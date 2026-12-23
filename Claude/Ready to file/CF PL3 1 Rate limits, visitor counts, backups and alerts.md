---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL3 1 Rate limits, visitor counts, backups and alerts
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL3 — Ops hardening.md
phase: Phase 1
depends_on:
  - "[[CF PL2 1 CI, release packaging, production configuration and deploy]]"
hot_files:
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - app public routes
  - communityfinder_job_catalog.cpp
  - admin.routes.ts
append_only:
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - app public routes
  - communityfinder_job_catalog.cpp
  - admin.routes.ts
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL3 1 Rate limits, visitor counts, backups and alerts

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — Rate limits, visitor counts, backups and alerts](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL3%20%E2%80%94%20Ops%20hardening) in Bucket PL3 — Ops hardening.

What keeps the live site healthy: rate limits an admin can change, visitor counts that identify nobody, and backups that are restored on a schedule to prove they work, with an email when something is wrong.

**From its Touches line:** repo communityfinder; hot files web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), app public routes (adds), communityfinder_job_catalog.cpp (adds), admin.routes.ts (adds); migration app; waits for CF PL2 1 CI, release packaging, production configuration and deploy.

**Defaults you may want to change before queuing:**
- 300 page requests a minute per address (setting: `public_reads_per_minute`, default 300).
- 300 calendar fetches an hour per address, because calendar services share addresses (setting: `calendar_feed_per_hour`, default 300).
- Off until someone turns it on, after the privacy page mentions it (setting: `visitor_counts_enabled`, default false).
- Kept two years, to compare one Pride season with the next (setting: `visitor_counts_keep_days`, default 730).
- Backups are kept 14 days on the server (setting: `BACKUP_KEEP_DAYS`, default 14).
- Copying backups to a bucket is optional (setting: `BACKUP_BUCKET`, default empty).
- A late backup alerts after 36 hours, so one slow night doesn't (setting: `backup_alert_hours`, default 36).
- A drill is due about every quarter (setting: `restore_drill_alert_days`, default 100).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
