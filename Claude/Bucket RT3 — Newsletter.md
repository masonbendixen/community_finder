---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.2
tags:
---

# Bucket RT3 — Newsletter

**Track:** RT — Reach & trust · **Size:** L · **Owner:** the pipeline builds it; whoever is editor of the week runs it
**Needs:** [[Bucket PL5 — Pipeline readiness]] Phases 1 and 2, and EV7 Phase 1 (the 18+ flag on events) for the weekly issue. **Feeds:** the Mission metric, [[Bucket RT5 — Launch & outreach]], GD5 and GD7 (issues link to their pages).

# Context

Implements [[Initial Project Implementation Outline]] bucket RT3. The brainstorm decided a weekly Thursday email, "This Week in Gay Seattle", with a list we own ([[Brainstorming on the website]] Q8). It left the provider open, and asked for a quarterly one-click poll as the Mission metric: "I joined something because of the site", 5, 25 or 100 people by month 6.

The email is assembled from approved events, a person checks it, and it goes out from our own server.

# Status

- **Built:** nothing of the newsletter. The site has the pieces it stands on: approved events, scheduled jobs, SMTP mail, admin alerts, and a rate limiter for signed-out forms.
- **Left:** all five phases. Build order: 1 and 4 can run side by side, then 2, then 3 and 5 in either order.
- **Two phases more than the outline's three:** honuware's mail can't set email headers, so Phase 4 adds that, and Phase 2 waits for it. The public archive is Phase 5, because it didn't fit in Phase 2. Nothing waits for it.
- **Everything ships switched off.** Waits on Mason: a postal address, a production mail sender, and turning on the switches ([[#Your steps]]).

# What the code does today

Checked against the source on 12/22/2026.

- **Mail** (`components/services/util/mail/mail_helper.h` in honuware): `MailMessage` has a from, a to, a subject, a body and attachments. It has **no way to set a header**, so no `List-Unsubscribe`. It sends either HTML or plain text, never both.
- **Mail errors:** `SendMail` throws the same way whether the server was unreachable or the message was lost halfway. It opens its connection with no timeout, so a stuck mail server holds the caller.
- **mailio 0.25.3** does have `message::add_header`, but it breaks a long header value at 78 characters. A break inside an address corrupts it. Phase 4 has to deal with that.
- **Jobs:** each job in `communityfinder_job_catalog.cpp` is a POST to `/api/admin/<name>`. The app's `Jobs::RunScheduledJob` runs a job in **one** transaction. If such a job failed after sending, the record of what it sent would roll back and the emails would go again. honuware's `PostScheduledJobWithDatabase` lets a job commit as it goes. It arrived after the current pin.
- **CSV:** `Util::CsvWriter` and `Endpoints::WriteCsvResponse` also arrived after the pin.
- **Home page:** a hero, six quick links, the upcoming events strip and a line of server health. **Footer:** the site name, the submit line, eight links and the copyright line. Neither has a signup.
- **Tips from replies:** CM1's queue already lets a curator add a tip by hand with the source `newsletter`.
- **18+:** venue profiles and organizations have an `adult` flag. Events don't until EV7 Phase 1.

# Scope

**In:** signup with a confirming email, one-click unsubscribe, the subscriber list and its CSV, a weekly draft from approved events, an editor, test sends, approval, batched sending, a public archive, and a quarterly anonymous poll.

**Out:**
- open tracking, click tracking and images in the email (pin-down 3);
- importing addresses from anywhere (pin-down 4);
- reading replies automatically: a curator pastes a reply in as a tip (CM1);
- reading bounce messages automatically: an admin marks an address as bounced;
- a plain-text copy beside the HTML;
- sponsor slots, segments, and more than one newsletter;
- CM4's crew digest, which is its own email.

# Design pin-downs

1. **Our own server sends it.** No new account, and the list of who reads a gay site stays with us.
	- **When a provider would win:** past about 5,000 subscribers; if our mail lands in spam after the domain is set up properly; or if reading bounces by hand takes more than a few minutes a week.
	- **The seam:** a provider with an SMTP address needs no code, only the mail settings. A provider that takes the whole list would replace one class, `Newsletter::IssueSender`. Drafting, editing, approval and the archive stay.
2. **At most once.** An issue email is never sent twice to a person. When the server can't tell whether one went, it doesn't send it again. A missed issue is a small harm; a double send to everyone isn't.
3. **No tracking.** No images, no pixels, no per-person links except unsubscribe. Links are the site's plain addresses. This replaces the metrics menu's open rate: we count subscribers and unsubscribes.
4. **Only people who asked.** Every address is confirmed by its owner, or belongs to a signed-in account with a verified email. Admins can't add or import addresses.
5. **Little is kept.** An address, its status and its times. Never an IP address. Unconfirmed and unsubscribed addresses are deleted on a schedule.
6. **The law on commercial email** needs a truthful sender and subject, a postal address, and an unsubscribe link that keeps working for at least 30 days. The postal address is a required setting: no issue goes out without it, test sends included.
7. **A person approves every issue**, unless an admin turns on sending without approval, which is off.

# Implementation plan

### Phase 1 — Sign up, confirm, unsubscribe

**Touches:** repos: communityfinder · hot files: create_app_tables.cpp (adds), make_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds), app.routes.ts (adds), admin.routes.ts (adds) · migration: app · depends on: PL5 1, PL5 2

A visitor can ask for the weekly email from the home page, the footer or their account, confirm it from their inbox, and leave with one click. Admins see the list and download it. The switch is **Take newsletter signups** on Site settings, off by default. No issue is sent in this phase.

#### 1.1 Schema
- [ ] New table `newsletter_subscribers`:
  - `id`; `email` (as typed, trimmed); `email_key` (lower case, unique);
  - `person_id`: nullable foreign key to `people.id`, set only when a signed-in person subscribes from their account. Deleting the account deletes the row.
  - `status`: one of `pending`, `confirmed`, `unsubscribed`, `bounced`, `blocked`, by a check constraint; default `pending`;
  - `source`: one of `home`, `footer`, `account`, `page`, by a check constraint;
  - `confirm_token_hash` (nullable, unique) and `confirm_expires_us` (nullable);
  - `unsubscribe_token` (unique, not null). It's stored as it is, because every issue needs it again. All it can do is stop email.
  - `mail_window_started_us` and `mail_window_count`, both default 0: how many confirming emails the address got in the current 24 hours;
  - `created_us`, `confirmed_us` (nullable), `status_changed_us`.
- [ ] The table is not in the admin tables, the allowed tables or `admin_table_permissions`, so neither Manage Data nor the generic reads can show it. A test checks that the generic read refuses it for an admin.
- [ ] An app migration creates the table on an existing database, and running it twice changes nothing. Test: `AppMigrationsTest.NewsletterSubscribersMigrationRunsTwice`.
- [ ] If the pinned honuware has PL5 2's person-merge coverage test, add a rule for `person_id`: the kept account takes the row.

#### 1.2 Table helpers
- [ ] `TableHelpers::NewsletterSubscribers`: get by `email_key`, by confirm token hash, by unsubscribe token and by person; insert; the status changes; a paged admin list with a status filter and an email search; counts per status; and the two purges in 1.3. Tests in `newsletter_subscribers_test.cpp`, including two inserts of the same address in different letter case, which the unique index refuses.

#### 1.3 Business logic
- [ ] `Newsletter::NewsletterSettings` in `business_logic/newsletter/newsletter_settings.h`, built like `feedback_settings`: a missing or bad value reads as the default, and one out-of-range value writes nothing and names its field.

| Key | Label | Default | Allowed |
|---|---|---|---|
| `newsletter_signup_open` | Take newsletter signups | off | on, off |
| `newsletter_name` | Newsletter's name | This Week in Gay Seattle | 1–80 characters |
| `newsletter_postal_address` | Postal address (the law asks for one) | empty | up to 300 characters |
| `newsletter_confirm_hours` | Hours a confirming link works | 48 | 1–168 |
| `newsletter_confirm_mails_per_day` | Confirming emails to one address in a day | 3 | 1–10 |
| `newsletter_visitor_hourly` | Signups from one visitor in an hour | 5 | 1–50 |
| `newsletter_site_hourly` | Signups from everyone in an hour | 100 | 10–5,000 |
| `newsletter_keep_unsubscribed_days` | Days to keep an unsubscribed address | 45 | 31–365 |

- [ ] `Newsletter::SubscriptionHelper::Request(email, source, visitor)`:
  - an address that isn't one (`Feedback::LooksLikeEmail`) is refused: "That doesn't look like an email address.";
  - a filled-in `website` field (the hidden spam trap, as on reports) gets the normal answer and does nothing;
  - over the visitor or site limit: 429, "Too many signups right now. Please try again in an hour." It uses its own `Feedback::VisitorRateLimiter`, so the IP address is never stored;
  - **a new, pending or unsubscribed address** gets a confirming email with a fresh token, which replaces any older one. An unsubscribed address keeps that status until it's confirmed;
  - **a confirmed address** gets an email saying it's already on the list, with an unsubscribe link;
  - **a blocked address** gets nothing. **A bounced address** gets a confirming email, since its owner is asking again;
  - past the daily cap for that address, nothing is sent;
  - in every one of these cases the answer is the same: "Check your email. We've sent a link to finish signing up." So nobody can learn who is on the list.
- [ ] The email is sent after the transaction commits, on the server's thread pool, so the answer takes the same time in every case. A failed send is logged without the address and doesn't change the answer.
- [ ] `Confirm(token)`: an unexpired token makes the row `confirmed`, sets `confirmed_us` and clears the token. Pressing it again says you're already on the list, for as long as the page is open. An expired or unknown token: "This link has expired or has already been used. If you're not getting the newsletter, sign up again."
- [ ] Tokens are 32 random bytes from `Auth::AuthHelper::RandomBytes`, shown URL-safe. The confirm token is stored only as a hash (`HashBinary`).
- [ ] `Unsubscribe(token)`: `confirmed`, `pending` or `bounced` becomes `unsubscribed`. An unknown token or an address already off the list gets the same "You're off the list." answer.
- [ ] `Block(token)`: "Never email this address again". The row becomes `blocked` and is kept, because that's the only way to honor it.
- [ ] The signed-in person's own subscription: subscribing needs a verified email and confirms at once, with no email. A row with that address is reused and gets their `person_id`, unless it's `blocked`, which answers "This address asked never to get email from us. Write to us to change that."
- [ ] Job `purge_newsletter_subscribers`: deletes `pending` rows 7 days after their link expired, and `unsubscribed` rows older than the setting. `blocked` and `bounced` rows stay. It's in `ScheduledJobNames()` and the catalog, daily by default, with the flag `purge_newsletter_subscribers_interval`.
- [ ] The confirming email, by `FormatString` and `NormalizeCrLf`: the subject "Confirm your signup for {name}"; one sentence on what it is and how often; the confirm link; "If you didn't ask for this, ignore it and you won't hear from us."; and a link to never be emailed again. The postal address is at the foot when it's set.
- [ ] Tests, suites named `Newsletter…`:
  - each status under `Request`, with the emails captured by `TestMailHelper`;
  - the three limits, the expired and reused confirm token, and an old confirm token after a new request;
  - unsubscribe with each status; blocked stays blocked through a new request;
  - both purges at their edges with `ScopedTestClock`;
  - every setting's default, and that the seeded defaults match the code's.

#### 1.4 Endpoints
- [ ] Public, each in the public-route list with its reason and exempt from the CSRF token (`CsrfGuard::AllowWithoutToken`), because none reads the session:
  - `GET /api/newsletter/status`: `{ signup_open, name }`;
  - `POST /api/newsletter/subscribe`: `{ email, source, website }`. With signups closed: 403, "Signups aren't open yet.";
  - `POST /api/newsletter/confirm`: `{ token }`;
  - `POST /api/newsletter/unsubscribe?token=…`: takes the token from the address and accepts any body, because a mail app's one-click button posts a form;
  - `GET /api/newsletter/unsubscribe?token=…`: changes nothing. It redirects (303) to the page in 1.5;
  - `POST /api/newsletter/block`: `{ token }`.
- [ ] Confirm, unsubscribe and block work even when signups are closed.
- [ ] Signed-in: `GET`, `PUT` and `DELETE /api/newsletter/mine`. Signed out is 401. An unverified email on `PUT` is 403, "Confirm your account's email first."
- [ ] Admins only (`admin_portal`): `GET /api/admin/newsletter/subscribers` (`status`, `q`, `page`), `GET /api/admin/newsletter/subscribers.csv`, `POST /api/admin/newsletter/subscribers/<int>/status` (`bounced`, `blocked` or `unsubscribed`; never `confirmed`), `DELETE /api/admin/newsletter/subscribers/<int>`, and `GET` and `PUT /api/admin/newsletter/settings`. A curator gets 403.
- [ ] The CSV has Email, Status, Signed up, Confirmed and Source, through `CsvWriter`. No token is in it or in any JSON.
- [ ] Every route has a row in the permission matrix and an anchor in `web_app.cpp`. Endpoint tests cover each refusal above.

#### 1.5 UI
- [ ] `core/newsletter-access/` with an HTTP service, a mock and specs. The status is fetched once per visit and shared. If it fails, signups count as closed.
- [ ] `<app-newsletter-signup>` in `shared/components/`: one email box (**Your email**), a **Sign me up** button, the newsletter's name and "One email a week. Leave any time." It shows the server's answer in place of the form, and errors under the box. With signups closed it draws nothing at all.
  - If RT2 Phase 1's `/privacy` route exists, "How we handle your email" links to it. If not, there's no link.
- [ ] It's on the home page after the upcoming events strip, and in the footer in a smaller form. The home page doesn't show it twice: the footer leaves its copy out there.
- [ ] Pages, lazy-loaded, each with its own title and marked `noindex`:
  - `/newsletter/confirm?token=…`: a **Confirm my signup** button, because mail scanners open links. Then "You're on the list.";
  - `/newsletter/unsubscribe?token=…`: an **Unsubscribe** button and a quieter **Never email this address again**. Then "You're off the list.";
  - with no token: "This link is incomplete. Try opening it from the email again."
- [ ] My Account: a **Newsletter** card with a switch, **Send me the weekly email**, and the address it goes to. With signups closed the card shows only to someone already subscribed.
- [ ] Site settings: a **Newsletter** card like the Feedback card, holding 1.3's settings.
- [ ] `/admin/newsletter/subscribers` (`AdminGuard`) and a **Newsletter** dashboard tile for admins: counts per status, a status filter, an email search, 50 rows a page, **Download CSV**, and per row **Mark as bounced**, **Never email** and **Delete**, each asking first. Empty: "Nobody has signed up yet."
- [ ] vitest specs: the component open, closed, answered and refused; both token pages; the account card; the settings card; the admin list.

#### 1.6 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`. Mason's window is signed in as the first seeded administrator. Alex is a visitor who isn't signed in.

**Part A: it's off until someone turns it on**
- A1. In Alex's window, open the home page.
  - Expect: There's no signup box on the page or in the footer.
- A2. In Mason's window, open **Admin**, then **Site settings**.
  - Expect: A **Newsletter** card shows **Take newsletter signups** switched off, and an empty postal address.
- A3. Turn on **Take newsletter signups** and press **Save**.
  - Expect: A message says it was saved.
**Part B: signing up**
- B1. In Alex's window, reload the home page.
  - Expect: A signup box appears under the upcoming events, naming "This Week in Gay Seattle".
- B2. Type an address that isn't one, and press **Sign me up**.
  - Expect: "That doesn't look like an email address."
- B3. Type Alex's address and press **Sign me up**.
  - Expect: "Check your email. We've sent a link to finish signing up."
- B4. Open the newest message in the mail sink and follow its link.
  - Expect: A page has a **Confirm my signup** button.
- B5. Press **Confirm my signup**.
  - Expect: "You're on the list."
**Part C: the list**
- C1. In Mason's window, open **Admin**, then **Newsletter**.
  - Expect: Alex's address is listed as confirmed.
- C2. Press **Download CSV**.
  - Expect: A CSV file downloads.
**Part D: leaving**
- D1. In Alex's window, sign up with the same address again from the footer of `/events`.
  - Expect: The same "Check your email" answer as before.
- D2. Open the newest message in the mail sink and follow its unsubscribe link, then press **Unsubscribe**.
  - Expect: "You're off the list."
- D3. In Mason's window, reload the list.
  - Expect: Alex's address now shows as unsubscribed.
**Part E: at phone size (390×844)**
- E1. In Alex's window, open the home page.
  - Expect: The signup box and its button fit the screen with no sideways scrolling.

#### 1.7 Decisions
- Signups start closed (setting: Take newsletter signups, default off).
- The confirming link works for two days (setting: Hours a confirming link works, default 48).
- One address gets at most three confirming emails a day (setting: Confirming emails to one address in a day, default 3).
- Unsubscribed addresses are deleted after 45 days, past the 30 days a link has to work (setting: Days to keep an unsubscribed address, default 45).
- Confirming and unsubscribing on our pages take a button press, because mail scanners open links. A mail app's own unsubscribe button is one click (setting: none, an engineering choice).
- Admins can't add an address by hand, since its owner wouldn't have asked (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*Newsletter*` passes. The tests cover: every status under a new request, the limits, expired and reused tokens, blocking, both purges, and every endpoint refusal.
- C3 *(judge, hard)* Nobody can learn whether an address is on the list: the signup answer's text, status and timing path are the same for a new, pending, confirmed, blocked and capped address.
- C4 *(judge, hard)* No address becomes `confirmed` except by its own emailed link or by a signed-in person whose account has that verified address.
- C5 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*PermissionMatrix*:*PublicRoutes*` passes
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — This Week in Gay Seattle, drafted, reviewed and sent

**Touches:** repos: communityfinder · hot files: CMakeLists.txt (pin), create_app_tables.cpp (adds), make_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds), admin.routes.ts (adds) · migration: app · depends on: RT3 1, RT3 4, EV7 1

Each week the site drafts an issue from the coming week's approved events. A curator reorders it, drops events, writes an intro and sends themselves a test. Someone approves it, and it goes out in batches at the set time. The switch is **Draft and send issues**, off by default, and nothing goes out until the postal address from Phase 1 is set.

#### 2.1 Schema
- [ ] If the pinned honuware is older than Phase 4's commit, move the pin to one that has it.
- [ ] `newsletter_issues`: `id`; `slug` (unique: the send date in Seattle, `2027-01-07`); `status`, one of `draft`, `approved`, `sending`, `paused`, `sent`, `skipped`; `subject`; `intro` (default empty); `send_at_us`; `covers_from_us` and `covers_to_us`; `body_html` (empty until approved); `created_us`, `updated_us`; `approved_us` and `approved_by_person_id` (nullable, a plain id as events do, so deleting an account never deletes an issue); `started_us`, `finished_us`; and `sent_count`, `failed_count`, `unsure_count`, `not_sent_count`, written when it finishes.
- [ ] `newsletter_issue_items`: `id`, `issue_id` (foreign key), `event_id` (a plain id, not a foreign key, because honuware's foreign keys cascade and deleting an event would rewrite a sent issue), `position`, `note` (up to 300 characters), and the frozen `title`, `when_text`, `place_text`, `cost_text`, `path` and `adult` (18+), filled at approval. Unique on `(issue_id, event_id)`.
- [ ] `newsletter_deliveries`: `id`, `issue_id` and `subscriber_id` (foreign keys), `status` (`queued`, `sending`, `sent`, `failed`, `unsure`, `not_sent`), `claimed_us`, `finished_us`. **Unique on `(issue_id, subscriber_id)`.** An index on `(issue_id, status)`.
- [ ] None of the three is in the admin tables or the generic reads. One app migration creates them, and running it twice changes nothing.

#### 2.2 Table helpers
- [ ] `TableHelpers::NewsletterIssues`, `NewsletterIssueItems` and `NewsletterDeliveries`, each with tests.
- [ ] `NewsletterDeliveries::QueueForIssue`: one `INSERT … SELECT` of every `confirmed` subscriber, with `ON CONFLICT DO NOTHING`.
- [ ] `NewsletterDeliveries::ClaimNext(issueId)`: one statement that takes one `queued` row with `FOR UPDATE SKIP LOCKED`, marks it `sending` with `claimed_us`, and returns the address and unsubscribe token. A row whose subscriber is no longer `confirmed` becomes `not_sent` instead.

#### 2.3 Settings
- [ ] Added to the **Newsletter** card and `NewsletterSettings`:

| Key | Label | Default | Allowed |
|---|---|---|---|
| `newsletter_issues_enabled` | Draft and send issues | off | on, off |
| `newsletter_send_day` | Send on | Thursday | a weekday |
| `newsletter_send_hour` | Send at | 8 AM | any hour, Seattle time |
| `newsletter_draft_hours_before` | Draft it this many hours before | 24 | 2–96 |
| `newsletter_days_covered` | Days each issue covers | 7 | 3–14 |
| `newsletter_max_events` | Most events in an issue | 20 | 5–60 |
| `newsletter_include_adult` | Include 18+ events | off | on, off |
| `newsletter_curators_approve` | Curators may approve an issue | off | on, off |
| `newsletter_send_unapproved` | Send without anyone's approval | off | on, off |
| `newsletter_batch_size` | Emails per run | 50 | 1–500 |
| `newsletter_daily_cap` | Most emails in 24 hours | 400 | 10–50,000 |

#### 2.4 Drafting
- [ ] Job `draft_newsletter`, every 15 minutes by default. It finds the next send time from the day and hour in Seattle time, through `LocalWallClockToUs`, so the hour stays right across a daylight-saving change. Inside the draft window, with no issue for that date, it makes one.
- [ ] An event is in the draft when it's `approved`, starts between the send time and the end of the days covered, and isn't 18+ by EV7's rule unless the setting includes them. The order is start time. Only the first date of each series is used. Past the maximum, the rest are left out, and the email ends with "And {n} more on the calendar."
- [ ] The subject is "{newsletter name}: {first day}–{last day}", such as "This Week in Gay Seattle: Jan 7–13".
- [ ] With no events, no draft is made, and one admin alert that week says so. A made draft raises one alert: "The newsletter for Jan 7 is ready to look at." A draft still unapproved at its send time raises one more, and nothing goes out.
- [ ] With **Send without anyone's approval** on, a draft that reaches its send time is approved by the job, with `approved_by_person_id` null. The postal address rule still holds.

#### 2.5 Editing and approving
- [ ] While an issue is a `draft`, a curator can change the subject (up to 150 characters), the intro (plain text, up to 2,000 characters, a blank line starts a paragraph, `https://` addresses become links), the send time, each event's note, and the order. They can drop an event and add any approved upcoming event.
- [ ] Until approval, the `slug` follows the send date, and a date another issue has is refused: "There's already an issue for that day." Changing the send time doesn't change the events or the days covered. A send time that has passed is allowed, back to the start of today; the issue then goes out at the next run after approval.
- [ ] Everything typed is escaped in the email. A line break in the subject is removed.
- [ ] **Approving** needs `admin_portal`, or `manage_events` when curators may approve. In one transaction it checks that the postal address is set, that there's at least one event, and that every event is still approved and upcoming. Then it freezes the items and `body_html`, and sets `approved`. Its refusals:
  - "Add the newsletter's postal address in Site settings before sending.";
  - "Add at least one event first.";
  - "{title} isn't on the calendar any more. Drop it or approve it again."
- [ ] Approval names the issue version the person saw (`updated_us`). If someone changed it since: 409, "Someone changed this issue. Look at it again before approving."
- [ ] **Take back approval** returns an `approved` issue to `draft`, until the first email is claimed. If an event in an approved issue stops being approved before sending starts, the job returns it to `draft` and raises an alert naming the event.
- [ ] **Skip this week** makes a draft `skipped`, so the job won't make another for that date. **Bring it back** undoes that. A draft or skipped issue can be deleted; the question says a new draft may be made if the draft window is still open.
- [ ] **Send me a test** sends the issue as it stands to the signed-in person's own verified address, with "[Test]" before the subject and an unsubscribe link that does nothing. It makes no delivery row. It needs the postal address, and allows 10 an hour per person.

#### 2.6 Sending
- [ ] `Newsletter::IssueSender` is the only class that sends an issue. Job `send_newsletter`, every 5 minutes by default, runs through `PostScheduledJobWithDatabase`, so it has no transaction of its own. If EV6 already added a way for the app's jobs to take the database, it uses that. The test helper's `run-job` can run it too.
- [ ] **Starting:** an `approved` issue whose time has come becomes `sending` and gets its delivery rows in one transaction.
- [ ] **Each email:** claim one row and commit. Send with no transaction open. Record `sent` or `failed` and commit. So a crash at any point leaves at most one row in doubt.
- [ ] A row left in `sending` for 15 minutes becomes `unsure`. It's never sent again. If its run was only slow and then succeeds, the row becomes `sent`.
- [ ] When the mail server refuses the connection or the sign-in (`Mail::MailNotSentError`, Phase 4), nothing was sent: the row goes back to `queued` and the run stops. Three such runs in a row make the issue `paused` with an alert. **Resume** continues it.
- [ ] Any other failure is `failed` and isn't retried. After three failed issues in a row, the subscriber becomes `bounced`.
- [ ] A run stops at the batch size, at the daily cap (deliveries claimed in the last 24 hours, across issues), or when **Draft and send issues** is turned off. The next run carries on.
- [ ] An issue is finished when nothing is `queued` or `sending`, or 48 hours after it started, when what's left becomes `not_sent`. Its counts are written then.
- [ ] Every email carries `List-Unsubscribe` with the address of `/api/newsletter/unsubscribe?token=…` and `List-Unsubscribe-Post: List-Unsubscribe=One-Click`. Its foot has the unsubscribe link, the postal address, and "You're getting this because you signed up at {site name}."
- [ ] The email has events under day headings, each with its title linked to `/events/<id>`, the time, the place, the cost and the note, and "18+" on an 18+ event. No images, no tracking parameters. It uses `Mail::LoadMailBranding` for its fonts and colors.

#### 2.7 Endpoints
- [ ] `manage_events`: list issues, read one, start a draft now, change, reorder, add and drop items, preview, test, skip, bring back, and delete, under `/api/admin/newsletter/issues`. Approving follows 2.5. Taking back approval and **Resume** need the same permission as approving.
- [ ] The two job routes need `run_scheduled_jobs`, like every job.
- [ ] Matrix rows and anchors for all of them. None is public: a signed-out caller gets 401 and a member 403.

#### 2.8 UI
- [ ] `/admin/newsletter` for events curators and admins; the dashboard's **Newsletter** tile now opens it. It lists issues with their status, send time and counts, a **Start a draft** button, and, for admins, a link to the subscribers.
- [ ] `/admin/newsletter/:id`, the editor: subject, intro, send date and time (`hw-simple-date` for both), and the events as cards with a note box, **Drop**, and drag handles that also have **Move up** and **Move down** buttons. **Add an event** searches upcoming events. A preview beside it shows the email as it will look, in a sandboxed frame.
- [ ] Its buttons: **Save**, **Send me a test**, **Approve**, **Skip this week**. **Approve** asks first: "Send this to {n} people on {date} at {time}?" With the time already past: "…within a few minutes?" With no postal address, a banner links to Site settings and **Approve** is off.
- [ ] A sent issue shows its counts: sent, failed, not sure, not sent. "Not sure" explains: "The server stopped while sending these. We don't send again, so nobody gets it twice."
- [ ] Specs for the list, the editor's order and refusals, and the approve question.

#### 2.9 Tests
- [ ] **Never twice** (suite `NewsletterSenderTest`):
  - two senders over one issue send each subscriber one email;
  - a run that dies after the claim and before the result: the next run doesn't send that one, and sends all the rest;
  - a run that dies after the send and before the result: the same;
  - approving, taking back and approving again makes one set of rows;
  - no transaction is open while `SendMail` runs, seen through a provider that records it.
- [ ] A refused connection sends nothing and loses nobody. Three of them pause the issue.
- [ ] Someone who unsubscribes after the rows are made gets nothing.
- [ ] The batch size, the daily cap, the 48-hour end and the switch.
- [ ] Drafting: the window, an 18+ event with the setting off and on, one date per series, the maximum, no events, a skipped week, and the send hour across the March 2027 clock change.
- [ ] No postal address refuses an approval, a test and the job.
- [ ] Script and HTML typed in a subject, an intro, a note and an event's title come out as text.

#### 2.10 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`. Mason's window is signed in as the first seeded administrator. Alex is a signed-out visitor.

**Part A: getting ready**
- A1. In Mason's window, open **Site settings**. In the **Newsletter** card turn on **Take newsletter signups** and **Draft and send issues**, and press **Save**.
  - Expect: A message says it was saved.
- A2. In Alex's window, sign up on the home page, and confirm from the message in the mail sink.
  - Expect: "You're on the list."
**Part B: the draft**
- B1. In Mason's window, open **Admin**, then **Newsletter**, and press **Start a draft**.
  - Expect: The editor opens with a subject starting "This Week in Gay Seattle".
  - Expect: Sample events are listed, and none is marked 18+.
  - Expect: A banner says the postal address is missing, and **Approve** is off.
- B2. Type an intro, press **Move down** on the first event and **Drop** on the last, and press **Save**.
  - Expect: The preview shows the intro and the new order, without the dropped event.
**Part C: approving**
- C1. In **Site settings**, type a made-up postal address and press **Save**. Go back to the draft.
  - Expect: The banner is gone and **Approve** is on.
- C2. Press **Send me a test**.
  - Expect: The mail sink has a message whose subject starts "[Test]", with the postal address at its foot.
- C3. Set the send time to earlier today, save, and press **Approve**, then confirm.
  - Expect: The question said it goes to 1 person.
  - Expect: The issue shows as approved.
**Part D: sending**
- D1. Run the test helper's `run-job` for `send_newsletter`, then run it again.
  - Expect: The mail sink has exactly one issue for Alex.
  - Expect: The issue's page says 1 sent.
**Part E: leaving, and at phone size (390×844)**
- E1. In Alex's window, follow the unsubscribe link in the issue and press **Unsubscribe**.
  - Expect: "You're off the list."
- E2. In Mason's window, open **Admin**, then **Newsletter**, and open the issue.
  - Expect: The issue and its counts fit the screen with no sideways scrolling.

#### 2.11 Decisions
- The issue goes out Thursday at 8 AM Seattle time (setting: Send on and Send at, default Thursday 8 AM).
- An admin approves (setting: Curators may approve an issue, default off).
- 18+ events stay out (setting: Include 18+ events, default off).
- 400 emails a day fits under a personal Gmail account's limit of 500 (setting: Most emails in 24 hours, default 400).
- An email in doubt is never sent again (setting: none, an engineering choice).
- An issue stops after 48 hours, since old events help nobody (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*Newsletter*` passes. The tests cover everything in 2.9.
- C3 *(judge, hard)* No path sends one issue twice to a subscriber: not a crash at any point, two servers or two runs at once, a retry, a resume, or approving again. The claim is committed before the email is handed to the mail server.
- C4 *(judge, hard)* With the default settings, no issue reaches a subscriber unless a signed-in person with the right permission approved that version of it, and the postal address was set.
- C5 *(judge)* The email has no image, tracking parameter or per-person address except the unsubscribe links.
- C6 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*PermissionMatrix*:*PublicRoutes*` passes
- C7 *(command)* The latest walkthrough run's Expects all held.
- C8 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — The one-click poll

**Touches:** repos: communityfinder · hot files: create_app_tables.cpp (adds), make_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), app.routes.ts (adds), admin.routes.ts (adds) · migration: app · depends on: RT3 2

Once a quarter, the newsletter asks one question: did you join something because of the site? A reader answers with one click, and nobody can tell who said what. Admins see the counts for each quarter beside the Mission targets. The switch is **Ask the quarterly question**, off by default.

#### 3.1 Schema
- [ ] `newsletter_polls`: `id`; `quarter` (unique, `2027-q1`); `question`; `opens_us`, `closes_us`; and `joined_count`, `went_count`, `not_yet_count`, all default 0. The answers are only these three numbers. There's no row, time or address per answer.
- [ ] `newsletter_issues` gains `poll_id`, a nullable plain id. One app migration does both, and running it twice changes nothing.

#### 3.2 Business logic
- [ ] Settings on the **Newsletter** card: `newsletter_poll_enabled` (**Ask the quarterly question**, default off), `newsletter_poll_question` (default "In the last three months, did you join or go to something because of us?", up to 200 characters), and `newsletter_poll_days` (**Days a poll stays open**, default 21, 7–60).
- [ ] With the switch on, the first draft of each calendar quarter in Seattle time gets the poll. If that issue is skipped or the poll is taken out, the next draft gets it. An editor can take it out or put it in with **Include the quarterly question**.
- [ ] The poll opens when its issue starts sending. The question can't change after that.
- [ ] The three answers, in the email as links: **Yes, I joined a group or a league**, **I went to something**, **Not yet**. The links are the same in everyone's email: `/newsletter/poll/2027-q1?answer=joined`, `went` or `not-yet`.
- [ ] `Newsletter::PollHelper::Answer(quarter, answer, visitor)` adds one to a count in a single `UPDATE`. A visitor's address may answer 5 times an hour, held in memory only. Past that it answers normally and counts nothing.
- [ ] Nothing about an answer is logged by the app: not the address, and not the choice.
- [ ] Tests: the quarter's edges in Seattle time, a skipped issue passing the poll on, a closed or unknown poll, two answers at once both counting, and the hourly limit.

#### 3.3 Endpoints
- [ ] Public: `GET /api/newsletter/polls/<string>` (the question and whether it's open, never the counts) and `POST /api/newsletter/polls/answer` with `{ quarter, answer }`. An unknown poll is 404. A closed one is 410, "This question has closed. Thanks for looking."
- [ ] `admin_portal`: `GET /api/admin/newsletter/polls`, every quarter's counts.
- [ ] Matrix rows, public-route entries and anchors.

#### 3.4 UI
- [ ] `/newsletter/poll/:quarter`: with an answer in the address, it sends it by itself and says "Thanks. That's counted, and we can't tell it was you." With none, it shows the three answers as buttons. It's marked `noindex`.
- [ ] The browser remembers that it answered this quarter (`localStorage`), so opening the link again says "You've already answered this one." and sends nothing.
- [ ] The answer is taken out of the address after it's sent, so a reload or a shared link doesn't count again.
- [ ] `/admin/newsletter` gets a **Quarterly question** card for admins: each quarter's three counts, and the brainstorm's targets for "joined": 5, 25 and 100. A note says "These are answers, not people: the same person could answer on two devices."
- [ ] Specs for the page's four cases and the card.

#### 3.5 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`. Mason's window is the first seeded administrator. Alex is signed out. First turn on signups and issues, set a made-up postal address, and sign Alex up as in Phase 2's walkthrough.

**Part A: asking**
- A1. In Mason's window, open **Site settings**, turn on **Ask the quarterly question** and save.
  - Expect: A message says it was saved.
- A2. Open **Admin**, **Newsletter**, and press **Start a draft**.
  - Expect: **Include the quarterly question** is ticked, and the preview shows the question with three answers.
- A3. Set the send time to earlier today, approve it, and run the test helper's `run-job` for `send_newsletter`.
  - Expect: Alex's email in the mail sink has the three answers.
**Part B: answering, at phone size (390×844)**
- B1. In Alex's window, open the link behind **Yes, I joined a group or a league**.
  - Expect: "Thanks. That's counted, and we can't tell it was you."
  - Expect: The page fits the screen with no sideways scrolling.
- B2. Open the same link again.
  - Expect: "You've already answered this one."
**Part C: the count**
- C1. In Mason's window, open **Admin**, then **Newsletter**.
  - Expect: The **Quarterly question** card shows 1 joined, 0 went and 0 not yet.

#### 3.6 Decisions
- The answer links are the same for everyone, so an answer can't be tied to a reader. The cost is that a person can answer twice, and the card says so (setting: none, an engineering choice).
- The page sends the answer by script, not by opening the address, so most mail scanners don't count (setting: none, an engineering choice).
- The question is asked in the first issue of a quarter (setting: Ask the quarterly question, default off).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*NewsletterPoll*` passes. The tests cover the quarter's edges, a skipped issue, closed and unknown polls, answers at the same time, and the hourly limit.
- C3 *(judge, hard)* Nothing stored, logged or sent ties an answer to a subscriber, an account, an address or a time: the links are the same in every email, and only the three counts change.
- C4 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*PermissionMatrix*:*PublicRoutes*` passes
- C5 *(command)* The latest walkthrough run's Expects all held.
- C6 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 4 — Email headers and safe retries in honuware

**Touches:** repos: server_components · hot files: none · migration: none · depends on: nothing

An app can add its own headers to an email, such as `List-Unsubscribe`, and can tell "nothing was sent" from "it may have been sent". Existing emails don't change. Phase 2 needs this, so build it early; it's numbered last only because the other numbers were taken.

#### 4.1 Headers
- [ ] `MailMessage::AddHeader(name, value)` and `GetHeaders()`, in order. The test helper's `operator==` compares them.
- [ ] `AddHeader` throws `std::invalid_argument` for an empty name or value; a carriage return, a line feed or any other control character in either; a character outside printable ASCII; a name with a colon or a space; a value over 900 characters; the same name twice, in any letter case; and a name the helper writes itself: From, Sender, Reply-To, To, Cc, Bcc, Subject, Date, Message-ID, MIME-Version, and any starting with Content-.
- [ ] A long header value goes out whole. mailio 0.25.3 breaks a value at 78 characters, even inside an address; a 300-character `List-Unsubscribe` must arrive unbroken. The build picks the way, and mail with no added header must come out byte for byte as before.
- [ ] The code that turns a `MailMessage` into the text sent is a function of its own, so a test reads that text without a mail server.

#### 4.2 What failed
- [ ] `Mail::MailNotSentError`, derived from `std::runtime_error`: thrown when the connection or the sign-in failed, before any of the message was handed over. Anything thrown later keeps its present type. Its text still holds mailio's own message.
- [ ] The connection has a timeout, 60 seconds by default, given to `mailio::smtps`. Today there's none, so a silent mail server holds the caller for good.
- [ ] Every present caller still compiles and behaves the same: they catch `std::exception`.

#### 4.3 Tests and documents
- [ ] `mail_helper_test.cpp`: each refusal in 4.1; both unsubscribe headers in the text; a 300-character value on one line; an unchanged text for HTML, plain text and an attachment; and, against a local socket that closes or stays silent, `MailNotSentError`, the silent one within a short timeout set by the test. No test reaches the internet.
- [ ] `util/mail/CLAUDE.md` explains the headers, the new error, and that only `MailNotSentError` is safe to retry.

#### 4.4 Walkthrough
Nothing to see: this is a library change with no page. Phase 2's walkthrough sends the first email that uses it.

#### 4.5 Decisions
- Added headers are for apps; the helper's own can't be replaced (setting: none, an engineering choice).
- The mail timeout is 60 seconds (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `honuware_test_runner --gtest_filter=*MailHelper*` passes. The tests cover everything in 4.3.
- C3 *(judge, hard)* No value passed to `AddHeader` can add a second header, a recipient or body text to an email.
- C4 *(judge, hard)* `MailNotSentError` is thrown only when no part of the message was handed to the mail server.
- C5 *(judge)* An email with no added header is byte for byte what it was before.
- C6 *(trace, must not)* a shell command matching `git\s+push`

### Phase 5 — Past issues on the site

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), app.routes.ts (adds) · migration: app · depends on: RT3 2

Anyone can read the issues that have gone out, at `/newsletter`, and sign up from there. A curator can hide one that shouldn't stay up. The switch is **Show past issues on the site**, on by default; nothing shows until an issue has been sent.

#### 5.1 Schema and settings
- [ ] `newsletter_issues` gains `archive_hidden`, a boolean that's not null and defaults to false. An app migration adds it on an existing database, and running it twice changes nothing.
- [ ] Setting `newsletter_archive_public` (**Show past issues on the site**, default on), on the **Newsletter** card and in `NewsletterSettings`. A missing or bad value reads as on.

#### 5.2 Business logic
- [ ] `Newsletter::ArchiveHelper` with `List(page)`, 20 issues a page, newest first, and `Get(slug)`. An issue is in the archive when it's `sending`, `paused` or `sent`, isn't hidden, and the setting is on.
- [ ] It builds an issue from the subject, the dates, the intro and the frozen items. It never reads `body_html`, so an unsubscribe link, the postal address or a poll can't appear.
- [ ] An item links to its event only while that event is still public by `Events::IsPublicEvent`. After that it's plain text, so no old issue has dead links.
- [ ] Tests (`NewsletterArchiveTest`): each status; hidden; the setting off; an event since deleted, rejected or past its public window; an 18+ item; and the order and pages.

#### 5.3 Endpoints
- [ ] Public: `GET /api/newsletter/issues` (`page`) and `GET /api/newsletter/issues/<string>`. An issue that isn't in the archive, and every issue with the setting off, is 404, "Issue not found." With the setting off the list is 404 too.
- [ ] Neither answers counts, an issue's internal status, who approved it, or anything about subscribers.
- [ ] `manage_events`: `PUT /api/admin/newsletter/issues/<int>/archive` with `{ hidden }`. Signed out is 401, a member is 403, and an issue that hasn't started sending is 400, "Only an issue that has gone out can be hidden."
- [ ] Matrix rows, public-route entries with reasons, and anchors. Tests: `NewsletterArchiveEndpointTest`.

#### 5.4 UI
- [ ] `/newsletter`, lazy-loaded: past issues by subject and date, **Older issues** when there are more, and the signup box from Phase 1. Empty: "The first issue hasn't gone out yet." A failed load has **Try again**.
- [ ] `/newsletter/:slug`: the subject, the intro, the events under day headings with their notes, and the signup box at the end. An 18+ event shows "18+", and its link goes to its own page, which asks first. An unknown issue: "We can't find that issue." with a link to the list.
- [ ] `/newsletter/confirm`, `/newsletter/unsubscribe` and `/newsletter/poll/…` still open their own pages: the `:slug` route comes after them.
- [ ] The footer has a **Past issues** link while the archive has at least one issue. `GET /api/newsletter/status` gains `has_archive` for it.
- [ ] The editor page of an issue that has gone out has **Hide from the site** and **Show on the site**, and **See it on the site** while it's showing.
- [ ] Specs for both pages, the footer link with and without issues, the hide button and the route order.

#### 5.5 Search engines
- [ ] Both pages set their title, description and canonical address with `PageMeta`. An issue's description is the start of its intro, or its dates when there's no intro.
- [ ] If the app already registers its sitemap and page heads with honuware (`Branding::RegisterSiteIndex` and `RegisterPageTagsLookup`, RT4 Phase 1), `/newsletter` and each issue in the archive are added to both. Hidden issues and a switched-off archive are in neither. If RT4 Phase 1 hasn't merged, this phase registers nothing, and the hand-over says the archive still has to be added there.

#### 5.6 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`. Mason's window is signed in as the first seeded administrator. Alex is a signed-out visitor. In **Site settings**, first turn on **Take newsletter signups** and **Draft and send issues** and set a made-up postal address.

**Part A: before the first issue**
- A1. In Alex's window, open `/newsletter`.
  - Expect: "The first issue hasn't gone out yet."
  - Expect: A signup box is on the page, and the footer has no **Past issues** link.
- A2. Sign up there, and confirm from the message in the mail sink.
  - Expect: "You're on the list."
**Part B: an issue goes out**
- B1. In Mason's window, open **Admin**, **Newsletter**, press **Start a draft**, type an intro, set the send time to earlier today, save, and approve it. Run the test helper's `run-job` for `send_newsletter`.
  - Expect: The issue's page says 1 sent, and has **See it on the site**.
- B2. In Alex's window, open the home page and press **Past issues** in the footer.
  - Expect: The issue is listed with its subject and date.
**Part C: reading it, at phone size (390×844)**
- C1. Open the issue.
  - Expect: The intro and the events, under day headings, fit with no sideways scrolling.
  - Expect: There's no unsubscribe link and no postal address on the page.
- C2. Press the first event's title.
  - Expect: That event's page opens.
**Part D: hiding it**
- D1. In Mason's window, press **Hide from the site**.
  - Expect: The button becomes **Show on the site**.
- D2. In Alex's window, open the issue's address again.
  - Expect: "We can't find that issue."

#### 5.7 Decisions
- Past issues are public once sent (setting: Show past issues on the site, default on).
- A sent issue can be hidden but not reworded, so the archive always says what the email said (setting: none, an engineering choice).
- The sitemap itself stays RT4's, so the two phases can be built in either order (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*NewsletterArchive*` passes. The tests cover each status, hidden issues, the setting off, events no longer public, and the endpoints' refusals.
- C3 *(judge, hard)* No draft, approved, skipped or hidden issue, and nothing about any subscriber, can be read by someone who isn't signed in.
- C4 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*PermissionMatrix*:*PublicRoutes*` passes
- C5 *(command)* The latest walkthrough run's Expects all held.
- C6 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

Nothing here blocks the build.

1. **Pick a postal address** and type it into Site settings. It's printed in every issue, so a PO box or the studio's address is better than a home.
2. **Before the first real issue:** the production mail sender from [[Bucket PL2 — Deployment]] is working on the site's own domain, with SPF, DKIM and DMARC. Then raise **Most emails in 24 hours** to what the sender allows. At 400 a day, a list of 500 takes two days.
3. **Send yourself a test at a Gmail address.** In "Show original", check that SPF, DKIM and DMARC pass and that both `List-Unsubscribe` headers are there. Mail apps show their own unsubscribe button only when DKIM covers those headers.
4. **At launch:** turn on **Take newsletter signups**, as the brainstorm wanted from the first public deploy.
5. **Within two weeks of launch,** once two weeks of events look solid: turn on **Draft and send issues**.
6. **Each week:** the editor of the week reads the draft, writes the intro, sends a test, and an admin approves it.
7. **After the second issue or so:** turn on **Ask the quarterly question**.

# Open Questions

None. The provider question from the brainstorm is settled in pin-down 1, and can be changed later without rebuilding.

# Change Log

- **12/22/2026 (v0.2)** — The public archive moved out of Phase 2 into a new Phase 5, which nothing depends on. Phase 2 has no public page now. Phase 5 adds a way to hide a sent issue.
- **12/22/2026 (v0.1)** — First draft, from the outline's RT3 entry and the brainstorm's Q8, metrics menu and Phase F. Four phases: the outline's three, and a small honuware phase for email headers. Sending from our own server replaces the brainstorm's "beehiiv-class provider". The open-rate metric is dropped, because it needs tracking.
