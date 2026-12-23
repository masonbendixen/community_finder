---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT4 1 Page heads, sitemap, robots and structured data
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT4 — SEO & AI surface.md
phase: Phase 1
depends_on:
  - "[[CF RT4 4 The honuware half canonical links, noindex, structured data, crawler rules hw]]"
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF PL5 2 Up to date with honuware and the UI library]]"
hot_files:
  - CMakeLists.txt (pin)
  - build_and_test.sh
  - main.cpp
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - app.config.ts
append_only:
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF RT4 1 Page heads, sitemap, robots and structured data

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — Page heads, sitemap, robots and structured data](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT4%20%E2%80%94%20SEO%20%26%20AI%20surface) in Bucket RT4 — SEO & AI surface.

Every public page tells search engines, link previews and assistants what it is. `/sitemap.xml` lists the pages, and `/robots.txt` keeps crawlers out of private areas. An administrator sets the Google and Bing verification codes and chooses which AI crawlers may read the site, on a **Search and AI** card in Site settings.

**From its Touches line:** repo communityfinder; hot files CMakeLists.txt (pin), build_and_test.sh, main.cpp, web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), app.config.ts; migration none; waits for CF RT4 4 The honuware half canonical links, noindex, structured data, crawler rules hw, CF PL5 1 A slot can walk CommunityFinder, CF PL5 2 Up to date with honuware and the UI library.

**Defaults you may want to change before queuing:**
- Assistants that look things up are allowed (setting: Let AI assistants look things up here, default on).
- Crawlers that collect training text are blocked (setting: Let AI companies train on this site, default off).
- Search engines may list the site (setting: Let search engines list this site, default on).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
