---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF CM4 3 Moderation and safety
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket CM4 — Crews & looking-for-group.md
phase: Phase 3
depends_on:
  - "[[CF CM4 2 The room]]"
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
# CF CM4 3 Moderation and safety

*Made 12/22/2026 from the CommunityFinder plan, wave 6 (crews). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 3 — Moderation and safety](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20CM4%20%E2%80%94%20Crews%20%26%20looking-for-group) in Bucket CM4 — Crews & looking-for-group.

A member can report a post, a comment or a whole crew. Stewards handle their own room, administrators back them up from the Feedback page, and an administrator can ban someone from every crew. Removed words are hidden, kept 30 days, then erased. It's all still behind **Crews**, which is off.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds); migration app; waits for CF CM4 2 The room, CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- Removed words are erased after a while. (setting: Days a removed post or comment is kept, default 30)
- A ban covers crews only and doesn't stop sign-in (OQ10). (setting: per ban, an end date or none)

### Mason's notes
*Anything to change before it's built. These decide.*
- 
