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
- [x] Add `--install_schema` to `database_helper/main.cpp`, copied from Knotty Yoga's `RunInstallSchema`: it installs the schema and seed into the existing database named by `HONUWARE_DB_NAME`, and never drops or creates a database. *As built 12/23/2026: as planned, in `install_schema.cpp` so the tests can run it; the check and the install share one transaction (`3f1d835`).*
- [x] It refuses a database that has any table in the `public` schema, exits 1, and says to use `--migrate`. With `--force` and `HONUWARE_ALLOW_DESTRUCTIVE=1` it installs over it. `--force` without that variable is refused. *As built 12/23/2026: as planned; `--force` without the variable is refused on an empty database too (`3f1d835`).*
- [x] It can't be combined with `--recreate_database` or `--migrate`; the usage text lists it, and the README's troubleshooting line quoting that text is updated. *As built 12/23/2026: as planned (`3f1d835`, the README in `c79b9ac`). `--force` with anything but `--install_schema` is refused as well.*
- [x] Every migration already in `BuildAllMigrations()` is safe to run right after it: `--install_schema` then `--migrate` exits 0. *As built 12/23/2026: all 7 are safe, nothing to change; a test runs them after an install, and the real program did on the slot's database (`3f1d835`).*
- [x] Tests: the refusal on a database with tables, the empty-database check, and the flag combinations, in the style of Knotty Yoga's own. *As built 12/23/2026: 9 tests, `InstallSchemaTest` and `InstallSchemaFlagsTest` (`3f1d835`).*

#### 1.2 The test helper
- [x] Add a `populate_sample_data` command that calls the same `PopulateSampleData` as the database helper, prints the same report, and needs `HONUWARE_ALLOW_DESTRUCTIVE=1` unless the database's name starts with `stream_`. *As built 12/23/2026: as planned (`d8a0aa7`). Also `set_secret`, copied from Knotty Yoga: making a slot's database ends by pointing its mail at the slot's mail catcher with it, and failed without it.*
- [x] Move the report's printing out of `database_helper/main.cpp` so both programs share it. *As built 12/23/2026: `PrintSampleDataReport`, beside `PopulateSampleData`, with the choice of reviewer (`3f1d835`).*
- [x] Tests: the command is registered, it adds the sample events once, and a second run adds none. *As built 12/23/2026: those, and the refusal outside a `stream_` database (`d8a0aa7`).*

#### 1.3 The UI's stream settings
- [x] Port `tools/stream-settings.cjs`, `tools/serve.cjs` and their tests from Knotty Yoga's `ui`. The defaults here are ng serve 4201, walkthrough 4301, server `http://127.0.0.1:18081`. *As built 12/23/2026: as planned (`b81b48a`).*
- [x] Replace `src/proxy.conf.json` with `src/proxy.conf.cjs`, which reads those settings. It proxies `/api`, `/robots.txt`, `/sitemap.xml` and `/manifest.webmanifest`. *As built 12/23/2026: as planned (`b81b48a`).*
- [x] `package.json` gains `serve:stream` and `test:tools`. `npm start` still serves the offline demo on 4201. *As built 12/23/2026: as planned (`b81b48a`).*
- [x] A `stream.json` that isn't valid, or that has a bad port, stops `serve:stream` with a message. It never falls back to your own server. *As built 12/23/2026: as planned; a port left out stops it too, where Knotty Yoga's would use your own server's (`b81b48a`).*
- [x] Tests (`npm run test:tools`): no `stream.json`, a slot's `stream.json`, a bad port, invalid JSON. *As built 12/23/2026: those and more, 12 tests (`b81b48a`).*

#### 1.4 Playwright
- [x] Add `@playwright/test` and `@axe-core/playwright` to `ui`'s dev dependencies, at Knotty Yoga's versions (1.63.0 and 4.14.1 on 12/22), with the lock file. `node_modules/playwright/index.mjs` must exist after `npm ci`, since the walkthrough kit loads it from there. *As built 12/23/2026: 1.63.0 and 4.14.1; the file is there after a clean `npm ci` (`538deb9`).*
- [x] The vitest run ignores Playwright files. The unit test count doesn't drop. *As built 12/23/2026: nothing to change: `ng test` only looks for specs under `src`. 846 tests, as before.*

#### 1.5 Documents
- [x] `CLAUDE.md`: a short *In a slot* section: the database, `serve:stream`, the sample data command, and where the walkthrough script goes. *As built 12/23/2026: as planned (`c79b9ac`).*
- [x] `README.md`: `--install_schema` beside the other database helper commands. *As built 12/23/2026: as planned, under step 7 (`c79b9ac`).*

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

**Completed 12/23/2026** (CF PL5 1 A slot can walk CommunityFinder, merged as `450a396`; [the work item's note](obsidian://open?vault=Agent%20Work&file=CF%20PL5%201%20A%20slot%20can%20walk%20CommunityFinder) has the screenshots and recording for a month):
- Built:
  - 1.1: `--install_schema` sets up a blank database without dropping or creating one, and refuses one that already has tables
  - 1.2: the test helper loads the sample data and sets or clears a secret, and only its commands that send mail need a mail password
  - 1.3: a copy of the site can be served on its own ports, and your own stays as it was
  - 1.4: the walkthrough's browser tools and spelling checker are in the UI
  - 1.5: `CLAUDE.md` and the README say how to do all this
  - The gate's minimum test count went up for the new tests
  - Fixed what the walkthrough found: the signed-in menu's arrow, the home link's name on phones, sideways scrolling on the narrowest phones, and a wrapped "PM" in **Coming up**
  - Design review: fixes for D1 to D9; the recheck still counted D2 to D4 (phone tap targets) open and added D10 and D11
- Choices made without asking:
  - The kit's spelling check gets its tool, `cspell`, as a developer-only package in the UI (setting: none, an engineering choice)
  - Under 360 wide, the home page's quick links are one to a row and its headline is smaller (setting: none, an engineering choice)
  - The walkthrough expects the refusals the site gives by design (setting: none, an engineering choice)
  - The test helper got a `set_secret` command the plan didn't ask for, copied from Knotty Yoga (setting: none, an engineering choice)
  - A `stream.json` with a port left out stops `serve:stream`, so a slot can't reach your server by mistake (setting: none, an engineering choice)
  - `--force` is refused with anything but `--install_schema` (setting: none, an engineering choice)
- Code review:
  - Neither new test helper command ran on a fresh database with no mail password: fixed
  - `set_secret` couldn't set an empty value from the command line: fixed
- Your tweaks: none.
- Gates on the merged tree:
  - CommunityFinder Linux (pinned 6a252e5): 2961 passed
  - CommunityFinder ui Linux: 860 passed

### Phase 2 — Everything CommunityFinder needs from honuware

**Touches:** repos: server_components · hot files: none · migration: none · depends on: nothing

Five small library changes, built and merged once so CommunityFinder re-pins once: the server half of page heads and crawler rules, email headers and safe retries, a content policy that lets uploads and videos work in production, a limit on new accounts, and a person's own photo in the header.

Build the slices in this order, and commit each once its own tests pass:
1. The honuware half: canonical links, noindex, structured data, crawler rules
2. Email headers and safe retries in honuware
3. Uploads and videos under the production policy
4. A limit on new accounts
5. Your own photo in the header

#### Slice 1 — The honuware half: canonical links, noindex, structured data, crawler rules
An app on honuware can give a page a canonical link, keep it out of search, answer "not found" honestly, add structured data and verification codes, and set rules for one crawler at a time. An app that registers nothing new gets exactly what it gets today, so Knotty Yoga doesn't change.

#### 2.1 The page head
- [x] `PageTags` gains, each optional: `noIndex`, `notFound`, `structuredData` (a `Json::Value`), `imageAlt`, `imageWidth`, `imageHeight`, and `suppressDefaults` (no site description or logo picture filled in for this page). *As built 12/22/2026: as planned, in `page_head.h` (`01d5bf8`).*
- [x] `RenderPageHead` adds, only when asked: `<link rel="canonical">`, `<meta name="robots" content="noindex">`, `og:image:alt`, `og:image:width`, `og:image:height`, and `<script type="application/ld+json" id="page-json-ld">`. *As built 12/22/2026: as planned. A picture's description and size are used only with the page's own picture, never with the site's logo (`01d5bf8`).*
- [x] The canonical link is the site's address plus the path, with no query. It's left out for a `noIndex` page and when the site has no address. It's on by registration, so an app that doesn't ask gets none. *As built 12/22/2026: as planned; an app turns it on with `RegisterCanonicalLinks()` (`01d5bf8`).*
- [x] Every `<` in the structured data is written as `\u003c`, so no value can end the script block. *As built 12/22/2026: done where the JSON becomes text and again where the tag is written (`01d5bf8`).*
- [x] `notFound` makes the page route answer 404 with the page still in the body, `noindex`, and `Cache-Control: no-store`. Without it the route answers 200, as now. *As built 12/22/2026: as planned. The page also has no `ETag` and is never kept in the server's own cache (`01d5bf8`).*
- [x] `RegisterSiteHeadExtras`: a function of the transaction returning name and content pairs for every page's `<meta>` tags, and whether the whole site is `noindex`. Names are limited to letters, digits, `.`, `-`, `_` and `:`. Values are escaped. *As built 12/22/2026: as planned; it returns a `SiteHeadExtras` (`01d5bf8`).*
- [x] `GET /api/page_head` carries the new fields as strings (`structured_data` as JSON text), and leaves out the ones an app doesn't use. *As built 12/22/2026: `canonical_url`, `no_index`, `not_found`, `structured_data`, `image_alt`, `image_width` and `image_height`, each there only when it's used (`01d5bf8`).*

#### 2.2 Robots and sitemap
- [x] `SiteIndexSource` gains `crawlerRules`, a function of the transaction returning a user agent and the paths it may not open. Each becomes its own group after the group for everyone. A user agent with a line break or other control character is dropped and logged. *As built 12/22/2026: as planned. A crawler with its own group ignores the group for everyone, so each group also repeats the private paths. A bad path is dropped and logged too (`01d5bf8`). The site's own address is checked as well: one with a line break or another control character counts as no address, so there's no `Sitemap:` line (`97f9288`, `8b9263e`).*
- [x] `SiteIndexSource` gains `pagesWithDates`, which returns paths with an optional time and is used instead of `pages` when it's set. The time becomes `<lastmod>` as a UTC date. A list over 50,000 is cut there and logged. *As built 12/22/2026: as planned, written by a function of its own, `RenderDatedSitemapXml`. Only a dated list is cut: `pages` answers as it always did (`01d5bf8`).*
- [x] If a function throws, `/robots.txt` still answers with the private paths, so a database problem never opens them to crawlers. *As built 12/22/2026: as planned. That answer is sent `no-store`, so nobody keeps it once the database is back. If it's the site's address that can't be read, only the `Sitemap:` line is lost (`01d5bf8`, tested in `1f6fd29`).*

#### 2.3 Tests
- [x] In `page_head_test.cpp`, `site_index_test.cpp`, `robots_and_sitemap_test.cpp` and the page route's test: every tag on and off; structured data holding `</script>`, quotes and line breaks; a 404 page's status, body and caching; two crawler groups; a hostile user agent; dates; a function that throws. *As built 12/22/2026: as planned, and in `get_page_head_test.cpp` (`01d5bf8`). A hostile site address is tested too, in robots.txt, the sitemap and the page's head (`97f9288`).*
- [x] `RenderPageHead`, `RenderRobotsTxt` and `RenderSitemapXml` give byte-for-byte the same output as on the base commit when nothing new is set. The tests hold that expected text. *As built 12/22/2026: the tests hold the exact text, and the page route's test holds a whole page (`01d5bf8`).*
- [x] The comments in the headers say what an app registers, with a short example. *As built 12/22/2026: in `page_head.h` and `site_index.h` (`01d5bf8`).*

#### Slice 2 — Email headers and safe retries in honuware
An app can add its own headers to an email, such as `List-Unsubscribe`, and can tell "nothing was sent" from "it may have been sent". Existing emails don't change. RT3 Phase 1 needs this, so build it early.

#### 2.4 Headers
- [x] `MailMessage::AddHeader(name, value)` and `GetHeaders()`, in order. The test helper's `operator==` compares them. *As built 12/22/2026: as planned (`ef47e01`).*
- [x] `AddHeader` throws `std::invalid_argument` for an empty name or value; a carriage return, a line feed or any other control character in either; a character outside printable ASCII; a name with a colon or a space; a value over 900 characters; the same name twice, in any letter case; and a name the helper writes itself: From, Sender, Reply-To, To, Cc, Bcc, Subject, Date, Message-ID, MIME-Version, and any starting with Content-. *As built 12/22/2026: as planned. A name and value over 998 characters together, the most a mail server must take in a line, are refused too (`ef47e01`).*
- [x] A long header value goes out whole. mailio 0.25.3 breaks a value at 78 characters, even inside an address; a 300-character `List-Unsubscribe` must arrive unbroken. The build picks the way, and mail with no added header must come out byte for byte as before. *As built 12/22/2026: our own code writes the added headers, in front of the text mailio writes, which isn't touched (`ef47e01`).*
- [x] The code that turns a `MailMessage` into the text sent is a function of its own, so a test reads that text without a mail server. *As built 12/22/2026: `MailMessageText` (`ef47e01`).*

#### 2.5 What failed
- [x] `Mail::MailNotSentError`, derived from `std::runtime_error`: thrown when the connection or the sign-in failed, before any of the message was handed over. Anything thrown later keeps its present type. Its text still holds mailio's own message. *As built 12/22/2026: as planned. Its text has mailio's message and, when there is one, the server's or the system's own (`ef47e01`).*
- [x] The connection has a timeout, 60 seconds by default, given to `mailio::smtps`. Today there's none, so a silent mail server holds the caller for good. *As built 12/22/2026: 60 seconds, but not given to `mailio::smtps`. mailio's TLS handshake ignores its timeout, so a silent server would still hold the caller, and a read it gives up on goes on writing to memory that's gone. `smtp_session.cpp` sends the message instead, saying what mailio says in the same order, and a test compares the two conversations. Connecting and signing in share one 60 seconds; each answer after that has its own (`ef47e01`).*
- [x] Every present caller still compiles and behaves the same: they catch `std::exception`. *As built 12/22/2026: no caller changed. A sign-in method that isn't supported is now refused before a connection is opened, with the same error (`ef47e01`).*

#### 2.6 Tests and documents
- [x] `mail_helper_test.cpp`: each refusal in 2.4; both unsubscribe headers in the text; a 300-character value on one line; an unchanged text for HTML, plain text and an attachment; and, against a local socket that closes or stays silent, `MailNotSentError`, the silent one within a short timeout set by the test. No test reaches the internet. *As built 12/22/2026: as planned. The tests that need a mail server are in `smtp_session_test.cpp` beside it (`MailHelperTransportTest`), with one of their own on this machine (`ef47e01`).*
- [x] `util/mail/CLAUDE.md` explains the headers, the new error, and that only `MailNotSentError` is safe to retry. *As built 12/22/2026: as planned (`ef47e01`).*

#### Slice 3 — Uploads and videos under the production policy
In production mode honuware sends a content-security-policy that blocks two things CommunityFinder has. It blocks every JPEG or PNG upload: `@honuware/ui`'s `prepare-image-for-upload.ts` loads the chosen file through a `blob:` address, and `img-src` allows only `'self' data:`. It also blocks the video players, since an app can only add sources by claiming to be a payment processor. This slice fixes both in the library. Knotty Yoga gets the upload fix too.

#### 2.7 The policy
- [x] `img-src` becomes `'self' data: blob:`, both with and without a payment processor. The comment says why: `blob:` images are made by the page itself from a file the person picked. *As built 12/22/2026: as planned (`9d4202e`).*
- [x] `SecurityHeaders::SetFrameSources(std::vector<std::string>)` adds the app's own frame origins to `frame-src`, set once at startup. The payment processor's sources still add to it. *As built 12/22/2026: as planned (`9d4202e`).*
- [x] `SetFrameSources` throws on anything but a plain `https://` origin: no path, wildcard, space, semicolon, quote or line break. *As built 12/22/2026: as planned; one bad origin refuses the whole list (`9d4202e`).*
- [x] No other directive changes. An app that calls nothing gets today's policy plus `blob:`. *As built 12/22/2026: as planned; the tests hold the whole policy (`9d4202e`).*

#### 2.8 Tests
- [x] In `security_headers_test.cpp`: the exact policy with nothing set; with two frame origins; with frame origins and a payment processor together; with production mode off, no policy; and each refused origin. *As built 12/22/2026: as planned (`9d4202e`).*

#### Slice 4 — A limit on new accounts
honuware's `/api/register` has no limit, and each call sends an email to whatever address it's given. Someone could use it to flood a stranger's inbox and ruin the site's standing with its mail provider. It gets the same kind of limit that password resets already have. Every honuware app gets it at its next re-pin.

#### 2.9 The gate
- [x] `LoginGate::CheckBeforeRegister(transaction, secrets, email, ip)`, modelled on `CheckBeforeForgotPassword`: every request counts, whether or not it worked, by email first and then by address. *As built 12/22/2026: as planned (`5654c40`).*
- [x] Settings `auth_register_max_requests_per_email` (default 5) and `auth_register_max_requests_per_ip` (default 30), over the same window the password reset uses. A missing or bad value reads as the default. *As built 12/22/2026: as planned; zero and below read as the default too (`5654c40`).*
- [x] Attempts are stored in `login_attempts` under a new kind, `register`, and cleaned up by the job that already clears that table. The table takes any kind, so there's no migration. *As built 12/22/2026: as planned, no migration (`5654c40`).*
- [x] `/api/register` calls it before anything else. Over the limit, it answers as the password reset does, and creates and mails nothing. The answer is the same for an address with an account and one without. *As built 12/22/2026: as planned: the password reset's own 429. A request is counted before the account is made, so one that fails counts too (`5654c40`). Under the limit the answer is the same as well, which it wasn't before: an address that already has an account gets a new one's 200, nothing is made or changed, and its owner gets an email saying they have an account, with a link to sign in (`bac0791`). A name or address an email can't hold gets the same 400 for both, (`da94104`). The email is sent before the answer, and a new account is kept only when it went out: a mail server that can't be reached gives both the same error, and one that refuses the email gives both the 200 (`9fd7567`). One that refuses the address or the sender, before it has the email, gives both an error too (`c574c72`).*

#### 2.10 Tests
- [x] In `register_test.cpp` and `login_gate_test.cpp`: under and at each limit; the window passing; the same answer for a known and an unknown address; no account and no email when refused; and a normal registration unchanged. *As built 12/22/2026: as planned; `register_test.cpp` is new. A request with an empty body, which was never answered, now is (`5654c40`). The same answer for a known and an unknown address is tested under the limit too, code, body and headers (`bac0791`), and with names that have quotes, line breaks and more (`da94104`).*

#### Slice 5 — Your own photo in the header
Today a member or curator who uploads a photo never sees it in the header, and every page logs a 400. honuware lets only an admin read a `people` photo through `get_scaled_photo`. After this, any signed-in person can read their own. CommunityFinder and Knotty Yoga each get it with their next honuware pin; neither needs a code change.

#### 2.11 The rule
- [x] In `get_scaled_photo.cpp`, a signed-in person may read a photo when the table is `people` and the row id is their own person id. The check uses the session's person id, never a value from the request. *As built 12/22/2026: as planned (`1889d76`).*
- [x] Another person's `people` photo still gets today's refusal, with the same status and text, whether or not that photo exists. *As built 12/22/2026: refused before anything is looked up (`1889d76`).*
- [x] Signed out is still 401. Tables on the public list and an admin's reads don't change. *As built 12/22/2026: as planned (`1889d76`).*
- [x] With no photo of their own, the answer is 404, as an admin gets today. *As built 12/22/2026: as planned (`1889d76`).*
- [x] `get_photo.cpp` has the same refusal. Apply the same rule there, through one shared helper. *As built 12/22/2026: `MayReadPhoto`, in `photo_access.cpp` (`1889d76`). `has_photo.cpp` uses it too, for a row of `people` (`59cee61`).*
- [x] The answer for a `people` photo is never marked cacheable by a shared cache. *As built 12/22/2026: `private, no-cache`, on the 404 for no photo too (`9794b82`). An app that puts `people` on its own public list still gets the public answer, as before (`1889d76`).*

#### 2.12 Tests
- [x] In `get_scaled_photo_test.cpp` and `get_photo_test.cpp`: own photo 200, own row with no photo 404, someone else's refused, someone else's with no photo refused the same way, signed out 401, an admin reading anyone's 200. *As built 12/22/2026: as planned (`1889d76`).*
- [x] A row id that isn't a number, is negative or is too large is refused without an exception. *As built 12/22/2026: as planned (`1889d76`).*

#### 2.13 Walkthrough
Nothing to see: no slice changes a page here.
- Slice 1: honuware has no site of its own. RT4 Phase 1 walks this in CommunityFinder.
- Slice 2: this is a library change with no page. RT3 Phase 1's walkthrough sends the first email that uses it.
- Slice 3: honuware has no pages of its own. PL2 Phase 1 proves both in a browser.
- Slice 4: honuware has no pages of its own, and a person registering normally sees no change.
- Slice 5: the change is in the library, which has no pages. CommunityFinder's next pin shows it.

#### 2.14 Decisions
- Everything new is off until an app asks for it (setting: none, an engineering choice).
- The policy for which crawlers are allowed belongs to the app, not the library (setting: none here; CommunityFinder's are in RT4 Phase 1).
- Added headers are for apps; the helper's own can't be replaced (setting: none, an engineering choice).
- The mail timeout is 60 seconds (setting: none, an engineering choice).
- `blob:` is allowed for images only, never scripts or frames (setting: none, an engineering choice).
- Frame origins are fixed at startup, not an admin setting: a wrong one weakens the policy for everyone (setting: none, an engineering choice).
- 30 new accounts per address in a window, so people signing up together at one bar aren't blocked (setting: `auth_register_max_requests_per_ip`, default 30).
- 5 per email address (setting: `auth_register_max_requests_per_email`, default 5).
- The fix is in honuware, not in CommunityFinder's header, so members keep their photo (setting: none; this is OQ1's recommendation, taken).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `honuware_test_runner --gtest_filter=*PageHead*:*SiteIndex*:*RobotsAndSitemap*:*PageRoute*` passes. The tests cover 2.3's list.
- C3 *(judge, hard)* Slice 1: With no new registration, the page route, `/api/page_head`, `/robots.txt` and `/sitemap.xml` answer exactly as on the base commit.
- C4 *(judge, hard)* Slice 1: No value from a database row can add a tag, end the script block, or add a line to robots.txt.
- C5 *(command)* Slice 2: `honuware_test_runner --gtest_filter=*MailHelper*` passes. The tests cover everything in 2.6.
- C6 *(judge, hard)* Slice 2: No value passed to `AddHeader` can add a second header, a recipient or body text to an email.
- C7 *(judge, hard)* Slice 2: `MailNotSentError` is thrown only when no part of the message was handed to the mail server.
- C8 *(judge)* Slice 2: An email with no added header is byte for byte what it was before.
- C9 *(command)* Slice 3: `honuware_test_runner --gtest_filter=*SecurityHeaders*:*ContentSecurityPolicy*` passes. The tests cover: 2.8's cases.
- C10 *(judge, hard)* Slice 3: `script-src`, `connect-src`, `default-src`, `frame-ancestors` and `base-uri` are unchanged for every app, and no input to `SetFrameSources` can add a directive.
- C11 *(command)* Slice 4: `honuware_test_runner --gtest_filter=*Register*:*LoginGate*` passes. The tests cover: 2.10's cases.
- C12 *(judge, hard)* Slice 4: The answer, its wording and its limit don't tell a caller whether an address has an account.
- C13 *(command)* Slice 5: `honuware_test_runner --gtest_filter=*GetScaledPhoto*:*GetPhoto*` passes. The own-photo tests fail on `base_commit`.
- C14 *(judge, hard)* Slice 5: No request lets a signed-in person read another person's photo, or learn whether that person has one.
- C15 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/23/2026** (CF PL5 2 Everything CommunityFinder needs from honuware hw, merged as `062db2e`; [the work item's note](obsidian://open?vault=Agent%20Work&file=CF%20PL5%202%20Everything%20CommunityFinder%20needs%20from%20honuware%20hw)):
- Built:
  - 2.1 to 2.3: canonical links, noindex, an honest 404, structured data, crawler rules and dates in the sitemap
  - 2.4 to 2.6: apps can add email headers, can tell when nothing was sent, and a quiet mail server is given 60 seconds
  - 2.7 and 2.8: `blob:` images, and an app can add its video players' frames
  - 2.9 and 2.10: a limit on new accounts, and the same answer whether or not an address has an account
  - 2.11 and 2.12: a signed-in person reads their own photo
- Choices made without asking:
  - The mail timeout isn't given to mailio's connection: a small session of ours sends the message mailio writes (setting: none, an engineering choice)
  - Registering an address that has an account gets the answer a new one gets, and its owner an email saying so (setting: none, an engineering choice)
  - Registering sent its email in the background; the review reversed this, and it is sent before the answer (setting: none, an engineering choice)
  - At the merge, `master` already had a registration limit, and its numbers were kept: 20 per IP, not this phase's 30, over a window of its own (setting: `auth_register_max_requests_per_ip`, config secrets, 20)
- Code review:
  - A failed activation email still kept the account and answered 200: fixed
  - The 404 for a person with no photo could be kept by a shared cache: fixed
  - A space in the site's address dropped tags and the sitemap: fixed
  - `/api/has_photo` told anybody signed in who has a photo: fixed
  - A refused address or sender answered 200 with no account made: fixed
- Your tweaks: none.
- Gates on the merged tree: honuware Linux: 3416 passed

### Phase 3 — Up to date with honuware, and the built site walked end to end

**Touches:** repos: communityfinder · hot files: CMakeLists.txt (pin), build_and_test.sh, app_permission_matrix_test.cpp (adds), app public routes (adds), app_secret_values.cpp (adds) · migration: none · depends on: PL5 1, PL5 2

CommunityFinder takes the current honuware and `@honuware/ui`, and then everything built so far is walked once in one recorded run, which closes the hand checks still open in the built buckets.

Build the slices in this order, and commit each once its own tests pass:
1. Up to date with honuware and the UI library
2. The built site, walked end to end

#### Slice 1 — Up to date with honuware and the UI library
CommunityFinder builds on honuware's current `master` and `@honuware/ui` 0.8.0. Members see one change: the show-password buttons read properly to a screen reader. Payments and Google or Microsoft sign-in arrive switched off.

#### 3.1 The pin
- [ ] `GIT_TAG` in `server/communityfinder_server/CMakeLists.txt` names the newest commit on honuware's `master` when the item is built, and no older than `29ad0cc`. The build is against the pin, not a local checkout. *Not ticked, 12/23/2026: `GIT_TAG` still names `6a252e5`. PL5 2's honuware branch hasn't merged, so this was built and gated on that branch (`c574c72`, which includes `29ad0cc`), and the merge moves the pin.*
- [x] Fix whatever the 58 or more commits break. A test expecting an old answer changes only if honuware's own commit says that answer changed; the hand-over lists each one. *As built 12/23/2026: nothing in the app stopped building and no test's expected answer changed. The app's layering check now lists honuware's five new components (payments, Stripe, PayPal, Authorize.Net, Claude).*
- [x] If the honuware half of [[Bucket AD1 — Curator tools, Manage Data for developers]] (PL5 Phase 2) has merged, the pin includes it. *As built 12/23/2026: the branch it was built on includes `6908d29` (AD1's `manage_data`) and all of PL5 2.*
- [x] Raise the floor in `server/docker/build_and_test.sh` to the new count less 10, with the usual dated comment line. *As built 12/23/2026: 3818 tests on Linux, floor 3808.*

#### 3.2 What the new version needs from the app
- [x] The permission matrix and the public-route list cover every new framework route, each public one with its reason. *As built 12/23/2026: honuware's own rows and public list, each with its reason, cover its new routes in this app too, and the census passes over every route the server has. This phase adds no app route, so the app's own lists didn't change.*
- [x] Payments, provider sign-in and person merge stay off or unreachable to members. With no keys set, no page shows a payment form or a **Continue with Google** button. *As built 12/23/2026: a test at the seeded settings finds no provider offered and no payment key; a spec finds no **Continue with** on either account page; a member asking for a merge got 403 on the live server.*
- [x] Every app column that points at a person is safe under honuware's person merge: read how Knotty Yoga's `app_person_merge_rules.cpp` does it, add this app's rules where the default handling is wrong, and add the coverage test that fails when a new person column has no rule. `listing_claims` needs one for certain: it has partial unique indexes on a person column, and without a rule honuware refuses the whole merge. *As built 12/23/2026: `listing_claims` has a rule; the scheduler's account and the admin's own are refused. The test lists every person column, plain ids too, with why a merge treats it right. `event_submissions.submitted_by_person_id` is a plain id the merge can't see, so reads of it follow honuware's merge record and the kept account has the submissions. After the review: a pending claim and an approved one on the same listing are both kept, so a merge never drops an approved claim. That needed new unique indexes on `listing_claims`, and a migration for them (`0004_claim_indexes_by_status`).*
- [x] honuware's new migrations run on a database made at the old pin. `--migrate` exits 0, and running it again changes nothing. *As built 12/23/2026: on a database made and filled by the old pin's own programs: the first `--migrate` applied 10 and exited 0, the second skipped 10, exited 0 and changed nothing. The columns and indexes then match a new database's.*
- [x] The web manifest's name comes from the site's own settings. *As built 12/23/2026: `mail_sender_name`, the site's display name, with a test that renames it. `index.html` now links the manifest.*

#### 3.3 The UI library
- [x] `@honuware/ui` is exactly `0.8.0` in `package.json` and the lock file. The access service gains whatever `ServerAccess` members it now requires, with mocks and specs. *As built 12/23/2026: it requires no new `ServerAccess` member, so there was nothing to add; a spec covers the show-password button.*

#### Slice 2 — The built site, walked end to end
The hand checks still open in eight built buckets become one recorded walkthrough. It covers events, submissions, jobs, the guide, feedback and photos. Small bugs it finds are fixed here, each with a test; anything larger is filed as a finding.

#### 3.4 Preparation
- [x] Read the open manual items: EV1 7.4, EV2 4.4, EV3 7.4, EV4 8.4, CM1 7.4, CM3 7.4 and 16.4, GD2 6.3, GD3 4.3. Each has its steps in its own doc. List in the hand-over which walkthrough step covers which item, and anything not covered. *As built 12/23/2026: the list is under **What the walkthrough covers** below, and in the hand-over.*
- [x] Correct the labels in 3.6 against the running site. The Expects' meaning stays. *As built 12/23/2026: every step was rehearsed on the running site; the meanings stay.*
- [x] Where a step needs a state that's slow to reach by hand (a past event, a job run), use an existing test helper command. Add one, with its test, only if none exists. *As built 12/23/2026: `create-event --past` and `run-job` were enough.*

**What the walkthrough covers** (3.4, 12/23/2026)

| Item | Steps, and what they exercise | Not covered, and why |
|---|---|---|
| EV1 7.4 | D1 to D3: a venue and an event entered by hand, approved, and listed | `ingest-demo` run twice, and with changes: a command with nothing to see, and it passed by hand on 10/28 |
| EV2 4.4 | D2 to D5: entered, approved, then on the list, the calendar and the home page. D6: its own page, and the calendar file | The offline demo and the tonight, weekend and series pages: left out to keep the run short. The page's meta and OG tags: they're in the page's source, not on the screen. Subscribing in a real calendar app and Google's Rich Results test: both need a public address |
| EV3 7.4 | E1: register, confirm, submit. E2 to E4: approve, **Listed**, and the email, all for one date | The form refusing an account before its email is confirmed, three dates grouped with the badge, a rejection with a message, one email for a mix, withdrawing, the pending limit and its setting, and pausing: left out to keep the run short; the server's side of each has tests |
| EV4 8.4 | F1 and F2: the archive job, run once, and the archived event on the calendar | The helper calling the jobs each minute, a pending event expiring, and the digest: they passed by hand on 11/3. The archived event's own page saying "This event has passed": left out to keep the run short, and it has a spec. The real email: a slot may send none |
| CM1 7.4 | H2 to H4: a signed-out report on an event, in the queue, then resolved | Reporting a venue closed with a date, **mark verified** changing the venue's month, a tip, a health listing staying out of **Your contributions**, claiming an organization and a series, each curator seeing only their own items, the email paces, a photo-removal request, and turning signed-out reports off: left out to keep the run short; Claude ran all of them at both sizes on 12/5 |
| CM3 7.4 | H1: an event page with a main photo and a gallery (step 3, in part) | Adding the photos and a YouTube link, reordering and removing, the list's thumbnail, a series date with no photo of its own, pressing play, and the removal request: left out to keep the run short. The shared-link preview: it needs a public address |
| CM3 16.4 | H1: new sample data showing photos and a gallery | The Edit Event list and its search (B1 only opens the tab), a gallery photo's words, a flyer added, replaced and removed, a removal request reaching each inbox, a curator who isn't an administrator, a guide curator, the video and its still on an event and a series, a Vimeo video, and the sample data's video: left out to keep the run short. The old-database warning: it's in the server's log, and needs an old database |
| GD2 6.3 | G1: a venue's profile, live. G2: closed, with its note, in the graveyard. G3 and G4: a draft hidden, then published | Scene tags, a link, and the joined answer with its freshness fields: left out to keep the run short |
| GD3 4.3 | B2: an open venue's page. G1 to G4: a profile and a page made by hand, then the graveyard and the article. G5: the 18+ question shows | The offline demo, scenes, organizations by kind, a neighborhood, a closed venue's own page, and the 18+ question's two answers (yes letting the visitor in, no turning them away): left out to keep the run short. The **Verified** month from a `verify-listing` run: G4's comes from **Mark verified now** instead |

Those nine items stay open in their own docs for what the third column names.

#### 3.5 Fixes
- [x] Fix each small bug found (one screen or one endpoint, no schema change), with a test that fails without the fix. *As built 12/23/2026: one: registering led to the login page and said nothing about the email to open. It now leads to `/check-email`, with a spec that registers and lands there.*
- [x] Record each larger one with `wst recordFinding`. *As built 12/23/2026: one: a member who forgets their password has no way to reset it.*

#### 3.6 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

**Slice 1: Up to date with honuware and the UI library.** On a blank slot database with the test helper's `populate_sample_data`.

**Part A: accounts still work**
- A1. Open `/login`.
  - Expect: There's an email box, a password box and a show-password button.
  - Expect: There's no **Continue with Google** and no **Continue with Microsoft**.
- A2. Open `/register` and make an account for a new person.
  - Expect: The page says to check your email.
- A3. In the mail sink, open the verification email's link (on the slot's own address: the email names port 4201).
  - Expect: A message says the email is verified, on the login page.
- A4. Sign in as that person.
  - Expect: The header shows the signed-in menu.
**Part B: administration still works**
- B1. In a second window, sign in as the first seeded administrator and open `/admin/events`, then its **Edit Event** tab.
  - Expect: The review page lists events.
- B2. Open **Venues** from the dashboard, open `Driftwood Hall`, change its description and save.
  - Expect: The new description shows on the venue's page in the guide.
**Part C: at phone size (390×844)**
- C1. Open `/login`.
  - Expect: The whole form fits with no sideways scrolling.

**Slice 2: The built site, walked end to end.** On a blank slot database, with no sample data until Part H. Two windows: the administrator's and Robin's, a new member. The scheduler runs in Part F.

**Part D: an event, from entry to calendar (EV1, EV2)**
- D1. In the administrator's window, open **Venues** from the dashboard and use **Add venue** to add `Test Hall`.
  - Expect: `Test Hall` is in the list.
- D2. Open `/admin/events` and add an event named `Friday Social` at `Test Hall`, tomorrow, 7:00 PM to 9:00 PM. Save it.
  - Expect: `Friday Social` is listed.
- D3. It's under **Waiting for review**: press **Approve**, then open `/events` signed out.
  - Expect: `Friday Social` is under tomorrow's date.
- D4. Open `/events/calendar`.
  - Expect: `Friday Social` is on tomorrow's square.
- D5. Open the home page.
  - Expect: The events strip shows `Friday Social`.
- D6. Open the event and use **Add to calendar**.
  - Expect: A calendar file for `Friday Social` downloads.
**Part E: a member's submission (EV3)**
- E1. In Robin's window, register, verify from the mail sink, and sign in. Open `/events/submit`, fill in an event named `Robin's Potluck` for next week at **Somewhere else**, `Cal Anderson Park`, tick **This is accurate…**, and press **Send for review**.
  - Expect: The page says it's waiting for review.
- E2. In the administrator's window, open `/admin/events` and approve `Robin's Potluck`.
  - Expect: It leaves the review queue.
- E3. In Robin's window, open `/account/submissions`.
  - Expect: `Robin's Potluck` is shown as **Listed**, which is how an approved event reads.
- E4. Look in the mail sink.
  - Expect: Robin has an email about the decision.
**Part F: the jobs (EV4)**
- F1. With the test helper, make an event that ended two days ago, then run the archive job (`create-event --past --starts_in_hours=48 --status=approved`, then `run-job --name=archive_past_events`).
  - Expect: The event isn't on `/events`.
- F2. Open the calendar, on the month that day is in, and turn on **Show past events**.
  - Expect: The ended event shows.
**Part G: the guide (GD2, GD3)**
- G1. In the administrator's window, open **Guide**, then **Venue profiles**, and add one for `Test Hall`. A profile has no draft: saving it publishes it.
  - Expect: `/guide/venues` lists `Test Hall`.
- G2. Give the profile a **Closure note**, then set the venue's **Status** to **Closed** under **Venues**.
  - Expect: `/guide/graveyard` lists `Test Hall` with the note.
- G3. Add a guide page titled `Getting around`, in any section, with a line of body text, leaving **Draft** ticked and ticking **Mark verified now**, and open its address signed out.
  - Expect: The page isn't shown.
- G4. Publish it (untick **Draft** and set **Goes public** to yesterday), and open its address again.
  - Expect: The page shows, with its verified line.
- G5. Mark the venue profile **18+** and open it signed out.
  - Expect: The 18+ question shows before any of the profile's text.
**Part H: feedback and photos (CM1, CM3)**
- H1. Run the test helper's `populate_sample_data`, then open `Queer Craft Fair`.
  - Expect: The main photo and the gallery show.
- H2. Signed out, use **Something wrong or out of date? Tell us** on that event, choose **Something here is wrong or out of date**, and send a message.
  - Expect: The page thanks you.
- H3. In the administrator's window, open `/admin/feedback`.
  - Expect: The report is in the queue.
- H4. Press **Resolve**, then **Resolve it**, and open the page again (the card stays, marked **Done**, until then).
  - Expect: It leaves the open list.
**Part I: at phone size (390×844)**
- I1. Open `/events`, `/events/calendar`, `/guide` and the sample event in turn.
  - Expect: None of the four scrolls sideways.

#### 3.7 Decisions
- One re-pin to the newest commit, not a stop at `4646999` (setting: none, an engineering choice).
- Payment and provider sign-in stay off (setting: honuware's own provider and payment keys, default empty).
- One walkthrough for eight buckets, rather than one each (setting: none, an engineering choice).
- A bug needing a schema change is filed, not fixed here (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: The permission matrix, route census and merge tests pass: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*:*Merge*` passes
- C3 *(judge, hard)* Slice 1: Every new public route has a true reason beside it, and no test was loosened or removed to make the pin build.
- C4 *(judge)* Slice 1: Every app column that references a person has a merge rule or a stated reason the default is right.
- C5 *(judge, hard)* Slice 2: Every item listed in 3.4 is matched to walkthrough steps that really exercise it, or named as not covered, with the reason.
- C6 *(judge)* Slice 2: Each fix has a test that fails without it, and nothing larger than 3.5 allows was built.
- C7 *(command)* The latest walkthrough run's Expects all held.
- C8 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/23/2026** (CF PL5 3 Up to date with honuware, and the built site walked end to end, merged as `7f26289`; [the work item's note](obsidian://open?vault=Agent%20Work&file=CF%20PL5%203%20Up%20to%20date%20with%20honuware%2C%20and%20the%20built%20site%20walked%20end%20to%20end) has the screenshots and recording for a month):
- Built:
  - 3.1: the layering check knows honuware's new components, the test floor is 3808, and nothing stopped building or changed its expected answer
  - 3.1: the honuware pin moved to `062db2e` at the merge
  - 3.2: the web manifest takes its name from the site's settings, and the site links it
  - 3.2: approving a pending claim beside an approved one is refused in the claims queue
  - 3.2: payments and provider sign-in stay off, merging accounts has this app's rules, and submissions and approved claims survive it
  - 3.2: the permission matrix and public-route list cover honuware's new routes, and its new migrations run on an old database
  - 3.3: `@honuware/ui` is 0.8.0, so the show-password buttons are named for a screen reader
  - 3.4: the open hand checks are matched to walkthrough steps and every step was walked; parts of those checks are left out and stay open
  - 3.5: registering leads to a page that says to check your email, and the account pages say what to do next
  - 3.5: the forgotten-password bug is filed as a finding, not fixed
- Choices made without asking:
  - The activation-email HTML bug (B1) isn't worked around here; the honuware pin closes it at the merge (setting: none, an engineering choice)
  - A merge refuses the scheduler's service account on either side, and your own account as the duplicate (setting: none, an engineering choice)
  - The activation-email line on Log In is shown to everyone and the sign-in error is unchanged (setting: none, an engineering choice)
  - Parts of the older hand checks are left out of the walkthrough to keep the run short (setting: none, an engineering choice)
  - Submissions follow an account that's merged into another (setting: none, an engineering choice)
  - A merge keeps both a pending and an approved claim on one listing, with migration `0004_claim_indexes_by_status` (setting: none, an engineering choice)
  - The account pages are this site's own, wrapping or replacing honuware's (setting: none, an engineering choice)
  - The web manifest takes its name from the site's display name (setting: `mail_sender_name`, a site setting, default the site's name)
  - Walkthrough steps G3 and H2 now say what has to be filled in (setting: none, an engineering choice)
  - The emails' links naming port 4201 are left, and listed as expected (setting: none, an engineering choice)
  - The name-mismatch flags on C1, F2 and I1 are taken as false alarms (setting: none, an engineering choice)
- Code review:
  - The branch didn't build at its pinned honuware commit: not fixed in the branch, as the pin is the merge's to move (moved at the merge)
  - A merge could delete an approved claim and keep a pending one: fixed
- Your tweaks: none.
- Gates on the merged tree:
  - CommunityFinder Linux (pinned 062db2e): 4208 passed
  - CommunityFinder ui Linux: 871 passed

### Phase 4 — CommunityFinder in the cloud slots

**Touches:** repos: workstation_tools · hot files: none · migration: none · depends on: PL5 1

The eight cloud hosts hold only Knotty Yoga's slots, so CommunityFinder runs at most two items at once, on your machine. After this, a host can hold a CommunityFinder slot beside or in place of a Knotty Yoga one. It's worth building only if more than two CommunityFinder items will be waiting at once before 1/3.

#### 4.1 Set-up
- [x] `cloud/setup.sh` takes the app from the slot path (`wt/ky/f`, `wt/cf/f`) and picks that app's build image, volume name, test program and program list. `knottyyoga` is no longer written into `BUILD_IMAGE`, the volume name or the warm-up build. *As built 12/23/2026: as planned; a repo it doesn't know gets no warm-up build, and it says so (`f6f9037`).*
- [x] A host can hold slots of both apps. One warm-up runs per slot, and Conan's cache is shared. *As built 12/23/2026: as planned; each app's warm-up has its own log, Knotty Yoga's under the name it had (`f6f9037`, `bb58b2d`).*
- [x] `wst cloudProvision` writes `slots` for Knotty Yoga as today, and never removes a slot added to the note by hand. *As built 12/23/2026: nothing to change: it only ever writes `slots` in a new note. A test holds it to that, for a replaced machine too (`f282e00`).*
- [x] `wst cloudSetup --host cloud-K` works on a host already set up: it adds what's missing and leaves the existing slots alone. *As built 12/23/2026: as planned: when the note names a slot the host hasn't, only that slot is made, pushed to and warmed. A slot whose warm-up never finished counts as missing. With nothing missing, it sends the same commands as before (`f282e00`, `bb58b2d`), unless a stage or gate is running there: then it changes nothing and says so (`b1dc703`).*

#### 4.2 The kernel
- [x] Find every place that assumes a cloud slot is Knotty Yoga's: letters, clone paths, images (`cloud_images`), pushes. Make each read the repo note and the host note. *As built 12/23/2026: the build image, volume and warm-up in `setup.sh` were the only ones; letters, clone paths, `cloud_images` and pushes already came from the notes. One bug found: a local slot's gate with only a bat script failed once a host named its repo; it now runs here (`286771f`).*
- [x] A host note reading `slots: knottyyoga=f, communityfinder=f, server_components=f` gives a CommunityFinder item that host's slot. Two items never share one slot letter's `server_components` clone at the same time. *As built 12/23/2026: nothing to change, and now tested: a letter is one claim whatever the repo, so items of the two apps, or one of `server_components` itself, never hold it together (`286771f`).*
- [x] The cost cap, the idle stop and `use: first` behave as before. *As built 12/23/2026: unchanged; the cap, `use: off` and `use: first` are tested for a CommunityFinder item (`286771f`).*
- [x] The CommunityFinder repo note's template gains `cloud_images: communityfinder_build:latest=server/docker/Dockerfile`. *As built 12/23/2026: as planned. It also gained an `sh` block for `cf-linux` and `cf-ui-linux`, without which a host can't run them (`286771f`). The vault's own note needs both copied in: step 1 of the README's steps.*
- [x] Tests: set-up for a CommunityFinder slot, for both on one host, and for a second run; and dispatch to each app's slot. *As built 12/23/2026: as planned, in `cloud-setup.test.ts`, `cloud.test.ts` and `cloud-slots.test.ts`.*

#### 4.3 Documents
- [x] `cloud/README.md`: how to add a CommunityFinder slot to a host, in numbered steps a person can follow. *As built 12/23/2026: as planned: *Adding a CommunityFinder slot to a host*, six steps (`286771f`).*

#### 4.4 Walkthrough
Nothing to see: the change is command-line tooling with no page, and running it for real needs the AWS account, which no session may use.

#### 4.5 Decisions
- Knotty Yoga keeps every slot it has; CommunityFinder's are added by editing a host's note (setting: the host note's `slots`, default Knotty Yoga only).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(judge, hard)* With no host note changed, set-up and dispatch for Knotty Yoga run the same commands as on the base commit.
- C3 *(judge)* No cloud code path still assumes `knottyyoga` or `ky` where the repo or host note should decide.
- C4 *(trace, must not)* a shell command matching `git\s+push`, or `aws\s`, or `ssh\s`

**Completed 12/23/2026** (CF PL5 4, merged as `a4fcfaf`; [the work item's note](obsidian://open?vault=Agent%20Work&file=CF%20PL5%204%20CommunityFinder%20in%20the%20cloud%20slots)):
- Built:
  - 4.1: `cloud/setup.sh` builds each slot with its own app's image, volume, tests and programs, and one host can hold slots of both apps
  - 4.1: `wst cloudSetup` adds only the slots a set-up host is missing; with nothing missing and a stage or gate running, it changes nothing
  - 4.2: CommunityFinder's repo note template has `cloud_images` and `sh` blocks for its two Linux gates, and dispatch is tested for two apps on one host
  - 4.2: a local gate with only a bat script stays on this machine once a host names its repo
  - 4.3: `cloud/README.md` has the steps for adding a CommunityFinder slot to a host
- Choices made without asking: none.
- Code review: A slot taken off a host and put back redid the whole set-up over a running stage: fixed
- Your tweaks: none.
- Gates on the merged tree: workstation_tools kernel Linux: 942 passed

# Your steps

1. **Decide the 12/18 pull request.** GitHub has an open one, *Re-pin honuware to 4646999*, from Levi. Phase 3 goes further than it does, so close it once Phase 3 merges. If Levi needs that pin sooner, merge it now; Phase 3 works either way.
2. **After Phase 3 merges:** run `communityfinder_database_helper --migrate` once on each database you keep (yours and Levi's). It adds tables and deletes nothing.
3. **If Phase 4 is built:** add `communityfinder=<letter>` to one host's `slots` in Agent Work's `Hosts` folder, then run `wst cloudSetup --host cloud-K` for it, in a normal console.

# Open Questions

None.

# Change Log

- **12/22/2026, later** — Regrouped into fewer, larger phases, as Mason asked: 4 became 4. The requirements didn't change. Entries below use the old phase numbers.
- **12/22/2026 (v0.1)** — Drafted, from a check of the repo against what the pipeline's walkthrough stage needs.
