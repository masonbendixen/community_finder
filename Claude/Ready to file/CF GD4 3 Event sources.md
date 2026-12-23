---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF GD4 3 Event sources
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket GD4 — Seed registries load.md
phase: Phase 3
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF GD4 2 The registry and content loader]]"
  - "[[CF GD4 4 Venues and profiles]]"
hot_files: []
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF GD4 3 Event sources

*Made 12/22/2026 from the CommunityFinder plan, wave 4 (what a launch needs, in content). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 3 — Event sources](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20GD4%20%E2%80%94%20Seed%20registries%20load) in Bucket GD4 — Seed registries load.

The registry of where events come from: about 75 sources, each with its address, kind and how it may be read. A curator sees them at `/admin/edit/event-sources`; EV5 and EV6 read them. It comes after the venues because a venue's own calendar names its venue. The recurring series are a phase of their own, 7, except three support-group series that GD9's lanes need early. Loading a source fetches nothing: EV6 and EV5 have their own switches.

**From its Touches line:** repo communityfinder; hot files none; migration none; waits for CF PL5 1 A slot can walk CommunityFinder, CF GD4 2 The registry and content loader, CF GD4 4 Venues and profiles.

**Defaults you may want to change before queuing:**
- A source whose terms forbid automated reading is entered but switched off (setting: **The scanner reads it** on each source, default off for these rows).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
