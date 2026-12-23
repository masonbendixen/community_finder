---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF CM4 2 Crews moderation, safety, notifications and the digest
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket CM4 — Crews & looking-for-group.md
phase: Phase 2
depends_on:
  - "[[CF CM4 1 Crews membership and the room]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF CM4 2 Crews moderation, safety, notifications and the digest

*Made 12/22/2026 from the CommunityFinder plan, wave 6 (crews). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — Crews: moderation, safety, notifications and the digest](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20CM4%20%E2%80%94%20Crews%20%26%20looking-for-group) in Bucket CM4 — Crews & looking-for-group.

What has to exist before Crews is turned on: reporting, moderation and safety tools, and then the emails. **Crews** stays off.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds); migration app; waits for CF CM4 1 Crews membership and the room.

**Defaults you may want to change before queuing:**
- Removed words are erased after a while. (setting: Days a removed post or comment is kept, default 30)
- A ban covers crews only and doesn't stop sign-in (OQ10). (setting: per ban, an end date or none)
- Digest times. (setting: Member digest, default 8 a.m. and Thursday)
- Each member's pace and what an email shows, per crew. (setting: Email me, default Weekly; Show, default the first 200 characters)

### Mason's notes
*Anything to change before it's built. These decide.*
- 
