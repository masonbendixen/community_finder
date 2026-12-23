---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · John-Michael (owner) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.2
tags:
---

# Bucket PL1 — CI + branch protection

**Track:** PL — Platform & ops · **Size:** S (~a day from the template) · **Stream:** Phase 0 (pulled forward as the merge arbiter) · **Owner:** John-Michael
**Needs:** nothing (the repo + both build systems already exist). **Feeds:** every stream — Interface Contract 6 ("CI is the arbiter") is this bucket; branch protection is what lets 3–4 committers fan out safely.

# Context

Implements [[Initial Project Implementation Outline]] Phase 0.4 / bucket PL1 and supersedes the CI half of [[Setting up the project]] Phase 15. Two GitHub Actions jobs — a **server job cloned from `server_components/.github/workflows/ci.yml`** (gcc container + postgres service + Conan cache + the test-count floor) and a **ui job** (npm ci + vitest + both builds) — plus **branch protection on `master`** requiring both checks. After this bucket: all work lands through PRs, each stream owner still runs their local docker gate per slice, and destructive DB ops (`--recreate_database`) stay human-run.

**Source templates (read these, then adapt):**

- `C:\Users\mason\source\repos\server_components\.github\workflows\ci.yml` — the server-job template (245 lines, heavily commented; the comments explain *why* each step is shaped the way it is — keep them in spirit).
- `C:\Users\mason\source\repos\server_components\docker\build_and_test.sh` and CF's own `server/docker/build_and_test.sh` + `build_common.sh` — the local twins. **The conan flags in CI must stay identical to CF's docker scripts** (same `build_type`, same `compiler.cppstd`, same `--build=missing`); if they drift, CI and the local gate build different binaries and disagreements become undebuggable. CF's docker scripts are the source of truth at implementation time.
- `C:\Users\mason\source\repos\honuware-web-components\.github\workflows\ci.yml` — the `verify` job there is the ui-job model (npm ci → lint → test → build); CF's version drops lint (not configured yet) and pack/publish (nothing is published).

# Status

- **Built:** nothing yet; the repo has no `.github` folder (checked 12/22).
- **Changed since August:** the pipeline merges and pushes `master` itself after Mason's sign-off, and honuware's own CI moved to nightly runs. Both are folded into Phase 1 and Your steps, which win over anything older in this doc.
- **Stale numbers:** the floor is 2845 now (2940 tests on 12/14), not about 1500.
- **Waits on Mason:** three short steps after Phase 1 merges.

# Scope

**In:** `.github/workflows/ci.yml` with the two jobs · test-count floor in CI **and** aligning the docker script's floor with it · branch protection rule on `master` requiring both checks · the team PR-flow convention written down (README section) · CI badge.

**Out (explicit non-goals):** deployment/release packaging, Docker images, AWS (**PL2**) · rate limiting, analytics, runbooks (**PL3**) · Windows CI (Mason's VS spot-checks stay manual, per the division of labor) · coverage/lint gates (add later if wanted — don't block Phase 0 on new tooling) · honuware's own CI (already exists in its repo).

# Design pin-downs

- **Job names are protected identities.** Branch protection matches on the job `name:` string — pin them now (`Server build + tests (Linux)`, `UI build + tests`) and never rename casually (the honuware template documents this trap; toolchain versions live in `container:`, not the name).
- **The test-count floor is load-bearing, in both places.** `communityfinder_test_cases` and `honuware_tests` are static libraries of self-registering `TEST()`s that `test/src/main.cpp` never references by symbol — a linker is entitled to silently drop them, and the volatile-anchor convention means a dropped endpoint TU 404s every route in Release while the exit code stays 0. The floor is the alarm. Policy: **floor = (measured actual − ~10), kept identical in CI and `server/docker/build_and_test.sh`, raised at every bucket's exit** (EV1 §7.2, GD2 §8.2 already say so). Suite was 1517 at Phase 9 — measure a fresh local run and set both floors accordingly (≈1500). If the floor ever trips on a real link regression, the fix is `$<LINK_LIBRARY:WHOLE_ARCHIVE,…>` — never lowering the floor.
- **Postgres service: leave `POSTGRES_DB` unset.** The image then names the default database after `POSTGRES_USER` (`docker`), which the framework's no-database bootstrap connection requires. Setting it "helpfully" breaks bootstrap.
- **FetchContent needs network + git in the container** — the configure step clones `github.com/honuware/server_components` at the pinned `GIT_TAG` (public repo, no token). The apt step already installs git.
- **Conan cold-start is real:** ConanCenter has no prebuilt gcc-14 binaries, so the first run compiles all ~16 packages (≈60–90 min, inside the 120-min timeout). The `actions/cache` step is what makes every later run 10–20 min. Cache key hashes the **app's** `conanfile.py`.
- **Don't "fix" the inert `if(!WIN32)` block** in `server/communityfinder_server/CMakeLists.txt` while you're in there — correcting it to `if(NOT WIN32)` activates a `CMAKE_C_COMPILER=/usr/bin/gcc` line that breaks the gcc:14.2.0 container (gcc lives under `/usr/local`). Known, deliberate, documented in SUTP Phase 2.
- **`.gitattributes` already pins `*.yml` to LF** (Phase 1.1) — no CRLF shebang risk from Windows checkouts.
- **vitest in CI:** GitHub sets `CI=true`, so `ng test` runs once and exits. If it ever hangs in watch mode, pass `--watch=false` explicitly.

# The workflow (drop-in, then verify against the templates)

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [ master ]
  pull_request:
  workflow_dispatch:

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  server:
    # Branch protection matches on this name — keep it stable.
    name: Server build + tests (Linux)
    runs-on: ubuntu-latest
    timeout-minutes: 120
    defaults:
      run:
        shell: bash            # container jobs otherwise fall back to dash (no pipefail)
        working-directory: server/communityfinder_server
    container:
      image: gcc:14.2.0
    services:
      postgres:
        image: postgres:13.1   # matches dev container + production
        env:
          POSTGRES_USER: docker
          POSTGRES_PASSWORD: docker
          # POSTGRES_DB intentionally unset -> default DB named `docker` (bootstrap needs it)
        options: >-
          --health-cmd "pg_isready -U docker"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 12
    env:
      HONUWARE_DB_HOST: postgres
      HONUWARE_DB_PORT: "5432"
      HONUWARE_DB_USER: docker
      HONUWARE_DB_PASSWORD: docker
      HONUWARE_DB_SSLMODE: disable   # Release/NDEBUG defaults to "prefer" otherwise
      CONAN_HOME: /root/.conan2
      # Floor policy: (measured actual - ~10), identical to server/docker/build_and_test.sh,
      # raised at every bucket exit. Set from a fresh local run before merging (~1500 today).
      MIN_EXPECTED_TESTS: "1500"
    steps:
      - uses: actions/checkout@v4

      - name: Install build tools
        # libkrb5-dev is not optional: static libpq auto-detects GSSAPI
        run: |
          set -euo pipefail
          apt-get update -qq
          apt-get install -y -qq --no-install-recommends cmake git python3-pip libkrb5-dev
          cmake --version

      - name: Install Conan 2.x
        run: |
          set -euo pipefail
          pip3 install --break-system-packages --quiet 'conan>=2.0,<3.0'
          conan profile detect --force
          conan --version

      - name: Cache Conan packages
        uses: actions/cache@v4
        with:
          path: /root/.conan2
          key: conan-gcc14.2.0-${{ hashFiles('server/communityfinder_server/conanfile.py') }}
          restore-keys: |
            conan-gcc14.2.0-

      - name: Conan install
        # Flags MUST match server/docker/build_common.sh (the local gate) exactly.
        run: |
          set -euo pipefail
          conan install . \
              --output-folder=build \
              --build=missing \
              -s build_type=Release \
              -s compiler.cppstd=17

      - name: CMake configure
        # Conan 2.28+ nests generators under conan/; probe the same candidates the template does.
        run: |
          set -euo pipefail
          TOOLCHAIN=""
          for candidate in \
              build/conan_toolchain.cmake \
              build/conan/conan_toolchain.cmake \
              build/build/conan_toolchain.cmake; do
              if [ -f "$candidate" ]; then
                  TOOLCHAIN="$(pwd)/$candidate"
                  break
              fi
          done
          if [ -z "$TOOLCHAIN" ]; then
              echo "ERROR: conan_toolchain.cmake not found under build/" >&2
              find build -name 'conan_toolchain.cmake' >&2 || true
              exit 1
          fi
          echo "Using toolchain: $TOOLCHAIN"
          cmake -S . -B build \
              -DCMAKE_BUILD_TYPE=Release \
              -DCMAKE_TOOLCHAIN_FILE="$TOOLCHAIN" \
              -DCMAKE_POLICY_DEFAULT_CMP0091=NEW

      - name: Build
        run: |
          set -euo pipefail
          cmake --build build -j "$(nproc)"

      - name: Run tests
        # THE COUNT ASSERTION IS LOAD-BEARING (dead-strip alarm) — never remove or lower casually.
        run: |
          set -euo pipefail
          cd build
          ./communityfinder_tests 2>&1 | tee test-output.txt

          count=$(sed -n 's/^\[==========\] Running \([0-9][0-9]*\) test.*/\1/p' \
                  test-output.txt | head -n 1)

          if [ -z "$count" ]; then
              echo "ERROR: could not parse a test count from the runner output." >&2
              exit 1
          fi

          echo "Tests executed: $count (floor: $MIN_EXPECTED_TESTS)"

          if [ "$count" -lt "$MIN_EXPECTED_TESTS" ]; then
              echo "ERROR: only $count tests ran, expected >= $MIN_EXPECTED_TESTS." >&2
              echo "       The suite did not fully link — anchors or a test bag were" >&2
              echo "       likely dead-stripped. Fix the link (WHOLE_ARCHIVE), never" >&2
              echo "       lower the floor. See CLAUDE.md." >&2
              exit 1
          fi

      - name: Upload test output
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: server-test-output
          path: server/communityfinder_server/build/test-output.txt
          if-no-files-found: ignore

  ui:
    # Branch protection matches on this name — keep it stable.
    name: UI build + tests
    runs-on: ubuntu-latest
    timeout-minutes: 30
    defaults:
      run:
        working-directory: ui
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
          cache-dependency-path: ui/package-lock.json

      - name: Install dependencies
        run: npm ci

      - name: Unit tests (vitest)
        run: npm test

      - name: Build (local / mock config)
        run: npx ng build --configuration local

      - name: Build (development config)
        run: npx ng build --configuration development
```

# Implementation plan

### Phase 1 — GitHub runs the tests

**Touches:** repos: communityfinder · hot files: build_and_test.sh · migration: none · depends on: nothing

GitHub Actions builds and tests the server and the UI on every pull request, every night, on tags and by hand. A push to `master` starts only a quick job that says so, as in honuware since 12/21: each push there is a merge that already passed the same tests on this machine.

#### 1.1 The workflow
- [ ] `.github/workflows/ci.yml`, adapted from `server_components/.github/workflows/ci.yml` as it is now. The YAML in [[#The workflow (drop-in, then verify against the templates)]] is from August, so where they differ honuware's wins: the pinned CMake 4.4.3 download with its checksum, `--lockfile` if this repo has a `conan.lock`, and its triggers.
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

#### 1.5 Walkthrough
Nothing to see: the change has no page. The first real run is on GitHub, after the push.

#### 1.6 Decisions
- The full run is nightly and on pull requests, not on every push (setting: the workflow's `on:` block).
- The production UI build is in CI now; OQ4 had put it off to PL2 (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* The workflow check script from 1.4 exits 0, and exits non-zero when a job is renamed or a conan flag is changed.
- C3 *(judge, hard)* The server job would go red if the tests failed, if the count fell below the floor, or if no count was printed; no step hides a failure.
- C4 *(judge)* The workflow has no secret, no write permission and no publish or deploy step.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **After Phase 1 merges,** change the CommunityFinder repo note in Agent Work: under `## Git`, *What a push to `master` starts* becomes "GitHub Actions: only the quick push job; the full run is nightly, on pull requests, on tags and by hand". Until then the pipeline's CI step expects nothing.
2. **Run it once by hand:** GitHub, Actions, CI, **Run workflow**. The first server run compiles every library, so expect 60 to 90 minutes. Later ones take 10 to 20.
3. **Then protect `master`:** GitHub, Settings, Branches, **Add rule** for `master`:
	- turn on **Require a pull request before merging**, with 0 approvals;
	- turn on **Require status checks to pass**, and pick `Server build + tests (Linux)` and `UI build + tests`;
	- leave **Do not allow bypassing the above settings** off, and force pushes and deletions blocked.

	The pipeline pushes `master` directly as you, an admin, after your sign-off. With bypassing disallowed, every one of its merges would be refused. Levi and John-Michael work through pull requests; if either is an admin on the repo, the rule is only advice to them.

# Open Questions

**All five are decided by default (12/22), and you can overrule any of them:**
- OQ1: 0 approvals, as recommended.
- OQ2: bypassing stays **allowed**, against the recommendation below. It was written before the pipeline pushed `master` for you.
- OQ3: no cache of the honuware clone, as recommended.
- OQ4: the production build is in CI now, since launch is close.
- OQ5: a newer run cancels an older one, as recommended.

*(Numbered; recommendations included so "agreed" suffices.)*

1. **Required approvals: 0 or 1?** Three-to-four trusted committers, CI as the arbiter, speed matters for the 8/18 push. *Rec: 0 — checks required, review by request; raise to 1 later if churn ever warrants it.*
2. **"Do not allow bypassing" ON?** Everyone on the repo is currently an admin, so without it the protection is advisory. Emergency path with it on = an admin visibly toggles the rule off, acts, re-enables. *Rec: ON — that visible act is the right friction for a merge arbiter.*
3. **Cache `build/_deps` (the honuware FetchContent clone)?** Saves a shallow-ish clone per run; adds cache-invalidation surface keyed on the pinned SHA. *Rec: skip now; revisit only if the clone step ever gets slow or flaky.*
4. **Add `ng build --configuration production` to the ui job?** Nothing consumes a production bundle before deployment. *Rec: defer to PL2, where the real deploy artifact gets built.*
5. **Keep `concurrency: cancel-in-progress`?** Cancels superseded runs on force-push/rapid pushes — cheaper queues, but a canceled cold-cache Conan build wastes its progress (the cache only saves on completed runs of the cache step — note `actions/cache` saves post-job regardless of later step failures, but not on cancellation). *Rec: keep it (matches the template); the cold build happens once.*

# Change Log

- **12/22/2026 (v0.2)** — The work items are now one pipeline phase plus Your steps. Protection fits the pipeline, which pushes `master` after sign-off; triggers follow honuware's 12/21 change; the five open questions are decided by default.
- **8/12/2026 (v0.1)** — Drafted.
