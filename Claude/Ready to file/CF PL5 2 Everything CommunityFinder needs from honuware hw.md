---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL5 2 Everything CommunityFinder needs from honuware hw
project: "[[CommunityFinder]]"
repo: "[[server_components]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL5 — Pipeline readiness.md
phase: Phase 2
depends_on: []
hot_files: []
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL5 2 Everything CommunityFinder needs from honuware hw

*Made 12/22/2026 from the CommunityFinder plan, wave 1 (start now). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 2 — Everything CommunityFinder needs from honuware](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL5%20%E2%80%94%20Pipeline%20readiness) in Bucket PL5 — Pipeline readiness.

Five small library changes, built and merged once so CommunityFinder re-pins once: the server half of page heads and crawler rules, email headers and safe retries, a content policy that lets uploads and videos work in production, a limit on new accounts, and a person's own photo in the header.

**From its Touches line:** repo server_components; hot files none; migration none; waits for nothing.

**Defaults you may want to change before queuing:**
- 30 new accounts per address in a window, so people signing up together at one bar aren't blocked (setting: `auth_register_max_requests_per_ip`, default 30).
- 5 per email address (setting: `auth_register_max_requests_per_email`, default 5).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
