---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF CM2 3 Tips and suggesting a business
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket CM2 — Crowd recommendations.md
phase: Phase 3
depends_on:
  - "[[CF CM2 2 Recommending]]"
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF CM2 3 Tips and suggesting a business

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 3 — Tips and suggesting a business](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20CM2%20%E2%80%94%20Crowd%20recommendations) in Bucket CM2 — Crowd recommendations.

A member can add a short tip to their recommendation ("Ask for Marco"). A guide curator checks it before anyone sees it, and it shows unsigned. A member can also suggest a business the guide doesn't list, and a curator adds it or declines. Both follow **Members can recommend listings** from Phase 2, which is off, and nothing here is ever kept about a health service.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds); migration app; waits for CF CM2 2 Recommending, CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- The tip length and tips per card. (setting: Recommendations card, defaults 280 characters and 3)
- Tips are hidden while the count is under the floor. (setting: Count shown from, default 3)
- Suggesting a business follows the recommending switch and its age and daily limits. (setting: Members can recommend listings, default off)
- Decided suggestions go when old reports do. (setting: the feedback keeping period, default 365 days)

### Mason's notes
*Anything to change before it's built. These decide.*
- 
