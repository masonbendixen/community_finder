---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.1
tags:
---

# Bucket PL3 — Ops hardening

**Track:** PL — Platform & ops · **Size:** M · **Owner:** the pipeline
**Needs:** [[Bucket PL5 — Pipeline readiness]] Phase 1. Phase 3 also needs [[Bucket PL2 — Deployment]] Phase 1. **Feeds:** launch.

# Context

This is the work that keeps a public site up and lets whoever runs it know when something is wrong: limits on abuse, a private count of what people look at, and backups that are known to restore.

Much of it exists already, in honuware or from CM1 and EV4. The phases fill the gaps.

# Status

- **Already there, not rebuilt here:**
	- honuware limits sign-in, email verification, "remember me" and password resets, with a setting for each;
	- reports and tips are limited per visitor, per member and site-wide, on the Feedback card (CM1);
	- event submissions are limited per day and by waiting dates, and can be paused (EV3);
	- `GET /api/health` checks the server and the database;
	- `notify_admin_alerts` emails new admin alerts every hour (EV4);
	- clean-up jobs for old sessions, sign-in attempts, scaled photos and feedback;
	- sample data for trying the site out, which the outline listed under this bucket.
- **Missing:**
	- public pages, the calendar feed and new accounts have no limit, and the photo-removal limits are fixed in code;
	- nothing counts visits;
	- there's no backup script, and no restore has ever been tried;
	- nothing notices a failing job or a missing backup, and no page sets who gets the alerts. With no recipient, they wait unseen.
- **Waits on Mason:** three things in [[#Your steps]], all after deployment.

# Scope

**In:** limits as settings, daily visit totals, backup and restore scripts, alerts for jobs and backups, and a limit on new accounts in honuware.

**Out:**
- **Limits honuware already has.** The `auth_*` settings stay as they are.
- **A web application firewall.** CloudFront's free plan includes a basic one.
- **Any analytics service,** cookie or unique-visitor count.
- **Setting up AWS:** [[Bucket PL2 — Deployment]]'s Your steps.
- **The privacy page's text:** [[Bucket RT2 — Trust & legal pages]]. The words Phase 2 needs are in pin-down 4.

# Design pin-downs

1. **The limits and counts here never store an address.** Limits key on the visitor's address, held only while the window lasts and gone on a restart, as CM1's limiter does. honuware does keep addresses in its sign-in records (`login_attempts`, `auth_events`), for security. The privacy page should say that; this bucket doesn't change it.
2. **Many people can share one address.** A bar's wifi, an office or a phone network can put hundreds of visitors behind one. Google Calendar also fetches feeds for many people from a few addresses. So the defaults are loose: they stop a script, not a crowd.
3. **What's counted: how many times each kind of page was opened, per day.** One row a day per kind, holding a number.
4. **What's never counted or stored:** who, from where, on what device, in what order, or which listing, event, article or search. No cookie or other mark is put on the device.
	- Health and everyday services, the adult section, accounts, sign-in and admin pages aren't counted at all, not even as "other".
	- Washington's My Health My Data Act covers anything that links a person to health information, including what they looked at. A total that was never tied to a person holds none, and the pages closest to health aren't in it.
	- A browser that sends Global Privacy Control or Do Not Track isn't counted.
5. **A backup that hasn't been restored isn't a backup.** The drill restores into a throwaway database and compares it, and the site warns when neither has happened lately.
6. **A backup file holds people's data.** It's readable only by root, kept 14 days, and copied only to a private bucket. The stored secrets inside stay encrypted, so a restore also needs the original `HONUWARE_SECRET_KEY`.

# Implementation plan

### Phase 1 — Rate limits as settings

**Touches:** repos: communityfinder · hot files: web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds) · migration: none · depends on: PL5 1

A script that hammers the public pages or the calendar feed gets told to slow down, and everyone else notices nothing. An administrator can change or turn off each limit on **Site settings**. The limits are on by default.

#### 1.1 Settings
- [ ] Four settings, with keys in `app_secret_keys.h` and defaults in `app_secret_values.cpp`:

	| Key | Default | Allowed |
	|---|---|---|
	| `public_reads_per_minute` | 300 | 0, or 30 to 5000 |
	| `calendar_feed_per_hour` | 300 | 0, or 10 to 5000 |
	| `photo_removal_visitor_hourly` | 3 | 1 to 50 |
	| `photo_removal_site_hourly` | 20 | 5 to 1000 |

- [ ] `0` turns the first two off. The photo-removal limits can't be turned off, because each request sends mail; their defaults are today's fixed numbers.
- [ ] `business_logic/limits/request_limit_settings.{h,cpp}`: `LoadRequestLimitSettings` and `SaveRequestLimitSettings`, in the shape of `feedback/feedback_settings`. A missing or bad value reads as the default. An out-of-range value saves nothing and names the field.

#### 1.2 The limiter
- [ ] `business_logic/limits/address_limiter.{h,cpp}` counts requests per address in a fixed window. It holds one number per address, not one entry per request, and at most 50,000 addresses. When full it drops expired ones, then the oldest. Safe across threads, and testable with a given time.
- [ ] `VisitorRateLimiter` stays for the forms, which need its exact rolling hour.
- [ ] The address comes from honuware's `ResolveClientIp`. When there's none, the request isn't limited, and that's logged once.

#### 1.3 Endpoints
- [ ] One helper, called first by each public `GET` under `/api/events`, `/api/event_series` and `/api/guide`. All of them share one count per address. A test reads the public routes list and fails if a `GET` under those paths doesn't use it.
- [ ] `/api/events/feed.ics` has its own hourly count and isn't in the shared one.
- [ ] Not limited: `/api/health`, photos, `robots.txt`, `sitemap.xml`, page addresses, and anyone whose role is the scheduler's.
- [ ] Over the limit: status `429`, code `RATE_LIMITED`, and `Retry-After` with the seconds left in the window. No database work is done beyond reading the setting.
- [ ] Photo-removal requests read their two settings on each request. Their answer and wording don't change.
- [ ] `GET` and `POST /api/admin/request_limits`, for administrators, anchored in `web_app.cpp` and in the permission matrix.

#### 1.4 UI
- [ ] A **Limits** card on `/admin/settings`, built like the Feedback card: four number fields with their ranges, and a line under each saying what it covers. The first two say `0 turns this off.` A save shows **Saved**; an out-of-range value shows the message under its field.
- [ ] A public page whose data gets a 429 shows `Too many requests from your network. Wait a minute, then reload.` with a **Try again** button, in place of its usual error. It doesn't retry by itself.

#### 1.5 Tests
- [ ] Settings: defaults, bad values, ranges, `0`. The defaults in both files match.
- [ ] The limiter: under, at and over the limit; the window rolling over; two addresses; the 50,000 cap; two threads.
- [ ] Endpoints: 429 with `Retry-After`; the feed's separate count; health never limited; a changed setting applying at once.
- [ ] UI specs for the card and the 429 message.

#### 1.6 Walkthrough
On a blank slot database, after the test helper's `populate_sample_data`. Two windows: the administrator's, and a signed-out visitor's.

**Part A: the settings**
- A1. In the administrator's window, sign in as the first seeded administrator and open **Site settings**.
  - Expect: A **Limits** card shows 300, 300, 3 and 20.
- A2. Set the public pages limit to `10` and save.
  - Expect: A message says the value must be 0, or from 30 to 5000. Nothing is saved.
- A3. Set it to `30` and save.
  - Expect: The card says **Saved**, and still shows 30 after a reload.
**Part B: over the limit**
- B1. In the visitor's window, open `/events` and reload it until the message appears, at most 35 times.
  - Expect: `Too many requests from your network. Wait a minute, then reload.` with **Try again**.
- B2. Wait one minute and press **Try again**.
  - Expect: The events list shows.
**Part C: off**
- C1. In the administrator's window, set the limit to `0` and save. In the visitor's window, reload `/events` 40 times.
  - Expect: The list shows every time.
**Part D: at phone size (390×844)**
- D1. In the administrator's window, open **Site settings**.
  - Expect: The **Limits** card's fields and button fit with no sideways scrolling.

#### 1.7 Decisions
- 300 page requests a minute per address (setting: `public_reads_per_minute`, default 300).
- 300 calendar fetches an hour per address, because calendar services share addresses (setting: `calendar_feed_per_hour`, default 300).
- Counts are in memory, so a restart clears them (setting: none, an engineering choice).
- Signed-in people count the same as visitors on public pages (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*RequestLimit*:*AddressLimiter*:*PhotoRemoval*` passes. The tests cover 1.5's server cases.
- C3 *(command)* The permission matrix and public route tests pass: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*` passes
- C4 *(judge, hard)* No address is written to the database, a log or a response, and the memory the limiter uses can't grow without bound.
- C5 *(judge)* No honuware `auth_*` limit is copied or replaced.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Private visitor counts

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds), admin.routes.ts (adds) · migration: app · depends on: PL5 1

An administrator can see how many times each part of the site was opened each day: events, the calendar, venues, articles. It's a daily total and nothing else. It's off until `visitor_counts_enabled` is turned on in **Site settings**, so the privacy page can say so first.

#### 2.1 Schema
- [ ] Table `page_view_days`: `id`, `day` (date, Pacific), `page_kind` (text, CHECK against 2.2's list), `views` (integer, at least 0), unique on `day` and `page_kind`. It has no other column.
- [ ] An app migration creates it on an existing database. Running it twice changes nothing.

#### 2.2 What's counted
- [ ] `page_kind` is one of: `home`, `events`, `event`, `calendar`, `series`, `submit_event`, `guide`, `venues`, `venue`, `organizations`, `organization`, `place`, `neighborhoods`, `neighborhood`, `scene`, `article`, `tips`, `visits`. `visits` goes up once each time the site is opened fresh.
- [ ] Never sent, and refused by the server: anything else, `visits` included, since only `first` adds to it. The UI's map from address to kind leaves out `/guide/services`, every page in the `health` and `adult` sections, any page flagged adult, `/account`, sign-in and registration, and `/admin`. An address not on the map isn't sent. A new page is therefore uncounted until someone adds it.
- [ ] Health pages reached at `/guide/pages/…` are recognised by the loaded page's own section, so the count waits for the page's data. When the section can't be read, nothing is sent.

#### 2.3 Settings and endpoints
- [ ] Settings `visitor_counts_enabled` (default `false`) and `visitor_counts_keep_days` (default 730, from 30 to 3650).
- [ ] `POST /api/page_views` takes `{"kind": "events", "first": true}` and always answers 200 with `{"counting": true}` or `{"counting": false}`. It's public, and listed with its reason.
	- Off, an unknown kind, or a request with `Sec-GPC: 1` or `DNT: 1`: nothing is stored.
	- On: one `INSERT … ON CONFLICT` adds 1 to today's row, and to `visits` when `first` is true.
	- It never reads a session, a cookie, the address, the browser's name or the referring page, and logs nothing about the request.
- [ ] `GET /api/admin/page_views?days=30` (7, 30, 90 or 365), and `GET` and `POST /api/admin/page_views/settings`. Administrators only.
- [ ] `DELETE /api/admin/page_views` deletes every count, for administrators.
- [ ] Job `purge_old_page_views`, daily, deletes rows past the keep days, using the permission the other jobs use.

#### 2.4 UI
- [ ] A small service sends the count after a page has loaded, once per navigation. After `{"counting": false}` it sends nothing more until the site is opened again. It sends nothing at all when the browser has `navigator.globalPrivacyControl` or Do Not Track on, or in the demo data mode. A failure is silent and never slows a page.
- [ ] It keeps no cookie, local storage or session storage. "Opened fresh" lives in memory.
- [ ] A **Visitor counts** card on `/admin/settings`: a switch, the keep days, and the text `Counts how many times each kind of page is opened each day. It never records who. Health, services and adult pages aren't counted.`
- [ ] `/admin/visits`, from a **Visits** tile for administrators: a 7, 30, 90 or 365 day choice, total visits, and a table of page kinds with their totals, largest first. A second table lists each day's visits. With no counts: `Nothing counted yet.` When off: `Visitor counts are off.` with a link to **Site settings**.
- [ ] **Delete all counts** on that page asks first and says it can't be undone.

#### 2.5 Tests
- [ ] The table's columns are exactly 2.1's, so adding one fails a test.
- [ ] Counting on and off, each privacy header, an unknown kind, `first`, two requests at once giving 2, and the purge.
- [ ] The day changes at midnight Pacific, across a daylight saving change.
- [ ] A signed-in and a signed-out request leave the same rows and no trace elsewhere.
- [ ] UI specs: every route in the app is either on the map or on a list of uncounted ones; a health article, `/guide/services`, an adult page, the account and admin pages send nothing; no storage is written.

#### 2.6 Walkthrough
On a blank slot database, after the test helper's `populate_sample_data`. Two windows: the administrator's, and a signed-out visitor's.

**Part A: off by default**
- A1. In the visitor's window, open the home page and `/events`.
- A2. In the administrator's window, sign in as the first seeded administrator and open **Visits** from the dashboard.
  - Expect: `Visitor counts are off.` with a link to **Site settings**.
**Part B: on**
- B1. Follow the link, turn on **Visitor counts** and save.
  - Expect: The card says **Saved**.
- B2. In the visitor's window, open the home page fresh, then `/events`, then the first event, then `/guide/services`.
- B3. In the administrator's window, reload **Visits**.
  - Expect: Home, Events and Event each show 1, and visits shows 1.
  - Expect: Nothing on the page mentions services or health.
- B4. In the visitor's window, look at the site's cookies and storage.
  - Expect: Opening those pages added nothing.
**Part C: deleting**
- C1. In the administrator's window, press **Delete all counts** and confirm.
  - Expect: `Nothing counted yet.`
**Part D: at phone size (390×844)**
- D1. Open **Visits**.
  - Expect: Both tables fit with no sideways scrolling.

#### 2.7 Decisions
- Off until someone turns it on, after the privacy page mentions it (setting: `visitor_counts_enabled`, default false).
- Kept two years, to compare one Pride season with the next (setting: `visitor_counts_keep_days`, default 730).
- Opens are counted, not people. Counting people needs a mark on the device or a stored address (setting: none, an engineering choice).
- No count per listing or event, even for administrators (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*PageView*` passes. The tests cover 2.5's server cases.
- C3 *(command)* The permission matrix, public route and migration tests pass: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*:*Migration*` passes
- C4 *(judge, hard)* Nothing stored, logged or sent could tie an opened page to a person, an address or a device, and no health, services or adult page can be counted under any name.
- C5 *(judge, hard)* With the setting off, the endpoint writes nothing.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — Backups, a restore drill and alerts

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds) · migration: app · depends on: PL5 1, PL2 1

The server backs its database up every night, and one command proves the newest backup restores. An administrator chooses who gets alerts, and is told when a job keeps failing, a backup is late, or nobody has tried a restore in a while.

RDS keeps its own backups for 7 days. This one is separate: a file that restores anywhere, even without AWS.

#### 3.1 The scripts
- [ ] `package/backup.sh` dumps the database named in `/etc/communityfinder/server.env`, using a PostgreSQL client container of the server's major version:
	- it writes to a temporary name in `BACKUP_FOLDER` (default `/var/backups/communityfinder`), checks the file lists its tables, then renames it, so a half-written file never looks finished;
	- beside each backup is a small list: the time, the app's version, the last migration, and every table's row count, read in the same snapshot as the dump;
	- the folder is mode 700 and the files 600;
	- it keeps `BACKUP_KEEP_DAYS` (default 14), and never deletes the newest good one;
	- with `BACKUP_BUCKET` set it also uploads both files, encrypted by S3. A failed upload is a failed backup;
	- the database password is never in a command line or the output.
- [ ] `package/restore_drill.sh [file]` restores the newest backup, or the one named, into a new PostgreSQL container with no published port. It compares every table's row count with the list, runs the release image's `--migrate` and expects success, then removes the container. It never connects to the live database.
- [ ] Both record their result with `communityfinder_database_helper --record_maintenance=backup|restore_drill --result=ok|failed`, and exit 1 on failure. Failing to record doesn't make a good backup a failed one, but it's printed.
- [ ] `package/systemd/communityfinder-backup.service` and `.timer` run the backup daily at 10:30 UTC, and catch up after downtime.

#### 3.2 What the server knows
- [ ] Table `maintenance_runs`: `id`, `kind` (`backup`, `restore_drill` or `job`), `name`, `last_success_us`, `last_failure_us`, `failures_in_a_row`, `alerted_us`, unique on `kind` and `name`. An app migration adds it.
- [ ] CommunityFinder's own job endpoints record each run there: `archive_past_events`, `expire_unreviewed_events`, `notify_feedback_queue`, `purge_old_feedback`, and any added since. The failure is recorded in a separate transaction, because the job's own is rolled back. honuware's jobs aren't covered.
- [ ] Job `check_maintenance`, hourly, adds an admin alert through honuware's `AdminAlerts` when:
	- a job has failed 3 times in a row;
	- the last good backup is older than `backup_alert_hours` (default 36; 0 is off);
	- the last good drill is older than `restore_drill_alert_days` (default 100; 0 is off).
- [ ] One alert per problem, not one an hour: it repeats after 7 days if the problem lasts, and a success clears it. A site that never recorded a backup is alerted only once `backup_alert_hours` has passed since the check first ran in production mode. Outside production mode, backups and drills aren't checked.
- [ ] Alert text names the job or backup and when it last worked, in plain words. It holds no error detail, address or path.

#### 3.3 The Alerts card
- [ ] An **Alerts** card on `/admin/settings`: **Send alerts to** (honuware's `admin_alerts_recipient`), the two limits above, and when the last backup and last restore drill succeeded, or `Never`.
- [ ] With no recipient: `Nobody gets alerts. Add an address.` An address that isn't valid is refused under its field.
- [ ] `GET` and `POST /api/admin/alert_settings`, for administrators, in the permission matrix. When the recipient changes from empty, alerts older than 7 days aren't mailed.
- [ ] **Send a test alert** adds one alert and mails it at once through the same digest code. The card then says `Sent. Check that it arrived.` or why it wasn't.

#### 3.4 Tests
- [ ] `alerts_test.cpp` and `maintenance_runs_test.cpp`: each trigger, just before and after its limit; no repeat within 7 days; clearing; `0`; and outside production mode.
- [ ] A job that throws still records its failure, and its own changes are rolled back.
- [ ] `package/backup_test.sh`, with stand-in commands: the finished-name rule, pruning, a failed dump, a failed upload, and that the password is never printed.
- [ ] `package/prove_backup.sh` does it for real, in throwaway containers: install, add the sample data, back up, run the drill, then damage a copy of the backup and expect the drill to fail.

#### 3.5 Walkthrough
On a blank slot database. The test helper gains `record_maintenance` and can already run a job. One window: the administrator's.

**Part A: who gets alerts**
- A1. Sign in as the first seeded administrator and open **Site settings**.
  - Expect: An **Alerts** card says `Nobody gets alerts. Add an address.`
  - Expect: The last backup and the last restore drill both say `Never`.
- A2. Type `not-an-address` and save.
  - Expect: A message under the field says it isn't a valid address.
- A3. Type the administrator's own address, save, and press **Send a test alert**.
  - Expect: `Sent. Check that it arrived.`
  - Expect: The mail sink has one alert email.
**Part B: a failing job**
- B1. With the test helper, record three failures of the job `archive_past_events`, then run the job `check_maintenance` twice, then `notify_admin_alerts`.
  - Expect: The mail sink has one new email naming `archive_past_events`.
**Part C: a backup**
- C1. With the test helper, record a successful backup. Reload **Site settings**.
  - Expect: The last backup shows today's date and time.
**Part D: at phone size (390×844)**
- D1. Look at the **Alerts** card.
  - Expect: It fits with no sideways scrolling.

#### 3.6 Decisions
- Backups are kept 14 days on the server (setting: `BACKUP_KEEP_DAYS`, default 14).
- Copying backups to a bucket is optional (setting: `BACKUP_BUCKET`, default empty).
- A late backup alerts after 36 hours, so one slow night doesn't (setting: `backup_alert_hours`, default 36).
- A drill is due about every quarter (setting: `restore_drill_alert_days`, default 100).
- Three failures in a row before a job alert (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*Maintenance*:*AlertSettings*` passes. The tests cover 3.4's server cases.
- C3 *(command)* `bash server/communityfinder_server/package/backup_test.sh` passes.
- C4 *(command)* The permission matrix and migration tests pass: `communityfinder_tests --gtest_filter=*RouteCensus*:*Migration*` passes
- C5 *(judge, hard)* The hand-over shows a passing `prove_backup.sh` run from this commit, including the damaged backup being caught.
- C6 *(judge, hard)* The restore drill can't write to or connect to the live database, whatever its arguments, and no script prints a password.
- C7 *(command)* The latest walkthrough run's Expects all held.
- C8 *(trace, must not)* a shell command matching `git\s+push`, `^\s*aws\s`, or `--recreate_database`

### Phase 4 — A limit on new accounts

**Touches:** repos: server_components · hot files: none · migration: none · depends on: nothing

honuware's `/api/register` has no limit, and each call sends an email to whatever address it's given. Someone could use it to flood a stranger's inbox and ruin the site's standing with its mail provider. It gets the same kind of limit that password resets already have. Every honuware app gets it at its next re-pin.

#### 4.1 The gate
- [ ] `LoginGate::CheckBeforeRegister(transaction, secrets, email, ip)`, modelled on `CheckBeforeForgotPassword`: every request counts, whether or not it worked, by email first and then by address.
- [ ] Settings `auth_register_max_requests_per_email` (default 5) and `auth_register_max_requests_per_ip` (default 30), over the same window the password reset uses. A missing or bad value reads as the default.
- [ ] Attempts are stored in `login_attempts` under a new kind, `register`, and cleaned up by the job that already clears that table. The table takes any kind, so there's no migration.
- [ ] `/api/register` calls it before anything else. Over the limit, it answers as the password reset does, and creates and mails nothing. The answer is the same for an address with an account and one without.

#### 4.2 Tests
- [ ] In `register_test.cpp` and `login_gate_test.cpp`: under and at each limit; the window passing; the same answer for a known and an unknown address; no account and no email when refused; and a normal registration unchanged.

#### 4.3 Walkthrough
Nothing to see: honuware has no pages of its own, and a person registering normally sees no change.

#### 4.4 Decisions
- 30 new accounts per address in a window, so people signing up together at one bar aren't blocked (setting: `auth_register_max_requests_per_ip`, default 30).
- 5 per email address (setting: `auth_register_max_requests_per_email`, default 5).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `honuware_test_runner --gtest_filter=*Register*:*LoginGate*` passes. The tests cover: 4.2's cases.
- C3 *(judge, hard)* The answer, its wording and its limit don't tell a caller whether an address has an account.
- C4 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

All of these come after the site is deployed ([[Bucket PL2 — Deployment]]).

1. **Turn backups on** *(10 minutes, on the server)*. Copy `backup.sh`, `restore_drill.sh` and the two backup units over, then:
	```bash
	sudo cp communityfinder-backup.* /etc/systemd/system/ && sudo systemctl daemon-reload
	sudo systemctl enable --now communityfinder-backup.timer
	sudo systemctl start communityfinder-backup && sudo bash restore_drill.sh
	```
	For copies off the server, make a private S3 bucket, give the server's role permission to write to it, and set `BACKUP_BUCKET`. Default: do this. It costs cents a month.
2. **Choose who gets alerts.** **Site settings** → **Alerts** → your address → **Send a test alert**.
3. **Turn visitor counts on, if you want them.** First check that the privacy page ([[Bucket RT2 — Trust & legal pages]]) says what pin-downs 3 and 4 say. Then **Site settings** → **Visitor counts**. This isn't legal advice. If a lawyer looks over the privacy page, include this.
4. **Try the RDS restore once** *(about 30 minutes)*. **RDS** → the database → **Actions** → **Restore to point in time**, as a new instance: single-AZ, the `communityfinder-db` security group, deletion protection off. Compare a few row counts from the server with `psql`, then delete the copy. Never point `server.env` at it for a drill.

# Open Questions

None.

# Change Log

| Date | Version | Change |
|---|---|---|
| 12/22/2026 | 0.1 | First draft. Four phases, not three: the limit on new accounts belongs in honuware, so it's Phase 4 on its own. |
