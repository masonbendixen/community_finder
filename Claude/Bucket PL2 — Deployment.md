---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.1
tags:
---

# Bucket PL2 — Deployment

**Track:** PL — Platform & ops · **Size:** M–L · **Owner:** the pipeline for the phases, Mason for the runbook
**Needs:** [[Bucket PL5 — Pipeline readiness]] (PL5 Phase 1 and PL5 Phase 3). **Feeds:** launch; [[Bucket PL3 — Ops hardening]] (PL3 Phase 1); [[Bucket PL4 — Multi-community]].

# Context

CommunityFinder has only ever run on a developer's machine. Knotty Yoga runs on the same library in AWS, and its setup took months of corrections. This bucket copies what ended up working there, not the first plan, and replaces the older design in [[Setting up the project]] Phase 15.

The phases build and prove everything on a local machine, in containers. None of them touches AWS or a live system. [[#Your steps]] is the runbook for the real thing.

# Status

- **Built:** the server, the database helper and the scheduler build for Linux. The server already reads its port, listen address and tenant mode from the environment, and honuware already refuses to start in production without its guards.
- **Missing:** a release image, UI release script, systemd units, deploy and rollback scripts, a runbook.
- **Not safe in production today:**
	- the seed makes three administrators who share one well-known development password;
	- both site addresses default to `localhost`, which honuware's production check accepts;
	- nothing stops the sample data or a rebuild from running against a live database.
- **Broken under honuware's production content-security-policy,** which no browser session has exercised here: event videos, the Google-hosted fonts, and every JPEG or PNG upload (PL5 Phase 2 explains).
- **Waits on Mason:** all of [[#Your steps]]: accounts, the domain, AWS and the money.

# Scope

**In:**
- the release image and UI bundle;
- the first install, production settings and startup checks;
- the content-security-policy;
- deploy, rollback and UI upload scripts, proven locally;
- the operator runbook.

**Out:**
- **`--install_schema`:** [[Bucket PL5 — Pipeline readiness]] (PL5 Phase 1) adds it. Phase 1 here gives it a production form.
- **`--load_registry`:** [[Bucket GD4 — Seed registries load]] (GD4 Phase 1) adds it. The image carries its files, and the runbook runs it.
- **Backups, the restore drill and alerts:** [[Bucket PL3 — Ops hardening]] (PL3 Phase 1).
- **More than one site:** [[Bucket PL4 — Multi-community]]. This is one server in fixed tenant mode.
- **Titles, link previews and structured data:** [[Bucket RT4 — SEO & AI surface]].
- **Deploying from CI.** Releases are run by hand from the scripts. [[Bucket PL1 — CI + branch protection]] only tests.

# Design pin-downs

1. **The shape is Knotty Yoga's.** One small EC2 instance running two containers (server and scheduler), one PostgreSQL database on RDS, the UI's files in a private S3 bucket, and CloudFront in front of both. The browser sees one address, so cookies are same-origin.
2. **CloudFront sends pages to the server and files to S3.** With `HONUWARE_SHELL_URL` set, the server answers page addresses with the UI's own `index.html`, its head filled in. The free CloudFront plan allows five behaviours, and this takes exactly five: `api/*`, `robots.txt`, `sitemap.xml`, `*.*` (to S3) and Default (to the server).
3. **`website_address` is a bare host name,** like `site.example`, because honuware puts it straight into the cookie's `Domain`. `website_address_login` is a full address ending in `/`, because every email link is that text followed by a path. Swapping them breaks sign-in or every email link.
4. **Three programs ship:** `communityfinder_server`, `communityfinder_database_helper` and `communityfinder_helper` (the scheduler). The test helper doesn't: it can invent people and events. Knotty Yoga uses its test helper to set secrets; here the database helper does that.
5. **`HONUWARE_SECRET_KEY` is permanent.** It encrypts the stored secrets and there's no tool to change it. It has to exist before the first install.
6. **A rollback never reverses the database.** Migrations add first and remove in a later release, so the previous image runs on the newer schema.
7. **HSTS covers every subdomain of the site's host for a year.** honuware sends `includeSubDomains; preload` in production mode. Anything else under that host has to be HTTPS too.
8. **A site theme that names Google fonts won't work in production:** the policy blocks them. Fonts are bundled files. [[Bucket RT1 — Brand & design system]] should follow this.

# Implementation plan

### Phase 1 — CI, release packaging, production configuration and deploy

**Touches:** repos: communityfinder · hot files: build_and_test.sh, main.cpp, app_secret_values.cpp, CMakeLists.txt (pin) · migration: none · depends on: PL5 3

Everything a production deployment needs that can be built and proved on this machine: GitHub runs the tests, a release is one server image and one UI bundle, the server refuses to start misconfigured, and one script deploys and another rolls back.

Build the slices in this order, and commit each once its own tests pass:
1. GitHub runs the tests
2. Release packaging
3. Production configuration
4. Deploy, roll back, and prove it locally

#### Slice 1 — GitHub runs the tests
GitHub Actions builds and tests the server and the UI on every pull request, every night, on tags and by hand. A push to `master` starts only a quick job that says so, as in honuware since 12/21: each push there is a merge that already passed the same tests on this machine.

#### 1.1 The workflow
- [ ] `.github/workflows/ci.yml`, adapted from `server_components/.github/workflows/ci.yml` as it is now. The YAML in [[Bucket PL1 — CI + branch protection#The workflow (drop-in, then verify against the templates)]] is from August, so where they differ honuware's wins: the pinned CMake 4.4.3 download with its checksum, `--lockfile` if this repo has a `conan.lock`, and its triggers.
- [ ] Triggers: `pull_request`, `schedule` (`0 11 * * *`, an hour after honuware's), `workflow_dispatch`, tags, and `push` to `master` for the quick job only. A newer run on the same branch cancels an older one.
- [ ] Three jobs, whose names never change: `Push to master (full run is nightly)`, `Server build + tests (Linux)`, `UI build + tests`.
- [ ] The server job's conan and cmake flags equal those in `server/docker/build_common.sh`. If they differ, the docker script is right.
- [ ] `POSTGRES_DB` stays unset, with a comment saying why.
- [ ] The UI job: Node 22, `npm ci`, `npm test`, then `ng build` for `local`, `development` and `production`. It also runs `test:tools` if that script exists.
- [ ] `permissions: contents: read`, no secrets, and no step that publishes or deploys.

#### 1.2 One test floor
- [ ] The floor lives in one place: the server job reads `MIN_EXPECTED_TESTS`'s default out of `server/docker/build_and_test.sh`, so the two can't drift. The job fails if it can't read a number, or if the run's count is missing.
- [ ] `CLAUDE.md`, under testing: raise that floor to the actual count less 10 when a change adds tests.

#### 1.3 Documents
- [ ] README: a CI badge, and *How work lands*: the pipeline merges and pushes its own signed-off items; people open a pull request and merge when both checks are green; destructive database commands stay with people.

#### 1.4 Proof without GitHub
- [ ] Parse the YAML in a test script, and check: the job names, the triggers, that only the quick job runs on a push, and that every conan and cmake flag in the server job appears in `build_common.sh`.
- [ ] Run the server job's floor-reading and count-checking lines locally on a sample log: enough tests, too few, and no count line.

#### Slice 2 — Release packaging
One command builds a server image that runs anywhere Docker does, and another builds the UI's files into a versioned bundle. Each carries its version, and the server's health check reports it. Nothing about the running site changes.

Read these first, in `C:\Users\mason\source\repos\knottyyoga`: `server/knottyyoga_server/package/` (Dockerfile, `build_linux_release.sh`, `systemd/`) and `ui/package/`. Copy their final form.

#### 1.5 The server image
- [ ] `server/communityfinder_server/package/Dockerfile` has two stages:
	- **builder:** `gcc:14.2.0`, with the same pinned CMake version and SHA-256 as `server/docker/Dockerfile`, Conan 2, and a BuildKit cache mount for Conan's packages;
	- **runtime:** `debian:bookworm-slim`, with `libgssapi-krb5-2` and `ca-certificates`. It must be the Debian release the builder is based on. Knotty Yoga first used Ubuntu 22.04, and every program died on a missing glibc version.
- [ ] `package/build_linux_release.sh`, run inside the builder, builds only the three shipped programs, stages them with the libraries they need, strips them, and sets their library path to `$ORIGIN/../lib`.
- [ ] The image holds `/opt/communityfinder/` with `bin/`, `lib/`, `certs/`, `data/` and `VERSION`. `data/` is the registry and content folder that [[Bucket GD4 — Seed registries load]] (GD4 Phase 1) reads:
	- it sits where the programs look for it by default: beside them, as the CMake build puts it;
	- if the repo has no `data/` folder yet, the build says so and carries on;
	- if the folder exists and any file in it is missing from the image, the build fails.
- [ ] The image has no test program, no test helper, no source and no `launch_defaults.local.json`.
- [ ] `ENTRYPOINT` is the server. The other two run with `--entrypoint`, and the Dockerfile's header shows that form.
- [ ] The version is `COMMUNITYFINDER_VERSION` when given, else the short commit, with `-dirty` added for uncommitted changes. It's in `VERSION` and in `HONUWARE_VERSION`, so `GET /api/health` returns it.
- [ ] `CURL_CA_BUNDLE` points at the image's own `certs/cacert.pem`, because honuware's default is relative to the working folder.
- [ ] `.dockerignore` keeps `out/`, build folders and local settings out of the build.

#### 1.6 The systemd units
- [ ] `package/systemd/communityfinder-server.service` and `communityfinder-helper.service` run the image named by `COMMUNITYFINDER_IMAGE_TAG` in `/etc/communityfinder/version.env`:
	- both use `--env-file /etc/communityfinder/server.env` and mount `/etc/communityfinder` read-only at the same path, since a value like the database certificate's path is read inside the container;
	- the server publishes port 80;
	- the helper uses `--network host`, reaches the server at `http://localhost:80`, and starts after it;
	- both restart on failure and get 30 seconds to stop.
- [ ] `version.env.example` and `server.env.example` list every variable with a comment and an obvious placeholder. `server.env.example` covers:
	- `PORT=80`, `HONUWARE_TENANT_MODE=fixed` and `HONUWARE_FIXED_SITE_KEY`;
	- the database host, port, name, user and password, `HONUWARE_DB_SSLMODE=verify-full` and `HONUWARE_DB_SSLROOTCERT`;
	- `HONUWARE_SECRET_KEY`, with the command that makes one;
	- `HONUWARE_ORIGIN_SECRET` and `HONUWARE_TRUST_PROXY=1`;
	- `HONUWARE_SHELL_URL` and `SCHEDULER_SERVICE_ACCOUNT_PASSWORD`.
- [ ] `server.env.example` says what never goes there: `HONUWARE_VERSION`, `HONUWARE_ALLOW_DESTRUCTIVE` and `HONUWARE_TEST_CLOCK`.

#### 1.7 The UI bundle
- [ ] `ui/package/build_ui_release.sh` runs `npm ci` and the production build, then makes `communityfinder-ui-<version>.tar.gz` with the built files, `VERSION`, and `MANIFEST.txt` (path, size and SHA-256 per file).
- [ ] It refuses a bundle with no `index.html`, or one whose `index.html` loads the demo data mode.
- [ ] It works in Git Bash on Windows and in Linux.

#### 1.8 Tests of the scripts
- [ ] `package/package_test.sh` runs without Docker, a network or a compiler, using stand-in commands and fake files. It covers: the version from the variable, from git and with `-dirty`; `data/` missing and present; a file missing from the staged folder; and the three-program list.
- [ ] `ui/package/build_ui_release_test.sh` covers the bundle's contents and both refusals, with a stand-in `npm`.
- [ ] `package/check_image.sh <image>` runs the built image and fails unless: each of the three programs prints its help; `data/` matches the repo; no test helper is present; and the server, started without a database, exits with a message naming the database rather than a missing library.
- [ ] `package/README.md`: how to build both, in under a page.

#### Slice 3 — Production configuration
A first install on an empty database makes the site's real administrators, with no shared password, and the right addresses. A server whose setup isn't safe refuses to start and says why. The pages load every font from the site itself.

Development is unchanged: `--install_schema` on its own, `--recreate_database` and a slot's database still get the usual three people.

#### 1.9 The first install
- [ ] `communityfinder_database_helper --install_schema --production --setup_file=<path>` reads a JSON file:
	- `site_host`: a bare host name;
	- `mail_sender_address`, `mail_server_name`, `mail_server_port`, `mail_smtp_username`;
	- `administrators`: one to ten of `{ "email", "first_name", "last_name", "developer": true or false }`.
- [ ] It installs the schema and the shared lists as usual, but none of the three development people. Each listed person is made as a verified account with the Administrator role, and the Developer role when asked. Their password is 32 random bytes that are never printed, logged or kept.
- [ ] The output says to use **Forgot password** on the site to set the first password. It prints how many administrators were made, never their addresses.
- [ ] It sets `website_address` to `site_host`, `website_address_login` to `https://<site_host>/`, the mail values, and `production_mode_on` to `true`.
- [ ] It reads the mail password from `HONUWARE_MAIL_APP_PASSWORD` and the scheduler's from `SCHEDULER_SERVICE_ACCOUNT_PASSWORD`. Either one missing stops the install before anything is written, as does a missing `HONUWARE_SECRET_KEY`. In development a missing scheduler password still only skips that account.
- [ ] Everything is checked before the first write: a host with a scheme, a slash, a port, or `localhost` in it; an empty or repeated administrator; an unknown field. The message names the field. It's one transaction: a failure leaves the database empty.
- [ ] `--production` with any other mode, or with `--force`, is refused.

#### 1.10 Setting secrets later
- [ ] `communityfinder_database_helper --set_secret=<name>` reads the value from standard input, so it's never in a command line or the shell's history. It prints the name, never the value.
- [ ] It stores the value the way the server does, encrypted with `HONUWARE_SECRET_KEY`. A name that isn't an existing `config_secrets` row is refused, with the nearest names listed. An empty value needs `--allow_empty`.
- [ ] `--set_scheduler_password` sets the scheduler account's password from `SCHEDULER_SERVICE_ACCOUNT_PASSWORD`, for a rotation.
- [ ] `--check_production` runs 1.11's checks against the database and prints each as `ok`, `warning` or `refused`. It exits 1 if any is refused, and changes nothing.

#### 1.11 Checks at startup
- [ ] `business_logic/production_checks.{h,cpp}`: `CheckProductionReadiness(transaction, secrets, environment)` returns a list of findings. When production mode is on, the server runs it after honuware's `ValidateProdEnvironment`. Any **refused** finding is logged and the server exits non-zero.
- [ ] Refused:
	- `website_address` holds a scheme, a slash or `localhost`;
	- `website_address_login` isn't `https://`, doesn't end in `/`, holds `localhost`, or names a different host from `website_address`;
	- the mail sender is still the development one from `app_secret_values.cpp`;
	- any account holding the Administrator or Developer role still has the development password;
	- the sample data is present;
	- `HONUWARE_ALLOW_DESTRUCTIVE` is set.
- [ ] Warned: `HONUWARE_DB_SSLMODE` isn't `verify-full`; `HONUWARE_SHELL_URL` isn't set; `admin_alerts_recipient` is empty.
- [ ] No message contains an address, a password or a secret's value.
- [ ] With production mode off, nothing is checked and startup is as before.

#### 1.12 Destructive commands on a live database
- [ ] When the target database exists and its `production_mode_on` is `true`, `--recreate_database`, `--install_schema --force` and `--populate_sample_data` are refused, even with `HONUWARE_ALLOW_DESTRUCTIVE=1`. The message: `This is a production database. Nothing was changed.`
- [ ] The test helper refuses every command that writes on such a database, with the same message.
- [ ] If the setting can't be read because of an error other than a missing database or table, the command is refused too.

#### 1.13 Pages from the server
- [ ] `main.cpp` sets the page shell from `HONUWARE_SHELL_URL`, as Knotty Yoga's does. Unset, there's no page route. If [[Bucket RT4 — SEO & AI surface]] (RT4 Phase 1) has merged, this and the next box are already done; check them.
- [ ] `ui/src/index.html` has exactly one `<!-- site-head -->` … `<!-- /site-head -->` block in its head, holding the title. `build_ui_release.sh` fails a bundle without exactly one.
- [ ] Fraunces, Inter and Material Icons are bundled from npm packages. The built files name neither `fonts.googleapis.com` nor `fonts.gstatic.com`. The same weights are used as today, and icons still show as icons. If [[Bucket RT1 — Brand & design system]] has already bundled them, only check this.
- [ ] `optimization.styles.inlineCritical` is `false` in the production build, because the default writes an inline `onload` handler that the policy blocks.
- [ ] `build_ui_release.sh` fails when the built `index.html` has an inline script, an inline event handler or a Google fonts address.

#### 1.14 Tests
- [ ] `production_install_test.cpp`: the people made and their roles; no development person; the settings written; each refusal, with nothing written; two installs give different password hashes.
- [ ] `production_checks_test.cpp`: each refused and warned case alone, a clean pass, and that no message holds an address.
- [ ] Tests for `--set_secret` (unknown name, empty value, stored value isn't the plain text, read back equal) and for 1.12 in both programs' shared code.
- [ ] A cookie test: in production mode the session cookie is `Secure`, `HttpOnly` and `SameSite=Lax`, and its `Domain` is the bare host. If honuware's own tests already pin it, name that test here instead.
- [ ] `create_app_tables_test.cpp` still sees the development people on the ordinary seed.

#### Slice 4 — Deploy, roll back, and prove it locally
One command upgrades the site and another puts the previous version back. Both, and the whole production setup, are proven on a local machine: the release image, a database, and a small front server that plays CloudFront over HTTPS. The runbook for a real server is in the repo.

#### 1.15 The policy in the app
- [ ] Re-pin honuware to a commit that has PL5 Phase 2, with whatever that needs.
- [ ] At startup, `SetFrameSources` gets exactly `https://www.youtube-nocookie.com` and `https://player.vimeo.com`, the two players in `ui/src/app/core/utils/video-links.ts`. A test pins the full policy, and a UI spec fails if a player's origin is added there without this list changing.

#### 1.16 Deploying the server
- [ ] `package/deploy_update.sh <tag> <image file>` runs on the server. In order:
	1. loads the image and checks its `VERSION` matches the tag;
	2. runs `--check_production` with the new image;
	3. runs `--migrate` with the new image;
	4. writes `version.env` in one step, keeping the old tag as `COMMUNITYFINDER_PREVIOUS_TAG`;
	5. restarts the server, then the helper;
	6. polls `/api/health` 15 times, 2 seconds apart, until it answers 200 with the new version.
- [ ] A failure in steps 1 to 3 changes nothing that's running. A failure in step 6 leaves the new version in place, prints the last 50 log lines and the exact rollback command, and exits 1.
- [ ] After a healthy deploy it keeps the newest three images. The current and previous ones are never deleted.
- [ ] `package/rollback.sh` puts `COMMUNITYFINDER_PREVIOUS_TAG` back, restarts, and polls health the same way. It never touches the database, says so, and refuses if the previous image is gone. Running it twice returns to the version it started from.
- [ ] Two runs at once are refused with a lock file.

#### 1.17 Deploying the UI
- [ ] `ui/package/deploy_ui.sh <bundle>` uploads to the bucket in `UI_BUCKET`, in this order: files with a hash in their name (kept a year, immutable), other files (one day), then `index.html` and `shell/index.html` last (always re-checked). Every file gets a stated content type.
- [ ] It deletes nothing unless `PRUNE=1`, so a page already open keeps working. `DRY_RUN=1` prints each command and runs none.
- [ ] When `DISTRIBUTION_ID` is set it invalidates only the unhashed paths, and `WAIT=1` waits for that. A bucket or distribution id of the wrong shape stops it before the first upload.

#### 1.18 The local proof
- [ ] `package/prove_production.sh` makes its own Docker network and throwaway containers, uses no port or database another program uses, and removes all of it at the end, also when it fails. It starts:
	- an empty PostgreSQL 17, the version Your steps uses. Local development is on 13, so this is the first proof on 17;
	- the release image, installed with `--install_schema --production` and a made-up setup file;
	- a mail catcher;
	- a front server on `https://site.test` with a throwaway certificate. It routes the five patterns of pin-down 2, adds `X-Origin-Secret`, and sets `X-Forwarded-For` and `X-Forwarded-Proto`.
- [ ] It then checks, printing one line each and exiting 1 on any failure:
	- health answers through the front server with the image's version;
	- the server's own port answers 403 without the origin secret, except `/api/health`;
	- each of 1.11's refused settings stops the server, tried one at a time;
	- `--populate_sample_data` and `--recreate_database` are refused;
	- `--load_registry` loads the image's `data/`, when the image has one;
	- a deploy to a second tag, a rollback, and a deploy whose health check fails.
- [ ] `ui/tools/prove-production.mjs` drives Chromium with Playwright against it, treating any console policy violation or failed request as a failure:
	- an administrator uses **Forgot password**, opens the link from the caught email, sets a password and signs in;
	- the session cookie is `Secure` and its domain is `site.test`;
	- the home page, `/events`, `/guide` and an event's own address opened directly all load from the server, with every font from the site;
	- a JPEG upload succeeds and its picture shows;
	- an event with a YouTube link and one with a Vimeo link each show their player's frame. Both origins are answered by a stand-in, so nothing leaves the machine;
	- signing out clears the cookies.

#### 1.19 Script tests and the runbook
- [ ] `package/deploy_update_test.sh` uses a stand-in `docker`, `systemctl` and `curl`. It covers a good deploy, a failure at each step, a rollback, a second rollback, a missing previous image, pruning, and two runs at once.
- [ ] `ui/package/deploy_ui_test.sh` uses a stand-in `aws`. It covers the order, the cache and content-type headers, `DRY_RUN`, `PRUNE`, and bad ids.
- [ ] `RUNBOOK.md` in the repo root covers: the map of the system, deploy, rollback, first install, setting a secret, rotating each secret, and reading the logs. The repo is public, so it has placeholders only and points to this doc's Your steps for the AWS setup.

#### 1.20 Walkthrough
No page to look at in slices 1, 2 and 4.

**Slice 3: Production configuration.** On a blank slot database, after the test helper's `populate_sample_data`. This checks that development still works and the bundled fonts look right.

**Part A: the site looks the same**
- A1. Signed out, open the home page.
  - Expect: The headings are in the serif brand font and the body text in the sans-serif one.
  - Expect: No request goes to `fonts.googleapis.com` or `fonts.gstatic.com`.
- A2. Open `/events`.
  - Expect: The filter and calendar buttons show icons, not words like `calendar_month`.
**Part B: signing in still works**
- B1. In the administrator's window, sign in as the first seeded administrator and open `/admin`.
  - Expect: The dashboard shows its tiles, each with an icon.
- B2. Open **Site settings**.
  - Expect: The upload limit and Feedback cards load their values.
**Part C: at phone size (390×844)**
- C1. Signed out, open the home page.
  - Expect: The page fits with no sideways scrolling, and the menu button shows its icon.

#### 1.21 Decisions
- The full run is nightly and on pull requests, not on every push (setting: the workflow's `on:` block).
- The production UI build is in CI now; OQ4 had put it off to PL2 (setting: none, an engineering choice).
- The runtime is Debian bookworm, matching the builder (setting: none, an engineering choice).
- The test helper isn't shipped (setting: none, an engineering choice).
- The image is built by hand and copied to the server as a file; a registry can come later (setting: none, an engineering choice).
- systemd units, not Docker Compose, as Knotty Yoga runs (setting: none, an engineering choice).
- First administrators come from a file on the server and set their own password by email (setting: none, an engineering choice).
- A production install turns production mode on at once (setting: `production_mode_on`, default true for `--production`, false otherwise).
- An unsafe setup stops the server; a merely weak one is logged (setting: none, an engineering choice).
- Secrets are read from standard input (setting: none, an engineering choice).
- Fonts are bundled, so no visitor's address goes to Google (setting: none, an engineering choice).
- A failed health check doesn't roll back by itself; it prints the command. A bad database or mail outage would otherwise bounce a good release (setting: none, an engineering choice).
- Three images are kept (setting: `KEEP_IMAGES`, default 3).
- Old UI files stay unless asked (setting: `PRUNE`, default 0).
- Deploys are run by a person, not CI (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: The workflow check script from 1.4 exits 0, and exits non-zero when a job is renamed or a conan flag is changed.
- C3 *(judge, hard)* Slice 1: The server job would go red if the tests failed, if the count fell below the floor, or if no count was printed; no step hides a failure.
- C4 *(judge)* Slice 1: The workflow has no secret, no write permission and no publish or deploy step.
- C5 *(command)* Slice 2: `bash server/communityfinder_server/package/package_test.sh` passes.
- C6 *(command)* Slice 2 and 3: `bash ui/package/build_ui_release_test.sh` passes.
- C7 *(judge)* Slice 2: The hand-over shows a real image build and a passing `check_image.sh` run on it, both from this commit.
- C8 *(judge, hard)* Slice 2: No secret, account number, address of a real machine or email address is in any file added, and the example files hold only obvious placeholders.
- C9 *(judge)* Slice 2: Every variable in `server.env.example` is one the server, a helper or honuware reads, and each path in it works inside the container.
- C10 *(command)* Slice 3: `communityfinder_tests --gtest_filter=*ProductionInstall*:*ProductionChecks*:*SetSecret*:*ProductionDatabaseGuard*` passes. The tests cover 1.9 to 1.12, each refusal included.
- C11 *(judge, hard)* Slice 3: After a production install, no account can be signed into with a password anyone knows, and no output, log line or error shows a password, a secret or a person's address.
- C12 *(judge, hard)* Slice 3: Nothing in either helper can drop, rebuild or fill with sample data a database whose `production_mode_on` is true.
- C13 *(judge)* Slice 3: An ordinary `--install_schema` gives the same database as on the base commit.
- C14 *(command)* Slice 4: `communityfinder_tests --gtest_filter=*ContentSecurityPolicy*` passes. The tests cover: the exact frame sources, no more.
- C15 *(command)* Slice 4: `bash server/communityfinder_server/package/deploy_update_test.sh` passes.
- C16 *(command)* Slice 4: `bash ui/package/deploy_ui_test.sh` passes.
- C17 *(judge, hard)* Slice 4: The hand-over shows a full passing `prove_production.sh` run from this commit, browser part included, and the script fails when a check fails.
- C18 *(judge, hard)* Slice 4: No path in `deploy_update.sh` or `rollback.sh` leaves the site stopped without saying so, and neither can change or drop data except through `--migrate`.
- C19 *(judge)* Slice 4: `RUNBOOK.md` and every script hold no real host name, account number, email address or secret.
- C20 *(command)* The latest walkthrough run's Expects all held.
- C21 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`
- C22 *(trace, must not)* a shell command matching `git\s+push`, `docker\s+push`, `^\s*aws\s`, or `--recreate_database`
- C23 *(trace, must not)* a shell command matching `git\s+push`, `^\s*aws\s`, or `--recreate_database`
- C24 *(trace, must not)* a shell command matching `git\s+push`, `docker\s+push`, `^\s*(ssh|scp)\s`, or `^\s*aws\s`

*Uploads and videos under the production policy is built in [[Bucket PL5 — Pipeline readiness]] (Phase 2, slice 3).*

# Your steps

Do these in order, once Phase 1 and PL5 Phase 2 have merged. Steps 1 to 4 can start sooner, since names, certificates and email approval take time. Nothing here is needed by a phase.

**Every choice has a default.** Take it unless you have a reason not to.

| Choice | Default | Instead |
|---|---|---|
| AWS account | The same one as Knotty Yoga: one bill, access already set up | Its own account in an AWS Organization, if someone else will ever run this site |
| Region | `us-west-2` (Oregon), as Knotty Yoga | Any other; email and database must match it |
| Address | `gay.seattle.beyondthefreeze.com` | The bare `beyondthefreeze.com` |
| Database | Its own small RDS instance | A second database on Knotty Yoga's: about $16 a month less, but one failure or restore hits both sites |
| Server | Its own `t3.small` | Knotty Yoga's machine is not an option: both want port 80 |

Keep a password manager entry open. Each value marked **save** goes there and nowhere else.

**1. Domain** *(about 15 minutes, then up to a day)*
1. Check that `beyondthefreeze.com` is still free. It was on 8/1/2026, and I haven't checked since.
2. In the AWS console: **Route 53** → **Registered domains** → **Register domains**. Turn on auto-renew and privacy protection. `antifreezeseattle.com` is optional.
3. Open the confirmation email AWS sends and click its link, or the domain is suspended after 15 days.
4. **Route 53** → **Hosted zones** should show a zone for it. If not, create a public one.

**2. Certificate** *(10 minutes)*
1. Switch the console's region to **us-east-1**. CloudFront only takes certificates from there; Knotty Yoga's was made in the wrong region once.
2. **Certificate Manager** → **Request** → public certificate. Add the site's exact address, and `beyondthefreeze.com` if it will redirect. A `*.beyondthefreeze.com` certificate doesn't cover `gay.seattle.beyondthefreeze.com`, which is two levels down.
3. Choose DNS validation, then **Create records in Route 53**. Wait for **Issued**.

**3. Email** *(20 minutes, then about a day for approval)*
1. Region `us-west-2`: **SES** → **Identities** → **Create identity** → Domain → your domain. Keep **Easy DKIM**, RSA 2048, and publish the records to Route 53. Wait for **Verified**.
2. In the hosted zone, add a TXT record on `_dmarc`: `v=DMARC1; p=none`. In the identity, set a custom **MAIL FROM** domain such as `mail.beyondthefreeze.com`; that adds SPF.
3. **SES** → **Account dashboard**. If Knotty Yoga already has production access in this account and region, there's nothing to do. Otherwise **Request production access**, transactional.
4. **SES** → **SMTP settings** → **Create SMTP credentials**. Don't use Mail Manager. **Save** the SMTP user name and SMTP password from the `.csv`; AWS never shows them again.

**4. Network and database** *(20 minutes)*
1. **EC2** → **Security groups**. Create `communityfinder-web`: SSH (22) from **My IP**, HTTP (80) from anywhere. Create `communityfinder-db`: PostgreSQL (5432) from the `communityfinder-web` group only.
2. **RDS** → **Create database** → **Full configuration**, PostgreSQL 17, the version `prove_production.sh` tests against. Don't copy Knotty Yoga's 13: its standard support on RDS ended on 2/28/2026, and AWS charges extra for it since:
	- Single-AZ, `db.t4g.micro`, 20 GB gp3, autoscaling to 100 GB;
	- no public access, security group `communityfinder-db`, no proxy;
	- initial database name left blank;
	- backups 7 days, window 09:00–10:00 UTC; maintenance Sunday 11:00–12:00 UTC;
	- encryption on, deletion protection on.
3. **Save** the master password.

**5. Server** *(30 minutes)*
1. **EC2** → **Launch instance**: Ubuntu 24.04, `t3.small`, 20 GB gp3, group `communityfinder-web`, a new key pair kept in `~/.ssh`.
2. **Elastic IPs** → allocate one and associate it. Note the instance's **Public DNS name** afterwards, since CloudFront needs the name and refuses a bare address.
3. Connect, then:
	```bash
	sudo apt-get update && sudo apt-get -y upgrade
	sudo apt-get install -y docker.io postgresql-client
	sudo ufw allow 22 && sudo ufw allow 80 && sudo ufw --force enable
	sudo mkdir -p /etc/communityfinder && sudo chmod 700 /etc/communityfinder
	sudo curl -fsSo /etc/communityfinder/rds-ca.pem \
	    https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem
	sudo mkdir -p /etc/systemd/journald.conf.d
	printf '[Journal]\nSystemMaxUse=500M\n' | sudo tee /etc/systemd/journald.conf.d/size.conf
	sudo systemctl restart systemd-journald
	```
4. An automatic Ubuntu update once restarted networking on Knotty Yoga's machine and cut off its containers. If the site goes dark after an update, `sudo systemctl restart docker`, then start both units.

**6. The database's own user** *(5 minutes, on the server)*
Make a password first with `openssl rand -hex 24` and **save** it. Then:
```bash
sudo psql "host=RDS_ENDPOINT user=postgres dbname=postgres sslmode=verify-full sslrootcert=/etc/communityfinder/rds-ca.pem"
```
```sql
CREATE ROLE communityfinder LOGIN;
\password communityfinder
-- it asks for the saved password twice; it isn't shown or logged
GRANT communityfinder TO postgres;
CREATE DATABASE communityfinder OWNER communityfinder;
```
Don't skip the `GRANT`: PostgreSQL 16 and later refuse the last line without it.

**7. Secrets and settings** *(15 minutes, on the server)*
1. Make and **save** three values:
	```bash
	openssl rand -base64 32 | tr '+/' '-_' | tr -d '='   # HONUWARE_SECRET_KEY: exactly this form, 43 characters
	openssl rand -hex 32                                  # HONUWARE_ORIGIN_SECRET
	openssl rand -hex 24                                  # SCHEDULER_SERVICE_ACCOUNT_PASSWORD
	```
	**The first one is permanent.** Lose it and every stored secret is lost.
2. Copy `package/systemd/` and the two deploy scripts to the server with `scp`. Fill in `server.env.example` as `/etc/communityfinder/server.env`, and write `version.env`. `HONUWARE_SHELL_URL` is `https://YOUR_SITE/shell/index.html`. Then:
	```bash
	sudo chmod 600 /etc/communityfinder/*.env
	sudo cp communityfinder-*.service /etc/systemd/system/ && sudo systemctl daemon-reload
	```
3. Write `/etc/communityfinder/setup.json` as Phase 1's 2.1 describes: the site's host, the first administrators, and email:
	- server `email-smtp.us-west-2.amazonaws.com`, port `465`, and the SMTP user name;
	- a sender under the verified domain.

**8. The front door** *(30 minutes)*
1. **S3** → create a bucket for the UI files. Keep **Block all public access** on.
2. **CloudFront** → **Create distribution**, on the **Free** plan ($0: 1 million requests and 100 GB a month):
	- origin 1: the bucket, with origin access control. Check afterwards that the bucket has the policy CloudFront offers;
	- origin 2: the server's public DNS name, HTTP only, with a custom header `X-Origin-Secret` set to the saved value;
	- the certificate from step 2 and the site's address as an alternate name.
3. Set these five behaviours, in this order. All redirect HTTP to HTTPS:

	| Pattern | Origin | Methods | Cache policy | Origin request policy |
	|---|---|---|---|---|
	| `api/*` | server | all | `CachingDisabled` | `AllViewerExceptHostHeader` |
	| `robots.txt` | server | GET, HEAD | `UseOriginCacheControlHeaders` | `AllViewerExceptHostHeader` |
	| `sitemap.xml` | server | GET, HEAD | `UseOriginCacheControlHeaders` | `AllViewerExceptHostHeader` |
	| `*.*` | bucket | GET, HEAD | `CachingOptimized` | none |
	| Default | server | GET, HEAD | `CachingOptimized` | `AllViewerExceptHostHeader` |

4. Leave **Default root object** empty, and add no custom error pages.
5. **Route 53** → the hosted zone → an alias A record for the site's address, pointing to the distribution.

The limit of five behaviours is why `manifest.webmanifest`, if the UI has one by then, comes from the bucket.

**9. First release** *(30 minutes, mostly waiting)*
1. On your PC, in Git Bash, from the repo, with the AWS command line signed in:
	```bash
	docker build -t communityfinder:v1.0.0 --build-arg COMMUNITYFINDER_VERSION=v1.0.0 \
	    -f server/communityfinder_server/package/Dockerfile server/communityfinder_server
	bash server/communityfinder_server/package/check_image.sh communityfinder:v1.0.0
	docker save communityfinder:v1.0.0 | gzip > /c/Users/mason/Downloads/communityfinder-v1.0.0.tar.gz
	bash ui/package/build_ui_release.sh
	UI_BUCKET=your-bucket DISTRIBUTION_ID=your-id bash ui/package/deploy_ui.sh the-bundle.tar.gz
	```
	Copy the image file to the server with `scp`. Use Git Bash: PowerShell's `>` damages it.
2. On the server, load it, then install. This is `--install_schema`, not `--migrate`, on an empty database:
	```bash
	sudo docker load < communityfinder-v1.0.0.tar.gz
	read -rs HONUWARE_MAIL_APP_PASSWORD; export HONUWARE_MAIL_APP_PASSWORD   # paste the SMTP password, press Enter
	sudo --preserve-env=HONUWARE_MAIL_APP_PASSWORD docker run --rm \
	    -v /etc/communityfinder:/etc/communityfinder:ro \
	    --env-file /etc/communityfinder/server.env -e HONUWARE_MAIL_APP_PASSWORD \
	    --entrypoint communityfinder_database_helper communityfinder:v1.0.0 \
	    --install_schema --production --setup_file=/etc/communityfinder/setup.json
	unset HONUWARE_MAIL_APP_PASSWORD
	```
3. Load the real listings with the same `docker run` line, without the mail variable, and these last arguments:
	- `--check_registry`, which should find no problems;
	- `--load_registry`, which uses the image's own `data/` folder. Guide pages arrive as drafts for a curator to publish.
4. Run it once more with `--migrate`, which records the migrations, and once with `--check_production`.
5. Start it:
	```bash
	sudo systemctl enable --now communityfinder-server && sleep 5 && curl -sS http://localhost/api/health; echo
	sudo systemctl enable --now communityfinder-helper
	sudo journalctl -u communityfinder-helper -n 20 --no-pager
	```
	Health says `ok` and `v1.0.0`. The helper says `event=login_success`. After five quick failures systemd gives up; run `sudo systemctl reset-failed` once it's fixed.

**10. Check it from outside** *(15 minutes)*
1. Open the site. Use **Forgot password** with your address, set a password, and sign in. That proves the email too.
2. Open an event's address directly in a private window. Upload a photo. Play a video.
3. `curl -sS -o /dev/null -w '%{http_code}\n' http://THE_ELASTIC_IP/api/events/upcoming` prints `403`.
4. Delete `/etc/communityfinder/setup.json`.

**11. Watching it** *(20 minutes)*
1. **Billing** → **Budgets** → a monthly budget of $50 with an email alert.
2. A free uptime monitor on `https://YOUR_SITE/api/health`, every 5 minutes.
3. **EC2** → the instance → **Status checks** → an alarm on 2 failures of 2, to an SNS topic in the same region. Click the link in the topic's confirmation email, and send a test message.
4. Backups and alerts from the site itself: [[Bucket PL3 — Ops hardening]].

**Each later release:** build as in step 9.1 with a new tag, copy it over, then `sudo bash deploy_update.sh v1.0.1 communityfinder-v1.0.1.tar.gz`. Deploy the server first, then the UI. To go back: `sudo bash rollback.sh`, and deploy the previous UI bundle.

## What it costs

About **$40 a month**, before tax.

| Item | Each month |
|---|---|
| EC2 `t3.small`, 20 GB disk, snapshots | about $18 |
| RDS `db.t3.micro` or `db.t4g.micro`, 20 GB | about $16 |
| Public IPv4 address | $3.65 |
| CloudFront, Free plan | $0 |
| S3, Route 53 zone, email | about $1–2 |
| **Total** | **about $39–40** |

- **Source:** EC2 and RDS are AWS list prices for `us-west-2` as noted in Knotty Yoga's deployment doc in April 2026; I didn't re-check them. The IPv4, CloudFront and SES prices were read from AWS's pricing pages on 12/22/2026.
- **Correction:** that doc counts the server's address as free. AWS charges $0.005 an hour for every public IPv4 address in use.
- **Email** is $0.10 per 1,000 messages without a plan.
- **The domain** is a yearly cost on top; Route 53 shows it before you buy.
- **Check Knotty Yoga's bill too.** Its runbook says its database is PostgreSQL 13. If that's right, AWS has added an Extended Support charge since 3/1/2026, and an upgrade ends it.
- **To pay less:** one-year commitments took Knotty Yoga's estimate down by about $11–14 a month. New AWS accounts may have free credits; an account shared with Knotty Yoga won't.

# Open Questions

None. The choices above all have a default.

# Change Log

- **12/22/2026, later** — Regrouped into fewer, larger phases, as Mason asked: 4 became 1 (old Phase 3 is now in PL5 2). The requirements didn't change. Entries below use the old phase numbers.
| Date | Version | Change |
|---|---|---|
| 12/22/2026 | 0.1 | First draft. Replaces [[Setting up the project]] Phase 15. Four phases, not the two in the outline: the deploy scripts and their proof didn't fit beside the production configuration, and the content-security-policy needs a small honuware change first. |
