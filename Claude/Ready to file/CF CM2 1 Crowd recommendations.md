---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF CM2 1 Crowd recommendations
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
# CF CM2 1 Crowd recommendations

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — Crowd recommendations](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20CM2%20%E2%80%94%20Crowd%20recommendations) in Bucket CM2 — Crowd recommendations.

Service trades, recommending a listing, and tips with suggestions of new businesses. Recommending ships switched off.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- The trades are data curators edit, seeded with nine. (setting: Service trades in the admin portal, default the nine)
- Recommending ships off. (setting: Members can recommend listings, default off)
- The account age, count floor and daily limit. (setting: the Recommendations card, defaults 14 days, 3 and 20)
- The tip length and tips per card. (setting: Recommendations card, defaults 280 characters and 3)
- Tips are hidden while the count is under the floor. (setting: Count shown from, default 3)
- Suggesting a business follows the recommending switch and its age and daily limits. (setting: Members can recommend listings, default off)
- Decided suggestions go when old reports do. (setting: the feedback keeping period, default 365 days)

### Mason's notes
*Anything to change before it's built. These decide.*
- 
