---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT4 2 A smaller first download
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT4 — SEO & AI surface.md
phase: Phase 2
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF PL5 2 Up to date with honuware and the UI library]]"
hot_files:
  - app.routes.ts
  - app.config.ts
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF RT4 2 A smaller first download

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — A smaller first download](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT4%20%E2%80%94%20SEO%20%26%20AI%20surface) in Bucket RT4 — SEO & AI surface.

The site opens faster, most of all on a phone. The first download was 922,947 bytes before compression in the production build of 12/7, against a 500 kB warning that has been ignored since October. This phase gets it to 800 kB or less and makes going over that a failed build. Nothing a person can do changes.

**From its Touches line:** repo communityfinder; hot files app.routes.ts, app.config.ts; migration none; waits for CF PL5 1 A slot can walk CommunityFinder, CF PL5 2 Up to date with honuware and the UI library.

**Defaults you may want to change before queuing:**
- None: its choices are engineering ones, listed under the phase's Decisions.

### Mason's notes
*Anything to change before it's built. These decide.*
- 
