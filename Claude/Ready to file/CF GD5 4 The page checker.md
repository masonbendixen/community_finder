---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF GD5 4 The page checker
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket GD5 — Nightlife & scenes content.md
phase: Phase 4
depends_on:
  - "[[CF GD4 2 The registry and content loader]]"
hot_files: []
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF GD5 4 The page checker

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 4 — The page checker](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20GD5%20%E2%80%94%20Nightlife%20%26%20scenes%20content) in Bucket GD5 — Nightlife & scenes content.

`check_registry` (from `GD4 2`) already refuses a page with bad front matter, a missing source or a dead link. This phase makes it also check what a page must contain and that its facts are backed by an excerpt, so a content phase can be tested by a program. **It runs before Phases 1 to 3**, and before any phase of GD6, GD7, GD9 or GD10. Pages with no rules row still load and pass; the checker lists them.

**From its Touches line:** repo communityfinder; hot files none; migration none; waits for CF GD4 2 The registry and content loader.

**Defaults you may want to change before queuing:**
- None: its choices are engineering ones, listed under the phase's Decisions.

### Mason's notes
*Anything to change before it's built. These decide.*
- 
