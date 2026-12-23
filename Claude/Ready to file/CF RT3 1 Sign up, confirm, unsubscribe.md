---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT3 1 Sign up, confirm, unsubscribe
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT3 — Newsletter.md
phase: Phase 1
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF PL5 2 Up to date with honuware and the UI library]]"
hot_files:
  - create_app_tables.cpp
  - make_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
  - app.routes.ts
  - admin.routes.ts
append_only:
  - create_app_tables.cpp
  - make_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
  - app.routes.ts
  - admin.routes.ts
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF RT3 1 Sign up, confirm, unsubscribe

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — Sign up, confirm, unsubscribe](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT3%20%E2%80%94%20Newsletter) in Bucket RT3 — Newsletter.

A visitor can ask for the weekly email from the home page, the footer or their account, confirm it from their inbox, and leave with one click. Admins see the list and download it. The switch is **Take newsletter signups** on Site settings, off by default. No issue is sent in this phase.

**From its Touches line:** repo communityfinder; hot files create_app_tables.cpp (adds), make_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds), app.routes.ts (adds), admin.routes.ts (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder, CF PL5 2 Up to date with honuware and the UI library.

**Defaults you may want to change before queuing:**
- Signups start closed (setting: Take newsletter signups, default off).
- The confirming link works for two days (setting: Hours a confirming link works, default 48).
- One address gets at most three confirming emails a day (setting: Confirming emails to one address in a day, default 3).
- Unsubscribed addresses are deleted after 45 days, past the 30 days a link has to work (setting: Days to keep an unsubscribed address, default 45).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
