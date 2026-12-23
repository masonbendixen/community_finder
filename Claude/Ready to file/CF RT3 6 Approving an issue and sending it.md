---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT3 6 Approving an issue and sending it
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT3 — Newsletter.md
phase: Phase 6
depends_on:
  - "[[CF RT3 2 This Week in Gay Seattle, drafted and edited]]"
  - "[[CF RT3 4 Email headers and safe retries in honuware hw]]"
hot_files:
  - CMakeLists.txt (pin)
  - create_app_tables.cpp
  - make_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
append_only:
  - create_app_tables.cpp
  - make_app_tables.cpp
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
# CF RT3 6 Approving an issue and sending it

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 6 — Approving an issue and sending it](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT3%20%E2%80%94%20Newsletter) in Bucket RT3 — Newsletter.

An admin approves a draft from Phase 2, and at its send time it goes to every confirmed subscriber in batches. A restart in the middle loses at most one email and never sends one twice. The switch is **Send approved issues**, off by default, and nothing goes out until the postal address from Phase 1 is set.

**From its Touches line:** repo communityfinder; hot files CMakeLists.txt (pin), create_app_tables.cpp (adds), make_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds); migration app; waits for CF RT3 2 This Week in Gay Seattle, drafted and edited, CF RT3 4 Email headers and safe retries in honuware hw.

**Defaults you may want to change before queuing:**
- Sending has its own switch, apart from drafting (setting: Send approved issues, default off).
- An admin approves (setting: Curators may approve an issue, default off).
- 400 emails a day fits under a personal Gmail account's limit of 500 (setting: Most emails in 24 hours, default 400).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
