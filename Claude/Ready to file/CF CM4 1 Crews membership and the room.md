---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF CM4 1 Crews membership and the room
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket CM4 — Crews & looking-for-group.md
phase: Phase 1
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
  - app.routes.ts
  - admin.routes.ts
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - app.routes.ts
  - admin.routes.ts
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF CM4 1 Crews membership and the room

*Made 12/22/2026 from the CommunityFinder plan, wave 6 (crews). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — Crews: membership and the room](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20CM4%20%E2%80%94%20Crews%20%26%20looking-for-group) in Bucket CM4 — Crews & looking-for-group.

Making and joining a crew, and the page where its members post. **Crews** stays off.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), app.routes.ts (adds), admin.routes.ts (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- One setting with three positions, so bulletins can open first. (setting: Crews, default Off)
- A crew's kind is picked per crew: discussion, announcements or bulletin (OQ15's recommendation). (setting: kind on each crew, default Discussion)
- The listing minimum and daily limits. (setting: the Settings tab, defaults 5 members, 5 joins and 1 crew request)
- Invite links last 14 days and 25 uses. (setting: per invite)
- Posts of someone who left stay, unnamed, unless they choose to delete them. (setting: the leave dialog, default keep)
- Lengths and hourly limits. (setting: `/admin/crews`, defaults 4,000, 1,000 and 120 characters; 10 posts and 30 comments)
- The reactions offered. (setting: the Reactions tab, default the seven)

### Mason's notes
*Anything to change before it's built. These decide.*
- 
