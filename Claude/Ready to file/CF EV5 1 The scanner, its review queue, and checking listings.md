---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF EV5 1 The scanner, its review queue, and checking listings
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV5 — AI scanner & freshness verifier.md
phase: Phase 1
depends_on:
  - "[[CF EV6 1 Structured feed import]]"
  - "[[CF EV7 1 18+ events]]"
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
# CF EV5 1 The scanner, its review queue, and checking listings

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — The scanner, its review queue, and checking listings](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV5%20%E2%80%94%20AI%20scanner%20%26%20freshness%20verifier) in Bucket EV5 — AI scanner & freshness verifier.

The AI scanner with its own account, monthly spending cap and review queue, and then the checks that find listings gone stale. It ships switched off.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp, main.cpp (adds), admin.routes.ts (adds); migration app; waits for CF EV6 1 Structured feed import, CF EV7 1 18+ events.

**Defaults you may want to change before queuing:**
- The scanner is off until someone turns it on (setting: `scanner_enabled`, default off).
- It stops at a monthly limit (setting: `scanner_monthly_budget_usd`, default 5).
- Changes to listed events wait for a curator (setting: `scanner_hold_changes`, default on; Mason, OQ5).
- The due list and the reminder never depend on the scanner, because guide pages and venue profiles have no address to scan and people must re-check them (setting: `freshness_reminder_days`, default 7).
- A clean check needs a person's click to count as verified (setting: `clean_check_verifies`, default `one_click`; Mason, OQ6).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
