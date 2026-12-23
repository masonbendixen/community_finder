---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF GD4 2 The registry and content loader
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket GD4 — Seed registries load.md
phase: Phase 2
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF GD4 1 Dropdowns for the fixed lists]]"
hot_files:
  - main.cpp
  - create_app_tables.cpp
append_only:
  - main.cpp
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF GD4 2 The registry and content loader

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — The registry and content loader](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20GD4%20%E2%80%94%20Seed%20registries%20load) in Bucket GD4 — Seed registries load.

One command fills a database from files in the repo: listings, event sources, series and links as JSON, and guide pages as Markdown drafts. Another checks the files without a database. A row that's already there is never overwritten. Everything GD4 to GD10 write goes through this, so the file format below is a contract: later phases may add keys, never change one. There is no setting; nothing runs unless someone runs the command.

**From its Touches line:** repo communityfinder; hot files main.cpp (adds), create_app_tables.cpp; migration none; waits for CF PL5 1 A slot can walk CommunityFinder, CF GD4 1 Dropdowns for the fixed lists.

**Defaults you may want to change before queuing:**
- None: its choices are engineering ones, listed under the phase's Decisions.

### Mason's notes
*Anything to change before it's built. These decide.*
- 
