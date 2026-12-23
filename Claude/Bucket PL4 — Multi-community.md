---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.1
tags:
---

# Bucket PL4 — Multi-community

**Track:** PL — Platform & ops · **Size:** M · **Owner:** the pipeline
**State:** **parked.** Its phases go last in line, after everything in every other bucket.
**Needs:** [[Bucket PL5 — Pipeline readiness]] Phases 1 and 2, and [[Bucket PL2 — Deployment]]. **Feeds:** a second community's site.

# Context

One server could run several community sites, such as Seattle and Tacoma. Each would have its own database, address, look, members and administrators. This is decision D8 in [[Setting up the project]], and this bucket replaces its Phase 14.

honuware already does most of it, and Knotty Yoga already uses it for more than one studio. What's left here is small: the parts of CommunityFinder that assume there's only one site.

# Status

- **Parked.** Nothing is waiting for it, and with one site nothing changes for anyone.
- **What un-parks it:** a real second community, with a named person who will run its events and guide, and an address for it. Tacoma or a sister site run by a partner would both count. An idea for one doesn't.
- **Already there, from honuware:**
	- each request finds its site from the `X-Honuware-Site` header CloudFront adds, through a control database's `tenants` table;
	- a database, connections, secrets and mail settings per site;
	- making a site, upgrading every site's database, suspending one, and a look and name per site.
- **Already there, in CommunityFinder:** `main.cpp` starts in this mode with `HONUWARE_TENANT_MODE=control`. Nothing has tested it.
- **Left:** state shared between sites by mistake, the command that makes a site, Seattle written into the pages, and jobs for more than one site.
- **Waits on Mason:** the decision to un-park. See [[#Your steps]].

# Scope

**In:** proving many sites on one server, making a site, each site's own words, and jobs for every site.

**Out:**
- **A `community_id` column on any table.** Each community has its own database.
- **Shared sign-in, shared events, or a page listing the communities.** A person who uses two sites has two accounts.
- **Communities outside the Pacific time zone.** The date code is fixed to `America/Los_Angeles` on both sides. That's right for Tacoma, and would be its own bucket for anywhere else.
- **Any change to a single-site setup.** Fixed mode stays the default.

# Design pin-downs

1. **One database per community, and one control database** (`honuware_control`) listing them. A mistake in a query can't show one community's people to another.
2. **One CloudFront distribution per community.** Each adds its own `X-Honuware-Site` and the shared origin secret. The server trusts the site header only because the origin secret proves CloudFront sent it.
3. **An unknown or suspended site gets honuware's refusal,** never another community's pages.
4. **One `HONUWARE_SECRET_KEY` encrypts every site's secrets.** Their administrators still can't see each other's.
5. **In control mode `HONUWARE_DB_NAME` must not be set.** honuware would send every site to that one database.
6. **Words a community chooses are settings. Lists it chooses are rows.** The city's name, tagline and contact address are settings; neighborhoods and scenes are already tables.

# Implementation plan

### Phase 1 — Many sites on one server

**Touches:** repos: communityfinder · hot files: main.cpp · migration: none · depends on: PL5 1, PL5 2

One running server answers for two communities, each from its own database, and nothing leaks between them. With one site, everything works as it does now. `HONUWARE_TENANT_MODE=control` turns it on.

#### 1.1 State shared by mistake
- [ ] The three process-wide limiters key on the site as well as the visitor: `SharedSignedOutReportLimiter`, `SharedMemberReportLimiter` and `SharedPhotoRemovalRateLimiter`. Today, member 12 of one site would use up member 12's reports on another, and one site's flood would close every site's forms.
- [ ] The same for any limiter [[Bucket PL3 — Ops hardening]] Phase 1 added.
- [ ] Read every `static`, singleton and startup-time value in `server/communityfinder_server/src`. The hand-over lists each one as safe to share, or fixed here. Anything read from settings is read per request, from that request's site.
- [ ] Every endpoint and job gets its database, secrets and mail from the request. None uses the server's own, or `App::kDatabaseName`. A test fails if an endpoint file names that constant.
- [ ] Work done after a response, such as queued email, keeps the site it started with.

#### 1.2 Startup
- [ ] Control mode with `HONUWARE_DB_NAME` set stops the server with a message naming both.
- [ ] Production checks ([[Bucket PL2 — Deployment]] Phase 2) run for every active site. One site failing them is logged and isn't served; the others are. No healthy site at all stops the server.
- [ ] Startup logs the mode and how many sites are active, not their names.

#### 1.3 Tests
- [ ] `multi_community_test.cpp` makes two databases and one server in control mode, with a different event, person and setting in each. It covers:
	- each header sees only its own events, guide, people and settings;
	- a session from one site isn't signed in on the other;
	- an unknown, missing and suspended site are each refused, and the answer names no other site;
	- filling one site's report limit leaves the other's alone;
	- an email sent for one site uses that site's sender and address.
- [ ] The databases it makes carry the platform's suffix, as the harness's own do, and are removed afterwards.
- [ ] In fixed mode, the existing tests pass unchanged.

#### 1.4 Walkthrough
Nothing to see: with one site, no page changes, and a slot has only one database. The two-site test covers it through the real endpoints.

#### 1.5 Decisions
- Fixed mode stays the default (setting: `HONUWARE_TENANT_MODE`, default fixed).
- One unhealthy site doesn't stop the others (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*MultiCommunity*:*RateLimiter*` passes. The tests cover 1.3's cases.
- C3 *(judge, hard)* No request, session, limit, email or cached value can cross from one site to another, and the hand-over's list of shared state is complete.
- C4 *(judge)* In fixed mode, every endpoint answers as on the base commit.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Making a new site

**Touches:** repos: communityfinder · hot files: web_app.cpp (adds), app_permission_matrix_test.cpp (adds), create_app_tables.cpp, app migrations (adds), app_secret_values.cpp (adds) · migration: app · depends on: PL4 1, PL2 2

One command makes a new community's site, empty and ready for its administrators, with none of Seattle's words or places on it. Each site's administrators set its name, city and contact details in **Site settings**. Seattle's site reads as it did.

#### 2.1 The commands
- [ ] `communityfinder_database_helper --create_tenant --site_key=<key> --db_name=<name> --display_name=<name> --setup_file=<path>`, through honuware's `Tenancy::ProvisionTenant`, as Knotty Yoga's does. The setup file is PL2's: the host, mail and first administrators. It never makes the development people.
- [ ] It refuses a site key or database already in use. `--force` replaces one only with `HONUWARE_ALLOW_DESTRUCTIVE=1`, and never one whose `production_mode_on` is true.
- [ ] `--register_tenant --site_key=<key> --db_name=<name> --display_name=<name>` adds an existing CommunityFinder database to the control database and changes nothing in it. This is how Seattle's own site joins. It refuses a database that has no CommunityFinder tables.
- [ ] With `HONUWARE_TENANT_MODE=control`, `--migrate` upgrades every active site through `Tenancy::MigrateAllTenants`. One failing doesn't stop the rest. It prints a line per site and exits 1 if any failed.
- [ ] `--set_secret`, `--check_production`, `--load_registry` and `--record_maintenance` take `--site_key` in control mode, and refuse to run without it.

#### 2.2 What a new site starts with
- [ ] The seed is split in two. **Every site** gets the roles, permissions, categories, scenes and admin page descriptions. **Seattle** also gets its neighborhoods. A new community starts with no neighborhoods and no guide pages.
- [ ] The choice is `--starter=blank` (the default for `--create_tenant`) or `--starter=seattle` (what `--install_schema` keeps using).
- [ ] Neighborhood regions are today a fixed list of three Seattle regions with a CHECK. A region becomes free text of up to 60 characters, grouped by its own value, with Seattle's three labels kept by the migration.
- [ ] Guide pages with no neighborhoods hide the neighborhood filter, tile and picker, instead of showing them empty.

#### 2.3 Each site's own words
- [ ] Settings, shown on `/admin/settings` in a **This community** card: `community_city` (default `Seattle`), `community_region` (default `Seattle and King County`), `community_tagline` (default today's footer line) and `community_contact_email` (default empty, hidden when empty). Each has a length limit and refuses HTML. If [[Bucket RT1 — Brand & design system]] or [[Bucket RT2 — Trust & legal pages]] already added one of these, extend it instead.
- [ ] They reach the pages in an `app` block of `/api/site_info`, through honuware's `Branding::RegisterSiteInfoBlock`. `GET` and `POST /api/admin/community` edit them, for administrators.
- [ ] Every place that says "Seattle" or "King County" to a visitor uses them. Found on 12/22: the home page, footer, `/events`, the calendar, series, submit and tips pages, the guide's home and the event editor. A spec fails if either name appears in a template or a page's code outside a named list of exceptions.
- [ ] The `new-to-seattle` section keeps its address on every site, and its label becomes `New to` and the city.
- [ ] A new site's values are blank until set. **Site settings** then shows `This community has no city yet.`, and pages leave the phrase out rather than say Seattle.

#### 2.4 Tests
- [ ] Making a site, registering an existing one, each refusal, both starters, and that a blank site has no person or neighborhood nobody asked for.
- [ ] Upgrading three sites with the middle one failing.
- [ ] The settings: defaults, limits, HTML refused. The region migration keeps every neighborhood and runs twice safely.
- [ ] UI specs with a city, with none, and with no neighborhoods.

#### 2.5 Walkthrough
On a blank slot database, after the test helper's `populate_sample_data`. Two windows: the administrator's, and a signed-out visitor's.

**Part A: Seattle is unchanged**
- A1. In the visitor's window, open the home page.
  - Expect: It names Seattle and King County, and so does the footer.
- A2. Open `/guide/neighborhoods`.
  - Expect: The neighborhoods are grouped under the same three headings as before.
**Part B: another city**
- B1. In the administrator's window, sign in as the first seeded administrator, open **Site settings**, and in **This community** set the city to `Tacoma` and the region to `Tacoma and Pierce County`. Save.
  - Expect: The card says **Saved**.
- B2. In the visitor's window, reload the home page.
  - Expect: It says Tacoma and Pierce County, and Seattle isn't on the page outside sample listings.
- B3. Open `/guide`.
  - Expect: One tile says **New to Tacoma**.
**Part C: at phone size (390×844)**
- C1. Open the home page.
  - Expect: It fits with no sideways scrolling.

#### 2.6 Decisions
- A new site starts blank rather than as a copy of Seattle (setting: `--starter`, default blank).
- Making a site is a command, not a page: it creates a database (setting: none, an engineering choice).
- No separate permission for the community's words; administrators have it, as they do the rest of the page (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*CreateTenant*:*CommunitySettings*:*Migration*:*CreateAppTables*` passes. The tests cover 2.4's server cases.
- C3 *(command)* The permission matrix and public route tests pass: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*` passes
- C4 *(judge, hard)* No command here can change or drop a community's database other than the one it names, and none can drop one in production mode.
- C5 *(judge)* With the defaults, the Seattle site reads the same as on the base commit.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — Jobs for every site

**Touches:** repos: communityfinder · hot files: communityfinder_job_catalog.cpp · migration: none · depends on: PL4 1, PL4 2

One scheduler runs each community's jobs against that community, and picks up a new site without a restart. With one site it behaves as it does now.

#### 3.1 The scheduler
- [ ] With `HONUWARE_TENANT_MODE=control`, `communityfinder_helper` reads the active sites from the control database and builds each one's jobs with its `X-Honuware-Site` header, as Knotty Yoga's `BuildMultiTenantKnottyYogaJobs` does, with honuware's `JobListProvider`.
- [ ] It checks for new, suspended and restored sites every `--tenant_refresh_interval` seconds (default 300; 0 is off). An unchanged list restarts nothing.
- [ ] Each site has its own scheduler account and session. All use the one `SCHEDULER_SERVICE_ACCOUNT_PASSWORD`. A failed sign-in on one site doesn't stop the others.
- [ ] Jobs start spread over the first minute, so ten sites don't all begin at once.
- [ ] In fixed mode the job list is identical to today's.

#### 3.2 Backups
- [ ] `backup.sh` ([[Bucket PL3 — Ops hardening]] Phase 3) backs up every active site and the control database, one file each. One failing doesn't stop the rest, and each result is recorded on its own site. If PL3 3 hasn't merged, skip this and say so in the hand-over.

#### 3.3 Tests
- [ ] In `communityfinder_job_catalog_test.cpp`: two sites give twice the jobs, each with its own header; fixed mode's list is unchanged; a suspended site has none; adding a site changes the list; the same sites in another order don't.
- [ ] A test runs `archive_past_events` for one of two sites and finds the other's past event untouched.
- [ ] `backup_test.sh` covers two sites, one failing.

#### 3.4 Walkthrough
Nothing to see: the scheduler has no page, and a slot has one site.

#### 3.5 Decisions
- One scheduler for every site (setting: none, an engineering choice).
- New sites are picked up within 5 minutes (setting: `--tenant_refresh_interval`, default 300).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*JobCatalog*:*MultiCommunity*` passes. The tests cover 3.3's server cases.
- C3 *(judge, hard)* Every job request in control mode names exactly one site, and no job can run against a site other than the one it names.
- C4 *(judge)* In fixed mode the scheduler's jobs, times and requests are the same as on the base commit.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **Decide when to un-park this.** Until there's a second community with someone to run it, leave these phases out of the queue. When there is one, tell me its city, its address, and its first administrators.
2. **Once the phases have merged,** for each new community, following [[Bucket PL2 — Deployment]]'s Your steps:
	- its address, certificate and sender in email (its steps 1 to 3);
	- its database, made by the master user as in step 6, or the `CREATEDB` right for the app's user, since `--create_tenant` makes one;
	- its CloudFront distribution as in step 8, with a second custom header `X-Honuware-Site` holding its site key;
	- `--create_tenant`, then `--load_registry` with that community's own listings.
3. **Moving Seattle to control mode** happens once, before the second site: run `--register_tenant` for Seattle's existing database, add its header in CloudFront, then take `HONUWARE_DB_NAME` out of `server.env` and set `HONUWARE_TENANT_MODE=control`. Its data doesn't move.

A second community adds little to the bill: the same server and database instance, and another free CloudFront plan. Its domain is the main cost.

# Open Questions

None. Un-parking is a decision for when a second community turns up, not a question to answer now.

# Change Log

| Date | Version | Change |
|---|---|---|
| 12/22/2026 | 0.1 | First draft, parked. Replaces [[Setting up the project]] Phase 14, which planned work honuware has since done. |
