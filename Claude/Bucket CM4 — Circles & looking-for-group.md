---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/4/2026
Version: 0.1
tags:
---

# Bucket CM4 — Circles & looking-for-group

**Track:** CM — Community · **Size:** L · **Stream:** D (owner: Mason / John-Michael with delegation, per the outline)
**Needs:**
- **The go/no-go in §1 first.** Nothing in §2–§9 starts until every §1 box is ticked. This is milestone M5's "CM4 Circles go/no-go (counsel + traction)".
- **CM1's report/moderation queue**, live and in use. Circle reports flow into it (pin-down 10). The outline says CM4 "needs CM1 maturity".
- **RT2's terms of service and privacy policy**, live. CM4 amends both (§1.2).
- **PL2's mail setup** (SES with SPF and DKIM on the real domain). On 11/20 a dev removal request from Gmail's SMTP went to spam. Join requests that land in spam would stall every circle.
- Accounts, roles and permissions (done, honuware). GD2's organizations and EV1's series and venues (done), which circles attach to.

**Feeds:**
- **GD8:** "pick your onramp" gets its natural ending, "join the circle" (GD8 §Context).
- **GD9:** "newly single" and "out later in life" are circle candidates (GD9 OQ5).
- **M5:** this doc is the go/no-go's checklist.

# Context

Implements the outline's bucket CM4: "The Q7 model as drafted: bounded member-visible rooms, stewards, no global feed, admin-approved creation, never-empty rule, LFG posts inside circles. Counsel gate + traction gate first." The model itself is the brainstorm's **"Circles, not forums"** section, written for Mason's Q7 answer:

> *"I want to get away from people arguing and disparaging each other publicly. I have no interest in being a bluesky or Facebook. I'm wondering if there is a way though to let people publish things and have a model where people who are part of certain groups / communities can see and possibly comment on those posts."*

**The idea in one line:** a front porch, not a town square. Public acrimony runs on three mechanics: a global feed (an audience to perform for), strangers (no cost to cruelty), and engagement scoring (conflict as the growth loop). Circles remove all three:
- **A circle is a named room attached to a real-world thing:** a league's players, a recurring night's regulars, a "New in Town — Fall 2026" cohort, the board-gayme crowd.
- **It never starts empty.** It launches with its existing group and a recruited **steward** (one or two members with moderation powers).
- **No global timeline anywhere.** A member's home is just "your circles".
- **Posts and comments are chronological.** No reshares, quote-posts, follower counts, ranking or trending.
- **Looking-for-group posts live inside circles**, never on a public classifieds board (Pillar 5, item 7).

**Why it's gated.** Circles are user-generated content (UGC), and the brainstorm keeps them in Phase H for three reasons:
- **Platform liability.** Hosting other people's words is where §230 applies, and two §230-sunset bills were live in Congress (12/2025–2026). FOSTA/SESTA is why Craigslist personals died. Personals stay a default **no** (Pillar 5, item 8).
- **Privacy.** Washington's My Health My Data Act (MHMDA) covers sexual-health and sexual-orientation-adjacent data, with a private right of action. Membership in a sober or HIV-support circle is exactly that kind of data.
- **Labor.** Moderation is real hours. The labor model is a rotating editor now and a paid curator at a revenue trigger (brainstorm Q6), and Circles add to that load.

Brainstorm Q9's rec is a second counsel review before any UGC feature. It still awaits Mason's "agreed" there. §1.2 assumes it.

**Still-open Q7 sub-questions** (name, default visibility, public-read circles, reactions) are carried into this doc's Open Questions 1–4, not re-decided here.

# Scope

**In:**
- the go/no-go (§1);
- seven tables (§2) and their helpers (§3);
- the visibility, membership, posting, invite, agreement, ban and notification logic, and a shared rate limiter (§4);
- the `/api/circles/*` endpoints and the admin endpoints (§5);
- the client: the directory, "your circles", the room, the join flow, steward tools, the admin page and the offline demo (§6);
- test_helper commands (§7);
- seeding 3–5 real circles, the code of conduct and the steward guide (§8);
- gates (§9).

**Out:**
- **the report button and moderation queue itself.** That's CM1. CM4 only registers its content with it (pin-down 10);
- **personals, dating and hookup posts**, at any point in this bucket (the FOSTA bright line, pin-down 14);
- **a site-wide looking-for-group board.** LFG is a post kind inside a circle;
- **images, video and embeds in posts** (OQ12);
- **reactions** at v1 (OQ4);
- **direct messages** between members. A DM system is a stranger-contact channel, which the model removes on purpose;
- **public profiles.** There are none, so membership is never shown outside the room;
- **open circle creation.** Every circle is admin-approved;
- **account deletion and data export**, beyond what CM4's own tables need. Those are honuware account features; a request is handled by an admin until they exist (§1.2 asks counsel whether that's enough);
- **push notifications and per-post email** (OQ11).

# Design pin-downs

1. **No global feed, anywhere.** There is no endpoint that lists posts across circles. There is no search over posts. There are no counts of followers, likes or views. A room lists its posts newest first, and nothing else orders them.
2. **Never empty, enforced on the server:**
	- A circle starts as a **request** from a signed-in person, who becomes its first steward.
	- It must be **attached to a real-world thing:** an organization, a series or a venue (optional FKs), or an anchor note for things with no row, such as a cohort.
	- An admin approves it. Approval needs at least one active steward who has accepted the current code of conduct.
	- It then stays **out of the directory** until it has a minimum number of active members (OQ6; rec 5). Until then the steward brings in the existing group with an invite link.
	- **A circle always has a steward.** The last steward can't leave or be demoted. They hand over first, or an admin steps in.
3. **Visibility, join policy and posting policy are per circle,** each a CHECK-constrained column:
	- `visibility`: `members_only` (default, OQ2) · `public_read` · `unlisted`;
	- `join_policy`: `open` · `approval` · `invite`;
	- `posting_policy`: `members` · `stewards_only`.

	An **announcement circle** is `public_read` plus `stewards_only` (a league posting season info). A `public_read` page carries `noindex`. Comments are shown to members only. **Adult-topic circles may not be `public_read`.**
4. **Every read is checked on the server,** in business_logic, never in the client. A non-member asking for a `members_only` or `unlisted` circle, or anything inside it, gets **404, not 403**, so a circle's existence doesn't leak.
5. **Privacy by construction:**
	- **Emails are never shown to anyone,** stewards included. Stewards manage members by display name.
	- **The member list is visible only to that circle's members** and to site admins with `manage_circles`. It's never public. Nothing outside the room says who belongs to it.
	- **The directory shows no member counts.** A "3 members" label on a sober circle can identify people, and counts are a vanity metric the model avoids.
	- **Display names** are first name plus last initial (OQ7).
	- **Emails name the circle in the body only.** Subjects are generic ("Your request on Beyond the Freeze"), so a lock-screen preview never says "HIV+ support circle".
	- **No analytics on circle activity** beyond aggregate server-side counts (posts per week, active circles). Nothing per person.
6. **Adults only.** Before a first join or circle request, a person accepts the **code of conduct** and **attests they're 18 or older**. One acceptance per person per code-of-conduct version, stored with the time. A new version asks again on the next action. The account must have a verified email (`email_verified_at`). Washington has no age-verification law as of mid-2026, so an attestation matches the site's 18+ posture (GD1 §6.7). Counsel confirms in §1.2.
7. **Text only at v1.**
	- Post body up to 4,000 characters; comment up to 1,000; LFG title up to 120.
	- URLs are auto-linked with `rel="nofollow ugc noopener"`.
	- No images, embeds or markdown (OQ12). Text is escaped on output.
8. **Full CRUD for everything created:**
	- **Authors** edit their own posts and comments (shown "edited" with the time) and delete them.
	- **Stewards** edit their circle's description, policies and anchor; remove posts, comments and members from their circle; and create and revoke invites.
	- **Admins** (`manage_circles`) do all of that in any circle, plus approve, reject, archive and delete circles, and manage bans.
	- **People** leave a circle, and withdraw a pending join request.
9. **Deletion and removal differ:**
	- **An author's delete is a hard delete** of the text (MHMDA's deletion right; "we can't leak what we don't collect").
	- **A moderator's removal hides** the item and records who, when and why. The text is kept for a limited time for appeals and legal requests, then purged (OQ9; rec 90 days).
	- **Archiving a circle** makes it read-only for its members and takes it out of the directory. The house rule is close, don't delete; only an admin hard-deletes a circle, which cascades.
10. **Moderation has three layers:**
	- **Stewards** handle their room: join decisions, removals, invites.
	- **Members report** a post, a comment or a whole circle **into CM1's report/moderation queue**. Each report carries the circle, so the circle's stewards see reports about their room as well as admins.
	- **Site admins** (`manage_circles`) backstop everything, act on the queue, and apply **community bans**.
11. **A community ban blocks all CM4 actions** (and, if CM1 and CM2 adopt it, theirs). It doesn't block sign-in. It's an app-side table checked by business_logic (OQ10). A banned person's memberships end; their posts stay unless a moderator removes them.
12. **Rate limits per person** on posts, comments, join requests and circle requests. They use the photo-removal limiter's sliding-window pattern (`PhotoRemovalRateLimiter` in `business_logic/events/photo_removal_request_helper.h`), generalized into a shared app class (§4.1). In-memory and per process is enough for one server; PL3's per-IP limits are separate.
13. **Email, kept minimal** (OQ11):
	- a join request goes to the circle's stewards;
	- the decision goes to the requester;
	- a removal notice goes to a removed member;
	- a circle decision goes to its requester;
	- nothing per post at v1.

	Sent through `::Mail::MailHelper`, From from `::Mail::LoadSenderAddress`, bodies built with `FormatString` and `NormalizeCrLf`, like the photo-removal mail. *honuware's mail-branding API is changing (uncommitted `LoadMailBranding` work as of 12/4). Use whatever is pinned when this is built.* A send failure is logged and never blocks the action.
14. **No commerce, no personals.** The code of conduct bans selling, paid services, sex for anything, and hookup solicitation. A reported item is removed. LFG is for activities ("two more for doubles on Saturday"), never dates. This is the FOSTA/SESTA bright line.
15. **Looking-for-group is a post kind,** `looking_for_group`, inside a circle. It adds:
	- an optional activity date and time (`hw-simple-date`);
	- an optional "spots wanted" number;
	- a filled/closed state the author sets.

	It closes itself the day after its date. Closed LFG posts stay readable in the room.
16. **Namespaces** (outline Contract 5): Stream D owns `/circles/*`, `/api/circles/*`, `/api/admin/circles/*` and the `manage_circles` permission. Its shared-file edits are one-line, alphabetized additions to `web_app.cpp`, the CMakeLists, `app.routes.ts` and the app permission seed (Contract 4).
17. **The directory is readable signed out.** It shows names, descriptions and what each circle is attached to, which markets the feature. Everything inside a circle needs a signed-in member. `unlisted` circles never appear.

# Work items

### 1. The go/no-go (no code; every box before §2 starts)

- [ ] 1.1 **Traction thresholds met** (OQ5 sets the numbers). *Rec, from Q7 and the metrics menu:*
	- 1,000 newsletter subscribers;
	- 1,000 weekly unique visitors, sustained for 4 weeks;
	- curation at or under 4 hours per person per week for 4 straight weeks, so there's room for moderation;
	- **at least three real groups with a willing steward** each (§8.1).

	Record the measured numbers and the date here.
- [ ] 1.2 **Counsel review** (the second engagement, per brainstorm Q9). Send this doc's pin-downs, the code-of-conduct draft (§8.2) and the RT2 pages. The scope:
	- **§230** posture and the status of the sunset bills;
	- **FOSTA/SESTA**: is pin-down 14 and the code of conduct enough?
	- **MHMDA**: membership in health-adjacent circles (OQ8), deletion (pin-down 9), retention (OQ9), and the privacy-policy additions;
	- **minors**: is the 18+ attestation adequate, and what does the Washington age-verification watch need?
	- **the terms of service and community guidelines** additions;
	- **a DMCA designated agent** registration with the Copyright Office, which hosting UGC calls for;
	- **legal-process and law-enforcement requests**, and the illegal-content duty: text-only lowers the risk, but counsel says what reporting obligations apply and how;
	- account deletion handled by hand until honuware has it (Scope, out).

	Record counsel's written answer here, and fold any required changes into the pin-downs before §2.
- [ ] 1.3 **Moderation staffing plan:**
	- who triages circle reports in CM1's queue, and in what rotation;
	- response targets (rec: reports within 24 hours, circle requests within 72);
	- the escalation path for illegal content and threats;
	- steward recruitment and onboarding (the guide in §8.3);
	- an hours estimate per week, checked against the labor model (rotating editor now, paid curator at the revenue trigger).
- [ ] 1.4 **Design review with Mason.** Wireframes for the directory, "your circles", a room (posts, comments, an LFG post), the join flow, the steward panel and the admin page. Walk through pin-downs 1–5 against them. Mason signs off here.
- [ ] 1.5 **Prerequisites live:** CM1's queue in use; RT2's terms and privacy pages published; PL2's mail domain set up, with a test email reaching an inbox, not spam.
- [ ] 1.6 **Go/no-go recorded** in the outline's M5 line, with the date and who decided.

*Everything below is behind §1.*

### 2. db_schema

Constants and DDL in `db_schema/circles.{h,cpp}` and siblings, following EV1's patterns (house `_us` microsecond times, FKs ON DELETE CASCADE, CHECKs from shared value lists).

- [ ] 2.1 **`circles`:**
	- `id`; `slug` (unique, kebab-case, stable forever per GD1 §2.3); `name`; `description`;
	- the anchor: `organization_id`, `series_id`, `venue_id` (each a nullable FK), and `anchor_note`. A CHECK requires at least one FK or a non-empty note (pin-down 2);
	- `visibility`, `join_policy`, `posting_policy` (pin-down 3), with an `adult` boolean and a CHECK that an `adult` circle isn't `public_read`;
	- `status`, CHECK in (`requested`, `active`, `archived`, `rejected`);
	- the reviewer quartet, EV1's pattern: `reviewed_by` (FK people), `reviewed_us`, `review_notes`, plus `requested_by` (FK people);
	- `created_us`, `updated_us`.
- [ ] 2.2 **`circle_members`:** `id`, `circle_id`, `person_id`, `role` CHECK (`member`, `steward`), `status` CHECK (`requested`, `active`, `removed`), `requested_us`, `joined_us`, `decided_by`, `decided_us`, `removal_reason`. Unique (`circle_id`, `person_id`).
- [ ] 2.3 **`circle_posts`:** `id`, `circle_id`, `author_person_id`, `kind` CHECK (`post`, `looking_for_group`), `title` (LFG only), `body`, `activity_us` (nullable), `spots_wanted` (nullable), `closed` (bool), `status` CHECK (`visible`, `removed`), `removed_by`, `removed_us`, `removed_reason`, `created_us`, `edited_us` (nullable). Index on (`circle_id`, `created_us`).
- [ ] 2.4 **`circle_comments`:** `id`, `post_id`, `author_person_id`, `body`, `status`, the three `removed_*` columns, `created_us`, `edited_us`.
- [ ] 2.5 **`circle_invites`:** `id`, `circle_id`, `token_hash` (never the token), `created_by`, `created_us`, `expires_us`, `max_uses`, `use_count`, `revoked_us`. The admin editor redacts `token_hash`.
- [ ] 2.6 **`community_agreements`:** `id`, `person_id`, `conduct_version`, `adult_attested` (CHECK true), `accepted_us`. Unique (`person_id`, `conduct_version`).
- [ ] 2.7 **`community_bans`:** `id`, `person_id` (unique), `reason`, `banned_by`, `banned_us`, `expires_us` (nullable = permanent).
- [ ] 2.8 **`create_app_tables.cpp`:**
	- the three places (`MakeAppTables`, `AppTableCreationOrder`, `PopulateAppTables`);
	- the **`manage_circles`** permission in `PopulateAppPermissions`, granted to Administrator;
	- admin column labels, and admin enums for every CHECK column (GD4 §1's pattern);
	- admin table permissions: the seven tables for `manage_circles` holders. Post and comment bodies are visible there to those admins only.
- [ ] 2.9 **Tests:**
	- every CHECK rejects an unknown value, including an `adult` `public_read` circle and a circle with no anchor;
	- the unique constraints hold (one membership per person per circle; one agreement per version; one ban per person);
	- deleting a circle cascades its members, posts, comments and invites;
	- GD4 §1's every-CHECK-has-an-enum test covers the new columns;
	- `create_app_tables_test.cpp`: `manage_circles` exists and Administrator holds it.

	Then the live `--recreate_database` check, run by Mason (the destructive-op rule).

### 3. table_helpers

One helper per table (`sql_util/table_helpers/circles.{h,cpp}` and siblings), typed CRUD only. Tests beside each, finding rows by unique id, never by position.

- [ ] 3.1 **`Circles`:** add, get by id and slug, update, set status, delete; `ListDirectory` (active, not `unlisted`); `ListRequested`; `ListForPerson(personId)`. **Tests:** status filters, slug lookup, the directory excludes `unlisted`, `requested` and `archived`.
- [ ] 3.2 **`CircleMembers`:** add, get, set role, set status, delete; `CountActive(circleId)`; `CountActiveStewards(circleId)`; `ListStewards`; `ListForCircle`. **Tests:** the counts ignore `requested` and `removed`.
- [ ] 3.3 **`CirclePosts`:** add, get, update text, set closed, remove, hard delete; `ListForCircle(circleId, beforeUs, limit)` (keyset paging, newest first); `CloseExpiredLookingForGroup(nowUs)`. **Tests:** paging is stable at equal times (tie-break on id); removed posts are filtered unless asked for.
- [ ] 3.4 **`CircleComments`:** the same shape per post. **Tests:** as 3.3.
- [ ] 3.5 **`CircleInvites`:** add, find by token hash, increment use, revoke. **Tests:** expired, revoked and used-up invites don't match.
- [ ] 3.6 **`CommunityAgreements`** (`Accept`, `HasAccepted(personId, version)`) and **`CommunityBans`** (add, update, delete, `GetActive(personId, nowUs)`). **Tests:** an expired ban isn't active.
- [ ] 3.7 **`PurgeRemovedOlderThan(cutoffUs)`** on posts and comments, for the retention job (OQ9). **Tests:** only removed items past the cutoff go.

### 4. business_logic (`business_logic/circles/`)

- [ ] 4.1 **A shared rate limiter.** Generalize `PhotoRemovalRateLimiter` into `business_logic/rate_limiter.{h,cpp}`: a named sliding window per key, plus an optional site-wide cap. The photo-removal helper switches to it with no change in behavior (its tests must pass unchanged). CM4 uses per-person windows (rec: 10 posts and 30 comments an hour, 5 join requests and 1 circle request a day). **Tests:** the existing photo-removal limiter tests, re-pointed; a key's window expiry; independent keys.
- [ ] 4.2 **`CircleAccess`:** pure functions over a circle row and the viewer's membership: `CanSeeCircle`, `CanReadPosts`, `CanReadComments`, `CanPost`, `CanComment`, `CanModerate`, `CanSeeMembers`. **Tests:** a table over every visibility × join policy × posting policy × viewer kind (signed out, signed in non-member, requested, member, steward, removed, banned, admin), checking each answer. This table is pin-down 3–5's contract.
- [ ] 4.3 **`CommunityAgreementHelper`:** the current code-of-conduct version (a constant bumped with the text); `RequireAccepted(personId)`, returning a typed refusal (`CONDUCT_NOT_ACCEPTED`) the client turns into the join dialog. **Tests:** a new version requires acceptance again.
- [ ] 4.4 **`CircleHelper`:**
	- `RequestCircle` (agreement, ban and rate checks; the requester becomes the first active steward);
	- `ReviewCircle` (approve or reject; approval refuses without an active steward, `NO_STEWARD`);
	- `UpdateCircle` (stewards: description, policies, anchor; admins: everything);
	- `ArchiveCircle`, `RestoreCircle`, `DeleteCircle` (admin);
	- `IsListed`: active, not `unlisted`, and at least the never-empty minimum of active members (OQ6).

	**Tests:** each refusal code; a steward can't change `status`; the directory listing flips once the minimum is reached; `adult` + `public_read` is refused before the database sees it.
- [ ] 4.5 **`MembershipHelper`:**
	- `Join`: `open` → active; `approval` → requested; `invite` → needs a valid invite token;
	- `DecideRequest`, `Leave`, `WithdrawRequest`, `RemoveMember`, `SetRole`;
	- **the steward invariant:** the last steward can't leave or be demoted (`LAST_STEWARD`).

	**Tests:** each policy path; a removed member can't rejoin an `open` circle without a steward re-adding them; a banned person can't join; the invariant in every path that could break it.
- [ ] 4.6 **`InviteHelper`:** create (returns the token once; stores only its hash), revoke, redeem. **Tests:** the token is never stored; expiry, use count and revocation.
- [ ] 4.7 **`PostHelper` and `CommentHelper`:** create (access, agreement, ban, rate and length checks), edit (author only; sets `edited_us`), delete (author; a hard delete), remove (moderator; hides and records why), list (via `CircleAccess`), and for LFG `SetClosed` plus the expiry close. **Tests:** every refusal; an author's delete leaves no text in the table; a removed post's text is hidden from members but kept for admins; a non-member's list is refused as not found.
- [ ] 4.8 **`CommunityBanHelper`:** ban, update, lift. A ban ends the person's memberships (status `removed`, reason "community ban"). **Tests:** a banned person is refused everywhere 4.2 checks; lifting it doesn't restore memberships.
- [ ] 4.9 **`CircleNotifications`:** the four emails of pin-down 13, as `FormatString` templates with `NormalizeCrLf`, generic subjects, and the circle named only in the body. Recipients are active stewards and verified emails only (the photo-removal `Recipients` pattern). **Tests:** render tests per email, including that no subject contains the circle's name; a send failure is logged and doesn't throw.
- [ ] 4.10 **Reports, through CM1's queue.** Register three reportable kinds (circle, circle post, circle comment) in whatever form CM1's queue defines. The queue's "remove" action calls 4.7's remove or 4.4's archive. Stewards can read their own circle's reports. *Shape this after CM1's doc lands; don't invent its tables.* **Tests:** a report about a post in circle A is visible to A's stewards and not to B's.
- [ ] 4.11 **Retention:** a daily EV4-style hygiene job `purge_removed_circle_content` that purges removed posts and comments past the retention window (OQ9), and closes expired LFG posts. **Tests:** through the job's business function, with a fixed clock.

### 5. endpoints

Thin: validate, authorize, delegate. Signed-in routes read the person from `GetSession()`. Admin routes use `RequirePermission(manage_circles)`. Each new translation unit gets a **volatile anchor** in `RegisterAllEndpoints()` (`web_app.cpp`). Errors use `ErrorResponse` with an `error_code` extension, like the photo-removal endpoint. Non-member access to hidden things is a 404 (pin-down 4).

- [ ] 5.1 **Directory and membership:** `GET /api/circles` (signed out OK; listed circles only), `GET /api/circles/mine`, `GET /api/circles/<slug>`, `POST /api/circles/<slug>/join`, `.../leave`, `.../withdraw`.
- [ ] 5.2 **Agreement:** `GET /api/circles/agreement` (the current version and whether the person accepted it), `POST /api/circles/agreement`.
- [ ] 5.3 **Requests and steward tools:** `POST /api/circles` (request a circle); `PATCH /api/circles/<slug>`; `GET .../members`; `POST .../members/<id>/decide`, `.../remove`, `.../role`; `POST .../invites`, `DELETE .../invites/<id>`; `POST /api/circles/invites/redeem`.
- [ ] 5.4 **Posts and comments:** `GET/POST /api/circles/<slug>/posts`; `PATCH/DELETE .../posts/<id>`; `POST .../posts/<id>/remove`; `POST .../posts/<id>/close`; the same four for comments.
- [ ] 5.5 **Admin:** `GET /api/admin/circles?status=`, `POST /api/admin/circles/<id>/review`, `.../archive`, `.../restore`, `DELETE /api/admin/circles/<id>`; bans as full CRUD under `/api/admin/community_bans`.
- [ ] 5.6 **Tests** per endpoint file, through the honuware endpoint harness:
	- 401 signed out (except 5.1's directory), 403 for admin routes without `manage_circles`;
	- **404 for a non-member** on every `members_only` and `unlisted` route, including posts, comments and members;
	- each `error_code` (`CONDUCT_NOT_ACCEPTED`, `NO_STEWARD`, `LAST_STEWARD`, `RATE_LIMITED`, `BANNED`, `TOO_LONG`);
	- **no response anywhere contains an email address** (one test walks every route's payload for an `@`);
	- `ThreadPool::Shutdown()` before the database assertions.

### 6. client

Check `@honuware/ui` first for every control (confirm dialog, empty states, paging) before writing one. **`hw-simple-date` for every date and time** (the LFG activity date).

- [ ] 6.1 **`CirclesAccess` seam:** interface, HTTP implementation and mock, with specs for each, added to `provideAppAccess()` in **both** `core/app-access-providers.ts` and its `.mock.ts` (CM3 §14's pattern). The mock seeds three demo circles: open, approval and announcement.
- [ ] 6.2 **`/circles`:** "Your circles" first (signed in), then the directory. Each card shows the name, what it's attached to, and the join policy. No member counts. **Specs:** signed out sees the directory only; `unlisted` never shows.
- [ ] 6.3 **The join dialog:** the code of conduct, the 18+ attestation checkbox, and the join itself, in one step when the person hasn't accepted the current version. **Specs:** a `CONDUCT_NOT_ACCEPTED` refusal opens it; declining leaves nothing changed.
- [ ] 6.4 **`/circles/:slug`, the room:**
	- posts newest first with "load older";
	- a composer that switches between a post and an LFG post (title, `hw-simple-date`, spots);
	- comments under each post;
	- the author's own edit and delete (delete asks first);
	- "filled" on the author's LFG posts;
	- a "Report" action on posts, comments and the circle, into CM1's flow.

	**Specs:** a non-member's 404 shows a plain "not found" page; edit shows "edited"; `stewards_only` hides the composer from members; the page sets `noindex` when `public_read`.
- [ ] 6.5 **`/circles/:slug/manage`, the steward panel:** join requests, members (by display name; promote, demote, remove with a reason), invites (create, copy the link once, revoke), removed items, and the circle's own settings. **Specs:** the last-steward refusal shows its message; no email appears anywhere on the page.
- [ ] 6.6 **"Start a circle":** the request form (name, description, anchor picker for an organization, series or venue, or an anchor note; policies). **Specs:** the anchor rule is checked before sending.
- [ ] 6.7 **`/admin/circles`:** requests to review, active and archived circles, and bans (full CRUD). A dashboard tile with a new audience, `circleAdmins` (`admin-dashboard.ts`'s `TileAudience`), and `AdminAreaGuard`'s door extended to `manage_circles` holders, like OQ24's guide curator. **Specs:** a `manage_circles`-only person sees just this tile and Manage Data, and is kept out of Users, Roles and the Events pages.
- [ ] 6.8 **Links in:** a "Circles" header link for signed-in people; "Join the circle" on GD8's onramp results and on an organization or series page whose circle is listed. Those last two are one-line, cross-stream additions to Stream A's and Stream B's pages; ping their owners.
- [ ] 6.9 **The offline demo** (`npm start`) runs the whole flow on the mock.

### 7. test_helper commands

- [ ] 7.1 **`create-circle --name … [--organization-id N] --steward-email …`:** an active circle with its steward, for local work.
- [ ] 7.2 **`add-circle-member --circle slug --email … [--steward]`.**
- [ ] 7.3 **`seed-demo-circles`:** three circles with members, posts, an LFG post and a removed comment, refusing on a database without the sample source (GD4 OQ6's rule: sample data never mixes with real data).
- [ ] 7.4 **Tests** in the existing test_helper command test style.

### 8. Launch content and seeding (content-ops)

- [ ] 8.1 **Recruit 3–5 real circles, each with a willing steward** (this is §1.1's last threshold). Candidates:
	- a league's players or a chorus (GD8's Freeze directory);
	- a recurring night's regulars, such as the board-gayme crowd;
	- a "New in Town" cohort for the current season;
	- "newly single" and "out later in life" (GD9 OQ5).
- [ ] 8.2 **The code of conduct, v1.** Written in GD1 §6's voice: warm, direct, no moralizing. It covers the 18+ rule, no selling or personals (pin-down 14), no outing (GD1 §6.9), what stewards and admins can do, and how to report. Counsel reviews it in §1.2.
- [ ] 8.3 **The steward guide:** a one-page how-to for the panel, response expectations, when to escalate to admins, and the no-outing rule.
- [ ] 8.4 **RT2 updates:** the terms and privacy-policy additions counsel asked for in §1.2.

### 9. Gates

- [ ] 9.1 **Docker gate green**, with the floor raised to the new count minus 10. Windows builds and tests too. Report "Windows: N passed. Linux: M passed."
- [ ] 9.2 **Vitest green** with the count, and `ng build` for production, development and local.
- [ ] 9.3 **The live seed check** (`--recreate_database`, run by Mason) with the seven tables and `manage_circles`.
- [ ] 9.4 **The manual loop**, with four accounts in separate private windows (admin, steward, member, outsider):
	1. the steward requests a circle; the admin approves it;
	2. the circle stays out of the directory until the minimum is reached through an invite link;
	3. the outsider gets "not found" on the room's URL;
	4. posts, comments, an LFG post with a date, edit, delete, close;
	5. the member reports a comment; the steward removes it; the admin sees it in CM1's queue;
	6. a community ban takes the member out of the circle;
	7. each email arrives in an inbox, with a subject that doesn't name the circle;
	8. on a phone as well as a desktop.
- [ ] 9.5 **A privacy check by hand:** view the page source and network responses as the member and the outsider; confirm no email address and no other circle's data appears anywhere.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

1. **What are they called?** *(Q7 sub-question, carried from the brainstorm.)*
	- **Background:** the brainstorm asked "Circles / Crews / Rooms?" and it's still open. `findyourcircle.com` and `buildyourcircle.com` are taken by others, which doesn't block a feature name.
	- **Rec: Circles.** It reads as small and personal, matches "your circles", and is already the word GD8 and GD9 use.
	- **Alternative:** Crews (sportier, fits leagues) or Rooms (plainest).
	- **What I need from you:** the name. Routes and copy follow it.
	- Mason- Circles already has baggage in this space. I like Crews tbh
2. **Default visibility.** *(Q7 sub-question.)*
	- **Background:** pin-down 3 offers `members_only`, `public_read` and `unlisted`.
	- **Rec: `members_only`.** It's the whole point of the model: nobody outside to perform for.
	- **Alternative:** `public_read` by default, which markets circles but gives every room an audience.
	- **What I need from you:** "members only" or your pick.
	- Mason- I like members_only be default. Let's be safe and have people choose to be more open.
3. **Any public-read circles at launch?** *(Q7 sub-question.)*
	- **Background:** a league posting season info wants an audience; a discussion room doesn't.
	- **Rec: announcement circles only** (`public_read` + `stewards_only`). No public-read circle where members post.
	- **Alternative:** none at launch, and add announcement circles later.
	- **What I need from you:** "announcement only", or "none".
	- Mason- I'll go with your recommendation.
4. **Reactions?** *(Q7 sub-question.)*
	- **Background:** the brainstorm allowed "at most one low-heat reaction (or none at v1)".
	- **Rec: none at v1.** Even one reaction becomes a score. A comment like "count me in" does the job.
	- **Alternative:** one "thanks" reaction with no visible count, only shown to the author.
	- **What I need from you:** "none" or "one".
	- Mason- I've found reactions are really popular. I would like to allow them and have a variety of options.
5. **The traction thresholds (§1.1).**
	- **Background:** the brainstorm's Q7 rec named 1,000 newsletter subscribers. The metrics menu's Solid column has 1,000 weekly visitors; its Sustainability row has 4 hours per week.
	- **Rec:** all four in §1.1: 1,000 subscribers, 1,000 weekly visitors for 4 weeks, curation at or under 4 hours per person per week for 4 weeks, and three groups with stewards.
	- **Alternative:** stewards alone. If three real groups ask for it and have stewards, that's the traction that matters for a feature with no cold start.
	- **What I need from you:** the numbers, or "agreed".
	- Mason- I don't really understand what you are asking me here. Can you elaborate more?
6. **The never-empty minimum.**
	- **Background:** pin-down 2 keeps a new circle out of the directory until enough members join through its invite link.
	- **Rec: 5 active members**, stewards included.
	- **Alternative:** no minimum, relying on admin approval to check the group is real.
	- **What I need from you:** a number, or "none".
	- Let's make this an admin setting configurable thing and default to 5.
7. **How are members named inside a circle?**
	- **Background:** accounts have first and last names, and nothing else. Members see each other's names in a room.
	- **Rec: first name and last initial** ("Levi K."). Enough to recognize someone from the league; less to search for.
	- **Alternative:** a chosen display name per person, which needs a new column and a rule against impersonation; or full names.
	- **What I need from you:** "first name + initial", "display name", or "full name".
	- Mason- I like first names plus initials. I really hate bullshit display names and feel like it hurts building community. The idea here is that this site is to facilitate people meeting up in person.
8. **Health-adjacent circles at launch?**
	- **Background:** under MHMDA, membership in a sober or HIV-support circle is consumer health data. Pin-down 5 keeps membership private by design, but the data still exists.
	- **Rec:** **sober circles yes** (sober is already one of the guide's scenes, and membership is private). **HIV-status and other health-condition circles not at launch;** the guide links to existing support groups instead. Counsel reviews both in §1.2.
	- **Alternative:** allow all, relying on privacy-by-design; or none, sober included.
	- **What I need from you:** "agreed", "all", or "none".
	- Mason- I'll go with your recommendation.
9. **What a moderator's removal keeps, and for how long.**
	- **Background:** an author's delete erases the text at once (pin-down 9). A moderator's removal is different: an appeal or a legal request may need what was said.
	- **Rec: keep removed text hidden for 90 days, then purge** (the §4.11 job).
	- **Alternative:** 30 days, or keep until an admin purges by hand.
	- **What I need from you:** a number of days. Counsel may override it in §1.2.
	- Mason- Let's make this admin configurable and default to 30 days.
10. **Community bans: in the app, or account suspension in honuware?**
	- **Background:** pin-down 11 bans someone from CM4 (and CM1/CM2 if they adopt it) without touching sign-in. honuware's `people` table has `locked_until` for login lockouts but no suspension.
	- **Rec: the app-side `community_bans` table.** It's all CM4 needs, and a banned person can still read events and the guide, which is harmless.
	- **Alternative:** honuware account suspension (proposed ledger item **H17**): a `suspended_us` column on `people`, checked at sign-in, with an admin action. It blocks the whole account and touches knottyyoga, so it costs a cross-repo bump.
	- **What I need from you:** "app" or "H17". *(H16 went to EV5's optional service-account change, drafted the same day.)*
	- Mason- I'll go with your recommendation.
11. **Email notifications beyond the essentials?**
	- **Background:** pin-down 13 sends only join requests, decisions and removals. With no per-post email, members only see new posts when they visit.
	- **Rec: no per-post email or digest at v1.** It keeps circle names and content out of inboxes, and it's one less thing to land in spam.
	- **Alternative:** an opt-in weekly digest per circle, with a generic subject.
	- **What I need from you:** "essentials only" or "add the digest".
	- Mason- We should have a user setting per group to choose notifications to be per message, once a day, weekly, or never. Let's default to weekly and would be nice if it was batched with other emails we do for the site if it's weekly / dailyl.
12. **Pictures and links in posts?**
	- **Background:** CM3's consent and no-outing policy governs photos. A photo in a circle post raises the same questions, with less oversight.
	- **Rec: text only, with links auto-linked.** Pictures can come later under CM3's consent rules.
	- **Alternative:** one image per post with CM3's consent box.
	- **What I need from you:** "text only" or "allow images".
	- Mason- Let's go with text only.

# Change Log

- **12/4/2026 (v0.1)** — Initial draft, from Mason's ask for docs for the buckets that had none.
	- **Built from:** the outline's CM4 blurb and M5 milestone; the brainstorm's "Circles, not forums" (Q7), Pillar 5, Q6 labor model, Q9 counsel timing and the MHMDA and §230 research; GD1 §6 (voice) and §8 (listing policy); and the real code (accounts, roles and permissions, the admin dashboard and `AdminAreaGuard`, the photo-removal rate limiter and mail).
	- **The shape:** §1 is the go/no-go (traction, counsel, moderation staffing, design review, prerequisites), and every build section waits on it.
	- **The design:** seven tables (the brainstorm sketched four; reports belong to CM1's queue), server-side visibility with 404s for non-members, a code of conduct with an 18+ attestation, text-only posts, looking-for-group as a post kind, private member lists, generic email subjects, and an app-side community ban.
	- **Carried, not decided:** the four Q7 sub-questions (OQ1–4). Twelve open questions in all.
	- **honuware:** none needed. **H17** (account suspension) is proposed only if OQ10 picks it.
