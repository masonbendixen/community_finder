---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF CM2 1 Service trades
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket CM2 — Crowd recommendations.md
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
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app public routes
  - app_permission_matrix_test.cpp
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF CM2 1 Service trades

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — Service trades](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20CM2%20%E2%80%94%20Crowd%20recommendations) in Bucket CM2 — Crowd recommendations.

A curator can say what kind of everyday service a listing is: a barber, a realtor, a photographer. Visitors see the trade on each card on `/guide/services` and can narrow the everyday services to one trade. Curators add, rename, reorder and retire trades in the admin portal. There is no setting: with nothing filed under a trade, the page looks as it does today.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- The trades are data curators edit, seeded with nine. (setting: Service trades in the admin portal, default the nine)

### Mason's notes
*Anything to change before it's built. These decide.*
- 
