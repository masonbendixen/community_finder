---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF EV6 2 The nightly job, settings and run history
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV6 — Structured feed import.md
phase: Phase 2
depends_on:
  - "[[CF EV6 1 The feed engine and Import now]]"
hot_files:
  - communityfinder_job_catalog.cpp
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - main.cpp
append_only:
  - communityfinder_job_catalog.cpp
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - main.cpp
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF EV6 2 The nightly job, settings and run history

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — The nightly job, settings and run history](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV6%20%E2%80%94%20Structured%20feed%20import) in Bucket EV6 — Structured feed import.

Every feed is read once a day without anyone clicking. A curator turns this on with **Read feeds automatically** on Event settings, which is off by default, and chooses how often. One page shows every run, and a feed that keeps failing emails the admins once.

**From its Touches line:** repo communityfinder; hot files communityfinder_job_catalog.cpp (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), main.cpp (adds); migration none; waits for CF EV6 1 The feed engine and Import now.

**Defaults you may want to change before queuing:**
- Automatic reading is off until someone turns it on, so loading a list of sources never starts fetching other people's sites by itself (setting: `feed_import_enabled`, default off).
- Each feed is read daily (setting: `feed_import_interval_hours`, default 24; EV6 OQ11).
- Run history is kept half a year (setting: `scan_runs_keep_days`, default 180).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
