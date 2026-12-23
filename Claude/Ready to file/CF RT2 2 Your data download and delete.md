---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF RT2 2 Your data download and delete
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket RT2 — Trust & legal pages.md
phase: Phase 2
depends_on:
  - "[[CF RT2 1 The trust pages, and agreeing to the terms]]"
hot_files:
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - app.routes.ts
append_only:
  - web_app.cpp
  - app_permission_matrix_test.cpp
  - app_secret_values.cpp
  - app.routes.ts
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF RT2 2 Your data download and delete

*Made 12/22/2026 from the CommunityFinder plan, wave 3 (what a launch needs, in code). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — Your data: download and delete](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20RT2%20%E2%80%94%20Trust%20%26%20legal%20pages) in Bucket RT2 — Trust & legal pages.

A member opens **Your data** from **My account**, downloads everything the site holds about them, or deletes their account. Deleting asks for the password, happens at once, and can't be undone. An administrator deleting someone in Manage Users now follows the same rules. **Members can delete their own account** starts on.

**From its Touches line:** repo communityfinder; hot files web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), app.routes.ts (adds); migration none; waits for CF RT2 1 The trust pages, and agreeing to the terms.

**Defaults you may want to change before queuing:**
- Members can delete their own account (setting: Members can delete their own account, default on).
- Reports outlive the account without the person's name, until `feedback_keep_days` removes them (setting: the existing feedback keep days, default 365).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
