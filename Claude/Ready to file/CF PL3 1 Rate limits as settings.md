---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL3 1 Rate limits as settings
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL3 — Ops hardening.md
phase: Phase 1
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
hot_files:
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
append_only:
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL3 1 Rate limits as settings

*Made 12/22/2026 from the CommunityFinder plan, wave 2 (foundations). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — Rate limits as settings](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL3%20%E2%80%94%20Ops%20hardening) in Bucket PL3 — Ops hardening.

A script that hammers the public pages or the calendar feed gets told to slow down, and everyone else notices nothing. An administrator can change or turn off each limit on **Site settings**. The limits are on by default.

**From its Touches line:** repo communityfinder; hot files web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds); migration none; waits for CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- 300 page requests a minute per address (setting: `public_reads_per_minute`, default 300).
- 300 calendar fetches an hour per address, because calendar services share addresses (setting: `calendar_feed_per_hour`, default 300).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
