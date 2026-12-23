---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT3 1 The newsletter sign up, draft, approve and send
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT3 — Newsletter.md
phase: Phase 1
depends_on:
  - "[[CF EV7 1 18+ events]]"
  - "[[CF PL5 3 Up to date with honuware, and the built site walked end to end]]"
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
  - CMakeLists.txt (pin)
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
# CF RT3 1 The newsletter sign up, draft, approve and send

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — The newsletter: sign up, draft, approve and send](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT3%20%E2%80%94%20Newsletter) in Bucket RT3 — Newsletter.

The whole path of a weekly issue: people sign up and confirm, the calendar drafts "This Week in Gay Seattle", an editor changes it, and an approved issue goes out from our own server. Sending stays off until it is turned on.

**From its Touches line:** repo communityfinder; hot files create_app_tables.cpp (adds), make_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds), app.routes.ts (adds), admin.routes.ts (adds), CMakeLists.txt (pin); migration app; waits for CF EV7 1 18+ events, CF PL5 3 Up to date with honuware, and the built site walked end to end.

**Defaults you may want to change before queuing:**
- Signups start closed (setting: Take newsletter signups, default off).
- The confirming link works for two days (setting: Hours a confirming link works, default 48).
- One address gets at most three confirming emails a day (setting: Confirming emails to one address in a day, default 3).
- Unsubscribed addresses are deleted after 45 days, past the 30 days a link has to work (setting: Days to keep an unsubscribed address, default 45).
- The weekly draft is off until someone turns it on (setting: Draft an issue every week, default off).
- The issue is meant for Thursday at 8 AM Seattle time (setting: Send on and Send at, default Thursday 8 AM).
- 18+ events stay out (setting: Include 18+ events, default off).
- Sending has its own switch, apart from drafting (setting: Send approved issues, default off).
- An admin approves (setting: Curators may approve an issue, default off).
- 400 emails a day fits under a personal Gmail account's limit of 500 (setting: Most emails in 24 hours, default 400).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
