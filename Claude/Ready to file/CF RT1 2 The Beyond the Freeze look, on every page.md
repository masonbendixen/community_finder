---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT1 2 The Beyond the Freeze look, on every page
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT1 — Brand & design system.md
phase: Phase 2
depends_on:
  - "[[CF PL5 3 Up to date with honuware, and the built site walked end to end]]"
  - "[[CF RT1 1 Theming in the UI library hwui]]"
hot_files:
  - app.config.ts
  - admin.routes.ts
  - styles.scss
  - main.cpp
  - app_secret_values.cpp
append_only:
  - admin.routes.ts
  - main.cpp
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF RT1 2 The Beyond the Freeze look, on every page

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — The Beyond the Freeze look, on every page](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT1%20%E2%80%94%20Brand%20%26%20design%20system) in Bucket RT1 — Brand & design system.

CommunityFinder takes the library's theming, gets its own look and home page, and then every other page is brought into line with it.

**Before you tick this:** publish `@honuware/ui` 0.9.0 (RT1, *Your steps*, step 1). This phase can't install it until then.

**From its Touches line:** repo communityfinder; hot files app.config.ts, admin.routes.ts (adds), styles.scss, main.cpp (adds), app_secret_values.cpp; migration none; waits for CF PL5 3 Up to date with honuware, and the built site walked end to end, CF RT1 1 Theming in the UI library hwui.

**Defaults you may want to change before queuing:**
- Keep the plum, coral and cream direction and finish it, rather than start over (setting: Site look, default the tables above).
- Fraunces and Inter, because both are open-licensed and already in use (setting: Fonts, default these two).
- The name on the site is "Beyond the Freeze" (setting: the site's display name, default "Beyond the Freeze").
- The footer credit is on from the start, as GD1 §8 requires (setting: the footer tagline, default the line above).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
