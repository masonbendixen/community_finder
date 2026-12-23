---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.1
tags:
---

# Bucket PL5 — Pipeline readiness

**Track:** PL — Platform & ops · **Size:** S–M · **Owner:** the pipeline
**Needs:** nothing. **Feeds:** every other bucket. Queue Phase 1 before anything else.

# Context

CommunityFinder was built by hand, in Mason's own checkout. The agentic pipeline (`workstation_tools`, the Agent Work vault) builds each work item in a slot: its own worktree, its own `stream_*` database, and its own ports. Knotty Yoga has been set up for that. CommunityFinder hasn't, and no CommunityFinder item has ever run.

This bucket closes the gaps, brings the libraries up to date, and has the pipeline walk everything already built, in place of the manual checks still open in EV1–EV4, CM1, CM3, GD2 and GD3.

# Status

- **Works today:** both gates in the repo note (`cf-linux`, `cf-ui-linux`), two local slots, the build image and volumes, the bind address and test clock settings.
- **Missing, so no item can be walked through:**
	- the database helper has no `--install_schema`, which is the only way a slot makes its database;
	- the UI has no `serve:stream` script, and its proxy always points at port 18081;
	- Playwright isn't installed in `ui`;
	- a slot can't load the sample data.
- **Behind:** honuware is pinned at `6a252e5`; its `master` was at `29ad0cc` on 12/22, 58 commits on, including the 12/21 sign-in security fix. `@honuware/ui` is 0.7.0; 0.8.0 is out.
- **Waits on Mason:** three things in [[#Your steps]].

# Scope

**In:** the slot tooling, the re-pin, one walk through everything built, and cloud slots for this repo.

**Out:** CI on GitHub ([[Bucket PL1 — CI + branch protection]]), deployment ([[Bucket PL2 — Deployment]]), and new features. A bug Phase 3 finds is fixed only if it's small.

# Implementation plan

### Phase 1 — A slot can walk CommunityFinder

**Touches:** repos: communityfinder · hot files: main.cpp · migration: none · depends on: nothing

A slot can make a blank CommunityFinder database, serve the site on its own ports, load the sample data, and be driven by Playwright. Your own checkout keeps working exactly as it does now: port 4201, the server on 18081. This is the first CommunityFinder item, so its walkthrough is also the proof that the pipeline works here.

#### 1.1 The database helper
- [ ] Add `--install_schema` to `database_helper/main.cpp`, copied from Knotty Yoga's `RunInstallSchema`: it installs the schema and seed into the existing database named by `HONUWARE_DB_NAME`, and never drops or creates a database.
- [ ] It refuses a database that has any table in the `public` schema, exits 1, and says to use `--migrate`. With `--force` and `HONUWARE_ALLOW_DESTRUCTIVE=1` it installs over it. `--force` without that variable is refused.
- [ ] It can't be combined with `--recreate_database` or `--migrate`; the usage text lists it, and the README's troubleshooting line quoting that text is updated.
- [ ] Every migration already in `BuildAllMigrations()` is safe to run right after it: `--install_schema` then `--migrate` exits 0.
- [ ] Tests: the refusal on a database with tables, the empty-database check, and the flag combinations, in the style of Knotty Yoga's own.

#### 1.2 The test helper
- [ ] Add a `populate_sample_data` command that calls the same `PopulateSampleData` as the database helper, prints the same report, and needs `HONUWARE_ALLOW_DESTRUCTIVE=1` unless the database's name starts with `stream_`.
- [ ] Move the report's printing out of `database_helper/main.cpp` so both programs share it.
- [ ] Tests: the command is registered, it adds the sample events once, and a second run adds none.

#### 1.3 The UI's stream settings
- [ ] Port `tools/stream-settings.cjs`, `tools/serve.cjs` and their tests from Knotty Yoga's `ui`. The defaults here are ng serve 4201, walkthrough 4301, server `http://127.0.0.1:18081`.
- [ ] Replace `src/proxy.conf.json` with `src/proxy.conf.cjs`, which reads those settings. It proxies `/api`, `/robots.txt`, `/sitemap.xml` and `/manifest.webmanifest`.
- [ ] `package.json` gains `serve:stream` and `test:tools`. `npm start` still serves the offline demo on 4201.
- [ ] A `stream.json` that isn't valid, or that has a bad port, stops `serve:stream` with a message. It never falls back to your own server.
- [ ] Tests (`npm run test:tools`): no `stream.json`, a slot's `stream.json`, a bad port, invalid JSON.

#### 1.4 Playwright
- [ ] Add `@playwright/test` and `@axe-core/playwright` to `ui`'s dev dependencies, at Knotty Yoga's versions (1.63.0 and 4.14.1 on 12/22), with the lock file. `node_modules/playwright/index.mjs` must exist after `npm ci`, since the walkthrough kit loads it from there.
- [ ] The vitest run ignores Playwright files. The unit test count doesn't drop.

#### 1.5 Documents
- [ ] `CLAUDE.md`: a short *In a slot* section: the database, `serve:stream`, the sample data command, and where the walkthrough script goes.
- [ ] `README.md`: `--install_schema` beside the other database helper commands.

#### 1.6 Walkthrough
On a blank slot database, signed out, then as the first seeded administrator. Before starting, run the test helper's `populate_sample_data`.

**Part A: the site answers on the slot's ports**
- A1. Open the home page.
  - Expect: The CommunityFinder home page opens.
  - Expect: The upcoming events strip shows sample events.
- A2. Open `/events`.
  - Expect: The list shows events under day headings.
- A3. Open the first event.
  - Expect: The event's page shows its name, date and venue.
- A4. Open `/guide`.
  - Expect: The guide's home page opens with its section tiles.
**Part B: signing in**
- B1. Open `/login` and sign in as the first seeded administrator.
  - Expect: The page's header shows the signed-in menu.
- B2. Open `/admin`.
  - Expect: The dashboard shows **Site settings**.
**Part C: at phone size (390×844)**
- C1. Open `/events`.
  - Expect: The list fits the screen with no sideways scrolling.

#### 1.7 Decisions
- The slot tooling is copied from Knotty Yoga, not shared as a package (setting: none, an engineering choice).
- Sample data loads through the test helper, because a slot runs the database helper only as `--install_schema` (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*InstallSchema*:*PopulateSampleData*` passes. The tests cover 1.1's refusals and 1.2's command.
- C3 *(command)* `npm run test:tools` passes in `ui`.
- C4 *(judge, hard)* `--install_schema` can't drop or overwrite a table without both `--force` and `HONUWARE_ALLOW_DESTRUCTIVE=1`, and nothing in the change runs `DROP DATABASE`.
- C5 *(judge)* With no `stream.json`, `npm start` and `ng serve -c development` use the same ports and server as on the base commit.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Up to date with honuware and the UI library

**Touches:** repos: communityfinder · hot files: CMakeLists.txt (pin), build_and_test.sh, app_permission_matrix_test.cpp (adds), app public routes (adds), app_secret_values.cpp (adds) · migration: none · depends on: PL5 1

CommunityFinder builds on honuware's current `master` and `@honuware/ui` 0.8.0. Members see one change: the show-password buttons read properly to a screen reader. Payments and Google or Microsoft sign-in arrive switched off.

#### 2.1 The pin
- [ ] `GIT_TAG` in `server/communityfinder_server/CMakeLists.txt` names the newest commit on honuware's `master` when the item is built, and no older than `29ad0cc`. The build is against the pin, not a local checkout.
- [ ] Fix whatever the 58 or more commits break. A test expecting an old answer changes only if honuware's own commit says that answer changed; the hand-over lists each one.
- [ ] If the honuware half of [[Bucket AD1 — Curator tools, Manage Data for developers]] Phase 1 has merged, the pin includes it.
- [ ] Raise the floor in `server/docker/build_and_test.sh` to the new count less 10, with the usual dated comment line.

#### 2.2 What the new version needs from the app
- [ ] The permission matrix and the public-route list cover every new framework route, each public one with its reason.
- [ ] Payments, provider sign-in and person merge stay off or unreachable to members. With no keys set, no page shows a payment form or a **Continue with Google** button.
- [ ] Every app column that points at a person is safe under honuware's person merge: read how Knotty Yoga's `app_person_merge_rules.cpp` does it, add this app's rules where the default handling is wrong, and add the coverage test that fails when a new person column has no rule. `listing_claims` needs one for certain: it has partial unique indexes on a person column, and without a rule honuware refuses the whole merge.
- [ ] honuware's new migrations run on a database made at the old pin. `--migrate` exits 0, and running it again changes nothing.
- [ ] The web manifest's name comes from the site's own settings.

#### 2.3 The UI library
- [ ] `@honuware/ui` is exactly `0.8.0` in `package.json` and the lock file. The access service gains whatever `ServerAccess` members it now requires, with mocks and specs.

#### 2.4 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`.

**Part A: accounts still work**
- A1. Open `/login`.
  - Expect: There's an email box, a password box and a show-password button.
  - Expect: There's no **Continue with Google** and no **Continue with Microsoft**.
- A2. Open `/register` and make an account for a new person.
  - Expect: The page says to check your email.
- A3. In the mail sink, open the verification email's link.
  - Expect: The page says the account is verified.
- A4. Sign in as that person.
  - Expect: The header shows the signed-in menu.
**Part B: administration still works**
- B1. In a second window, sign in as the first seeded administrator and open `/admin/events`.
  - Expect: The review page lists events.
- B2. Open **Venues** from the dashboard, open one, change its description and save.
  - Expect: The new description shows in the list or on the venue's page.
**Part C: at phone size (390×844)**
- C1. Open `/login`.
  - Expect: The whole form fits with no sideways scrolling.

#### 2.5 Decisions
- One re-pin to the newest commit, not a stop at `4646999` (setting: none, an engineering choice).
- Payment and provider sign-in stay off (setting: honuware's own provider and payment keys, default empty).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* The permission matrix, route census and merge tests pass: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*:*Merge*` passes
- C3 *(judge, hard)* Every new public route has a true reason beside it, and no test was loosened or removed to make the pin build.
- C4 *(judge)* Every app column that references a person has a merge rule or a stated reason the default is right.
- C5 *(command)* The latest walkthrough run's Expects all held.
- C6 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — The built site, walked end to end

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: PL5 1

The hand checks still open in eight built buckets become one recorded walkthrough. It covers events, submissions, jobs, the guide, feedback and photos. Small bugs it finds are fixed here, each with a test; anything larger is filed as a finding.

#### 3.1 Preparation
- [ ] Read the open manual items: EV1 7.4, EV2 4.4, EV3 7.4, EV4 8.4, CM1 7.4, CM3 7.4 and 16.4, GD2 6.3, GD3 4.3. Each has its steps in its own doc. List in the hand-over which walkthrough step covers which item, and anything not covered.
- [ ] Correct the labels in 3.3 against the running site. The Expects' meaning stays.
- [ ] Where a step needs a state that's slow to reach by hand (a past event, a job run), use an existing test helper command. Add one, with its test, only if none exists.

#### 3.2 Fixes
- [ ] Fix each small bug found (one screen or one endpoint, no schema change), with a test that fails without the fix.
- [ ] Record each larger one with `wst recordFinding`.

#### 3.3 Walkthrough
On a blank slot database, with no sample data until Part E. Two windows: the administrator's and Robin's, a new member. The scheduler runs in Part C.

**Part A: an event, from entry to calendar (EV1, EV2)**
- A1. In the administrator's window, open **Venues** from the dashboard and add a venue named `Test Hall`.
  - Expect: `Test Hall` is in the list.
- A2. Open `/admin/events` and add an event named `Friday Social` at `Test Hall`, tomorrow, 7:00 PM to 9:00 PM. Save it.
  - Expect: `Friday Social` is listed.
- A3. Approve it if it's waiting for review, then open `/events` signed out.
  - Expect: `Friday Social` is under tomorrow's date.
- A4. Open `/events/calendar`.
  - Expect: `Friday Social` is on tomorrow's square.
- A5. Open the home page.
  - Expect: The events strip shows `Friday Social`.
- A6. Open the event and use its add-to-calendar link.
  - Expect: A calendar file for `Friday Social` downloads.
**Part B: a member's submission (EV3)**
- B1. In Robin's window, register, verify from the mail sink, and sign in. Open `/events/submit`, fill in an event named `Robin's Potluck` for next week, and send it.
  - Expect: The page says it's waiting for review.
- B2. In the administrator's window, open `/admin/events` and approve `Robin's Potluck`.
  - Expect: It leaves the review queue.
- B3. In Robin's window, open `/account/submissions`.
  - Expect: `Robin's Potluck` is shown as approved.
- B4. Look in the mail sink.
  - Expect: Robin has an email about the decision.
**Part C: the jobs (EV4)**
- C1. With the test helper, make an event that ended two days ago, then run the archive job.
  - Expect: The event isn't on `/events`.
- C2. Open the calendar and turn on **Show past events**.
  - Expect: The ended event shows.
**Part D: the guide (GD2, GD3)**
- D1. In the administrator's window, add a guide profile for `Test Hall` and publish it.
  - Expect: `/guide/venues` lists `Test Hall`.
- D2. Set `Test Hall` to closed, with a closure note.
  - Expect: `/guide/graveyard` lists `Test Hall` with the note.
- D3. Add a guide page as a draft, and open its address signed out.
  - Expect: The page isn't shown.
- D4. Publish it, and open its address again.
  - Expect: The page shows, with its verified line.
- D5. Mark a venue profile 18+ and open it signed out.
  - Expect: The 18+ question shows before any of the profile's text.
**Part E: feedback and photos (CM1, CM3)**
- E1. Run the test helper's `populate_sample_data`, then open a sample event with a gallery.
  - Expect: The main photo and the gallery show.
- E2. Signed out, use the report link on that event and send a message.
  - Expect: The page thanks you.
- E3. In the administrator's window, open `/admin/feedback`.
  - Expect: The report is in the queue.
- E4. Mark it done.
  - Expect: It leaves the open list.
**Part F: at phone size (390×844)**
- F1. Open `/events`, `/events/calendar`, `/guide` and the sample event in turn.
  - Expect: None of the four scrolls sideways.

#### 3.4 Decisions
- One walkthrough for eight buckets, rather than one each (setting: none, an engineering choice).
- A bug needing a schema change is filed, not fixed here (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(judge, hard)* Every item listed in 3.1 is matched to walkthrough steps that really exercise it, or named as not covered, with the reason.
- C3 *(judge)* Each fix has a test that fails without it, and nothing larger than 3.2 allows was built.
- C4 *(command)* The latest walkthrough run's Expects all held.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 4 — CommunityFinder in the cloud slots

**Touches:** repos: workstation_tools · hot files: none · migration: none · depends on: PL5 1

The eight cloud hosts hold only Knotty Yoga's slots, so CommunityFinder runs at most two items at once, on your machine. After this, a host can hold a CommunityFinder slot beside or in place of a Knotty Yoga one. It's worth building only if more than two CommunityFinder items will be waiting at once before 1/3.

#### 4.1 Set-up
- [ ] `cloud/setup.sh` takes the app from the slot path (`wt/ky/f`, `wt/cf/f`) and picks that app's build image, volume name, test program and program list. `knottyyoga` is no longer written into `BUILD_IMAGE`, the volume name or the warm-up build.
- [ ] A host can hold slots of both apps. One warm-up runs per slot, and Conan's cache is shared.
- [ ] `wst cloudProvision` writes `slots` for Knotty Yoga as today, and never removes a slot added to the note by hand.
- [ ] `wst cloudSetup --host cloud-K` works on a host already set up: it adds what's missing and leaves the existing slots alone.

#### 4.2 The kernel
- [ ] Find every place that assumes a cloud slot is Knotty Yoga's: letters, clone paths, images (`cloud_images`), pushes. Make each read the repo note and the host note.
- [ ] A host note reading `slots: knottyyoga=f, communityfinder=f, server_components=f` gives a CommunityFinder item that host's slot. Two items never share one slot letter's `server_components` clone at the same time.
- [ ] The cost cap, the idle stop and `use: first` behave as before.
- [ ] The CommunityFinder repo note's template gains `cloud_images: communityfinder_build:latest=server/docker/Dockerfile`.
- [ ] Tests: set-up for a CommunityFinder slot, for both on one host, and for a second run; and dispatch to each app's slot.

#### 4.3 Documents
- [ ] `cloud/README.md`: how to add a CommunityFinder slot to a host, in numbered steps a person can follow.

#### 4.4 Walkthrough
Nothing to see: the change is command-line tooling with no page, and running it for real needs the AWS account, which no session may use.

#### 4.5 Decisions
- Knotty Yoga keeps every slot it has; CommunityFinder's are added by editing a host's note (setting: the host note's `slots`, default Knotty Yoga only).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(judge, hard)* With no host note changed, set-up and dispatch for Knotty Yoga run the same commands as on the base commit.
- C3 *(judge)* No cloud code path still assumes `knottyyoga` or `ky` where the repo or host note should decide.
- C4 *(trace, must not)* a shell command matching `git\s+push`, or `aws\s`, or `ssh\s`

# Your steps

1. **Decide the 12/18 pull request.** GitHub has an open one, *Re-pin honuware to 4646999*, from Levi. Phase 2 goes further than it does, so close it once Phase 2 merges. If Levi needs that pin sooner, merge it now; Phase 2 works either way.
2. **After Phase 2 merges:** run `communityfinder_database_helper --migrate` once on each database you keep (yours and Levi's). It adds tables and deletes nothing.
3. **If Phase 4 is built:** add `communityfinder=<letter>` to one host's `slots` in Agent Work's `Hosts` folder, then run `wst cloudSetup --host cloud-K` for it, in a normal console.

# Open Questions

None.

# Change Log

- **12/22/2026 (v0.1)** — Drafted, from a check of the repo against what the pipeline's walkthrough stage needs.
