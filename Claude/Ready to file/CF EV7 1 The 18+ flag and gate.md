---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF EV7 1 The 18+ flag and gate
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV7 — 18+ events.md
phase: Phase 1
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
hot_files:
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
append_only:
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
# CF EV7 1 The 18+ flag and gate

*Made 12/22/2026 from the CommunityFinder plan, wave 2 (foundations). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — The 18+ flag and gate](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV7%20%E2%80%94%2018%2B%20events) in Bucket EV7 — 18+ events.

A curator can mark an event, a series or a whole source as 18+. Until an admin turns on **List 18+ events** (Site settings, off by default), such events aren't public. Once it's on, they stay out of every list and feed, and someone with the link gets the 18+ gate first.

**From its Touches line:** repo communityfinder; hot files create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- 18+ events aren't public until an admin says so (setting: `adult_events_listed`, default off).
- An event at an 18+ venue starts as 18+ when it's imported or submitted, and a curator can clear it (setting: `event_sources.default_adult`, default off, for a whole source).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
