---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF EV5 2 Checking listings
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket EV5 — AI scanner & freshness verifier.md
phase: Phase 2
depends_on:
  - "[[CF EV5 1 The scanner, its account and its review queue]]"
  - "[[CF EV6 3 Feeds read from event pages]]"
hot_files:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
  - main.cpp
append_only:
  - make_app_tables.cpp
  - create_app_tables.cpp
  - app migrations
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - communityfinder_job_catalog.cpp
  - main.cpp
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF EV5 2 Checking listings

*Made 12/22/2026 from the CommunityFinder plan, wave 5 (growth). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — Checking listings](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20EV5%20%E2%80%94%20AI%20scanner%20%26%20freshness%20verifier) in Bucket EV5 — AI scanner & freshness verifier.

The Freshness page lists everything that's due for a re-check: venues, venue profiles, organizations, places, services, guide pages and series. **That list and its weekly reminder work with the scanner off.** With the scanner on, it also opens each listing's website, says what looks closed, moved or different, and lets a curator confirm all the clean ones in one click. It watches four local news feeds for closings.

**From its Touches line:** repo communityfinder; hot files make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds), main.cpp (adds); migration app; waits for CF EV5 1 The scanner, its account and its review queue, CF EV6 3 Feeds read from event pages.

**Defaults you may want to change before queuing:**
- The due list and the reminder never depend on the scanner, because guide pages and venue profiles have no address to scan and people must re-check them (setting: `freshness_reminder_days`, default 7).
- A clean check needs a person's click to count as verified (setting: `clean_check_verifies`, default `one_click`; Mason, OQ6).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
