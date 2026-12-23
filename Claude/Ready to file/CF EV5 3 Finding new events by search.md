---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF EV5 3 Finding new events by search
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV5 — AI scanner & freshness verifier.md
phase: Phase 3
depends_on:
  - "[[CF EV5 1 The scanner, its account and its review queue]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - main.cpp
  - admin.routes.ts
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - main.cpp
  - admin.routes.ts
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF EV5 3 Finding new events by search

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 3 — Finding new events by search](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV5%20%E2%80%94%20AI%20scanner%20%26%20freshness%20verifier) in Bucket EV5 — AI scanner & freshness verifier.

The scanner searches the web for events nobody has told us about, a few searches a day from a list of terms admins control. A cheap yes/no throws out most results, and the pages that pass are read like any other page, into the review queue. A page that's a whole calendar becomes a suggested source. It's off until **Look for new events by search** is turned on.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), main.cpp (adds), admin.routes.ts (adds); migration app; waits for CF EV5 1 The scanner, its account and its review queue.

**Defaults you may want to change before queuing:**
- Search is off until someone turns it on (setting: `search_enabled`, default off; this answers OQ11).
- Brave is the search service, behind an interface, within its free allowance as listed on 12/4 (setting: `search_monthly_searches`, default 1000).
- Suggested terms wait for a person (setting: `search_auto_add_terms`, default off).
- New terms get a fifth of the searches (setting: `search_new_term_share_percent`, default 20).
- Haiku does the first yes/no as well. No second model company (setting: `scanner_model`, default `claude-haiku-5-5`).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
