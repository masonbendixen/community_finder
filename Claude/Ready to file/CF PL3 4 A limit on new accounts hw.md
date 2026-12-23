---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL3 4 A limit on new accounts hw
project: "[[CommunityFinder]]"
repo: "[[server_components]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL3 — Ops hardening.md
phase: Phase 4
depends_on: []
hot_files: []
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL3 4 A limit on new accounts hw

*Made 12/22/2026 from the CommunityFinder plan, wave 1 (start now). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 4 — A limit on new accounts](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL3%20%E2%80%94%20Ops%20hardening) in Bucket PL3 — Ops hardening.

honuware's `/api/register` has no limit, and each call sends an email to whatever address it's given. Someone could use it to flood a stranger's inbox and ruin the site's standing with its mail provider. It gets the same kind of limit that password resets already have. Every honuware app gets it at its next re-pin.

**From its Touches line:** repo server_components; hot files none; migration none; waits for nothing.

**Defaults you may want to change before queuing:**
- 30 new accounts per address in a window, so people signing up together at one bar aren't blocked (setting: `auth_register_max_requests_per_ip`, default 30).
- 5 per email address (setting: `auth_register_max_requests_per_email`, default 5).

### Mason's notes
*Anything to change before it's built. These decide.*
- 
