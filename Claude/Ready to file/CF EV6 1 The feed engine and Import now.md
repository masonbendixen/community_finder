---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF EV6 1 The feed engine and Import now
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV6 — Structured feed import.md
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
  - main.cpp
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - main.cpp
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF EV6 1 The feed engine and Import now

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — The feed engine and Import now](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV6%20%E2%80%94%20Structured%20feed%20import) in Bucket EV6 — Structured feed import.

A curator opens an event source, says it's a calendar feed or a Squarespace events list, and presses **Import now**. Its events for the next 90 days land in the review queue with the right venue, series and tags. The page shows what each run did. Nothing imports on its own until Phase 2. Only a source with **How to read its feed** set can be imported.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), main.cpp (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder, CF PL5 2 Up to date with honuware and the UI library.

**Defaults you may want to change before queuing:**
- Stand-in feeds are answered inside the program for `.stand-in.test` addresses, and only off production. The private-address guard is never loosened, even for a test (setting: production_mode_on, an existing setting).
- "Trust this source" is off for every source (setting: `event_sources.auto_approve`, default off; EV6 OQ3).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
