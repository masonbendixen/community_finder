---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF CM2 2 Recommending
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket CM2 — Crowd recommendations.md
phase: Phase 2
depends_on:
  - "[[CF CM2 1 Service trades]]"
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
# CF CM2 2 Recommending

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — Recommending](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20CM2%20%E2%80%94%20Crowd%20recommendations) in Bucket CM2 — Crowd recommendations.

A signed-in member can press **Recommend** on an everyday service or a group, and take it back. Once enough members have, the card says "Recommended by 7 members". Nobody's name is ever shown. It all waits behind **Members can recommend listings** on Site settings, which is **off**: off, there's no button and no count, and nothing can be stored. Health services, recovery groups, community-support groups and 18+ groups never take a recommendation, whatever the settings say.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds); migration app; waits for CF CM2 1 Service trades, CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- Recommending ships off. (setting: Members can recommend listings, default off)
- The account age, count floor and daily limit. (setting: the Recommendations card, defaults 14 days, 3 and 20)

### Mason's notes
*Anything to change before it's built. These decide.*
- 
