---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL3 2 Private visitor counts
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL3 — Ops hardening.md
phase: Phase 2
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
  - admin.routes.ts
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
  - admin.routes.ts
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL3 2 Private visitor counts

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — Private visitor counts](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL3%20%E2%80%94%20Ops%20hardening) in Bucket PL3 — Ops hardening.

An administrator can see how many times each part of the site was opened each day: events, the calendar, venues, articles. It's a daily total and nothing else. It's off until `visitor_counts_enabled` is turned on in **Site settings**, so the privacy page can say so first.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds), admin.routes.ts (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- Off until someone turns it on, after the privacy page mentions it (setting: `visitor_counts_enabled`, default false).
- Kept two years, to compare one Pride season with the next (setting: `visitor_counts_keep_days`, default 730).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
