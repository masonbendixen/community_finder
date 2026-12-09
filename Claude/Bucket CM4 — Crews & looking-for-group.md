---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/4/2026
Version: 0.3
tags:
---

# Bucket CM4 — Crews & looking-for-group

**Track:** CM — Community · **Size:** L · **Stream:** D (owner: Mason / John-Michael with delegation, per the outline)
**Needs:**
- **The go/no-go in §1 first.** Nothing in §2–§9 starts until every §1 box is ticked. This is milestone M5's "CM4 go/no-go (counsel + traction)".
- **CM1's report/moderation queue**, live and in use. Crew reports flow into it (§4.12). The outline says CM4 "needs CM1 maturity". CM4 also reuses CM1's rate limiter and its paced-email job pattern.
- **RT2's terms of service and privacy policy**, live. CM4 amends both (§1.2).
- **PL2's mail setup** (SES with SPF and DKIM on the real domain). On 11/20 a dev removal request from Gmail's SMTP went to spam. Join requests and digests that land in spam would stall every crew.
- Accounts, roles and permissions (done, honuware). GD2's organizations and EV1's series and venues (done), which crews attach to.

**Feeds:**
- **GD8:** "pick your onramp" gets its natural ending, "join the crew" (GD8 §Context). GD8 and GD9 still say "circle"; they take the new name when next touched.
- **GD9:** "newly single" and "out later in life" are crew candidates (GD9 OQ5).
- **M5:** this doc is the go/no-go's checklist.

# Context

Implements the outline's bucket CM4: "The Q7 model as drafted: bounded member-visible rooms, stewards, no global feed, admin-approved creation, never-empty rule, LFG posts inside circles. Counsel gate + traction gate first." The model itself is the brainstorm's **"Circles, not forums"** section, written for Mason's Q7 answer:

> *"I want to get away from people arguing and disparaging each other publicly. I have no interest in being a bluesky or Facebook. I'm wondering if there is a way though to let people publish things and have a model where people who are part of certain groups / communities can see and possibly comment on those posts."*

**The name is Crews** (OQ1). Mason: *"Circles already has baggage in this space. I like Crews."* The brainstorm's "Circles" sections describe the same model.

**The idea in one line:** a front porch, not a town square. Public acrimony runs on three mechanics: a global feed (an audience to perform for), strangers (no cost to cruelty), and engagement scoring (conflict as the growth loop). Crews remove all three:
- **A crew is a named room attached to a real-world thing:** a league's players, a recurring night's regulars, a "New in Town — Fall 2026" cohort, the board-gayme crowd.
- **It never starts empty.** It launches with its existing group and a recruited **steward** (one or two members with moderation powers).
- **No global timeline anywhere.** A member's home is just "your crews".
- **Posts and comments are chronological.** No reshares, quote-posts, follower counts, ranking or trending. Reactions show inside the room but never order anything (OQ4).
- **Looking-for-group posts live inside crews**, never on a public classifieds board (Pillar 5, item 7).
- **It's for meeting in person.** Members appear as first name and last initial, never a made-up handle (OQ7). Mason: *"The idea here is that this site is to facilitate people meeting up in person."*

**Why it's gated.** Crews are user-generated content (UGC), and the brainstorm keeps them in Phase H for three reasons:
- **Platform liability.** Hosting other people's words is where §230 applies, and two §230-sunset bills were live in Congress (12/2025–2026). FOSTA/SESTA is why Craigslist personals died. Personals stay a default **no** (Pillar 5, item 8).
- **Privacy.** Washington's My Health My Data Act (MHMDA) covers sexual-health and sexual-orientation-adjacent data, with a private right of action. Membership in a sober crew is exactly that kind of data.
- **Labor.** Moderation is real hours. The labor model is a rotating editor now and a paid curator at a revenue trigger (brainstorm Q6), and Crews add to that load.

Brainstorm Q9's rec is a second counsel review before any UGC feature. It still awaits Mason's "agreed" there. §1.2 assumes it.

# Scope

**In:**
- the go/no-go (§1);
- ten tables (§2) and their helpers (§3);
- the visibility, membership, posting, reaction, invite, agreement, ban and notification logic, the member digest, and the settings (§4);
- the `/api/crews/*` endpoints, the admin endpoints and three scheduled jobs (§5);
- the client: the directory, "your crews", the room, the join flow, steward tools, the admin page and settings, and the offline demo (§6);
- test_helper commands (§7);
- seeding 3–5 real crews, the code of conduct and the steward guide (§8);
- gates (§9).

**Out:**
- **the report button and moderation queue itself.** That's CM1. CM4 adds its three kinds of content to it (§4.12);
- **personals, dating and hookup posts**, at any point in this bucket (the FOSTA bright line, pin-down 14);
- **a site-wide looking-for-group board.** LFG is a post kind inside a crew;
- **images, video and embeds in posts** (OQ12: text only);
- **direct messages** between members. A DM system is a stranger-contact channel, which the model removes on purpose;
- **public profiles.** There are none, so membership is never shown outside the room;
- **open crew creation.** Every crew is admin-approved;
- **crews about HIV status or other health conditions** at launch (OQ8). Sober crews are in;
- **account suspension in honuware** (OQ10: bans are app-side, so H17 is withdrawn);
- **account deletion and data export**, beyond what CM4's own tables need. Those are honuware account features; a request is handled by an admin until they exist (§1.2 asks counsel whether that's enough);
- **push notifications.**

# Design pin-downs

1. **No global feed, anywhere.** There is no endpoint that lists posts across crews. There is no search over posts. There are no follower or view counts. A room lists its posts newest first, and nothing else orders them. Reaction counts show on each item inside the room, and nothing is ever ranked, sorted or totaled by them (pin-down 18).
2. **Never empty, enforced on the server:**
	- A crew starts as a **request** from a signed-in person, who becomes its first steward.
	- It must be **attached to a real-world thing:** an organization, a series or a venue (optional FKs), or an anchor note for things with no row, such as a cohort.
	- An admin approves it. Approval needs at least one active steward who has accepted the current code of conduct.
	- It then stays **out of the directory** until it has a minimum number of active members, stewards included: **5 by default, an admin setting from 1 to 25** (OQ6). Until then the steward brings in the existing group with an invite link.
	- **A crew always has a steward.** The last steward can't leave or be demoted. They hand over first, or an admin steps in.
3. **Visibility, join policy and posting policy are per crew,** each a CHECK-constrained column:
	- `visibility`: **`members_only` (the default, OQ2)** · `public_read` · `unlisted`;
	- `join_policy`: `open` · `approval` · `invite`;
	- `posting_policy`: `members` · `stewards_only`. *(OQ15 proposes a third kind: approved posters, and no comments.)*

	- **`public_read` is for announcement crews only** (OQ3): a league posting season info. A CHECK allows `public_read` only with `stewards_only`, so no crew where members post is ever public.
	- A `public_read` page carries `noindex`. Comments and reactions are shown to members only.
	- **Adult-topic crews may not be `public_read`.**
	- Mason (OQ2): *"Let's be safe and have people choose to be more open."* A steward can widen visibility later; it never starts wide.
4. **Every read is checked on the server,** in business_logic, never in the client. A non-member asking for a `members_only` or `unlisted` crew, or anything inside it, gets **404, not 403**, so a crew's existence doesn't leak.
5. **Privacy by construction:**
	- **Emails are never shown to anyone,** stewards included. Stewards manage members by display name.
	- **The member list is visible only to that crew's members** and to site admins with `manage_crews`. It's never public. Nothing outside the room says who belongs to it.
	- **The directory shows no member counts.** A "3 members" label on a sober crew can identify people, and counts are a vanity metric the model avoids.
	- **Display names are first name plus last initial** ("Levi K."; OQ7), from the account's names. There's no separate handle.
	- **Who reacted** is shown only inside the room, like everything else there.
	- **Every email's subject and first line are generic** ("New messages on Beyond the Freeze"), so a lock-screen preview never names a crew. The crew is named further down the body, except in a health-related crew's email, which never names it (pin-downs 13 and 21).
	- **No analytics on crew activity** beyond aggregate server-side counts (posts per week, active crews). Nothing per person.
6. **Adults only.** Before a first join or crew request, a person accepts the **code of conduct** and **attests they're 18 or older**. One acceptance per person per code-of-conduct version, stored with the time. A new version asks again on the next action. The account must have a verified email (`email_verified_at`). Washington has no age-verification law as of mid-2026, so an attestation matches the site's 18+ posture (GD1 §6.7). Counsel confirms in §1.2.
7. **Text only** (OQ12).
	- Lengths are admin settings (pin-down 20): a post up to **4,000** characters by default, a comment up to **1,000**, an LFG title up to **120**.
	- URLs are auto-linked with `rel="nofollow ugc noopener"`.
	- No images, embeds or markdown. Text is escaped on output.
8. **Full CRUD for everything created:**
	- **Authors** edit their own posts and comments (shown "edited" with the time) and delete them.
	- **Members** add, change and remove their own reactions, and set their email choices per crew.
	- **Stewards** edit their crew's description, policies and anchor; remove posts, comments and members from their crew; and create and revoke invites.
	- **Admins** (`manage_crews`) do all of that in any crew, plus approve, reject, archive and delete crews, manage bans, manage the reaction set, and change the crew settings.
	- **People** leave a crew, and withdraw a pending join request.
9. **Deletion and removal differ:**
	- **An author's delete is a hard delete** of the text (MHMDA's deletion right; "we can't leak what we don't collect"). Its reactions go with it.
	- **A moderator's removal hides** the item and records who, when and why. The text is kept for appeals and legal requests, then purged: **30 days by default, an admin setting from 7 to 365** (OQ9). Counsel may set a floor in §1.2.
	- **Archiving a crew** makes it read-only for its members and takes it out of the directory. The house rule is close, don't delete; only an admin hard-deletes a crew, which cascades.
10. **Moderation has three layers:**
	- **Stewards** handle their room: join decisions, removals, invites.
	- **Members report** a post, a comment or a whole crew **into CM1's queue** (§4.12). Each report carries the crew, so the crew's stewards see reports about their room as well as admins. Stewards never see who reported.
	- **Site admins** (`manage_crews`) backstop everything, act on the queue, and apply **community bans**.
11. **A community ban blocks all CM4 actions** (and, if CM1 and CM2 adopt it, theirs). It doesn't block sign-in. It's an app-side table checked by business_logic (OQ10). A banned person's memberships end; their posts stay unless a moderator removes them.
12. **Rate limits per person** on posts, comments, join requests and crew requests. CM4 reuses CM1's `Feedback::VisitorRateLimiter` (CM1 §3.1), keyed by person. The limits are admin settings (pin-down 20), read on each check. In memory and per process is enough for one server; PL3's per-IP limits are separate.
13. **Email** (OQ11).
	- **The essentials go at once,** whatever a member's setting:
		- a join request, to the crew's stewards;
		- the decision, to the requester;
		- a removal notice, to a removed member;
		- a crew decision, to its requester.
	- **New posts and comments follow each member's setting, per crew:** "Email me: every message · daily · weekly · never". **Weekly by default.** It's set on the crew's page and in "Your crews", and every email links to it.
		- **Every message:** one email per new post or comment, sent within five minutes by a job like CM1's (§4.10). Nobody waits on email while posting.
		- **Daily and weekly:** folded into the **member digest** (pin-down 19): one email per person with every crew on that pace in it.
		- **Never:** nothing. The member sees new posts when they visit.
	- Nobody is emailed their own posts or comments. Reactions never send email.
	- **What an email says about each message is the member's choice too, per crew** (OQ14):
		- **the first 200 characters** (the default; the length is an admin setting, pin-down 20);
		- **no words:** who posted, in which crew, and a link;
		- **the full text.**
	- **A health-related crew's emails carry no words and don't name the crew** (pin-down 21). Its members get no content choice.
	- Sent through `::Mail::MailHelper`, From from `::Mail::LoadSenderAddress`, bodies built with `FormatString` and `NormalizeCrLf`, like the photo-removal mail. *honuware's mail-branding API is changing (uncommitted `LoadMailBranding` work as of 12/4). Use whatever is pinned when this is built.*
	- A send failure is logged and never blocks the action. For the paced emails, the stamp still moves forward and an admin alert is recorded, as CM1 does.
14. **No commerce, no personals.** The code of conduct bans selling, paid services, sex for anything, and hookup solicitation. A reported item is removed. LFG is for activities ("two more for doubles on Saturday"), never dates. This is the FOSTA/SESTA bright line.
15. **Looking-for-group is a post kind,** `looking_for_group`, inside a crew. It adds:
	- an optional activity date and time (`hw-simple-date`);
	- an optional "spots wanted" number;
	- a filled/closed state the author sets.

	It closes itself the day after its date. Closed LFG posts stay readable in the room.
16. **Namespaces** (outline Contract 5): Stream D owns `/crews/*`, `/api/crews/*`, `/api/admin/crews/*`, `/api/admin/member_digest/*` and the `manage_crews` permission. Its shared-file edits are one-line, alphabetized additions to `web_app.cpp`, the CMakeLists, `app.routes.ts`, the scheduler's job catalog and the app permission seed (Contract 4). CM1's report tables and queue get three new kinds of target (§4.12), a cross-bucket change within Stream D.
17. **The directory is readable signed out.** It shows names, descriptions and what each crew is attached to, which markets the feature. Everything inside a crew needs a signed-in member. `unlisted` crews never appear.
18. **Reactions** (OQ4, OQ13). Mason: *"I've found reactions are really popular. I would like to allow them and have a variety of options."*
	- On posts and comments, from a set admins manage (`reaction_kinds`). It's seeded with seven (OQ13): 👍 ❤️ 😂 🎉 😮 😢 🏳️‍🌈.
	- **One reaction per person per item.** Picking another changes it, and picking yours again removes it.
	- Each item shows a count per reaction. A tap shows who, by display name, to members only.
	- **Reactions never order, rank or total anything.** No "most liked", no per-person totals, no "top posts", and no email.
	- An admin can switch a reaction off: it leaves the picker, and existing uses stay. Deleting one removes every use of it (honuware's foreign keys always cascade), and the admin page says so first.
	- A removed post's or comment's reactions are hidden with it.
19. **The member digest** (OQ11: "batched with other emails we do for the site").
	- **One email per person per period,** sent from our own server, with a section per source. Crews are the first source. Anything else the site later sends members on a schedule joins it as another section, rather than becoming its own email.
	- **Daily at 8 a.m. and weekly on Thursdays at 8 a.m., Seattle time.** Both are admin settings on Site settings (pin-down 20). Thursday matches the newsletter's day.
	- **Nothing to say means no email.**
	- **It never goes through the newsletter's outside provider** (RT3). Crews are members-only, so their words stay on our server and in the member's own inbox. The weekly newsletter stays its own email.
	- One job, `send_member_digests`, runs every five minutes and sends whichever digests are due. Each person's last daily and weekly send are stamped, so a late run never sends twice.
20. **The settings.** Mason's rule: numbers like these are admin settings with a sensible default, so they can change with use and without code.

	| Setting | Default | Range | Where |
	|---|---|---|---|
	| Members before a crew is listed | 5 | 1 to 25 | `/admin/crews` |
	| Days a removed post or comment is kept | 30 | 7 to 365 | `/admin/crews` |
	| Posts per person per hour | 10 | 1 to 100 | `/admin/crews` |
	| Comments per person per hour | 30 | 1 to 300 | `/admin/crews` |
	| Join requests per person per day | 5 | 1 to 50 | `/admin/crews` |
	| Crew requests per person per day | 1 | 1 to 10 | `/admin/crews` |
	| Post length | 4,000 | 500 to 10,000 | `/admin/crews` |
	| Comment length | 1,000 | 100 to 4,000 | `/admin/crews` |
	| LFG title length | 120 | 40 to 200 | `/admin/crews` |
	| Email excerpt length | 200 characters | 50 to 1,000 | `/admin/crews` |
	| Daily digest hour | 8 a.m. | any hour | Site settings |
	| Weekly digest day | Thursday | any day | Site settings |

	- The crew settings need `manage_crews`. The digest times are site-wide, so they need `admin_portal`.
	- Each length's database CHECK holds the top of its range, not the default. Shortening a limit applies to new and edited text only.
	- The reaction set is a table, not a setting (pin-down 18).
21. **Health-adjacent crews** (OQ8).
	- **Sober crews are in.** Sober is already one of the guide's scenes, and membership is private (pin-down 5).
	- **Crews about HIV status or other health conditions aren't, at launch.** The guide links to existing support groups instead.
	- The admin approving a request checks this, and the request form says so. Counsel reviews both in §1.2.
	- **The approving admin marks a sober crew as health-related** (`health_related`). The request form asks, and the admin decides. Its emails quote nothing and don't name the crew: "2 new posts in one of your crews", with a link (OQ14). Only an admin can change the mark.

# Work items

### 1. The go/no-go (no code; every box before §2 starts)

- [ ] 1.1 **Real demand, and time to moderate** (OQ5):
	- **at least three real groups, each with a willing steward** (§8.1);
	- **curation at or under 4 hours per person per week, for 4 weeks running**, so there's time left to moderate.

	Record the numbers and the date here. Site traffic isn't part of this gate. Each crew starts with its own group's people (pin-down 2), so newsletter and visitor counts don't say whether crews will work.
- [ ] 1.2 **Counsel review** (the second engagement, per brainstorm Q9). Send this doc's pin-downs, the code-of-conduct draft (§8.2) and the RT2 pages. The scope:
	- **§230** posture and the status of the sunset bills;
	- **FOSTA/SESTA**: is pin-down 14 and the code of conduct enough?
	- **MHMDA**: membership in sober crews (pin-down 21), deletion (pin-down 9), the removal retention (30 days by default; is there a floor?), emails that carry members' words into inboxes (each member's choice, and never for health-related crews; OQ14), and the privacy-policy additions;
	- **minors**: is the 18+ attestation adequate, and what does the Washington age-verification watch need?
	- **the terms of service and community guidelines** additions;
	- **a DMCA designated agent** registration with the Copyright Office, which hosting UGC calls for;
	- **legal-process and law-enforcement requests**, and the illegal-content duty: text-only lowers the risk, but counsel says what reporting obligations apply and how;
	- account deletion handled by hand until honuware has it (Scope, out).

	Record counsel's written answer here, and fold any required changes into the pin-downs before §2.
- [ ] 1.3 **Moderation staffing plan:**
	- who triages crew reports in CM1's queue, and in what rotation;
	- response targets (rec: reports within 24 hours, crew requests within 72);
	- the escalation path for illegal content and threats;
	- steward recruitment and onboarding (the guide in §8.3);
	- an hours estimate per week, checked against the labor model (rotating editor now, paid curator at the revenue trigger).
- [ ] 1.4 **Design review with Mason.** Wireframes for the directory, "your crews", a room (posts, comments, reactions, an LFG post, the email setting), the join flow, the steward panel, the admin page and its settings, and a digest email. Walk through pin-downs 1–5 and 18 against them. Mason signs off here.
- [ ] 1.5 **Prerequisites live:** CM1's queue in use; RT2's terms and privacy pages published; PL2's mail domain set up, with a test email reaching an inbox, not spam.
- [ ] 1.6 **Go/no-go recorded** in the outline's M5 line, with the date and who decided.

*Everything below is behind §1.*

### 2. db_schema

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds) · migration: none · depends on: CM4 1, GD4 1

Constants and DDL in `db_schema/crews.{h,cpp}` and siblings, following EV1's patterns (house `_us` microsecond times, FKs ON DELETE CASCADE, CHECKs from shared value lists).

- [ ] 2.1 **`crews`:**
	- `id`; `slug` (unique, kebab-case, stable forever per GD1 §2.3); `name`; `description`;
	- the anchor: `organization_id`, `series_id`, `venue_id` (each a nullable FK), and `anchor_note`. A CHECK requires at least one FK or a non-empty note (pin-down 2);
	- `visibility` (default `members_only`), `join_policy`, `posting_policy` (pin-down 3), an `adult` boolean, and a `health_related` boolean (default false; set by admins, pin-down 21);
	- CHECKs: `public_read` only with `stewards_only` (OQ3), and an `adult` crew never `public_read`;
	- `status`, CHECK in (`requested`, `active`, `archived`, `rejected`);
	- the reviewer quartet, EV1's pattern: `reviewed_by` (FK people), `reviewed_us`, `review_notes`, plus `requested_by` (FK people);
	- `created_us`, `updated_us`.
- [ ] 2.2 **`crew_members`:** `id`, `crew_id`, `person_id`, `role` CHECK (`member`, `steward`), `status` CHECK (`requested`, `active`, `removed`), `requested_us`, `joined_us`, `decided_by`, `decided_us`, `removal_reason`, **`email_pace`** CHECK (`every_message`, `daily`, `weekly`, `never`) default `weekly`, **`email_content`** CHECK (`excerpt`, `none`, `full`) default `excerpt` (OQ14), and **`told_through_us`** (the newest post or comment this member has been emailed about). Unique (`crew_id`, `person_id`).
- [ ] 2.3 **`crew_posts`:** `id`, `crew_id`, `author_person_id`, `kind` CHECK (`post`, `looking_for_group`), `title` (LFG only; 200 at most), `body` (10,000 at most), `activity_us` (nullable), `spots_wanted` (nullable), `closed` (bool), `status` CHECK (`visible`, `removed`), `removed_by`, `removed_us`, `removed_reason`, `created_us`, `edited_us` (nullable). Index on (`crew_id`, `created_us`).
- [ ] 2.4 **`crew_comments`:** `id`, `post_id`, `author_person_id`, `body` (4,000 at most), `status`, the three `removed_*` columns, `created_us`, `edited_us`.
- [ ] 2.5 **`crew_invites`:** `id`, `crew_id`, `token_hash` (never the token), `created_by`, `created_us`, `expires_us`, `max_uses`, `use_count`, `revoked_us`. The admin editor redacts `token_hash`.
- [ ] 2.6 **`reaction_kinds`**, built like EV1's `categories`: `id`, `slug` (unique), `emoji`, `label` (the words a screen reader says), `sort_order`, `enabled` (true), `created_us`, `updated_us`. Seeded with OQ13's seven.
- [ ] 2.7 **`crew_reactions`:** `id`, `person_id`, `post_id` and `comment_id` (nullable FKs; a CHECK that exactly one is set), `reaction_kind_id`, `created_us`, `updated_us`. Unique (`person_id`, `post_id`) and (`person_id`, `comment_id`), each partial on its column being set. Index on each item column.
- [ ] 2.8 **`community_agreements`:** `id`, `person_id`, `conduct_version`, `adult_attested` (CHECK true), `accepted_us`. Unique (`person_id`, `conduct_version`).
- [ ] 2.9 **`community_bans`:** `id`, `person_id` (unique), `reason`, `banned_by`, `banned_us`, `expires_us` (nullable = permanent).
- [ ] 2.10 **`member_digest_stamps`:** `id`, `person_id` (unique), `daily_sent_us`, `weekly_sent_us` (pin-down 19).
- [ ] 2.11 **`create_app_tables.cpp`:**
	- the three places (`MakeAppTables`, `AppTableCreationOrder`, `PopulateAppTables`) for all ten tables, and the seven reactions;
	- the **`manage_crews`** permission in `PopulateAppPermissions`, granted to Administrator;
	- admin column labels, and admin enums for every CHECK column (GD4 §1's pattern);
	- admin table permissions: the crew tables and `reaction_kinds` for `manage_crews` holders. Post and comment bodies are visible there to those admins only. `member_digest_stamps` is admin-only.
- [ ] 2.12 **Tests:**
	- every CHECK rejects an unknown value, including an `adult` `public_read` crew, a `public_read` crew where members post, a crew with no anchor, and a reaction on both a post and a comment;
	- the unique constraints hold (one membership per person per crew; one reaction per person per item; one agreement per version; one ban per person; one digest stamp per person);
	- each length CHECK holds its ceiling;
	- deleting a crew cascades its members, posts, comments, reactions and invites; deleting a reaction kind cascades its uses;
	- GD4 §1's every-CHECK-has-an-enum test covers the new columns;
	- `create_app_tables_test.cpp`: `manage_crews` exists, Administrator holds it, and the seven reactions are seeded.

	Then the live `--recreate_database` check, run by Mason (the destructive-op rule).

### 3. table_helpers

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: CM4 2

One helper per table (`sql_util/table_helpers/crews.{h,cpp}` and siblings), typed CRUD only. Tests beside each, finding rows by unique id, never by position.

- [ ] 3.1 **`Crews`:** add, get by id and slug, update, set status, delete; `ListDirectory` (active, not `unlisted`); `ListRequested`; `ListForPerson(personId)`. **Tests:** status filters, slug lookup, the directory excludes `unlisted`, `requested` and `archived`.
- [ ] 3.2 **`CrewMembers`:** add, get, set role, set status, set email pace, record told-through, delete; `CountActive(crewId)`; `CountActiveStewards(crewId)`; `ListStewards`; `ListForCrew`; `ListActiveByPace(pace)`. **Tests:** the counts ignore `requested` and `removed`.
- [ ] 3.3 **`CrewPosts`:** add, get, update text, set closed, remove, hard delete; `ListForCrew(crewId, beforeUs, limit)` (keyset paging, newest first); `ListNewSince(crewId, afterUs)`; `CloseExpiredLookingForGroup(nowUs)`. **Tests:** paging is stable at equal times (tie-break on id); removed posts are filtered unless asked for.
- [ ] 3.4 **`CrewComments`:** the same shape per post. **Tests:** as 3.3.
- [ ] 3.5 **`CrewInvites`:** add, find by token hash, increment use, revoke. **Tests:** expired, revoked and used-up invites don't match.
- [ ] 3.6 **`ReactionKinds`** (`ListEnabled` in order, get by slug) and **`CrewReactions`** (set, remove, `CountsForItems(postIds, commentIds)`, `WhoReacted(item, kind)`). **Tests:** setting twice changes the row, not adds one; counts per kind; a switched-off kind still counted on old items.
- [ ] 3.7 **`CommunityAgreements`** (`Accept`, `HasAccepted(personId, version)`) and **`CommunityBans`** (add, update, delete, `GetActive(personId, nowUs)`). **Tests:** an expired ban isn't active.
- [ ] 3.8 **`MemberDigestStamps`:** get, record daily, record weekly. **Tests:** each.
- [ ] 3.9 **`PurgeRemovedOlderThan(cutoffUs)`** on posts and comments, for the retention job. **Tests:** only removed items past the cutoff go.

### 4. business_logic (`business_logic/crews/`)

**Touches:** repos: communityfinder · hot files: app_secret_keys.h (adds) · migration: none · depends on: CM4 3

- [ ] 4.1 **Rate limits:** CM1's `Feedback::VisitorRateLimiter`, one window per action keyed by person, with the limits read from the settings (§4.13) on each check. **Tests:** each action's window, a changed setting applying at once, and independent people.
- [ ] 4.2 **`CrewAccess`:** pure functions over a crew row and the viewer's membership: `CanSeeCrew`, `CanReadPosts`, `CanReadComments`, `CanPost`, `CanComment`, `CanReact`, `CanModerate`, `CanSeeMembers`. **Tests:** a table over every visibility × join policy × posting policy × viewer kind (signed out, signed in non-member, requested, member, steward, removed, banned, admin), checking each answer. This table is pin-downs 3–5's contract.
- [ ] 4.3 **`CommunityAgreementHelper`:** the current code-of-conduct version (a constant bumped with the text); `RequireAccepted(personId)`, returning a typed refusal (`CONDUCT_NOT_ACCEPTED`) the client turns into the join dialog. **Tests:** a new version requires acceptance again.
- [ ] 4.4 **`CrewHelper`:**
	- `RequestCrew` (agreement, ban and rate checks; the requester becomes the first active steward);
	- `ReviewCrew` (approve or reject, and set `health_related`; approval refuses without an active steward, `NO_STEWARD`);
	- `UpdateCrew` (stewards: description, policies, anchor; admins: everything);
	- `ArchiveCrew`, `RestoreCrew`, `DeleteCrew` (admin);
	- `IsListed`: active, not `unlisted`, and at least the settings' minimum of active members (pin-down 2).

	**Tests:** each refusal code; a steward can't change `status` or `health_related`; the listing flips once the minimum is reached, and again when the setting changes; `adult` + `public_read`, and `public_read` + `members` posting, are refused before the database sees them.
- [ ] 4.5 **`MembershipHelper`:**
	- `Join`: `open` → active; `approval` → requested; `invite` → needs a valid invite token. A new member's email pace is `weekly`, and their told-through stamp starts at the join, so nobody gets a backlog;
	- `DecideRequest`, `Leave`, `WithdrawRequest`, `RemoveMember`, `SetRole`, `SetEmailChoices` (pace and content; the member's own only; content is always `none` in a health-related crew);
	- **the steward invariant:** the last steward can't leave or be demoted (`LAST_STEWARD`).

	**Tests:** each policy path; a removed member can't rejoin an `open` crew without a steward re-adding them; a banned person can't join; the invariant in every path that could break it; one member can't set another's email choices.
- [ ] 4.6 **`InviteHelper`:** create (returns the token once; stores only its hash), revoke, redeem. **Tests:** the token is never stored; expiry, use count and revocation.
- [ ] 4.7 **`PostHelper` and `CommentHelper`:** create (access, agreement, ban, rate and length checks, the lengths from the settings), edit (author only; sets `edited_us`), delete (author; a hard delete, with its reactions), remove (moderator; hides and records why), list (via `CrewAccess`, with reaction counts and the viewer's own reaction), and for LFG `SetClosed` plus the expiry close. **Tests:** every refusal; an author's delete leaves no text and no reactions in the tables; a removed post's text is hidden from members but kept for admins; a non-member's list is refused as not found.
- [ ] 4.8 **`ReactionHelper`:** `React(viewer, item, kindSlug)` (sets or changes), `Unreact`, `WhoReacted` (members only). **Tests:** a non-member's reaction is not found; a switched-off kind is refused for new reactions but still shown on old ones; a removed item's reactions are hidden; no reaction sends an email.
- [ ] 4.9 **`CommunityBanHelper`:** ban, update, lift. A ban ends the person's memberships (status `removed`, reason "community ban"). **Tests:** a banned person is refused everywhere 4.2 checks; lifting it doesn't restore memberships.
- [ ] 4.10 **`CrewNotifications`:**
	- the four essential emails of pin-down 13, sent at once. Recipients are active stewards and verified emails only (the photo-removal `Recipients` pattern);
	- `NotifyEveryMessage(nowUs)`: for each active member on `every_message`, one email per post or comment newer than their stamp, not their own, then the stamp moves. Run by the `notify_crew_messages` job every five minutes;
	- `DigestSection(person, period)`: the Crews section for §4.11, covering that person's crews on `daily` or `weekly`, newer than each membership's stamp.

	All as `FormatString` templates with `NormalizeCrLf`, with the generic subject and first line (pin-down 5), and each message shown per the member's content choice (pin-down 13). **Tests:** render tests per email, including that no subject or first line contains a crew's name; each content choice, with the excerpt length from the settings; a health-related crew's email has no message text and no crew name, whatever the member chose; nobody gets their own messages; `never` gets nothing; a send failure is logged, doesn't throw, and still moves the stamp.
- [ ] 4.11 **`MemberDigest`** (`business_logic/member_digest/`): a list of sections, each a function returning what's new for one person and period. Crews are the first. `SendDueDigests(nowUs)` sends each person one email per due period, only when some section has something, then stamps it. Run by `send_member_digests` every five minutes. **Tests:** a daily digest goes once a day at the set hour and a weekly one once a week on the set day; nothing new means no email and no stamp; a late run doesn't send twice; changing the hour applies at the next run.
- [ ] 4.12 **Reports, through CM1's queue** (CM1 pin-downs 1, 9, 10 and its §1.1):
	- CM1's `listing_reports` gains `crew_id`, `crew_post_id` and `crew_comment_id` (nullable FKs, ON DELETE CASCADE), and a kind `conduct` ("Breaks the code of conduct"), with its target CHECK widened. `Feedback::ListingTarget` learns `crew`, `crew_post` and `crew_comment`, whose domain is `manage_crews`.
	- Only signed-in members can report crew content, since only they can see it.
	- The queue page shows crew reports to `manage_crews` holders, and CM1's email job counts them in those holders' paced emails.
	- The queue's actions call 4.7's remove or 4.4's archive.
	- **A crew's stewards see reports about their crew** in the steward panel, without the reporter's name.
	- An author's hard delete of a post takes its reports with it; the content they were about is gone.

	**Tests:** a report about a post in crew A is visible to A's stewards and not B's, never with the reporter's name; a non-member can't report; removing from the queue hides the post.
- [ ] 4.13 **`crew_settings.{h,cpp}`** and the digest times: `Crews::LoadCrewSettings` and `SaveCrewSettings`, plus `MemberDigest::LoadDigestSettings` and `SaveDigestSettings`, as `Events::LoadGallerySettings` does it (`config_secrets`, keys in `app_secret_keys.h`). The settings and ranges are pin-down 20's. Each out-of-range value has its own `…_OUT_OF_RANGE` code naming the field. A missing or malformed value reads as the default. **Tests:** the defaults, a bad stored value, each end of each range, and saving one setting leaving the others alone.
- [ ] 4.14 **Retention:** a daily EV4-style hygiene job `purge_removed_crew_content` that purges removed posts and comments past the settings' window, and closes expired LFG posts. **Tests:** through the job's business function, with a fixed clock and a changed setting.

### 5. endpoints

**Touches:** repos: communityfinder · hot files: web_app.cpp (adds), app_public_routes_test.cpp (adds), communityfinder_job_catalog.cpp (adds), scheduled_jobs.cpp (adds) · migration: none · depends on: CM4 4

Thin: validate, authorize, delegate. Signed-in routes read the person from `GetSession()`. Admin routes use `RequirePermission(manage_crews)`, except the digest times, which need `admin_portal`. Each new translation unit gets a **volatile anchor** in `RegisterAllEndpoints()` (`web_app.cpp`). Errors use `ErrorResponse` with an `error_code` extension, like the photo-removal endpoint. Non-member access to hidden things is a 404 (pin-down 4).

- [ ] 5.1 **Directory and membership:** `GET /api/crews` (signed out OK; listed crews only), `GET /api/crews/mine`, `GET /api/crews/<slug>`, `POST /api/crews/<slug>/join`, `.../leave`, `.../withdraw`, and `PUT /api/crews/<slug>/email` (pace and content).
- [ ] 5.2 **Agreement:** `GET /api/crews/agreement` (the current version and whether the person accepted it), `POST /api/crews/agreement`.
- [ ] 5.3 **Requests and steward tools:** `POST /api/crews` (request a crew); `PATCH /api/crews/<slug>`; `GET .../members`; `POST .../members/<id>/decide`, `.../remove`, `.../role`; `POST .../invites`, `DELETE .../invites/<id>`; `GET .../reports`; `POST /api/crews/invites/redeem`.
- [ ] 5.4 **Posts, comments and reactions:** `GET/POST /api/crews/<slug>/posts`; `PATCH/DELETE .../posts/<id>`; `POST .../posts/<id>/remove`; `POST .../posts/<id>/close`; `PUT/DELETE .../posts/<id>/reaction`; `GET .../posts/<id>/reactions`; the same for comments, without close. `GET /api/crews/reaction_kinds` lists the enabled set.
- [ ] 5.5 **Admin:** `GET /api/admin/crews?status=`, `POST /api/admin/crews/<id>/review`, `.../archive`, `.../restore`, `DELETE /api/admin/crews/<id>`; bans as full CRUD under `/api/admin/community_bans`; `GET` and `PATCH /api/admin/crews/settings`; `GET` and `PATCH /api/admin/member_digest/settings` (`admin_portal`). The reaction set is edited in Manage Data.
- [ ] 5.6 **The job routes:** `POST /api/admin/notify_crew_messages`, `/api/admin/send_member_digests` and `/api/admin/purge_removed_crew_content`, gated by `run_scheduled_jobs` like EV4's. Three rows in the helper's job catalog: the first two every 300 seconds, the third every 86,400.
- [ ] 5.7 **Tests** per endpoint file, through the honuware endpoint harness:
	- 401 signed out (except 5.1's directory), 403 for admin routes without `manage_crews` (or `admin_portal` for the digest times);
	- **404 for a non-member** on every `members_only` and `unlisted` route, including posts, comments, reactions, members and reports;
	- each `error_code` (`CONDUCT_NOT_ACCEPTED`, `NO_STEWARD`, `LAST_STEWARD`, `RATE_LIMITED`, `BANNED`, `TOO_LONG`, and the settings' range codes);
	- **no response anywhere contains an email address** (one test walks every route's payload for an `@`);
	- `ThreadPool::Shutdown()` before the database assertions.

### 6. client

**Touches:** repos: communityfinder · hot files: app.routes.ts (adds), app-access-providers.ts (adds), app-access-providers.mock.ts (adds), admin.routes.ts (adds), admin-dashboard.ts (adds), admin-area.guard.ts, site-settings.ts (adds) · migration: none · depends on: CM4 5

Check `@honuware/ui` first for every control (confirm dialog, empty states, paging) before writing one. **`hw-simple-date` for every date and time** (the LFG activity date).

- [ ] 6.1 **`CrewsAccess` seam:** interface, HTTP implementation and mock, with specs for each, added to `provideAppAccess()` in **both** `core/app-access-providers.ts` and its `.mock.ts` (CM3 §14's pattern). The mock seeds three demo crews (open, approval and announcement) with reactions on a few posts.
- [ ] 6.2 **`/crews`:** "Your crews" first (signed in), each with its email settings, then the directory. Each card shows the name, what it's attached to, and the join policy. No member counts. **Specs:** signed out sees the directory only; `unlisted` never shows.
- [ ] 6.3 **The join dialog:** the code of conduct, the 18+ attestation checkbox, and the join itself, in one step when the person hasn't accepted the current version. It says emails come weekly and where to change that. **Specs:** a `CONDUCT_NOT_ACCEPTED` refusal opens it; declining leaves nothing changed.
- [ ] 6.4 **`/crews/:slug`, the room:**
	- posts newest first with "load older";
	- a composer that switches between a post and an LFG post (title, `hw-simple-date`, spots), with the length from the settings;
	- comments under each post;
	- reactions on posts and comments: the counts, the viewer's own highlighted, a picker with the enabled set, and a tap on a count to see who (pin-down 18);
	- the author's own edit and delete (delete asks first);
	- "filled" on the author's LFG posts;
	- the email settings in the room's header: "Email me: every message · daily · weekly · never" and "Show: the first 200 characters · no words · the full text" (no content choice in a health-related crew);
	- a "Report" action on posts, comments and the crew, into CM1's flow.

	**Specs:** a non-member's 404 shows a plain "not found" page; edit shows "edited"; `stewards_only` hides the composer from members; the page sets `noindex` when `public_read`; reacting, changing and removing a reaction; each pace and content choice saves; a health-related crew offers no content choice.
- [ ] 6.5 **`/crews/:slug/manage`, the steward panel:** join requests, members (by display name; promote, demote, remove with a reason), invites (create, copy the link once, revoke), removed items, reports about the crew (without the reporter), and the crew's own settings. **Specs:** the last-steward refusal shows its message; no email or reporter name appears anywhere on the page.
- [ ] 6.6 **"Start a crew":** the request form (name, description, anchor picker for an organization, series or venue, or an anchor note; policies, `members_only` preselected). It says crews about health conditions aren't open yet. It asks whether the crew is about sobriety or recovery, which suggests the health-related mark to the reviewing admin (pin-down 21). **Specs:** the anchor rule and the `public_read` rule are checked before sending.
- [ ] 6.7 **`/admin/crews`:** requests to review (with the health-related mark), active and archived crews, bans (full CRUD), and a Settings tab with pin-down 20's crew settings and a link to the reaction set in Manage Data. A dashboard tile with a new audience, `crewAdmins` (`admin-dashboard.ts`'s `TileAudience`), and `AdminAreaGuard`'s door extended to `manage_crews` holders, like CM3 OQ24's guide curator. **Specs:** a `manage_crews`-only person sees just this tile and Manage Data, and is kept out of Users, Roles and the Events pages; each setting saves and shows its range error.
- [ ] 6.8 **Site settings** (`/admin/settings`, admins only): a "Member digest" card with the daily hour and the weekly day. **Specs.**
- [ ] 6.9 **Links in:** a "Crews" header link for signed-in people; "Join the crew" on GD8's onramp results and on an organization or series page whose crew is listed. Those last two are one-line, cross-stream additions to Stream A's and Stream B's pages; ping their owners.
- [ ] 6.10 **The offline demo** (`npm start`) runs the whole flow on the mock.

### 7. test_helper commands

**Touches:** repos: communityfinder · hot files: command_runner.cpp (adds), main.cpp (adds) · migration: none · depends on: CM4 4

- [ ] 7.1 **`create-crew --name … [--organization-id N] --steward-email …`:** an active crew with its steward, for local work.
- [ ] 7.2 **`add-crew-member --crew slug --email … [--steward] [--pace …]`.**
- [ ] 7.3 **`seed-demo-crews`:** three crews with members, posts, reactions, an LFG post and a removed comment, refusing on a database without the sample source (GD4 OQ6's rule: sample data never mixes with real data).
- [ ] 7.4 **Tests** in the existing test_helper command test style.

### 8. Launch content and seeding (content-ops)

- [ ] 8.1 **Recruit 3–5 real crews, each with a willing steward** (§1.1's last threshold). Candidates:
	- a league's players or a chorus (GD8's Freeze directory);
	- a recurring night's regulars, such as the board-gayme crowd;
	- a "New in Town" cohort for the current season;
	- "newly single" and "out later in life" (GD9 OQ5).
- [ ] 8.2 **The code of conduct, v1.** Written in GD1 §6's voice: warm, direct, no moralizing. It covers the 18+ rule, no selling or personals (pin-down 14), no outing (GD1 §6.9), what stewards and admins can do, and how to report. Counsel reviews it in §1.2.
- [ ] 8.3 **The steward guide:** a one-page how-to for the panel, response expectations, when to escalate to admins, and the no-outing rule.
- [ ] 8.4 **RT2 updates:** the terms and privacy-policy additions counsel asked for in §1.2.

### 9. Gates

**Touches:** repos: communityfinder · hot files: build_and_test.sh · migration: none · depends on: CM4 6, CM4 7

- [ ] 9.1 **Docker gate green**, with the floor raised to the new count minus 10. Windows builds and tests too. Report "Windows: N passed. Linux: M passed."
- [ ] 9.2 **Vitest green** with the count, and `ng build` for production, development and local.
- [ ] 9.3 **The live seed check** (`--recreate_database`, run by Mason) with the ten tables, the seven reactions and `manage_crews`.
- [ ] 9.4 **The manual loop**, with four accounts in separate private windows (admin, steward, member, outsider):
	1. the steward requests a crew; the admin approves it;
	2. the crew stays out of the directory until the minimum is reached through an invite link;
	3. the outsider gets "not found" on the room's URL;
	4. posts, comments, an LFG post with a date, edit, delete, close;
	5. reactions: add, change, remove, and see who reacted; switch a reaction off in Manage Data and it leaves the picker;
	6. email paces: "every message" mails within five minutes; "daily" and "weekly" arrive as one digest at the set time (set the hour near now to test); "never" sends nothing; each content choice shows what it says; a health-related crew's email quotes nothing and names no crew;
	7. the member reports a comment; the steward sees it without the reporter's name and removes it; the admin sees it in CM1's queue;
	8. a community ban takes the member out of the crew;
	9. each email arrives in an inbox, with a subject and first line that don't name the crew;
	10. on a phone as well as a desktop.
- [ ] 9.5 **A privacy check by hand:** view the page source and network responses as the member and the outsider; confirm no email address and no other crew's data appears anywhere.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

*All fourteen are decided (12/4). OQ15 is new, from Mason's note on OQ5.*

1. **What are they called?** *(Q7 sub-question, carried from the brainstorm.)*
	- **Background:** the brainstorm asked "Circles / Crews / Rooms?" and it's still open. `findyourcircle.com` and `buildyourcircle.com` are taken by others, which doesn't block a feature name.
	- **Rec: Circles.** It reads as small and personal, matches "your circles", and is already the word GD8 and GD9 use.
	- **Alternative:** Crews (sportier, fits leagues) or Rooms (plainest).
	- **What I need from you:** the name. Routes and copy follow it.
	- Mason- Circles already has baggage in this space. I like Crews tbh
	- **Decided (12/4): Crews.** The doc, its file name, routes (`/crews`, `/api/crews/*`), tables (`crews`, `crew_members`, …) and the permission (`manage_crews`) all follow. The outline's CM4 entries are renamed. GD8 and GD9 take the name when next touched.
2. **Default visibility.** *(Q7 sub-question.)*
	- **Background:** pin-down 3 offers `members_only`, `public_read` and `unlisted`.
	- **Rec: `members_only`.** It's the whole point of the model: nobody outside to perform for.
	- **Alternative:** `public_read` by default, which markets crews but gives every room an audience.
	- **What I need from you:** "members only" or your pick.
	- Mason- I like members_only be default. Let's be safe and have people choose to be more open.
	- **Decided (12/4): `members_only` by default,** the database default and preselected on the request form. A steward can widen it later.
3. **Any public-read crews at launch?** *(Q7 sub-question.)*
	- **Background:** a league posting season info wants an audience; a discussion room doesn't.
	- **Rec: announcement crews only** (`public_read` + `stewards_only`). No public-read crew where members post.
	- **Alternative:** none at launch, and add announcement crews later.
	- **What I need from you:** "announcement only", or "none".
	- Mason- I'll go with your recommendation.
	- **Decided (12/4): announcement crews only,** enforced by a CHECK (§2.1).
4. **Reactions?** *(Q7 sub-question.)*
	- **Background:** the brainstorm allowed "at most one low-heat reaction (or none at v1)".
	- **Rec: none at v1.** Even one reaction becomes a score. A comment like "count me in" does the job.
	- **Alternative:** one "thanks" reaction with no visible count, only shown to the author.
	- **What I need from you:** "none" or "one".
	- Mason- I've found reactions are really popular. I would like to allow them and have a variety of options.
	- **Decided (12/4): reactions, with a variety** (pin-down 18). The no-scoring rule still holds: counts show on each item in the room, but nothing is ordered, ranked or totaled by them, and no reaction sends email. Two tables: `reaction_kinds` (admins manage the set) and `crew_reactions`. Which reactions, and how many per person, is OQ13.
5. **The traction thresholds (§1.1).**
	- **Background:** the brainstorm's Q7 rec named 1,000 newsletter subscribers. The metrics menu's Solid column has 1,000 weekly visitors; its Sustainability row has 4 hours per week.
	- **Rec:** all four in §1.1: 1,000 subscribers, 1,000 weekly visitors for 4 weeks, curation at or under 4 hours per person per week for 4 weeks, and three groups with stewards.
	- **Alternative:** stewards alone. If three real groups ask for it and have stewards, that's the traction that matters for a feature with no cold start.
	- **What I need from you:** the numbers, or "agreed".
	- Mason- I don't really understand what you are asking me here. Can you elaborate more?
	- **Answer to Mason's question (12/4): §1.1 is the "are we ready to build this?" test.**
		- **Why it exists:** Crews are the biggest and riskiest bucket: other people's words on our site, moderation hours every week, and a second lawyer's bill. The outline puts them last (milestone M5) on purpose. §1.1 lists the signs that the site is ready, and nothing in §2–§9 starts until they're true.
		- **It's a checklist for you to tick, not code or a setting.** You'd look at the numbers, write them in §1.1 with the date, and decide.
		- **Each number answers one question:**
			- *Is there an audience?* 1,000 newsletter subscribers: people who asked to hear from us every week.
			- *Is it steady, not a launch spike?* 1,000 different visitors a week, four weeks running, from PL3's aggregate counts (nobody is tracked).
			- *Does the team have time to moderate?* Curating the site takes four hours or less per person per week, four weeks running. If curating already uses everyone's time, nobody is left to moderate.
			- *Do real groups want it?* Three real groups, such as a league, a recurring night and a newcomer cohort, each with someone willing to be its steward.
		- **Having laid it out, I'd now recommend only the last two.** A crew doesn't need site traffic, because the never-empty rule means each one starts with its own group's people. The newsletter and visitor numbers measure the guide and the calendar, not whether crews will work. What matters is that groups want crews, which justifies the lawyer's bill, and that the team has time to moderate them.
	- *Rec (revised): three groups with stewards, plus curation at or under 4 hours per person per week for 4 weeks.*
	- *Alternative:* all four, as drafted. It waits longer, and proves the site itself is established first.
	- *Alternative:* the groups alone.
	- **What I need from you now:** "groups and hours", "all four", "groups alone", or your own numbers.
	- Mason- I'll go with your recommendation but it would be nice to have an in between option. It would be nice for people to be able to subscribe to a forum and have approved people post even without a full blown everyone can comment option. What do you think?
	- **Decided (12/4): groups and hours** (§1.1). The newsletter and visitor numbers are out of the gate.
	- **Reply to the in-between idea (12/4):** I like it. In a crew where a few approved people post and everyone else subscribes, the parts that make crews risky are missing: strangers posting, arguments, and a moderation load. So it could ship before full crews, under a lighter gate. It's a design change, so it's OQ15.
6. **The never-empty minimum.**
	- **Background:** pin-down 2 keeps a new crew out of the directory until enough members join through its invite link.
	- **Rec: 5 active members**, stewards included.
	- **Alternative:** no minimum, relying on admin approval to check the group is real.
	- **What I need from you:** a number, or "none".
	- Let's make this an admin setting configurable thing and default to 5.
	- **Decided (12/4): an admin setting, 5 by default, from 1 to 25** (pin-down 20). One means the steward alone, which is "no minimum".
7. **How are members named inside a crew?**
	- **Background:** accounts have first and last names, and nothing else. Members see each other's names in a room.
	- **Rec: first name and last initial** ("Levi K."). Enough to recognize someone from the league; less to search for.
	- **Alternative:** a chosen display name per person, which needs a new column and a rule against impersonation; or full names.
	- **What I need from you:** "first name + initial", "display name", or "full name".
	- Mason- I like first names plus initials. I really hate bullshit display names and feel like it hurts building community. The idea here is that this site is to facilitate people meeting up in person.
	- **Decided (12/4): first name and last initial,** with no handles (pin-down 5). The Context now says the feature is for meeting in person.
8. **Health-adjacent crews at launch?**
	- **Background:** under MHMDA, membership in a sober or HIV-support crew is consumer health data. Pin-down 5 keeps membership private by design, but the data still exists.
	- **Rec:** **sober crews yes** (sober is already one of the guide's scenes, and membership is private). **HIV-status and other health-condition crews not at launch;** the guide links to existing support groups instead. Counsel reviews both in §1.2.
	- **Alternative:** allow all, relying on privacy-by-design; or none, sober included.
	- **What I need from you:** "agreed", "all", or "none".
	- Mason- I'll go with your recommendation.
	- **Decided (12/4): as recommended** (pin-down 21). The approving admin checks it, and the request form says so.
9. **What a moderator's removal keeps, and for how long.**
	- **Background:** an author's delete erases the text at once (pin-down 9). A moderator's removal is different: an appeal or a legal request may need what was said.
	- **Rec: keep removed text hidden for 90 days, then purge** (the §4.14 job).
	- **Alternative:** 30 days, or keep until an admin purges by hand.
	- **What I need from you:** a number of days. Counsel may override it in §1.2.
	- Mason- Let's make this admin configurable and default to 30 days.
	- **Decided (12/4): an admin setting, 30 days by default, from 7 to 365** (pin-down 20). §1.2 asks counsel whether there's a floor.
10. **Community bans: in the app, or account suspension in honuware?**
	- **Background:** pin-down 11 bans someone from CM4 (and CM1/CM2 if they adopt it) without touching sign-in. honuware's `people` table has `locked_until` for login lockouts but no suspension.
	- **Rec: the app-side `community_bans` table.** It's all CM4 needs, and a banned person can still read events and the guide, which is harmless.
	- **Alternative:** honuware account suspension (proposed ledger item **H17**): a `suspended_us` column on `people`, checked at sign-in, with an admin action. It blocks the whole account and touches knottyyoga, so it costs a cross-repo bump.
	- **What I need from you:** "app" or "H17". *(H16 went to EV5's optional service-account change, drafted the same day.)*
	- Mason- I'll go with your recommendation.
	- **Decided (12/4): in the app.** H17 is withdrawn; the outline says so.
11. **Email notifications beyond the essentials?**
	- **Background:** pin-down 13 sends only join requests, decisions and removals. With no per-post email, members only see new posts when they visit.
	- **Rec: no per-post email or digest at v1.** It keeps crew names and content out of inboxes, and it's one less thing to land in spam.
	- **Alternative:** an opt-in weekly digest per crew, with a generic subject.
	- **What I need from you:** "essentials only" or "add the digest".
	- Mason- We should have a user setting per group to choose notifications to be per message, once a day, weekly, or never. Let's default to weekly and would be nice if it was batched with other emails we do for the site if it's weekly / dailyl.
	- **Decided (12/4): each member picks per crew: every message, daily, weekly or never; weekly by default** (pin-down 13).
		- **"Batched with other emails":** daily and weekly go into one **member digest** per person (pin-down 19), with a section per crew. Anything else the site later sends members on a schedule joins it as another section.
		- **It doesn't go into the weekly newsletter.** The newsletter goes out through an outside provider (RT3), and crews' members-only words shouldn't pass through one. The digest is sent from our own server on Thursdays, the newsletter's day.
		- "Every message" goes within five minutes, by a job like CM1's.
		- The essentials still go at once, and subjects and first lines stay generic. What the body says about each message is OQ14.
12. **Pictures and links in posts?**
	- **Background:** CM3's consent and no-outing policy governs photos. A photo in a crew post raises the same questions, with less oversight.
	- **Rec: text only, with links auto-linked.** Pictures can come later under CM3's consent rules.
	- **Alternative:** one image per post with CM3's consent box.
	- **What I need from you:** "text only" or "allow images".
	- Mason- Let's go with text only.
	- **Decided (12/4): text only,** with links auto-linked (pin-down 7).

*Added 12/4 from the answers to OQ4 and OQ11.*

13. **Which reactions, and how many per person?**
	- **Background:** OQ4 brings reactions in "with a variety of options". The set lives in a table admins manage, so this only picks the starting set and the rules.
	- *Rec:*
		- **seven to start:** 👍 like · ❤️ love · 😂 funny · 🎉 celebrate · 😮 wow · 😢 sad · 🏳️‍🌈 pride. Sad is there for "I can't make it" and bad news, aimed at the news, not the person.
		- **no negative ones:** no 👎 and no 😡. The model's whole aim is no public put-downs, and a thumbs-down count is one.
		- **one per person per item,** changeable. A person can't stack five reactions on one post, which keeps reactions a quick response, not a pile-on.
	- *Alternative:* several reactions per person per item, as Slack and Discord allow.
	- *Alternative:* include 👎 or 😡.
	- **What I need from you:** "agreed", or changes to the set or the rules.
	- Mason- Agreed.
	- **Decided (12/4): as recommended.** The seven, none negative, one per person per item (pin-down 18).
14. **What do crew emails say about each message?** Every email's subject and first line are generic either way (pin-down 5), so a lock-screen preview names no crew.
	- **Background:** a digest or a per-message email is useful only if it says something. But whatever it says leaves our server for the member's inbox (often Gmail), and for a sober crew that's health-adjacent (MHMDA).
	- *Rec: who wrote it, which crew, the first 200 characters, and a link.* Enough to decide whether to open the site, and the full text stays here. The 200 becomes an admin setting (0 to 1,000).
	- *Alternative:* no words at all: "3 new posts in Board Gayme Night", with a link. It's the safest, and the least useful.
	- *Alternative:* the full text, as Google Groups and Discourse send it.
	- **What I need from you:** "first 200 characters", "no words", or "full text". Counsel reviews the choice in §1.2.
	- Mason- Let's disable it for health groups. Let's have a per group user configurable option to choose between first 200 characters, no words, or full text.
	- **Decided (12/4): each member chooses per crew, and health-related crews quote nothing** (pin-downs 13 and 21).
		- **The choices:** the first 200 characters (the default, as recommended), no words, or the full text. They're stored as `crew_members.email_content`. The 200 is an admin setting, from 50 to 1,000 (pin-down 20).
		- **"Health groups"** are crews the approving admin marks as health-related, with a new `health_related` flag on `crews`. That's sober crews today, since pin-down 21 keeps other health crews out at launch. Their emails carry no words, and their members don't get the choice.
		- **They also leave out the crew's name:** "2 new posts in one of your crews", with a link. A name like "Sober Saturdays" in an inbox says as much as a quote would, so I've read "disable it" as covering the name too.
		- Counsel still reviews the choices in §1.2.

*Added 12/4 from Mason's note on OQ5.*

15. **An in-between kind of crew: a few approved people post, and everyone else subscribes.**
	- **Background:** Mason: *"It would be nice for people to be able to subscribe to a forum and have approved people post even without a full blown everyone can comment option."* Today's design has two posting policies, and neither is that:
		- `members`: everyone posts and comments;
		- `stewards_only`: stewards post, and members still comment.
	- *Rec: yes, as a third kind of crew, and ship it first.*
		- **A new role, poster:** a member a steward approves to post, without moderation powers. A claimed organization's representative (CM1 pin-down 8) is a natural poster.
		- **`posting_policy` becomes `members` · `posters`.** Stewards always post; a `posters` crew with no posters is today's `stewards_only`.
		- **A comments switch per crew** (`comments_open`). The request form then offers three kinds:
			- **Discussion:** everyone posts and comments;
			- **Announcements:** posters post, and members comment;
			- **Bulletin:** posters post, and everyone else reads and gets email.
		- **In a bulletin, readers don't see each other.** The member list and who reacted are shown only to stewards and posters, because readers are subscribers, not a group that meets. Reactions stay on, as counts.
		- **`public_read` stays limited to crews where members can't post** (OQ3). A public bulletin is, for example, a league's season news that anyone can read and members get by email.
		- **Ship bulletins as phase 1, under a lighter gate.** A handful of named, approved people write, and nobody replies. Phase 1's gate:
			- counsel's OK, which could ride RT2's engagement rather than wait for the second one;
			- CM1's queue in use;
			- mail set up (§1.5).

			Phase 2 opens comments, member posting and looking-for-group, under the full §1 (groups and hours). Most of the build is phase 1: tables, membership, posts, reactions, email, the digest and admin. Phase 2 is mainly comments, member posting and LFG.
	- *Alternative:* the third kind, but in one phase, behind the full §1 gate.
	- *Alternative:* not now. Stewards-only announcement crews already cover a league's news, and posters can come later.
	- **What I need from you:** "two phases", "one phase" or "not now". With two phases, I'll split §1 into a phase-1 gate and a phase-2 gate, and add phase 1's questions to RT2's counsel list in the outline.

# Change Log

- **12/4/2026 (v0.1)** — Initial draft, from Mason's ask for docs for the buckets that had none.
	- **Built from:** the outline's CM4 blurb and M5 milestone; the brainstorm's "Circles, not forums" (Q7), Pillar 5, Q6 labor model, Q9 counsel timing and the MHMDA and §230 research; GD1 §6 (voice) and §8 (listing policy); and the real code (accounts, roles and permissions, the admin dashboard and `AdminAreaGuard`, the photo-removal rate limiter and mail).
	- **The shape:** §1 is the go/no-go (traction, counsel, moderation staffing, design review, prerequisites), and every build section waits on it.
	- **The design:** seven tables (the brainstorm sketched four; reports belong to CM1's queue), server-side visibility with 404s for non-members, a code of conduct with an 18+ attestation, text-only posts, looking-for-group as a post kind, private member lists, generic email subjects, and an app-side community ban.
	- **Carried, not decided:** the four Q7 sub-questions (OQ1–4). Twelve open questions in all.
	- **honuware:** none needed. **H17** (account suspension) is proposed only if OQ10 picks it.
- **12/4/2026 (v0.2)** — **Mason's answers: eleven decided, OQ5 explained and still open, OQ13 and OQ14 new.**
	- **OQ1, renamed to Crews** throughout: the doc and its file (was "Bucket CM4 — Circles & looking-for-group"), routes, tables and `manage_crews`. The outline's links and CM4 entries follow.
	- **OQ4, reactions:** pin-down 18, `reaction_kinds` and `crew_reactions` (§2.6–2.7), `ReactionHelper` (§4.8), routes (§5.4) and the room (§6.4).
	- **OQ11, email per crew:** an `email_pace` on each membership (weekly by default), an every-message job, and a new **member digest** (pin-down 19, §2.10, §4.10–4.11) that batches daily and weekly email into one per person, from our own server, never through the newsletter's provider.
	- **OQ6, OQ9, and Mason's settings rule:** pin-down 20's table: the listing minimum (5), removal retention (30 days), the rate limits, the lengths, and the digest times, on `/admin/crews` and Site settings (§4.13, §6.7–6.8).
	- **OQ2, OQ3, OQ7, OQ8, OQ12:** as recommended. A CHECK now allows `public_read` only for announcement crews. Health-condition crews are pin-down 21.
	- **OQ10:** bans stay in the app. H17 is withdrawn.
	- **CM1 landed, so §4.12 is concrete:** crew reports are three new target types and a `conduct` kind on CM1's `listing_reports`, worked by `manage_crews` holders. Stewards see their crew's reports without the reporter's name. The rate limiter is CM1's `Feedback::VisitorRateLimiter` rather than a new shared class.
	- **OQ5:** explained, with a revised recommendation: the groups-and-stewards check plus the team-hours check, without the newsletter and visitor numbers.
	- Ten tables now (seven, plus `reaction_kinds`, `crew_reactions` and `member_digest_stamps`) and three scheduled jobs.
- **12/4/2026 (v0.3)** — **OQ5, OQ13 and OQ14 decided; OQ15 new.**
	- **OQ5:** §1.1's gate is now three groups with stewards, plus the team-hours check. The newsletter and visitor numbers are gone, and so is the need for PL3's analytics.
	- **OQ13:** the seven reactions, as recommended.
	- **OQ14:** each member picks, per crew, what emails say (`crew_members.email_content`: the first 200 characters, no words, or the full text). The excerpt length is an admin setting. A new `health_related` flag on `crews`, set by admins, makes a crew's emails quote nothing and leave out its name.
		- Pin-downs 5, 8, 13, 20 and 21 follow, along with §1.2, §2.1–2.2, §4.4–4.5, §4.10, §5.1, §6.2, §6.4, §6.6–6.7 and §9.4.
	- **OQ15**, from Mason's in-between idea: a bulletin kind of crew (approved posters, no comments), possibly shipped first under a lighter gate. Pin-down 3 points to it; nothing else changes until it's decided.
