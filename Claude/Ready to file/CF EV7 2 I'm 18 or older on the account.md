---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: "CF EV7 2 I'm 18 or older on the account"
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV7 — 18+ events.md
phase: Phase 2
depends_on:
  - "[[CF EV7 1 The 18+ flag and gate]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app.routes.ts
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF EV7 2 I'm 18 or older on the account

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — "I'm 18 or older" on the account](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV7%20%E2%80%94%2018%2B%20events) in Bucket EV7 — 18+ events.

A signed-in member can turn on "I'm 18 or older and want to see 18+ events" in My Account. From then on, 18+ events are in their calendar and lists with a badge, and open without the gate. Turning it off hides them again and deletes the record. It's offered only while **List 18+ events** is on.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app.routes.ts; migration app; waits for CF EV7 1 The 18+ flag and gate.

**Defaults you may want to change before queuing:**
- It's offered only while 18+ events are listed (setting: `adult_events_listed`, default off).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
