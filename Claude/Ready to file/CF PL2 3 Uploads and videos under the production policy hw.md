---
fileClass: Filed issue
kind: Feature
ready: false
priority:
size: full
name: CF PL2 3 Uploads and videos under the production policy hw
project: "[[CommunityFinder]]"
repo: "[[server_components]]"
doc: C:\Users\mason\Documents\Obsidian\CommunityFinder\Claude\Bucket PL2 — Deployment.md
phase: Phase 3
depends_on: []
hot_files: []
append_only: []
needs_migration: false
filed_from:
filed_on: 12/22/2026
problem:
work_item:
---
# CF PL2 3 Uploads and videos under the production policy hw

*Made 12/22/2026 from the CommunityFinder plan, wave 1 (start now). Not queued: it does nothing until it is in Agent Work's Filed folder and `ready` is ticked.*

**The plan:** [Phase 3 — Uploads and videos under the production policy](obsidian://open?vault=CommunityFinder&file=Claude%2FBucket%20PL2%20%E2%80%94%20Deployment) in Bucket PL2 — Deployment.

In production mode honuware sends a content-security-policy that blocks two things CommunityFinder has. It blocks every JPEG or PNG upload: `@honuware/ui`'s `prepare-image-for-upload.ts` loads the chosen file through a `blob:` address, and `img-src` allows only `'self' data:`. It also blocks the video players, since an app can only add sources by claiming to be a payment processor. This phase fixes both in the library. Knotty Yoga gets the upload fix too.

**From its Touches line:** repo server_components; hot files none; migration none; waits for nothing.

**Defaults you may want to change before queuing:**
- None: its choices are engineering ones, listed under the phase's Decisions.

### Mason's notes
*Anything to change before it's built. These decide.*
- 
