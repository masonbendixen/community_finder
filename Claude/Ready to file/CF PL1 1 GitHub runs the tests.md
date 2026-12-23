---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL1 1 GitHub runs the tests
project: "[[CommunityFinder]]"
repo: "[[communityfinder]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL1 — CI + branch protection.md
phase: Phase 1
depends_on: []
hot_files:
  - build_and_test.sh
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL1 1 GitHub runs the tests

*Made 12/22/2026 from the CommunityFinder plan, wave 1 (start now). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 1 — GitHub runs the tests](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL1%20%E2%80%94%20CI%20%2B%20branch%20protection) in Bucket PL1 — CI + branch protection.

GitHub Actions builds and tests the server and the UI on every pull request, every night, on tags and by hand. A push to `master` starts only a quick job that says so, as in honuware since 12/21: each push there is a merge that already passed the same tests on this machine.

**From its Touches line:** repo communityfinder; hot files build_and_test.sh; migration none; waits for nothing.

**Defaults you may want to change before queuing:**
- The full run is nightly and on pull requests, not on every push (setting: the workflow's `on:` block).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
