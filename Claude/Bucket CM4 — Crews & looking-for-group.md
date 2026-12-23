---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.4
tags:
---

# Bucket CM4 — Crews & looking-for-group

**Track:** CM — Community · **Size:** L · **Stream:** D (owner: Mason / John-Michael with delegation, per the outline)
**Needs:**
- **PL5 Phase 1**, so a slot can build and walk CommunityFinder.
- CM1 (built): the rate limiter, the queue page and the paced-email job. GD2's organizations and EV1's series and venues (built), which crews attach to.
- **Before it's turned on, not before it's built:** the go/no-go in Your steps (demand, counsel, moderators, the design review, RT2's pages, and mail that reaches inboxes).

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

Brainstorm Q9's rec is a second counsel review before any UGC feature. It still awaits Mason's "agreed" there. Your steps assume it.

# Status

- **Built:** nothing yet.
- **Left:** four phases. 1: crews and membership. 2: the room. 3: moderation and safety. 4: notifications and the digest.
- **Off until you say so:** everything ships behind **Crews** on Site settings, which is **Off**. Off, no route, link or email shows that crews exist.
- **Decided:** fourteen of fifteen open questions. OQ15 (bulletins) has no answer yet, so it's built as a choice on each crew, and the setting can open bulletins alone.
- **Waits on Mason, before turning it on:** the go/no-go, in Your steps.

# Scope

**In:**
- one setting over the whole feature, off by default;
- crews of three kinds (discussion, announcements, bulletin), the directory, joining, invites, the code of conduct, and steward and administrator tools;
- posts, comments, reactions and looking-for-group;
- reports, removal, bans, and erasing removed text;
- email at each member's pace, and the member digest;
- test helper commands and the offline demo.

**Out:**
- **CM1's reports and queue.** Crew reports have their own table, and show as one more tab on CM1's page for `manage_crews` holders;
- **personals, dating and hookup posts**, at any point in this bucket (the FOSTA bright line, pin-down 14);
- **a site-wide looking-for-group board.** LFG is a post kind inside a crew;
- **images, video and embeds in posts** (OQ12: text only);
- **direct messages** between members. A DM system is a stranger-contact channel, which the model removes on purpose;
- **public profiles.** There are none, so membership is never shown outside the room;
- **open crew creation.** Every crew is admin-approved;
- **crews about HIV status or other health conditions** at launch (OQ8). Sober crews are in;
- **account suspension in honuware** (OQ10: bans are app-side, so H17 is withdrawn);
- **account deletion and data export**, beyond what CM4's own tables need. RT2 Phase 2 builds those; until then an administrator handles a request by hand;
- **push notifications.**

# Design pin-downs

1. **No global feed, anywhere.** There is no endpoint that lists posts across crews. There is no search over posts. There are no follower or view counts. A room lists its posts newest first, and nothing else orders them. Reaction counts show on each item inside the room, and nothing is ever ranked, sorted or totaled by them (pin-down 18).
2. **Never empty, enforced on the server:**
	- A crew starts as a **request** from a signed-in person, who becomes its first steward.
	- It must be **attached to a real-world thing:** an organization, a series or a venue or an anchor note for things with no row, such as a cohort. The link is its own table: deleting a venue must not delete the crew that meets there.
	- An admin approves it. Approval needs at least one active steward who has accepted the current code of conduct.
	- It then stays **out of the directory** until it has a minimum number of active members, stewards included: **5 by default, an admin setting from 1 to 25** (OQ6). Until then the steward brings in the existing group with an invite link.
	- **A crew always has a steward.** The last steward can't leave or be demoted. They hand over first, or an admin steps in. Deleting or merging an account can still leave a crew with none: it's then flagged "Needs a steward", and nobody joins or posts until an administrator names one.
3. **Kind, visibility and join policy are per crew,** each a CHECK-constrained column:
	- `visibility`: **`members_only` (the default, OQ2)** · `public_read` · `unlisted`;
	- `join_policy`: `open` · `approval` · `invite`;
	- `kind` (OQ15's recommendation; it replaces `posting_policy`):
		- `discussion`, the default: every member posts and comments;
		- `announcements`: stewards and posters post, members comment;
		- `bulletin`: stewards and posters post, nobody comments, and readers don't see each other.
	- A **poster** is a member a steward lets post, with no moderation powers.

	- **`public_read` is for announcement and bulletin crews only** (OQ3): a league posting season info. A CHECK refuses it for a discussion crew, and for one that ever was, so members' old posts can't be opened to the public by a change of kind.
	- A `public_read` page carries `noindex`. Comments and reactions are shown to members only.
	- **Adult-topic crews may not be `public_read`.**
	- Mason (OQ2): *"Let's be safe and have people choose to be more open."* A steward can widen visibility later; it never starts wide.
4. **Every read is checked on the server,** in business_logic, never in the client. A non-member asking for a `members_only` or `unlisted` crew, or anything inside it, gets **404, not 403**, so a crew's existence doesn't leak. A hidden crew and a made-up address answer the same, byte for byte.
5. **Privacy by construction:**
	- **Emails are never shown to anyone,** stewards included. Stewards manage members by display name.
	- **The member list is visible only to that crew's members** (in a bulletin, only to its stewards and posters) and to site admins with `manage_crews`. It's never public. Nothing outside the room says who belongs to it.
	- **The directory shows no member counts.** A "3 members" label on a sober crew can identify people, and counts are a vanity metric the model avoids.
	- **Display names are first name plus last initial** ("Levi K."; OQ7), from the account's names. There's no separate handle.
	- **Who reacted** is shown only inside the room, like everything else there.
	- **Every email's subject and first line are generic** ("New messages on Beyond the Freeze"), so a lock-screen preview never names a crew. The crew is named further down the body, except in a health-related crew's email, which never names it (pin-downs 13 and 21).
	- **No analytics on crew activity** beyond aggregate server-side counts (posts per week, active crews). Nothing per person.
6. **Adults only.** Before a first join or crew request, a person accepts the **code of conduct** and **attests they're 18 or older**. One acceptance per person per code-of-conduct version, stored with the time. A new version asks again on the next action. The account must have a verified email (`email_verified_at`). Washington has no age-verification law as of mid-2026, so an attestation matches the site's 18+ posture (GD1 §6.7). Counsel confirms (Your steps).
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
	- **A moderator's removal hides** the item and records who, when and why. The text is kept for appeals and legal requests, then purged: **30 days by default, an admin setting from 7 to 365** (OQ9). Counsel may set a floor.
	- **Archiving a crew** makes it read-only for its members and takes it out of the directory. The house rule is close, don't delete; only an admin hard-deletes a crew, which cascades.
10. **Moderation has three layers:**
	- **Stewards** handle their room: join decisions, removals, invites.
	- **Members report** a post, a comment or a whole crew. The crew's stewards see reports about their room, and so do admins, on a **Crew reports** tab of the Feedback page. Stewards never see who reported. A report about the crew itself, or about a steward's own words, goes to admins only.
	- **Site admins** (`manage_crews`) backstop everything, act on the queue, and apply **community bans**.
11. **A community ban blocks all CM4 actions** (and, if CM1 and CM2 adopt it, theirs). It doesn't block sign-in. It's an app-side table checked by business_logic (OQ10). A banned person's memberships end; their posts stay unless a moderator removes them. The ban is checked by itself on every action, not only through membership.
12. **Rate limits per person** on posts, comments, join requests and crew requests. CM4 reuses CM1's `Feedback::VisitorRateLimiter` (CM1 §3.1), keyed by person. The limits are admin settings (pin-down 20), read on each check. In memory and per process is enough for one server; PL3's per-IP limits are separate.
13. **Email** (OQ11).
	- **The essentials go at once,** whatever a member's setting:
		- a join request, to the crew's stewards;
		- the decision, to the requester;
		- a removal notice, to a removed member;
		- a crew decision, to its requester.
	- **New posts and comments follow each member's setting, per crew:** "Email me: every message · daily · weekly · never". **Weekly by default.** It's set on the crew's page and in "Your crews", and every email links to it.
		- **Every message:** one email per new post or comment, sent within five minutes by a job like CM1's. Nobody waits on email while posting.
		- **Daily and weekly:** folded into the **member digest** (pin-down 19): one email per person with every crew on that pace in it.
		- **Never:** nothing. The member sees new posts when they visit.
	- Nobody is emailed their own posts or comments. Reactions never send email.
	- **What an email says about each message is the member's choice too, per crew** (OQ14):
		- **the first 200 characters** (the default; the length is an admin setting, pin-down 20);
		- **no words:** who posted, in which crew, and a link;
		- **the full text.**
	- **A health-related crew's emails carry no words and don't name the crew** (pin-down 21). Its members get no content choice.
	- Sent through `::Mail::MailHelper`, From from `::Mail::LoadSenderAddress`, bodies built with `FormatString` and `NormalizeCrLf`, like the photo-removal mail. Use whatever mail-branding API is pinned when this is built.
	- A send failure is logged and never blocks the action. For the paced emails, the stamp still moves forward and an admin alert is recorded, as CM1 does.
14. **No commerce, no personals.** The code of conduct bans selling, paid services, sex for anything, and hookup solicitation. A reported item is removed. LFG is for activities ("two more for doubles on Saturday"), never dates. This is the FOSTA/SESTA bright line.
15. **Looking-for-group is a post kind,** `looking_for_group`, inside a crew. It adds:
	- an optional activity date and time (`hw-simple-date`);
	- an optional "spots wanted" number;
	- a filled/closed state the author sets.

	It reads as closed the day after its date. Closed LFG posts stay readable in the room.
16. **Namespaces** (outline Contract 5): Stream D owns `/crews/*`, `/api/crews/*`, `/api/admin/crews/*`, `/api/admin/member_digest/*` and the `manage_crews` permission. Its shared-file edits are one-line, alphabetized additions to `web_app.cpp`, the CMakeLists, `app.routes.ts`, the scheduler's job catalog and the app permission seed (Contract 4). CM1's queue page gains one tab. `/api/site_features` is new and names no feature that's off.
17. **The directory is readable signed out,** once Crews is on. It shows names, descriptions and what each crew is attached to, which markets the feature. Everything inside a crew needs a signed-in member. `unlisted` crews never appear.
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
	- One job, `send_member_digests`, runs every five minutes and sends whichever digests are due. Each person's last daily and weekly moment is stamped, sent or not, so a late run never sends twice and a quiet morning isn't sent later.
	- A section can't set the subject or the first line. The digest owns both.
20. **The settings.** Mason's rule: numbers like these are admin settings with a sensible default, so they can change with use and without code.

	| Setting | Default | Range | Where |
	|---|---|---|---|
	| Crews | Off | Off, Bulletins only, All crews | Site settings |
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

	- The crew settings need `manage_crews`. **Crews** and the digest times are site-wide, so they need `admin_portal`.
	- Each length's database CHECK holds the top of its range, not the default. Shortening a limit applies to new and edited text only.
	- The reaction set is a table, not a setting (pin-down 18).
21. **Health-adjacent crews** (OQ8).
	- **Sober crews are in.** Sober is already one of the guide's scenes, and membership is private (pin-down 5).
	- **Crews about HIV status or other health conditions aren't, at launch.** The guide links to existing support groups instead.
	- The admin approving a request checks this, and the request form says so. Counsel reviews both.
	- **The approving admin marks a sober crew as health-related** (`health_related`). The request form asks, and the admin decides. Its emails quote nothing and don't name the crew: "2 new posts in one of your crews", with a link to `/crews`, since the crew's own address gives its name (OQ14). Only an admin can change the mark.
22. **One setting, off by default.**
	- **Off:** every crew route is a plain 404, `/crews` is an unknown address, and no link, tile, tab, sitemap entry or email mentions crews. Only the **Crews** card on Site settings shows, to administrators.
	- **Bulletins only:** crews of the other two kinds behave as if it were off. This is OQ15's lighter first step.
	- **All crews:** everything.
	- Turning it off again hides crews and keeps their contents. Removed text is still erased on time.
23. **Private in the database's own tools too.** Crew tables join no admin list, so Manage Data can't show who is in a sober crew, not even to a developer. v0.3 listed them there. Administrators work from `/admin/crews`.

# Implementation plan

Four phases, in order. Everything ships behind one setting, **Crews**, which is **Off** (pin-down 22). These rules hold in every phase:

- **Off means gone.** Every crew route answers the plain 404 body to everyone, administrators included. No page, link, tile, tab or email mentions crews. The only trace is the **Crews** card on Site settings, for administrators.
- **Private tables.** No crew table joins an admin list (`admin_top_level_tables`, nested, `admin_table_permissions`, `allowed_tables`), so Manage Data and the generic routes can't read one.
- **No identity leaves the server.** No answer carries an email address or a `person_id`. (`person_id` also opens a person's photo, through honuware's `get_scaled_photo`.) Members are known by `member_id`, the id of their `crew_members` row.
- **Owner and actor columns differ.** A column saying whose row it is (`person_id`, `author_person_id`) is a foreign key that cascades. A column saying who acted (`…_by_person_id`) is a plain id, so deleting an administrator's account never deletes a crew they approved.
- **Plain unique constraints only.** honuware's account merge refuses a unique index on a person column that has a `WHERE`. If PL5 Phase 2 has merged, its merge coverage test must pass with each new table.

**Already built, and used here** (CM1, AD1, EV4): `Feedback::VisitorRateLimiter`, the settings pattern (`feedback_settings.h`), the queue page (`pages/admin/admin-feedback.ts`), the every-five-minutes mail job (`feedback_notifications.cpp`) and the job catalog.

### Phase 1 — Crews and membership

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), app.routes.ts (adds), admin.routes.ts (adds) · migration: app · depends on: PL5 1

A member can ask to start a crew, an administrator approves it, and its steward brings people in with an invite link. Once enough have joined, it's listed at `/crews`, where others can join or ask to. The room itself is empty until Phase 2: it shows the description and the members. All of it needs **Crews** on Site settings, which is off.

#### 1.1 Schema
- [ ] **`crews`** (`db_schema/crews.{h,cpp}`):
  - `id`; `slug` (unique, null until approved); `name` (1 to 100); `description` (1 to 2,000);
  - `kind`, CHECK (`discussion`, `announcements`, `bulletin`), default `discussion` (OQ15);
  - `visibility`, CHECK (`members_only`, `public_read`, `unlisted`), default `members_only`; `join_policy`, CHECK (`open`, `approval`, `invite`), default `approval`;
  - `had_discussion` (true once the crew has ever been a discussion), `adult` and `health_related` (default false); `anchor_note` (1 to 200, never empty);
  - `status`, CHECK (`requested`, `active`, `archived`, `rejected`), default `requested`;
  - `requested_by_person_id`, `reviewed_by_person_id` (plain ids), `reviewed_us`, `review_notes`, `created_us`, `updated_us`;
  - CHECKs: `public_read` never with `had_discussion`, so members' old posts can't be opened to the public by changing the crew's kind; `had_discussion` true whenever the kind is `discussion`; `public_read` never with `adult`; an `active` or `archived` crew has a slug.
- [ ] **`crew_anchors`**: `id`, `crew_id` (foreign key, unique), and exactly one of `organization_id`, `series_id`, `venue_id` (foreign keys). It's a separate table because honuware's foreign keys always delete their children: with the column on `crews`, a curator deleting a venue would delete the crew and everything said in it. The crew keeps the name in `anchor_note`.
- [ ] **`crew_members`**: `id`; `crew_id` and `person_id` (foreign keys, a unique constraint on the pair); `role`, CHECK (`member`, `poster`, `steward`); `status`, CHECK (`requested`, `active`, `removed`); `requested_us`, `joined_us`, `decided_by_person_id`, `decided_us`, `removal_reason`; and, for Phase 4, `email_pace`, CHECK (`every_message`, `daily`, `weekly`, `never`), default `weekly`, `email_content`, CHECK (`excerpt`, `none`, `full`), default `excerpt`, and `told_through_us`.
- [ ] **`crew_invites`**: `id`, `crew_id`, `token_hash` (unique; never the token), `created_by_person_id`, `created_us`, `expires_us`, `max_uses`, `use_count`, `revoked_us`.
- [ ] **`community_agreements`**: `id`, `person_id`, `conduct_version`, `adult_attested` (CHECK true), `accepted_us`; unique on (`person_id`, `conduct_version`).
- [ ] **The permission `manage_crews`** in the app permission seed, granted to Administrator, with no table grants.
- [ ] All five tables are in `MakeAppTables` and `AppTableCreationOrder`, and in no admin list. `PrivateAppTables()` in `create_app_tables.h` names them (CM2 Phase 2 adds that function; add it here if it isn't there). `RegistersEveryAppTableWithTheAdminEditor` and `DescribesEveryColumnOfEveryAppTable` skip the tables it names, and `CreateAppTablesTest.PrivateTablesAreInNoAdminList` checks each is in none.
- [ ] **The app migration** (the build claims the number) `…_crews`: the five tables and the permission. Test: `AppMigrationsTest.CrewsMigrationRunsTwice`.
- [ ] Tests, `CrewsSchemaTest`: every CHECK; both unique pairs; `DeletingAVenueKeepsItsCrew` (and an organization, and a series); `DeletingTheApproverKeepsTheCrew`; deleting a crew deletes its members, invites and anchor; deleting a person deletes their memberships and agreements; `UniqueIndexesArePlain`.

#### 1.2 Table helpers
- [ ] `TableHelpers::Crews`, `CrewMembers`, `CrewInvites` and `CommunityAgreements`, typed CRUD, including `CrewMembers::CountActive`, `CountActiveStewards` and `CrewInvites::Redeem` (one conditional update, so two people can't share the last use). Tests: `CrewsTableTest`, `CrewMembersTest`, `CrewInvitesTest`, `CommunityAgreementsTest`; counts ignore `requested` and `removed`; an expired, revoked or used-up invite doesn't redeem.

#### 1.3 Business logic (`business_logic/crews/`)
- [ ] **`crew_mode`**: the setting `crews_mode`, `off` (default), `bulletins` or `all`. A missing or unknown value is `off`. With `bulletins`, a crew of another kind behaves in every way as if the setting were off. Tests: `CrewModeTest`.
- [ ] **`crew_settings`**, on the model of `feedback_settings`: members before a crew is listed (5; 1 to 25), join requests per person per day (5; 1 to 50), crew requests per person per day (1; 1 to 10). Tests: `CrewSettingsTest`, with the defaults, bad stored values and each end of each range.
- [ ] **`crew_access`**: pure functions `CanSeeCrew`, `CanSeeMembers`, `CanPost`, `CanComment`, `CanReact`, `CanReadPosts`, `CanModerate` over the crew, the mode and the viewer. Test: `CrewAccessTest.EveryViewerAgainstEveryCrew`, a table over kind × visibility × mode × viewer (signed out, member elsewhere, requested, member, poster, steward, removed, administrator).
  - In a `bulletin`, only stewards, posters and administrators see the member list.
- [ ] **`agreement_helper`**: the code of conduct's text and version in one file (`conduct_text.h`), and `RequireAccepted`, which refuses with `CONDUCT_NOT_ACCEPTED`. A new version asks again. The draft covers: 18 and over, no outing anyone, no selling, paid services or personals, looking-for-group is for activities, what stewards and administrators can see and do, how long removed text is kept, how to report. Tests: `CrewAgreementTest`.
- [ ] **`crew_helper`**:
  - `RequestCrew` (confirmed email, agreement, daily limit; the requester becomes the active steward);
  - `ReviewCrew` (approve with a slug and the health-related mark, or reject with a note; approval refuses with `NO_STEWARD` when no active steward has accepted the current code). The slug is checked only here, so asking for a taken name never tells a member that a hidden crew has it;
  - `UpdateCrew` (stewards: description, kind, visibility, join policy, anchor; administrators also name, `adult` and `health_related`), `ArchiveCrew`, `RestoreCrew`, `DeleteCrew`;
  - `IsListed`: active, not `unlisted`, allowed by the mode, and at the minimum.
- [ ] **`membership_helper`**: `Join`, `WithdrawRequest`, `DecideRequest`, `Leave`, `RemoveMember`, `SetRole`. A removed member can't rejoin unless a steward adds them back. The last steward can't leave, be demoted or be removed (`LAST_STEWARD`), and two stewards leaving at once can't both succeed (the crew's row is locked).
- [ ] **A crew can still lose its last steward,** when their account is deleted or merged. It then shows "Needs a steward" on `/admin/crews`, nobody can join, and an administrator names one.
- [ ] **`invite_helper`**: create (a random token, returned once; the hash is stored; 14 days and 25 uses unless the steward changes them, up to 90 days and 100), revoke, redeem.
- [ ] **Names:** `CrewDisplayName` gives the first name and last initial ("Levi K."). It's the only place a crew answer gets a name.
- [ ] Logs hold ids and codes only: no crew name, no member name, no invite token.
- [ ] Tests, `CrewHelperTest`, `CrewMembershipTest` and `CrewInviteHelperTest`: each refusal code; the steward rule on every path; the listing flips at the minimum and when the setting changes; `public_read` refused for a discussion crew, one that used to be (`WAS_DISCUSSION`), and an 18+ crew; a steward can't change `health_related`.

#### 1.4 Endpoints
- [ ] **`GET /api/site_features`**, public: `{"features": []}`, with `"crews"` in the list only when the mode isn't off. **`GET` and `PATCH /api/admin/site_features`** (`admin_portal`) read and save `crews_mode`.
- [ ] **Members:** `GET /api/crews` and `GET /api/crews/<string>` (public); `GET /api/crews/mine`; `GET /api/crews/policy`; `GET` and `POST /api/crews/agreement`; `POST /api/crews`; `POST /api/crews/<string>/join`, `/leave`, `/withdraw`; `POST /api/crews/invites/redeem`.
- [ ] **Stewards:** `PATCH /api/crews/<string>`; `GET /api/crews/<string>/members`; `POST /api/crews/<string>/members/<int>/decide`, `/remove`, `/role`; `GET` and `POST /api/crews/<string>/invites`; `DELETE /api/crews/<string>/invites/<int>`.
- [ ] **Administrators** (`manage_crews`): `GET /api/admin/crews?status=`; `PATCH` and `DELETE /api/admin/crews/<int>`; `POST /api/admin/crews/<int>/review`, `/archive`, `/restore`, `/steward`; `GET` and `PATCH /api/admin/crews/settings`.
- [ ] **What an outsider learns:**
  - a listed crew's card (name, description, anchor, kind, join policy, 18+ mark) is public;
  - an unlisted crew, one under the minimum, a requested, rejected or archived one, and a slug nobody has: the same 404, byte for byte;
  - inside routes answer 401 signed out for any slug, and that same 404 to a signed-in non-member. A listed crew's member list is a 404 too.
- [ ] Every crew answer, a refusal included, carries `Cache-Control: no-store`. No answer, page or card gives a member count to a non-member.
- [ ] **The off check runs before sign-in.** So the signed-out census, which runs with crews off, gets 404 rather than 401: list each signed-in crew route in `app_public_routes_test.cpp` with the reason "404 while crews are off; the matrix checks 401 with them on". The matrix's seed function turns the mode to `all`, and each row still says `SignIn` for a signed-out caller. Anchors for each file.
- [ ] Tests, `CrewsEndpointTest`, `AdminCrewsEndpointTest`, and:
  - `CrewsOffTest.EveryCrewRouteIsNotFound`: walks every registered route with `crews` in its rule, as each caller, with the setting off. A new route is covered without touching the test;
  - `CrewsOffTest.BulletinsModeHidesOtherKinds`;
  - `CrewPrivacyTest.HiddenCrewAnswersLikeAMadeUpSlug`: compares status, headers and body;
  - `CrewPrivacyTest.NoAnswerCarriesAnEmailOrAPersonId`: walks every crew route's answer as each caller, for an `@` or a `person_id`;
  - `CrewPrivacyTest.GenericRoutesRefuseCrewTables`: honuware's generic read and write refuse each table, to an administrator who is also a developer.

#### 1.5 UI
- [ ] **`core/crews-access/`** (interface, HTTP, mock) in both `app-access-providers` files. A `SiteFeatures` service reads `/api/site_features` and treats any failure as off. The mock has crews on, with one crew of each kind.
- [ ] **Off:** a guard on `/crews` and `/admin/crews` does what an unknown address does (goes home). No header link, dashboard tile, or link on another page.
- [ ] **`/crews`**, linked as **Crews** in the header for signed-in members: "Your crews" (with **Waiting for approval** and **Asked to join**), then the directory, by name. An 18+ crew's card sits behind the site's 18+ gate. No member counts. Empty: "No crews are listed yet."
- [ ] **`/crews/:slug`**: the card, the join button for its policy (**Join**, **Ask to join**, or "Invite only"), and for members the description, the member list and **Leave**. Not found: "We can't find that page. If someone invited you, sign in and use their link." It's the same page for a hidden crew and a made-up one.
- [ ] **The code of conduct dialog,** before a first join or request: the text and "I'm 18 or older, and I'll follow this". Closing it changes nothing. The text is also at `/crews/code-of-conduct`.
- [ ] **`/crews/join/:token`**: signed out, it goes to sign in and back; then the dialog, then the crew. A bad link says "This invite doesn't work any more. Ask for a new one."
- [ ] **`/crews/start`**: name, description, what it's attached to (an organization, a series, a venue, or words), kind (each explained in a line), who can see it (**Members only** picked), how people join, 18+, and "Is this crew about sobriety or recovery?". It says: "Crews about HIV status or other health conditions aren't open yet. The guide lists support groups."
- [ ] **`/crews/:slug/manage`** for stewards: requests, members (**Make a steward**, **Make a poster**, **Remove**), invites (the link shows once, with **Copy**), and the crew's settings.
- [ ] **`/admin/crews`** for `manage_crews`: requests, active and archived crews, **Needs a steward**, and a Settings tab. A dashboard tile for `manage_crews` holders; `AdminAreaGuard` lets them into that page and no other.
- [ ] **Site settings:** a **Crews** card with **Off**, **Bulletins only** and **All crews**. Leaving **Off** asks: "Turn this on only after the go/no-go in the plan."
- [ ] An organization's and a series' page shows **Join the crew** when its crew is listed.
- [ ] Vitest specs: off, each join policy, the dialog, the not-found page, the last-steward message, the guard, no email address in any rendered page.

#### 1.6 Walkthrough
On a blank seeded database with `--populate_sample_data`. The test helper gains `create-member --first_name --last_name --email [--days_old N]` unless it has one by now. Make Ana Ruiz, Ben Cole and Cal Dunn.

**Part A: off**
- A1. In Mason's window, sign in and look at the header and `/admin`.
  - Expect: Nothing mentions crews.
- A2. Open `/crews`.
  - Expect: The home page, as for any address that doesn't exist.

**Part B: starting one**
- B1. Open **Site settings**. On the **Crews** card pick **All crews**, confirm, and save.
  - Expect: The header has a **Crews** link.
- B2. In Ana's window, sign in, open **Crews**, then **Start a crew**. Name it `Eastlake Morning Miles`, attach it to **Eastlake Run Club**, pick **Discussion** and **Ask to join**, and send. Accept the code of conduct when it asks.
  - Expect: "Your crews" lists it as **Waiting for approval**.
- B3. In Mason's window, open `/admin/crews`, open the request, and approve it. On the Settings tab, set **Members before a crew is listed** to 2 and save.
  - Expect: It's active. Signed out in a third window, `/crews` doesn't list it.
- B4. In the third window, open `/crews/eastlake-morning-miles`, then `/crews/no-such-crew`.
  - Expect: The same page, word for word.

**Part C: joining**
- C1. In Ana's window, open the crew's **Manage** page, create an invite and copy the link.
  - Expect: Leaving the page and coming back, the link isn't shown again.
- C2. In Ben's window, sign in, open the link and accept the code of conduct.
  - Expect: Ben is in, and sees "Ana R." and "Ben C.", with no email address.
- C3. In Cal's window, sign in and open `/crews`.
  - Expect: The crew is listed now, with no member count.
- C4. Click **Ask to join**. In Ana's window, approve Cal.
  - Expect: Cal's page lists the crew under "Your crews".
- C5. In Ana's window, click **Leave**.
  - Expect: It refuses: "You're the last steward. Make someone else a steward first."
- C6. In Cal's window at 390×844, open the crew.
  - Expect: Everything fits, and nothing scrolls sideways.

#### 1.7 Decisions
- One setting with three positions, so bulletins can open first. (setting: Crews, default Off)
- A crew's kind is picked per crew: discussion, announcements or bulletin (OQ15's recommendation). (setting: kind on each crew, default Discussion)
- A crew's link to a venue, group or series is its own table. (setting: none, an engineering choice)
- A signed-out visitor gets 401 on inside routes for any slug, which says nothing about the crew. (setting: none, an engineering choice)
- The listing minimum and daily limits. (setting: the Settings tab, defaults 5 members, 5 joins and 1 crew request)
- Invite links last 14 days and 25 uses. (setting: per invite)

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*Crew*:*CommunityAgreements*:CreateAppTablesTest*` passes. The tests cover:
  - with the setting off, every crew route is a 404 for every caller;
  - a hidden crew answers exactly like a made-up slug;
  - no answer carries an email address or a person id;
  - deleting a venue, or the administrator who approved it, leaves the crew.
- C3 *(judge, hard)* With **Crews** off, nothing a member, a visitor or a curator can reach shows that crews exist: no route, link, page, tile, tab, sitemap entry or email. Only the Site settings card does, and only to administrators.
- C4 *(judge, hard)* No one outside a crew can learn who is in it, how many are, or that a hidden crew exists, from any answer (its status, headers or words), a log line, or a page they can open without `manage_crews`.
- C5 *(command)* `communityfinder_tests --gtest_filter=RouteCensus*:*PublicRoutes*` passes. Each new route has a matrix row, checked with crews on.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — The room

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds) · migration: app · depends on: CM4 1, PL5 1

Members can post in their crew, comment, react, and look for people to join an activity. Who may post and comment follows the crew's kind. Posts show newest first and nothing else orders them. It's all still behind **Crews**, which is off.

#### 2.1 Schema
- [ ] **`crew_posts`**: `id`, `crew_id`, `author_person_id` (both foreign keys), `kind`, CHECK (`post`, `looking_for_group`), `title` (200 at most, only on looking-for-group), `body` (1 to 10,000), `activity_us` and `spots_wanted` (null, or 1 to 99), `closed`, `status`, CHECK (`visible`, `removed`), `removed_by_person_id`, `removed_us`, `removed_reason`, `created_us`, `edited_us`. An index on (`crew_id`, `created_us`).
- [ ] **`crew_comments`**: `id`, `post_id`, `author_person_id`, `body` (1 to 4,000), and the same status, removal and time columns.
- [ ] **`reaction_kinds`**, like `categories`: `slug` (unique), `emoji`, `label`, `sort_order`, `enabled`, times. Seeded with 👍 like, ❤️ love, 😂 funny, 🎉 celebrate, 😮 wow, 😢 sad, 🏳️‍🌈 pride.
- [ ] **`crew_reactions`**: `id`, `person_id`, `post_id` or `comment_id` (exactly one), `reaction_kind_id`, times. Plain unique constraints on (`person_id`, `post_id`) and (`person_id`, `comment_id`).
- [ ] All four are private tables. The app migration `…_crew_room`; test `AppMigrationsTest.CrewRoomMigrationRunsTwice`, which also checks a reaction an administrator deleted doesn't come back.
- [ ] Tests, `CrewRoomSchemaTest`: each CHECK and ceiling; one reaction per person per item; deleting a crew, a post, a person or a reaction kind takes what hangs from it.

#### 2.2 Table helpers
- [ ] `CrewPosts` (with `ListForCrew(crewId, before, limit)`, paged by time then id), `CrewComments`, `ReactionKinds`, `CrewReactions` (with `CountsForItems`, one query a page). Tests: `CrewPostsTest`, `CrewCommentsTest`, `ReactionKindsTest`, `CrewReactionsTest`; paging is stable when two posts share a time.

#### 2.3 Business logic
- [ ] **Five more settings:** posts per person per hour (10; 1 to 100), comments per person per hour (30; 1 to 300), post length (4,000; 500 to 10,000), comment length (1,000; 100 to 4,000), looking-for-group title length (120; 40 to 200). Tests in `CrewSettingsTest`.
- [ ] **`post_helper` and `comment_helper`:** create, edit (author only, sets `edited_us`), delete, list. Every one goes through `crew_access`, then the agreement, the rate limit and the length.
  - Kinds: in `discussion` every member posts and comments; in `announcements` stewards and posters post and members comment; in `bulletin` stewards and posters post and nobody comments (`COMMENTS_CLOSED`).
  - **An author's delete erases the row,** with its comments and reactions. The dialog says so.
  - A crew with no steward, or an archived one, takes no new words (`NO_STEWARD`, `ARCHIVED`); members can still read and delete their own.
- [ ] **Looking for group:** a title, and optionally a date, a time and spots wanted. The author marks it filled or open again. It reads as closed the day after its date, Seattle time, worked out when read, so no job is needed.
- [ ] **`reaction_helper`:** set, change, remove, and who reacted. One per person per item. A switched-off reaction can't be added, and old ones still show. In a bulletin, readers see counts, and only stewards and posters see who.
- [ ] **Leaving:** the leave dialog offers "Also delete my posts and comments", unticked. Otherwise they stay, signed "Former member".
- [ ] Nothing totals, sorts or ranks by reactions or comments, and no route lists posts across crews.
- [ ] Tests, `CrewPostHelperTest`, `CrewCommentHelperTest`, `CrewReactionHelperTest`: each kind × role; each refusal; `AuthorsDeleteLeavesNoText` (searches the tables for the words); the day-after rule across the March and November clock changes with `ScopedTestClock`; a former member's name is gone.

#### 2.4 Endpoints
- [ ] `GET` and `POST /api/crews/<string>/posts`; `PATCH` and `DELETE /api/crews/<string>/posts/<int>`; `POST /api/crews/<string>/posts/<int>/closed`; `GET` and `POST /api/crews/<string>/posts/<int>/comments`; `PATCH` and `DELETE /api/crews/<string>/comments/<int>`; `PUT` and `DELETE` a reaction, and `GET` who reacted, on each; `GET /api/crews/reaction_kinds`.
- [ ] The posts list is public only for a `public_read` crew: signed out, it gives the posts with no names, comments or reactions, and "a steward" or "a poster" as the author. For any other crew it's the plain 404.
- [ ] A post id from another crew is a 404, never that crew's post.
- [ ] **The reaction set:** `GET`, `POST`, `PATCH`, `DELETE /api/admin/crews/reaction_kinds` (`manage_crews`).
- [ ] Anchors, matrix rows, the public-list entries as in Phase 1, `no-store`. Tests: `CrewPostsEndpointTest`, and Phase 1's `CrewsOffTest` and `CrewPrivacyTest` walks, now with posts, comments and reactions in the crews. `CrewPrivacyTest.AnotherCrewsPostIsNotFound`.

#### 2.5 UI
- [ ] **The room** on `/crews/:slug`: posts newest first with **Load older**; a box to write a post or **Looking for group** (`hw-simple-date` for the date and time); comments under each post; a counter from the policy; "edited" with the time.
- [ ] Text is escaped, line breaks kept, and web addresses linked with `rel="nofollow ugc noopener"`. No pictures, embeds or markdown.
- [ ] Reactions: counts, yours highlighted, a picker with the enabled set, and who reacted on a tap. Each has its label for a screen reader.
- [ ] Your own posts and comments have **Edit** and **Delete**, which asks first.
- [ ] A `public_read` page sets a `noindex` robots tag and removes it on leaving. No crew page is in the sitemap.
- [ ] **`/admin/crews`**, a Reactions tab: add, edit, reorder, switch off, delete. Delete says how many uses go with it.
- [ ] Vitest specs: each kind's composer, the link rule with a hostile address (`javascript:`), the noindex tag coming and going, each reaction state, the delete dialog.

#### 2.6 Walkthrough
On a blank seeded database with `--populate_sample_data`. The test helper gains `create-crew --name --kind --visibility --steward_person_id [--health_related]` and `add-crew-member --crew_slug --person_id [--role] [--pace]`, which accept the code of conduct for them. Set the mode to **All crews**. Make Ana (steward), Ben (member) and Cal (in no crew), and a discussion crew, `Eastlake Morning Miles`.

**Part A: talking**
- A1. In Ana's window, open the crew and post `Green Lake loop, 7am Saturday. https://example.org/route`.
  - Expect: It's at the top, signed "Ana R.", and the address is a link.
- A2. In Ben's window, comment `Count me in`, and pick 🎉 on the post.
  - Expect: 🎉 shows 1, highlighted. Picking ❤️ moves it: one reaction, not two.
- A3. In Ben's window, edit the comment.
  - Expect: It says "edited".
- A4. In Cal's window, open the crew's address.
  - Expect: The plain not-found page.

**Part B: looking for group**
- B1. In Ben's window, post a **Looking for group**: `Two more for doubles`, a date tomorrow, 2 spots.
  - Expect: It shows the date and "2 spots".
- B2. Click **Mark as filled**.
  - Expect: It says "Filled".

**Part C: deleting and leaving**
- C1. In Ana's window, delete the first post and confirm.
  - Expect: The post, Ben's comment and the reactions are gone.
- C2. In Ben's window, click **Leave**, without ticking the box. In Ana's window, reload.
  - Expect: The doubles post is signed "Former member".

**Part D: a public bulletin**
- D1. With the test helper, make a public bulletin, `League News`, with Ana as steward and Ben as a member. As Ana, post `Season opens April 5`.
  - Expect: In Ben's window there's no comment box and no member list.
- D2. Signed out at 390×844, open the bulletin.
  - Expect: The post is there without Ana's name, and nothing scrolls sideways.

#### 2.7 Decisions
- Looking-for-group closes when read, not by a job. (setting: none, an engineering choice)
- A public bulletin's posts carry no personal names to people outside it. (setting: none, an engineering choice)
- Posts of someone who left stay, unnamed, unless they choose to delete them. (setting: the leave dialog, default keep)
- Lengths and hourly limits. (setting: `/admin/crews`, defaults 4,000, 1,000 and 120 characters; 10 posts and 30 comments)
- The reactions offered. (setting: the Reactions tab, default the seven)

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*Crew*:*ReactionKinds*` passes. The tests cover:
  - who may post, comment and react, for each kind and role;
  - an author's delete leaves no text;
  - a post id from another crew is not found;
  - the off and privacy walks, with content in the crews.
- C3 *(judge, hard)* Only a crew's members and `manage_crews` holders can read a post, comment or reaction, except the posts of a `public_read` crew, which carry no member's name to an outsider.
- C4 *(judge)* No route, page or query lists, ranks or totals anything across crews, or orders anything by reactions.
- C5 *(command)* `communityfinder_tests --gtest_filter=RouteCensus*:*PublicRoutes*` passes, with the new routes listed.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — Moderation and safety

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds) · migration: app · depends on: CM4 2, PL5 1

A member can report a post, a comment or a whole crew. Stewards handle their own room, administrators back them up from the Feedback page, and an administrator can ban someone from every crew. Removed words are hidden, kept 30 days, then erased. It's all still behind **Crews**, which is off.

#### 3.1 Schema
- [ ] **`crew_reports`**: `id`; `crew_id`; `post_id` and `comment_id` (null foreign keys, at most one set; neither means the crew itself); `reporter_person_id` (a foreign key); `reason`, CHECK (`conduct`, `outing`, `danger`, `other`); `message` (1,000 at most); `status`, CHECK (`new`, `actioned`, `dismissed`); `reviewed_by_person_id`, `reviewed_us`, `review_notes`, `created_us`. It's separate from CM1's `listing_reports` because curators and Manage Data can read that one.
- [ ] **`community_bans`**: `id`, `person_id` (a foreign key, unique), `reason`, `banned_by_person_id`, `banned_us`, `expires_us` (null means no end).
- [ ] Both private. The app migration `…_crew_moderation`; test `AppMigrationsTest.CrewModerationMigrationRunsTwice`. Tests: `CrewModerationSchemaTest`, each CHECK and cascade; deleting the administrator who banned someone leaves the ban.

#### 3.2 Table helpers
- [ ] `CrewReports` and `CommunityBans` (`GetActive(personId, nowUs)`), and `PurgeRemovedBefore(cutoffUs)` on posts and comments. Tests: `CrewReportsTest`, `CommunityBansTest`; an expired ban isn't active; only removed items past the cutoff go.

#### 3.3 Business logic
- [ ] **`crew_moderation`**: `RemovePost`, `RemoveComment` (a steward of that crew, or `manage_crews`; a reason is required) and `Restore`. A removed item is hidden with its reactions; members see "Removed by a steward", its author sees the reason, and stewards and administrators see the words until they're erased.
- [ ] **`crew_reports`**: only someone who can see the item can report it, once while a report of theirs is open, 10 a day at most. Stewards see reports about their crew, **never the reporter**, and the words of the report. **They don't see** a report about the crew itself, or about a steward's own post or comment: those go to administrators only, and the reporter is told "This goes to the site's administrators".
- [ ] **`community_ban_helper`**: ban, change, lift. A ban sets the person's memberships to `removed`, and is checked by itself on every action (request, join, redeem, post, comment, react, report), not only through membership, because an account merge can move a ban onto another account. It can't leave a crew without a steward silently: the crew is flagged **Needs a steward**. A banned person can still read nothing inside, delete their own posts, and use the rest of the site. Lifting it restores no membership.
- [ ] **Erasing:** the job `purge_removed_crew_content`, daily, erases removed posts and comments older than the setting **Days a removed post or comment is kept** (30; 7 to 365), and closed reports of the same age. It runs with crews off too, since keeping words longer than promised is the worse failure.
- [ ] Tests, `CrewModerationTest`, `CrewReportHelperTest`, `CommunityBanHelperTest`, `CrewRetentionTest`: a steward of A can't see or act on B; `ReporterNeverShownToStewards`; `StewardDoesntSeeReportsAboutThemselves`; a ban refused on every action, on an account with a live membership row; the purge at 29 and 31 days with `ScopedTestClock`, and after the setting changes.

#### 3.4 Endpoints
- [ ] `POST /api/crews/<string>/reports`; `GET /api/crews/<string>/reports` and `POST /api/crews/<string>/reports/<int>/decide` (stewards); `POST …/posts/<int>/remove`, `…/comments/<int>/remove`; `GET /api/crews/<string>/removed`.
- [ ] `GET /api/admin/crews/reports?status=`, `POST /api/admin/crews/reports/<int>/decide`; `GET`, `POST`, `PATCH`, `DELETE /api/admin/crews/bans` (a ban names a `member_id` or a `report_id`, never a person id). `POST /api/admin/purge_removed_crew_content`, for the scheduler.
- [ ] The job's route is the one exception to "off means 404": it's behind `run_scheduled_jobs` and answers as the other jobs do. `CrewsOffTest` names it as such.
- [ ] Anchors, matrix rows, public-list entries as before, the job in the catalog. Tests: `CrewModerationEndpointTest`, and the off and privacy walks with reports, a removed post and a ban present.

#### 3.5 UI
- [ ] **Report** on posts, comments and the crew: the reason ("Breaks the code of conduct", "Outs someone", "Someone may be in danger", "Something else") and a note. For danger it says: "If someone is in danger now, call 911." Sent: "Thanks. The stewards can see this, but not who sent it."
- [ ] **The Manage page** gains **Reports** and **Removed**, and **Remove** on each post and comment in the room.
- [ ] **`/admin/feedback`** gains a **Crew reports** tab for `manage_crews` holders, only when crews are on, with **Remove**, **Dismiss**, **Ban** and **Archive the crew**. The Feedback tile counts them for those holders only. **`/admin/crews`** gains **Bans**.
- [ ] A banned person who tries to join sees: "You can't take part in crews. Contact us if you think that's a mistake."
- [ ] **The steward guide** at `/crews/steward-guide`, linked from Manage: what each button does, when to pass something to an administrator, never out anyone.
- [ ] Vitest specs: no reporter in any steward view, the tab hidden from curators and when off, each message.

#### 3.6 Walkthrough
On a blank seeded database with `--populate_sample_data` and the mode **All crews**. With the test helper, make a discussion crew with Ana as steward and Ben and Cal as members. As Cal, post `Selling tickets, cheap`.

**Part A: a report**
- A1. In Ben's window, open the crew and report Cal's post: **Breaks the code of conduct**.
  - Expect: "Thanks. The stewards can see this, but not who sent it."
- A2. In Ana's window, open **Manage**, then **Reports**.
  - Expect: The post and the reason, and Ben's name nowhere.
- A3. Click **Remove** and type a reason.
  - Expect: In Ben's window, the post says "Removed by a steward".
  - Expect: In Cal's window, it also shows the reason.

**Part B: a report about the steward**
- B1. In Ana's window, post `Test post`. In Ben's window, report it.
  - Expect: "This goes to the site's administrators."
- B2. In Ana's window, reload **Reports**.
  - Expect: It isn't there.
- B3. In Mason's window, open **Feedback**, then **Crew reports**.
  - Expect: It's there.

**Part C: a ban**
- C1. In Mason's window, open `/admin/crews`, open the crew, and ban Cal with a reason.
  - Expect: Cal is under **Bans**.
- C2. In Cal's window at 390×844, reload the crew.
  - Expect: The plain not-found page, and `/crews` still opens.
- C3. In Mason's window, lift the ban.
  - Expect: Cal isn't back in the crew.

**Part D: erasing**
- D1. With the test helper, age the removed post by 31 days (`age-crew-removal --post_id --days 31`, new) and run the job `purge_removed_crew_content`. In Ana's window, open **Manage**, then **Removed**.
  - Expect: It's empty.

#### 3.7 Decisions
- Crew reports have their own table, not CM1's. (setting: none, an engineering choice)
- Reports about a steward skip that crew's stewards. (setting: none, an engineering choice)
- Removed words are erased after a while. (setting: Days a removed post or comment is kept, default 30)
- A ban covers crews only and doesn't stop sign-in (OQ10). (setting: per ban, an end date or none)
- The eraser runs with crews off. (setting: none, an engineering choice)

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*Crew*:*CommunityBan*` passes. The tests cover:
  - no steward answer names a reporter;
  - a steward doesn't see a report about their own words;
  - a ban refuses every action;
  - removed text is erased after the setting's days.
- C3 *(judge, hard)* A reporter can't be identified by a steward or another member: not by name, id, the order of the list, a time finer than the day, or the words of any message the site writes.
- C4 *(judge, hard)* A banned person can't take part in any crew by any route, and a steward has no power over a crew that isn't theirs.
- C5 *(command)* `communityfinder_tests --gtest_filter=RouteCensus*:*PublicRoutes*` passes, with the new routes listed.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 4 — Notifications and the digest

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp (adds) · migration: app · depends on: CM4 3, PL5 1

Members hear about their crews by email, at the pace they pick for each one: every message, daily, weekly or never. Daily and weekly mail goes out as one member digest per person, which later site emails can join. No subject or first line ever names a crew. With **Crews** off, nothing is sent.

#### 4.1 Schema
- [ ] **`member_digest_stamps`**: `id`, `person_id` (a foreign key, unique), `daily_through_us`, `weekly_through_us`. Private. The app migration `…_member_digest`; test `AppMigrationsTest.MemberDigestMigrationRunsTwice`.

#### 4.2 Table helpers
- [ ] `MemberDigestStamps` (get, create, move each), and on `CrewMembers` `SetEmailChoices` and `MoveToldThrough`. Tests: `MemberDigestStampsTest`, `CrewMembersTest`.

#### 4.3 Business logic: the member digest (`business_logic/member_digest/`)
- [ ] **The seam.** A `DigestSource` has a name, `PeopleFor(period)`, and `Section(person, period, nowUs)`, which returns HTML and text, or nothing, plus what to stamp once it's sent. Sources are listed in one place (`digest_sources.cpp`). The digest owns the subject ("Your Beyond the Freeze update", from the site's name) and the first line; **a source has no way to set either**. The newsletter (RT3) or another email can add a source later; nothing here knows about it, and nothing is ever sent through the newsletter's provider.
- [ ] **When:** daily at 8 a.m. and weekly on Thursday at 8 a.m., Seattle time. `SendDueDigests(nowUs)` finds the latest daily and weekly moment at or before now, and sends to each person whose stamp is older. After an outage a person gets one email, not one per missed day.
- [ ] **The stamp moves even when there was nothing to say.** Otherwise a quiet morning would leave the digest due, and a 10 a.m. post would send it at 10:05. A person with no stamp row gets one at now, and no email.
- [ ] Someone due both on a Thursday gets one email with both.
- [ ] **Settings** (`admin_portal`): **Daily digest hour** (8 a.m.; any hour) and **Weekly digest day** (Thursday; any day).
- [ ] Tests, `MemberDigestTest`, with a made-up source: `NothingToSayMeansNoEmail`; `AQuietMorningIsNotSentLater`; `ALateRunSendsOnce`; both clock changes; a changed hour; `ASourceCannotSetTheSubject`; one source failing doesn't stop the others; no sources, no email.

#### 4.4 Business logic: crew email (`crew_notifications`)
- [ ] **At once, whatever the pace:** a join request, to the stewards; the answer, to the person who asked; a removal, to the person removed; a crew's approval or rejection, to its requester; and "Your crew needs a steward", to `manage_crews` holders. A failed send is logged and never blocks the action.
- [ ] **Every message:** the job `notify_crew_messages`, every five minutes: one email per new post or comment to each member on that pace.
- [ ] **Daily and weekly:** the crews `DigestSource`, a section per crew.
- [ ] **What each says about a message** is the member's choice per crew: the first 200 characters (an administrator's setting, **Email excerpt length**, 50 to 1,000), no words, or the full text.
- [ ] **A health-related crew's email** never quotes a message, names a person or names the crew: "2 new posts in one of your crews", with a link. The page offers no content choice, and the server ignores a stored one. This covers the at-once emails too.
- [ ] Nobody is emailed their own words, a reaction, a removed or deleted item, or anything from a crew they've left, been removed from or been banned from. Only to a confirmed address. In a bulletin, no email names a reader.
- [ ] A new member's `told_through_us` starts when they join, and moves to now when they come off **never**, so nobody gets a backlog.
- [ ] A link in an email carries the crew's address, so in a health-related crew's email it goes to `/crews` instead.
- [ ] **CM1's queue mail** tells `manage_crews` holders "A crew report", with a count and a link, never the crew's name. An administrator's alert about a failed crew email holds neither an address nor a crew.
- [ ] Tests, `CrewNotificationsTest`: `NoSubjectOrFirstLineNamesACrew` (every email, both formats); `HealthRelatedEmailsSayNothing` (every email, each content choice; searches the whole message for the crew's name and slug, a member's name and the post's words); each pace and choice; `NeverMeansNever`; own words; a failed send moves the stamp and names no one; `CrewsOffTest.NoEmailIsSent`.

#### 4.5 Endpoints
- [ ] `PUT /api/crews/<string>/email`; `GET` and `PATCH /api/admin/member_digest/settings` (`admin_portal`); `POST /api/admin/notify_crew_messages` and `/api/admin/send_member_digests`, for the scheduler, every 300 seconds. With crews off, the first job does nothing and the digest has no source with anything to say.
- [ ] Anchors, matrix rows, and the off and privacy walks. Tests: `MemberDigestEndpointTest`, `CrewEmailEndpointTest`; one member can't set another's choices.

#### 4.6 UI
- [ ] On the crew's page and in "Your crews": **Email me** (Every message, Daily, Weekly, Never) and **Show** (The first 200 characters, No words, The full text). A health-related crew shows only the first, with "Emails about this crew never say its name or what was posted."
- [ ] The join dialog says: "We'll email you once a week. You can change that any time."
- [ ] Every crew email ends with a link to `/crews`, where the pace is.
- [ ] Site settings gains a **Member digest** card, shown only when crews are on or another source exists. `/admin/crews` gains the excerpt length.
- [ ] Vitest specs: each choice saves, the health-related crew, the card hidden when off.

#### 4.7 Walkthrough
On a blank seeded database with `--populate_sample_data` and the mode **All crews**. With the test helper, make `Eastlake Morning Miles` (Ana steward; Ben on every message, Cal on weekly) and `Sober Saturdays`, health-related (Ana steward, Ben on every message). Jobs run with the helper's `run-job`.

**Part A: every message**
- A1. In Ana's window, post `Green Lake loop, 7am Saturday` in Eastlake Morning Miles. Run `notify_crew_messages` and look in the mail sink.
  - Expect: One email, to Ben, titled "New messages on" and the site's name. Its first line names no crew. Lower down it has the crew, "Ana R." and the words.
- A2. Run the job again.
  - Expect: No new email.

**Part B: a health-related crew**
- B1. In Ana's window, post `Six months today` in Sober Saturdays. Run the job.
  - Expect: Ben's email says "1 new post in one of your crews". "Sober", "Ana" and the words appear nowhere in it, and its link goes to `/crews`.
- B2. In Ben's window, open Sober Saturdays.
  - Expect: **Email me** is there and **Show** isn't.

**Part C: the digest**
- C1. Run `send_member_digests` once, which starts everyone's stamp and sends nothing. With the test helper, move Cal's digest stamp back 8 days (`age-digest-stamp --person_id --days 8`, new), and run the job.
  - Expect: Cal gets one email with a section for Eastlake Morning Miles.
- C2. Run the job again.
  - Expect: No new email.

**Part D: never, and off**
- D1. In Ben's window at 390×844, set Eastlake Morning Miles to **Never**. In Ana's window, post again, and run `notify_crew_messages`.
  - Expect: The choice saved and fits the screen, and Ben gets nothing.
- D2. In Mason's window, set **Crews** to **Off**. Run both jobs.
  - Expect: No new email, and the header's **Crews** link is gone.

#### 4.8 Decisions
- The digest is a list of sources, with crews first. RT3 isn't needed and can join later. (setting: none, an engineering choice)
- Digest times. (setting: Member digest, default 8 a.m. and Thursday)
- Each member's pace and what an email shows, per crew. (setting: Email me, default Weekly; Show, default the first 200 characters)
- A health-related crew's email links to `/crews`, because the crew's own address gives its name. (setting: none, an engineering choice)

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*Crew*:*MemberDigest*:FeedbackNotifications*` passes. The tests cover:
  - no subject or first line names a crew;
  - a health-related crew's email has no crew name, slug, person or words;
  - a quiet morning isn't sent later, and a late run sends once;
  - with crews off, no email is sent.
- C3 *(judge, hard)* No email, subject, preview line, link, alert or log line could tell someone looking over a member's shoulder which crew they're in, before they open it; and for a health-related crew, not after either.
- C4 *(judge)* A new digest source can be added by writing one class and listing it, without touching crews, and can't change the subject or first line.
- C5 *(command)* `communityfinder_tests --gtest_filter=RouteCensus*:*PublicRoutes*` passes, with the new routes listed.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

## Your steps

This is milestone M5's go/no-go. **None of it blocks the build. All of it comes before Crews leaves Off** on the live site.

1. **Real demand, and time to moderate** (OQ5). Record the numbers and the date here:
	- at least three real groups, each with a willing steward;
	- curation at or under 4 hours per person per week, for 4 weeks running.
2. **Counsel review** (the second engagement, brainstorm Q9). Send the pin-downs, the code of conduct and RT2's pages:
	- **§230**, and where the sunset bills stand;
	- **FOSTA/SESTA:** are pin-down 14 and the code of conduct enough?
	- **MHMDA:** membership in sober crews, deletion, how long removed text is kept (30 days; is there a floor?), emails that carry members' words, and the privacy-policy additions;
	- **minors:** is the 18+ attestation enough, and what does Washington's age-verification watch need?
	- the additions to the terms and the community guidelines;
	- **a DMCA designated agent**, which hosting members' words calls for;
	- **legal requests and illegal content:** what must be reported, and how;
	- account deletion, by hand until RT2 Phase 2's page exists.
3. **A moderation plan:** who takes crew reports and in what rotation; answers within 24 hours for reports and 72 for crew requests (recommended); who handles threats and illegal content; hours a week.
4. **The design review:** try all four phases on a test site against pin-downs 1 to 5 and 18.
5. **Approve the words:** the code of conduct and the steward guide the build drafts, after counsel's changes. RT2's pages get counsel's additions.
6. **Check what it stands on:** CM1's queue in daily use, RT2's terms and privacy pages live, and a test email from the real domain (PL2) reaching an inbox, not spam.
7. **Recruit 3 to 5 crews with stewards:** a league or chorus, a recurring night's regulars, a "New in Town" cohort, "newly single" or "out later in life" (GD9 OQ5).
8. **Record the decision** in the outline's M5 line, then set **Crews** on Site settings. **Bulletins only** can come first, with a lighter gate: counsel's OK (it can ride on RT2's review), CM1's queue in use, and mail working.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

*All fourteen are decided (12/4). OQ15, from Mason's note on OQ5, is the only one open, and the build doesn't wait for it.*

*Section numbers below are the old layout's: §1 is now Your steps, and §2 to §9 are the phases. Where an answer mentions Manage Data or CM1's report table, pin-downs 10 and 23 replace it.*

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
	- **What the build does meanwhile (12/22):** the recommendation, as a choice on each crew. All three kinds are built, and **Crews** on Site settings has **Bulletins only** between **Off** and **All crews**. So "two phases", "one phase" and "not now" are all just which position you pick, and when.
	- **What I need from you:** "agreed", or "no bulletins", which hides that kind from the request form.

# Change Log

- **12/22/2026 (v0.4)** — **Recut into four phases for the agentic pipeline.** No decision of Mason's changed.
	- The go/no-go no longer blocks the build. Everything ships behind **Crews**, off by default, and the go/no-go is Your steps before turning it on.
	- **OQ15** had no answer, so its recommendation is built as a per-crew `kind`, with **Bulletins only** as a setting. It replaces `posting_policy`.
	- **Corrected, because honuware's foreign keys always delete their children:** v0.3's reviewer columns would have deleted a crew with the account of the administrator who approved it, and its anchor columns would have deleted a crew with its venue. Actors are now plain ids, and the anchor is its own table.
	- **Corrected:** "nothing new means no stamp" would have sent a quiet morning's digest at the next post. The stamp now always moves.
	- Unique constraints are plain, because honuware's account merge refuses partial ones on a person column.
	- Crew reports have their own table, since curators can read CM1's. A steward doesn't see reports about themselves.
	- Crew tables are in no admin list. The reaction set is edited on `/admin/crews`: Manage Data is a developer tool since AD1.
	- A crew that was ever a discussion can't become public.
	- Looking-for-group closes when read, so there's no job for it.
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
