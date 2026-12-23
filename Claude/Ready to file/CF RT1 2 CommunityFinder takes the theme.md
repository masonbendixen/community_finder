---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT1 2 CommunityFinder takes the theme
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT1 — Brand & design system.md
phase: Phase 2
depends_on:
  - "[[CF RT1 1 Theming in the UI library hwui]]"
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF PL5 2 Up to date with honuware and the UI library]]"
hot_files:
  - app.config.ts
  - admin.routes.ts
  - styles.scss
  - main.cpp
append_only:
  - admin.routes.ts
  - main.cpp
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF RT1 2 CommunityFinder takes the theme

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — CommunityFinder takes the theme](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT1%20%E2%80%94%20Brand%20%26%20design%20system) in Bucket RT1 — Brand & design system.

An administrator opens **Site look** or **Fonts** from the admin dashboard, changes a color, a font or the home page's words, and the site shows it at once. The look can be saved as a folder and loaded again. The site looks the same as before until someone changes a value. This phase needs `@honuware/ui` 0.9.0 on npm. A session can't put it there, so queue this only after the tag in [[#Your steps]].

**Before you tick this:** publish `@honuware/ui` 0.9.0 (RT1, *Your steps*, step 1). This phase can't install it until then.

**From its Touches line:** repo communityfinder; hot files app.config.ts, admin.routes.ts (adds), styles.scss, main.cpp (adds); migration none; waits for CF RT1 1 Theming in the UI library hwui, CF PL5 1 A slot can walk CommunityFinder, CF PL5 2 Up to date with honuware and the UI library.

**Defaults you may want to change before queuing:**
- None: its choices are engineering ones, listed under the phase's Decisions.

### Mason's notes
*Anything to change before it's built. These decide.*
- 
