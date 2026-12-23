---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL2 2 Production configuration
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL2 — Deployment.md
phase: Phase 2
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF PL2 1 Release packaging]]"
hot_files:
  - main.cpp
  - app_secret_values.cpp
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL2 2 Production configuration

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — Production configuration](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL2%20%E2%80%94%20Deployment) in Bucket PL2 — Deployment.

A first install on an empty database makes the site's real administrators, with no shared password, and the right addresses. A server whose setup isn't safe refuses to start and says why. The pages load every font from the site itself.

**From its Touches line:** repo communityfinder; hot files main.cpp, app_secret_values.cpp; migration none; waits for CF PL5 1 A slot can walk CommunityFinder, CF PL2 1 Release packaging.

**Defaults you may want to change before queuing:**
- A production install turns production mode on at once (setting: `production_mode_on`, default true for `--production`, false otherwise).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
