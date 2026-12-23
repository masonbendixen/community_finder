---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF EV6 1 Structured feed import
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV6 — Structured feed import.md
phase: Phase 1
depends_on:
  - "[[CF PL5 3 Up to date with honuware, and the built site walked end to end]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - main.cpp
  - communityfinder_job_catalog.cpp
  - app_secret_values.cpp
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - main.cpp
  - communityfinder_job_catalog.cpp
  - app_secret_values.cpp
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF EV6 1 Structured feed import

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — Structured feed import](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV6%20%E2%80%94%20Structured%20feed%20import) in Bucket EV6 — Structured feed import.

The feed engine with **Import now**, the nightly job with its settings and run history, and feeds read from event pages. The nightly job ships switched off.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), main.cpp (adds), communityfinder_job_catalog.cpp (adds), app_secret_values.cpp (adds); migration app; waits for CF PL5 3 Up to date with honuware, and the built site walked end to end.

**Defaults you may want to change before queuing:**
- Stand-in feeds are answered inside the program for `.stand-in.test` addresses, and only off production. The private-address guard is never loosened, even for a test (setting: production_mode_on, an existing setting).
- "Trust this source" is off for every source (setting: `event_sources.auto_approve`, default off; EV6 OQ3).
- Automatic reading is off until someone turns it on, so loading a list of sources never starts fetching other people's sites by itself (setting: `feed_import_enabled`, default off).
- Each feed is read daily (setting: `feed_import_interval_hours`, default 24; EV6 OQ11).
- Run history is kept half a year (setting: `scan_runs_keep_days`, default 180).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
