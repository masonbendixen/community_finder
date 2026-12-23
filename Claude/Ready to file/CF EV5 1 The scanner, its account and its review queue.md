---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF EV5 1 The scanner, its account and its review queue
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV5 — AI scanner & freshness verifier.md
phase: Phase 1
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF EV6 2 The nightly job, settings and run history]]"
  - "[[CF EV7 1 The 18+ flag and gate]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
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
# CF EV5 1 The scanner, its account and its review queue

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — The scanner, its account and its review queue](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV5%20%E2%80%94%20AI%20scanner%20%26%20freshness%20verifier) in Bucket EV5 — AI scanner & freshness verifier.

A separate program reads the event pages that have no feed, has a small Claude model pull out the events, and sends them to the review queue with the words it read. Changes to an event that's already public wait on a new Freshness page instead of being written. It's off until **Read pages with AI** is turned on in Event settings, and it stops at a monthly spending cap, $5 by default.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp, main.cpp (adds), admin.routes.ts (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder, CF EV6 2 The nightly job, settings and run history, CF EV7 1 The 18+ flag and gate.

**Defaults you may want to change before queuing:**
- The scanner is off until someone turns it on (setting: `scanner_enabled`, default off).
- It stops at a monthly limit (setting: `scanner_monthly_budget_usd`, default 5).
- Changes to listed events wait for a curator (setting: `scanner_hold_changes`, default on; Mason, OQ5).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
