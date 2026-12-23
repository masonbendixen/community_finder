---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL3 3 Backups, a restore drill and alerts
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL3 — Ops hardening.md
phase: Phase 3
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF PL2 1 Release packaging]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL3 3 Backups, a restore drill and alerts

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 3 — Backups, a restore drill and alerts](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL3%20%E2%80%94%20Ops%20hardening) in Bucket PL3 — Ops hardening.

The server backs its database up every night, and one command proves the newest backup restores. An administrator chooses who gets alerts, and is told when a job keeps failing, a backup is late, or nobody has tried a restore in a while.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder, CF PL2 1 Release packaging.

**Defaults you may want to change before queuing:**
- Backups are kept 14 days on the server (setting: `BACKUP_KEEP_DAYS`, default 14).
- Copying backups to a bucket is optional (setting: `BACKUP_BUCKET`, default empty).
- A late backup alerts after 36 hours, so one slow night doesn't (setting: `backup_alert_hours`, default 36).
- A drill is due about every quarter (setting: `restore_drill_alert_days`, default 100).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
