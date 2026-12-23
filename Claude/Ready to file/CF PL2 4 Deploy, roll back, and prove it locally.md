---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL2 4 Deploy, roll back, and prove it locally
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL2 — Deployment.md
phase: Phase 4
depends_on:
  - "[[CF PL2 1 Release packaging]]"
  - "[[CF PL2 2 Production configuration]]"
  - "[[CF PL2 3 Uploads and videos under the production policy hw]]"
  - "[[CF PL5 2 Up to date with honuware and the UI library]]"
hot_files:
  - main.cpp
  - CMakeLists.txt (pin)
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL2 4 Deploy, roll back, and prove it locally

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 4 — Deploy, roll back, and prove it locally](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL2%20%E2%80%94%20Deployment) in Bucket PL2 — Deployment.

One command upgrades the site and another puts the previous version back. Both, and the whole production setup, are proven on a local machine: the release image, a database, and a small front server that plays CloudFront over HTTPS. The runbook for a real server is in the repo.

**From its Touches line:** repo communityfinder; hot files main.cpp, CMakeLists.txt (pin); migration none; waits for CF PL2 1 Release packaging, CF PL2 2 Production configuration, CF PL2 3 Uploads and videos under the production policy hw, CF PL5 2 Up to date with honuware and the UI library.

**Defaults you may want to change before queuing:**
- Three images are kept (setting: `KEEP_IMAGES`, default 3).
- Old UI files stay unless asked (setting: `PRUNE`, default 0).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
