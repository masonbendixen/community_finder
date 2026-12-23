---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF EV5 4 A local model and evals
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV5 — AI scanner & freshness verifier.md
phase: Phase 4
depends_on:
  - "[[CF EV5 1 The scanner, its account and its review queue]]"
hot_files:
  - app_secret_values.cpp
  - main.cpp
append_only:
  - app_secret_values.cpp
  - main.cpp
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF EV5 4 A local model and evals

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 4 — A local model and evals](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV5%20%E2%80%94%20AI%20scanner%20%26%20freshness%20verifier) in Bucket EV5 — AI scanner & freshness verifier.

One command scores a model on 20 test pages and says whether it's good enough, so changing models is a measured choice. The scanner can also use a model on your own machine instead of Claude, or with Claude as the fallback, chosen in Event settings. Claude stays the default.

**From its Touches line:** repo communityfinder; hot files app_secret_values.cpp (adds), main.cpp (adds); migration none; waits for CF EV5 1 The scanner, its account and its review queue.

**Defaults you may want to change before queuing:**
- Claude stays the default. The local backend is there if a machine is bought for other reasons (setting: `scanner_backend`, default `claude`; Mason, OQ2).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
