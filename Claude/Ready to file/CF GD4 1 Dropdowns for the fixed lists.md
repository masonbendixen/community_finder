---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF GD4 1 Dropdowns for the fixed lists
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket GD4 — Seed registries load.md
phase: Phase 1
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
hot_files:
  - create_app_tables.cpp
  - app migrations
append_only:
  - create_app_tables.cpp
  - app migrations
needs_migration: true
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF GD4 1 Dropdowns for the fixed lists

*Made 12/22/2026 from the CommunityFinder plan, wave 2 (foundations). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — Dropdowns for the fixed lists](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20GD4%20%E2%80%94%20Seed%20registries%20load) in Bucket GD4 — Seed registries load.

A developer editing a row in Manage Data picks a status, kind or cadence from a dropdown instead of typing it. The curator editors at `/admin/edit/…` already do this (AD1, `curation-kinds.ts`), so they don't change. The dropdowns are built from the database's own checks, so they can't offer a value it refuses, and a table added later gets its dropdowns without anyone listing them. There is no setting.

**From its Touches line:** repo communityfinder; hot files create_app_tables.cpp (adds), app migrations (adds); migration app; waits for CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- None: its choices are engineering ones, listed under the phase's Decisions.

### Mason's notes
*Anything to change before it's built. These decide.*
- 
