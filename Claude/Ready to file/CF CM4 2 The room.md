---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF CM4 2 The room
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket CM4 — Crews & looking-for-group.md
phase: Phase 2
depends_on:
  - "[[CF CM4 1 Crews and membership]]"
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF CM4 2 The room

*Made 12/22/2026 from the CommunityFinder plan, wave 6 (crews). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — The room](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20CM4%20%E2%80%94%20Crews%20%26%20looking-for-group) in Bucket CM4 — Crews & looking-for-group.

Members can post in their crew, comment, react, and look for people to join an activity. Who may post and comment follows the crew's kind. Posts show newest first and nothing else orders them. It's all still behind **Crews**, which is off.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds); migration app; waits for CF CM4 1 Crews and membership, CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- Posts of someone who left stay, unnamed, unless they choose to delete them. (setting: the leave dialog, default keep)
- Lengths and hourly limits. (setting: `/admin/crews`, defaults 4,000, 1,000 and 120 characters; 10 posts and 30 comments)
- The reactions offered. (setting: the Reactions tab, default the seven)

### Mason's notes
*Anything to change before it's built. These decide.*
- 
