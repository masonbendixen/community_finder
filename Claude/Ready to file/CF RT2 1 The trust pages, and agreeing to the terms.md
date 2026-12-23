---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT2 1 The trust pages, and agreeing to the terms
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT2 — Trust & legal pages.md
phase: Phase 1
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF PL5 2 Up to date with honuware and the UI library]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app public routes
  - app_secret_values.cpp
  - app.routes.ts
  - admin.routes.ts
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app public routes
  - app_secret_values.cpp
  - app.routes.ts
  - admin.routes.ts
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF RT2 1 The trust pages, and agreeing to the terms

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — The trust pages, and agreeing to the terms](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT2%20%E2%80%94%20Trust%20%26%20legal%20pages) in Bucket RT2 — Trust & legal pages.

An administrator reads, edits and publishes six pages: About, listing policy, privacy, terms, community guidelines and contact. Each published page is linked in the footer. With **Ask members to agree to the terms** on (it starts off), a member agrees to the current terms and confirms their age before they can submit, report while signed in, or claim. After a change that matters, they're asked again.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations, web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app public routes (adds), app_secret_values.cpp (adds), app.routes.ts (adds), admin.routes.ts (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder, CF PL5 2 Up to date with honuware and the UI library.

**Defaults you may want to change before queuing:**
- Agreeing is off until Mason turns it on (setting: Ask members to agree to the terms, default off).
- Accounts are for adults (setting: Minimum age for an account, default 18).
- A wording fix doesn't ask again; the administrator says when a change matters (setting: Ask everyone to agree again, on each version, default off).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
