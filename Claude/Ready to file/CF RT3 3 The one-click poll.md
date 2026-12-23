---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT3 3 The one-click poll
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT3 — Newsletter.md
phase: Phase 3
depends_on:
  - "[[CF RT3 6 Approving an issue and sending it]]"
hot_files:
  - create_app_tables.cpp
  - make_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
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
  - app.routes.ts
  - admin.routes.ts
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF RT3 3 The one-click poll

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 3 — The one-click poll](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT3%20%E2%80%94%20Newsletter) in Bucket RT3 — Newsletter.

Once a quarter, the newsletter asks one question: did you join something because of the site? A reader answers with one click, and nobody can tell who said what. Admins see the counts for each quarter beside the Mission targets. The switch is **Ask the quarterly question**, off by default.

**From its Touches line:** repo communityfinder; hot files create_app_tables.cpp (adds), make_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), app.routes.ts (adds), admin.routes.ts (adds); migration app; waits for CF RT3 6 Approving an issue and sending it.

**Defaults you may want to change before queuing:**
- The question is asked in the first issue of a quarter (setting: Ask the quarterly question, default off).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
