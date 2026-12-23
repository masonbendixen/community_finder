---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL5 2 Up to date with honuware and the UI library
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL5 — Pipeline readiness.md
phase: Phase 2
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
hot_files:
  - CMakeLists.txt (pin)
  - build_and_test.sh
  - app_permission_matrix_test.cpp
  - app public routes
  - app_secret_values.cpp
append_only:
  - app_permission_matrix_test.cpp
  - app public routes
  - app_secret_values.cpp
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL5 2 Up to date with honuware and the UI library

*Made 12/22/2026 from the CommunityFinder plan, wave 2 (foundations). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — Up to date with honuware and the UI library](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL5%20%E2%80%94%20Pipeline%20readiness) in Bucket PL5 — Pipeline readiness.

CommunityFinder builds on honuware's current `master` and `@honuware/ui` 0.8.0. Members see one change: the show-password buttons read properly to a screen reader. Payments and Google or Microsoft sign-in arrive switched off.

**From its Touches line:** repo communityfinder; hot files CMakeLists.txt (pin), build_and_test.sh, app_permission_matrix_test.cpp (adds), app public routes (adds), app_secret_values.cpp (adds); migration none; waits for CF PL5 1 A slot can walk CommunityFinder.

**Defaults you may want to change before queuing:**
- Payment and provider sign-in stay off (setting: honuware's own provider and payment keys, default empty).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
