---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL2 1 CI, release packaging, production configuration and deploy
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL2 — Deployment.md
phase: Phase 1
depends_on:
  - "[[CF PL5 3 Up to date with honuware, and the built site walked end to end]]"
hot_files:
  - build_and_test.sh
  - main.cpp
  - app_secret_values.cpp
  - CMakeLists.txt (pin)
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL2 1 CI, release packaging, production configuration and deploy

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — CI, release packaging, production configuration and deploy](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL2%20%E2%80%94%20Deployment) in Bucket PL2 — Deployment.

Everything a production deployment needs that can be built and proved on this machine: GitHub runs the tests, a release is one server image and one UI bundle, the server refuses to start misconfigured, and one script deploys and another rolls back.

**From its Touches line:** repo communityfinder; hot files build_and_test.sh, main.cpp, app_secret_values.cpp, CMakeLists.txt (pin); migration none; waits for CF PL5 3 Up to date with honuware, and the built site walked end to end.

**Defaults you may want to change before queuing:**
- The full run is nightly and on pull requests, not on every push (setting: the workflow's `on:` block).
- A production install turns production mode on at once (setting: `production_mode_on`, default true for `--production`, false otherwise).
- Three images are kept (setting: `KEEP_IMAGES`, default 3).
- Old UI files stay unless asked (setting: `PRUNE`, default 0).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
