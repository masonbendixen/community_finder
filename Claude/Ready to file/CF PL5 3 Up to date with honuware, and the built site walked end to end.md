---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL5 3 Up to date with honuware, and the built site walked end to end
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL5 — Pipeline readiness.md
phase: Phase 3
depends_on:
  - "[[CF PL5 1 A slot can walk CommunityFinder]]"
  - "[[CF PL5 2 Everything CommunityFinder needs from honuware hw]]"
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
# CF PL5 3 Up to date with honuware, and the built site walked end to end

*Made 12/22/2026 from the CommunityFinder plan, wave 2 (foundations). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 3 — Up to date with honuware, and the built site walked end to end](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL5%20%E2%80%94%20Pipeline%20readiness) in Bucket PL5 — Pipeline readiness.

CommunityFinder takes the current honuware and `@honuware/ui`, and then everything built so far is walked once in one recorded run, which closes the hand checks still open in the built buckets.

**From its Touches line:** repo communityfinder; hot files CMakeLists.txt (pin), build_and_test.sh, app_permission_matrix_test.cpp (adds), app public routes (adds), app_secret_values.cpp (adds); migration none; waits for CF PL5 1 A slot can walk CommunityFinder, CF PL5 2 Everything CommunityFinder needs from honuware hw.

**Defaults you may want to change before queuing:**
- Payment and provider sign-in stay off (setting: honuware's own provider and payment keys, default empty).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
