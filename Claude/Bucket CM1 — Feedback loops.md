---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/5/2026
Version: 0.6
tags:
---

# Bucket CM1 — Feedback loops

**Track:** CM — Community · **Size:** S–M · **Stream:** D (owner: Mason or John-Michael)
**Needs:**
- GD2 and GD3 (done): the listing tables and the public pages the report link sits on.
- EV2 and EV3 (done): the event and series pages, and the submit form that stays the only way in for new events.
- EV4 (done): the scheduler, for the workers' emails and the clean-up job (§4.6).
- CM3 Phase 2 (done): the photo-removal form, its rate limiter, its spam trap and its CSRF exemption, which this bucket generalizes.
- Accounts (done), for claims.

**Feeds:**
- **CM2:** it reads this bucket's claims (`listing_claims`) to stop a business recommending itself, and puts its own moderation into this bucket's queue page.
- **CM4 (Crews):** crew reports reuse the queue. CM4 §4.12 adds `crew_id`, `crew_post_id` and `crew_comment_id` and a `conduct` kind to `listing_reports`, worked by `manage_crews` holders. CM4 also reuses the rate limiter and the paced-email job pattern.
- **EV5:** reports are the "tier-zero signal" the freshness architecture names. A report that a place closed is a verification lead.
- **RT2:** GD1 §8.5's correction promise ("every page carries the report path") becomes true.
- **RT3:** newsletter replies become tips (OQ10).
- **M4:** "CM1 flags live".

# Context

Implements [[Initial Project Implementation Outline]] bucket CM1: "'Report stale / closed / new info' flags on every listing → admin queue; org/venue self-service claim + edit-suggestion flow (admin-approved); reader-tips lane." It covers items 2–4 of the brainstorm's Pillar 5 and item 5 of its freshness architecture ("community flags as tier-zero signal"), all from Phase G. [[Brainstorming on the website]]

**Why it matters:** the site's claim is freshness. Today a reader who spots a closed bar has no way to tell us.
- GD1 §8.5 promised "the report path (a mailto at launch; CM1's flag button later)" on every page. **The mailto was never built:** no guide page has a report link today. CM1 supplies the real one.
- CM3 OQ8 made photo removal a stand-in "until CM1's report flag". It became a server-sent form (CM3 Phase 2 §12). It joins this queue too (OQ2), and its email stays as it is.

**What already exists to reuse:**
- `business_logic/events/photo_removal_request_helper.{h,cpp}`: the checks, the HTML escaping, the on-site page link, the in-memory rate limiter (per visitor and site-wide), the recipient list and one email per recipient.
- `endpoints/photo_removal_requests.cpp`: the `website` spam trap, `Auth::ResolveClientIp`, and honuware's `CsrfGuard::AllowWithoutToken(path)` for a public form.
- `shared/components/photo-removal-form`: the inline form pattern, with a fallback address if sending fails.
- The `curator` role, `manage_events` and `manage_guide`, `AdminAreaGuard`, and the dashboard's tile audiences (CM3 §12.5, OQ24).
- `shared/components/freshness-footer`: every listing page ends with it, so one change reaches them all.
- EV4's scheduler and its stamp-forward digest pattern (`notify_admin_alerts`).
- EV1's reviewer quartet (`status`, `reviewed_by`, `reviewed_us`, `review_notes`).

# Scope

**In:**
- reports on any listing, event or series page: closed, moved, out of date, something new (§1–§5);
- tips about things we don't list yet, from a site-wide page;
- claims for venues, organizations, service listings and series, approved by a curator (OQ5);
- owner updates and "everything's still right" confirmations from approved claimants;
- one admin queue page for all of it, and a "Your contributions" page for the people who sent things;
- email about new items to the people who work the queue, each at the pace they choose (OQ4);
- a clean-up of decided items after a period an admin sets, a year by default (OQ9; §4.6);
- photo removal stored in the queue too (OQ2);
- two site settings for admins: the keeping period, and whether people who aren't signed in may report (OQ3).

**Out:**
- **anything that changes a listing by itself.** A report never edits a listing or its status. A curator does, in the admin editor. A claimant never edits a listing directly either.
- **new events.** Tips about an event point to `/events/submit` (EV3's single-intake rule).
- **recommendations, suggestions of businesses, and moderated tips on listings** (CM2);
- **Crews and their reports** (CM4, which extends this queue);
- **reading newsletter replies automatically** (RT3; OQ10);
- **a public "claimed" badge** (OQ6);
- **claims on places and guide pages** (OQ5).

# Interface contracts this bucket must honor

1. **Namespaces (outline Contract 5).** Stream D owns its routes:
	- server: `/api/listing_reports*`, `/api/listing_claims*`, `/api/admin/feedback/*`, and two job routes (§4.6);
	- client: `/tips`, `/account/contributions`, `/admin/feedback`.
2. **Shared-file etiquette (Contract 4).** One-line additions to `create_app_tables.cpp`, `web_app.cpp`, the CMakeLists, `app.routes.ts`, `admin.routes.ts` and the scheduler's job catalog.
	- **It also touches other streams' page templates,** one line each: the freshness footer gets the report link (§5.2), so each page passes its listing to the footer. The event page and the services cards get the link directly. GD3 planned for this ("CM1 flag buttons attach to these pages").
		- The claim link goes on the venue, organization and series pages and the services cards (§5.4). The Site settings page gains a Feedback card (§5.8).
3. **Freshness (Contract 3, GD1 §5).** `last_verified_at_us` changes only by a human verification act. A report never bumps it. A curator resolving a report may stamp it, and only by ticking "I checked the facts" (pin-down 9).
4. **Privacy (brainstorm, MHMDA).** No address a person gives is ever public. No IP address is stored. Nothing about a health listing is tied to an account (pin-down 11).

# Shared with CM2 (pinned identically in both docs)

- **Tables:** CM1 creates `listing_reports` and `listing_claims`. CM2 creates `listing_recommendations` and `business_suggestions`.
- **Targets:** a report, claim or recommendation names what it's about by `target_type` and `target_id` in the API, from one list: `venue`, `organization`, `place`, `service_listing`, `guide_page`, `series`, `event`.
	- In the database, each target is its own nullable foreign-key column (`venue_id`, `organization_id` and so on), ON DELETE CASCADE, with a CHECK on how many may be set, as `guide_links` does.
	- `Feedback::ListingTarget` (`business_logic/feedback/listing_target.h`) parses, checks and maps a target. CM2 uses it.
- **The claim check CM2 calls:** `TableHelpers::ListingClaims::HasApprovedClaim(transaction, personId, target)`.
- **Permissions: no new one** (OQ1, decided 12/4). Each item goes to whoever can edit what it's about:
	- `manage_events` for events and series;
	- `manage_guide` for organizations, places, service listings and guide pages;
	- **either** for venues, since both permissions reach `venues`;
	- **either** for tips, which aren't about a listing yet;
	- CM2's items are about service listings and organizations, so they're `manage_guide`'s.
- **Pages:**
	- `/admin/feedback`, with tabs. CM1 has "Reports & tips" and "Claims"; CM2 adds "Recommendation tips" and "Suggestions".
	- `/account/contributions` ("Your contributions"), with tabs. CM1 has "Reports & tips" and "Listings you manage"; CM2 adds "Recommendations" and "Suggestions".
- **The client seam:** `core/feedback-access/` (CM1) and `core/recommendations-access/` (CM2). Each is an abstract class with HTTP and mock versions, wired in `app-access-providers.ts` and its `.mock.ts`.
- **The rate limiter:** `Feedback::VisitorRateLimiter` (`business_logic/feedback/visitor_rate_limiter.{h,cpp}`), moved out of the photo-removal helper (§3.1). CM2 uses it too.

# Design pin-downs

1. **A report is a lead, not an edit.** It lands in the queue as `new`. A curator checks it, fixes the listing in the admin editor if it's right, then resolves or dismisses the report. Nothing on the public site changes because someone reported it.
2. **Report kinds.** The visitor picks one:
	- `closed`: "It's closed";
	- `moved`: "It moved";
	- `out_of_date`: "Something here is wrong or out of date";
	- `new_info`: "There's something new" (a new night, new hours, a new name).

	Three more kinds come from elsewhere:
	- `tip`: from `/tips`, about something we don't list (pin-down 7);
	- `owner_update` and `owner_confirmed`: from an approved claimant (pin-down 8);
	- `photo_removal`: from CM3's form (OQ2, §3.7). It never comes through the report form.
3. **Every kind except `tip` names exactly one target.** A `tip` names none. The database's CHECK enforces it.
4. **What a visitor gives:**
	- the kind;
	- a message, required for every kind except `owner_confirmed` (2,000 characters by default, a setting; §3.8);
	- for `closed` and `moved`, an optional "Since when?" date, through `hw-simple-date`, stored as `effective_date_us`;
	- an optional reply address (254 at most).

	The page sends the target, the page's site-relative path and its title, as the photo-removal form does.
5. **Signing in is optional for reports and tips, and worth doing** (OQ3: "open with the switch").
	- Signed out, anyone can report or tip. The person who notices a closed bar is rarely a member.
	- The form says what an account adds: "Sign in to follow this report and see our answer."
	- A signed-in reporter's report is linked to their account, so they can see, edit and withdraw it while it's `new` (full CRUD). "Let them know" reaches them without their typing an address.
	- An anonymous report can't be edited or withdrawn later, and the form says so.
	- **An admin switch on Site settings, "Accept reports and tips from people who aren't signed in",** is on by default. If abuse shows up, an admin turns it off, with no deploy. While it's off, a signed-out visitor sees "Sign in to tell us" instead of the form.
	- The switch never touches photo removal (§3.7): a person asking us to take down a picture of themselves never needs an account.
	- **Claims and owner updates always need a signed-in account with a confirmed email.**
6. **Spam and floods**, as photo removal does it:
	- the hidden `website` field: filled in means accepted and dropped;
	- the rate limits, counted only after the checks pass:
		- **signed out: 5 an hour per visitor** (by client IP, in memory, never stored), and **60 an hour for all signed-out reports together**;
		- **signed in: 20 an hour per account,** outside the 60, so a flood of anonymous spam never locks members out;
		- all three numbers are admin settings with these defaults (§3.8);
	- the CSRF exemption for `POST /api/listing_reports` only. A signed-in person's other feedback calls keep the CSRF check;
	- the queue marks items sent by signed-in members and can show those alone (`from_member`, §1.1).
7. **Tips.** `/tips` ("Tell us what we're missing") asks what it is and where, in one message box.
	- It says plainly that **events go through the submit form**, and links to it.
	- A curator who adds the listing resolves the tip.
	- A curator can also add a tip by hand from the queue, with `source` set to `newsletter` or `email` (OQ10).
8. **Claims.** A signed-in member says "this is mine": which listing, their relationship (`owner`, `manager`, `organizer`, `staff` or `other`), and how we can check.
	- **The check is the curator's judgment, with what they checked written in the notes** (OQ7). No phone calls. The form asks which of these the claimant can do:
		- their confirmed email is at the business's own domain;
		- they post a code we give them from the business's official account;
		- the business answers our message at its listed contact.
	- A curator approves or rejects it, with notes. The claimant gets an email either way.
	- **An approved claimant can:**
		- send an `owner_update` ("our hours changed");
		- send an `owner_confirmed` ("everything's still right");
		- see their listings under "Listings you manage".
	- Those items are marked "from the listing's owner" in the queue, so a curator can act faster. **They still don't change the listing by themselves.**
	- **No public badge** (OQ6). The claim shows only to the claimant and the curators.
	- Several people may hold approved claims on one listing (a league's board). One person has at most one live claim per listing.
	- A claimant can withdraw a pending claim or let go of an approved one (both delete the row). A curator can revoke one (status `revoked`, kept for the record).
	- **Claimable at launch:** venues, organizations, service listings and series (OQ5).
	- **A series claim covers its dates.** An organizer's update can name the series or one of its events ("this Friday is cancelled"), and any report they send about one of its events is marked "from the listing's owner".
	- Claims go to whoever can edit what they're about (pin-down 10): series to `manage_events`, organizations and service listings to `manage_guide`, venues to either.
9. **Resolving.** A curator resolves (`resolved`) or dismisses (`dismissed`) an item, with notes. Two optional ticks:
	- **"I checked the facts: mark the listing verified today"** (OQ8). This sets the listing's `last_verified_at_us`, the human act GD1 §5 asks for. `verified_stamped` records that it happened. Dismissing never stamps, and the tick isn't offered there.
	- **"Let them know":** emails the reporter, if they gave an address or were signed in with a confirmed one. The email says only that we looked and what we did, in the curator's words.
10. **Who sees what in the queue** (OQ1): each worker sees the items their permissions can act on (Shared with CM2). Admins see everything. Curators don't get this bucket's three tables in Manage Data. They use the queue page, which filters on the server.
11. **Health listings.** A report about a service listing with `is_health` set **never stores `person_id`**, even when the reporter is signed in. It isn't shown under their contributions. They can still give a reply address on purpose. A report that a clinic closed isn't health data, but tying an account to a clinic could suggest it is (MHMDA). The rule stands (OQ11), and RT2's counsel review carries the question.
12. **Telling the queue's workers: each picks their own pace** (OQ4).
	- **Who's a worker:** everyone who holds `manage_events` or `manage_guide` through a role and has a confirmed email, each once (as photo removal's `Recipients` finds them). Admins hold both.
	- **The four paces,** chosen on `/admin/feedback` ("Email me about new items"):
		- `every_item`: one email per item;
		- `hourly`: at most one email an hour, listing what's new;
		- `daily`: at most one email a day, listing what's new;
		- `none`: no email; the worker checks the site, where the dashboard tile shows the count.
	- **The default is `hourly`** until a worker chooses.
	- **One job does all four:** `notify_feedback_queue` runs every five minutes. For each worker it finds the new items in their domains since their own stamp, then sends per their pace. So "each one" arrives within five minutes, and a busy afternoon of reports never slows the person sending one (photo removal's email takes seconds, inline).
	- "At most one an hour" means the first item after a quiet spell goes out at the next run, and later ones wait for the hour to pass. "A day" works the same way.
	- **Every email shows kinds, counts and listing names, and links to `/admin/feedback`. It never shows a reporter's address or message.**
	- **Each worker's stamps live in their own row** (`feedback_email_paces`, §1.3): how far they've been told, and when the last email went. A worker seen for the first time starts from now, so nobody gets a backlog. The queue page still shows everything.
	- **`photo_removal` items are left out** of these emails, because CM3's email has already gone to the same people at once (OQ2). The `none` pace doesn't silence that email (OQ12).
	- The job is written to take other item kinds, so CM2's tabs can join it.
13. **Keeping things** (OQ9): a daily job, `purge_old_feedback`, deletes resolved and dismissed items once they've been decided longer than the keeping period.
	- The period is a site setting: **365 days by default, from 30 to 1,825 (five years)**, set on the admin-only Site settings page. "Keep forever" isn't offered.
	- Shortening it deletes the older decided items at the next daily run, and the card says so.
	- Pending items and claims are kept whatever the setting.

# Layered work items

### 1. db_schema

- [x] 1.1 **`listing_reports`** (`db_schema/listing_reports.{h,cpp}`):

	| Column | Type | Notes |
	|---|---|---|
	| `id` | BIGSERIAL | |
	| `kind` | TEXT NOT NULL | CHECK in (`closed`, `moved`, `out_of_date`, `new_info`, `tip`, `owner_update`, `owner_confirmed`, `photo_removal`) |
	| `venue_id`, `organization_id`, `place_id`, `service_listing_id`, `guide_page_id`, `series_id`, `event_id` | BIGINT NULL | FKs, ON DELETE CASCADE |
	| `page_path` | TEXT | `''` default; site-relative, 300 at most |
	| `page_title` | TEXT | 200 at most |
	| `message` | TEXT | 5,000 at most in the database; the setting's limit on save |
	| `photo` | TEXT | `''`; which photo, for `photo_removal` only |
	| `effective_date_us` | BIGINT NULL | "since when", for `closed` and `moved` |
	| `reply_email` | TEXT | `''` default |
	| `person_id` | BIGINT NULL | FK → `people`, ON DELETE CASCADE; never set for a health listing (pin-down 11) |
	| `from_owner` | BOOLEAN | false; set when the sender holds an approved claim on the target, or on the series of the event it names (pin-down 8) |
	| `from_member` | BOOLEAN | false; set when sent signed in, even when `person_id` stays empty for a health listing (pin-down 6) |
	| `source` | TEXT | CHECK in (`site`, `newsletter`, `email`), default `site` |
	| `status` | TEXT | CHECK in (`new`, `resolved`, `dismissed`), default `new` |
	| `reviewed_by`, `reviewed_us`, `review_notes` | | EV1's reviewer quartet, as `events` has them |
	| `verified_stamped` | BOOLEAN | false |
	| `created_us`, `updated_us` | BIGINT | |

	- **CHECK `listing_reports_target`:** a `tip` has no target, and every other kind has exactly one.
	- **Indexes:** (`status`, `created_us`); each target column; `person_id`.
- [x] 1.2 **`listing_claims`** (`db_schema/listing_claims.{h,cpp}`):

	| Column | Type | Notes |
	|---|---|---|
	| `id` | BIGSERIAL | |
	| `person_id` | BIGINT NOT NULL | FK → `people`, ON DELETE CASCADE |
	| `venue_id`, `organization_id`, `service_listing_id`, `series_id` | BIGINT NULL | exactly one set; FKs, ON DELETE CASCADE |
	| `relationship` | TEXT NOT NULL | CHECK in (`owner`, `manager`, `organizer`, `staff`, `other`) |
	| `how_to_verify` | TEXT | 1,000 at most |
	| `status` | TEXT | CHECK in (`pending`, `approved`, `rejected`, `revoked`), default `pending` |
	| `reviewed_by`, `reviewed_us`, `review_notes` | | the reviewer quartet |
	| `created_us`, `updated_us` | BIGINT | |

	- **CHECK `listing_claims_exactly_one_target`.**
	- **One live claim per person per listing:** a partial unique index per target column, on (`person_id`, target) where `status` is `pending` or `approved`.
- [x] 1.3 **`feedback_email_paces`** (`db_schema/feedback_email_paces.{h,cpp}`), one row per queue worker (pin-down 12):

	| Column | Type | Notes |
	|---|---|---|
	| `id` | BIGSERIAL | |
	| `person_id` | BIGINT NOT NULL UNIQUE | FK → `people`, ON DELETE CASCADE |
	| `pace` | TEXT NOT NULL | CHECK in (`every_item`, `hourly`, `daily`, `none`), default `hourly` |
	| `told_through_us` | BIGINT | the newest item's `created_us` this worker has been told about |
	| `last_sent_us` | BIGINT | when their last email went; 0 for never |
	| `created_us`, `updated_us` | BIGINT | |

	The worker changes their pace whenever they like (create and update). The row goes when their account does. Someone who loses the permissions keeps the row, and the job skips them.
- [x] 1.4 **`create_app_tables.cpp`:** the three places (`MakeAppTables`, `AppTableCreationOrder`, `PopulateAppTables`), admin column labels, and admin enums for every CHECK list (GD4 §1's pattern, if it has landed). All three tables are admin-only in Manage Data (pin-down 10).
- [x] 1.5 **Tests:**
	- every CHECK refuses an unknown value;
	- `ReportTargetMatchesKind`: a tip with a target, and an `out_of_date` without one, are both refused;
	- `ClaimNeedsExactlyOneTarget`, across all four target columns;
	- `OneLiveClaimPerPersonPerListing`: a second pending claim is refused, but a new one after a rejection is allowed;
	- `OneEmailPacePerPerson`;
	- deleting a listing cascades its reports and claims;
	- deleting a person cascades their reports, claims and email pace.

	Then the live `--recreate_database` check (Mason runs it; tracked in §7.3).

### 2. table_helpers

- [x] 2.1 `TableHelpers::ListingReports` (`sql_util/table_helpers/listing_reports.{h,cpp}`):
	- `Insert`;
	- `GetById`;
	- `ListForPerson(personId)`, newest first;
	- `ListForQueue(statusFilter, domains, membersOnly, limit, offset)`, where `domains` is the set the caller may see (pin-down 10);
	- `CountNewByDomain()`, for the dashboard badge;
	- `ListNewSince(createdAfterUs, domains)`, oldest first and without `photo_removal`, for the workers' emails;
	- `UpdateMessage(id, personId, …)`, only while `new` and only the sender's;
	- `DeleteOwn(id, personId)`, only while `new`;
	- `Decide(id, status, reviewerId, notes, verifiedStamped)`;
	- `DeleteDecidedBefore(cutoffUs)`.

	**Tests:** each, with the domain filter shown keeping an events curator away from a guide report and a guide curator away from an event report; both see venue reports and tips.
- [x] 2.2 `TableHelpers::ListingClaims` (`sql_util/table_helpers/listing_claims.{h,cpp}`):
	- `Insert`;
	- `GetById`;
	- `ListForPerson`;
	- `ListForQueue(statusFilter, domains)`;
	- `UpdatePending(id, personId, relationship, howToVerify)`;
	- `DeleteOwn(id, personId)`: a pending or approved claim;
	- `Decide(id, status, reviewerId, notes)`;
	- **`HasApprovedClaim(personId, target)`**, the one CM2 calls;
	- `ListApprovedForPerson(personId)`.

	**Tests:** each, including `HasApprovedClaim` false for pending, rejected and revoked claims, and a series claim found for the series itself.
- [x] 2.3 `TableHelpers::FeedbackEmailPaces` (`sql_util/table_helpers/feedback_email_paces.{h,cpp}`):
	- `GetForPerson(personId)`;
	- `SetPace(personId, pace)`: inserts or updates;
	- `StartFrom(personId, nowUs)`: the first-seen row, with the default pace;
	- `RecordSent(personId, toldThroughUs, lastSentUs)`.

	**Tests:** each, and a second `SetPace` updating the same row.

### 3. business_logic (`business_logic/feedback/`)

- [x] 3.1 **`visitor_rate_limiter.{h,cpp}`:** `Feedback::VisitorRateLimiter`, moved from `PhotoRemovalRateLimiter` with the same behavior. Photo removal keeps its own instance and limits (3 and 20). Signed-out reports get a shared one (5 and 60), and signed-in reports one keyed by account (20, with no site-wide cap; pin-down 6). The report limits are read from the settings on each check, so a change applies at once. **Tests:** the photo-removal tests still pass unchanged, plus the new limits, and a full signed-out cap leaving a member free to send.
- [x] 3.2 **`listing_target.{h,cpp}`:** `ListingTarget { type, id }`, with:
	- `Parse(typeText, id)`;
	- `ColumnFor(type)`;
	- `DomainsFor(target)` (pin-down 10);
	- `Exists(transaction, target)`;
	- `IsHealth(transaction, target)`: a service listing with `is_health`;
	- `PublicPath(transaction, target)`: the page's path, from its slug or id;
	- `StampVerified(transaction, target, nowUs)`: sets `last_verified_at_us` on the right table. A venue report stamps the venue row and its guide profile (`venue_profiles.last_verified_at_us`), which is the date the venue page shows (v0.6). Events have no stamp, so it's a no-op that says so.
	- `SeriesOf(transaction, target)`: an event's series, if it has one, for pin-down 8's series claims.

	**Tests:** every type both ways, an unknown type, a missing row, health and not, each path, and the stamp on each table.
- [x] 3.3 **`report_helper.{h,cpp}`** (`Feedback::ReportHelper`):
	- **`Submit(transaction, request, viewer, limiters, visitor, nowUs)`**, in this order:
		- the spam trap;
		- signed out while the switch is off (§3.8): refused with `SIGN_IN_REQUIRED`;
		- the checks: kind (never `photo_removal`), target and length rules, a site-relative path, a reply address that looks like one, and `effective_date_us` only for `closed` and `moved`;
		- the owner kinds require an approved claim on the target, or on its series for an event;
		- the rate limit, by visitor or by account;
		- the insert, with `person_id` left empty for a health target, and `from_member` and `from_owner` set.
	- `UpdateOwn`, `DeleteOwn` and `ListOwn` for "Your contributions".
	- Error codes as photo removal names them (`REQUIRED`, `TOO_LONG`, `BAD_PAGE`, `BAD_EMAIL`, `RATE_LIMITED`), plus `BAD_TARGET`, `NOT_OWNER`, `NOT_EDITABLE` and `SIGN_IN_REQUIRED`.

	**Tests:**
	- each kind accepted;
	- each error code;
	- the spam trap dropped quietly;
	- with the switch off, signed out refused and signed in accepted;
	- a signed-in report on a health listing stored without `person_id` but with `from_member`;
	- an owner update refused without an approved claim, and marked `from_owner` with one;
	- a series claimant's report on one of its events marked `from_owner`;
	- edit and withdraw refused once decided, and refused for someone else's report.
- [x] 3.4 **`claim_helper.{h,cpp}`** (`Feedback::ClaimHelper`): `Submit` (signed in, confirmed email, claimable type (venue, organization, service listing or series), no live claim), `UpdateOwn`, `DeleteOwn`, `ListOwn`, and `Review(id, decision, notes, reviewer)` with the claimant's email (`FormatString` templates, `NormalizeCrLf`, `::Mail::LoadSenderAddress`). **Tests:** each rule, both emails, and revoking.
- [x] 3.5 **`feedback_queue_helper.{h,cpp}`:**
	- `ListForWorker(transaction, viewer)`: reports and claims the viewer may act on;
	- `Resolve(id, outcome, notes, stampVerified, notify, reviewer)`: decides, stamps through `ListingTarget::StampVerified` when asked, and sends the "we looked" email when asked and possible;
	- `Summary(viewer)`;
	- `CanNotify(report)` (v0.6): whether there's someone to tell (a reply address, or the account's confirmed one). Each queue row carries it as `can_notify`, and the page offers "Let them know" only then.

	**Tests:** domain filtering per kind of curator, an admin seeing all, the stamp set only when ticked, the email only when ticked, a decided item refused a second decision, and `can_notify` for each kind of sender.
- [x] 3.6 **`feedback_notifications.{h,cpp}`** (pin-down 12):
	- `Workers(transaction)`: everyone holding `manage_events` or `manage_guide` through a role, with a confirmed email, each once, with their domains;
	- `GetEmailPace(viewer)` and `SetEmailPace(viewer, pace)`, for the worker's own choice;
	- `RunFeedbackNotifications(transaction, db, secrets, mail, nowUs)`: for each worker, the new items in their domains since `told_through_us`, sent per their pace, then their stamps move forward. Each email names the pace they chose ("for each new item", "at most once an hour", "at most once a day"; v0.6);
	- `PurgeOldFeedback(transaction, secrets, nowUs)`: pin-down 13, reading the keeping period from §3.8.

	**Tests:**
	- nothing new means no mail and the same stamps;
	- `every_item` sends one email per item; `hourly` and `daily` send one listing, then nothing until the period passes; `none` sends nothing but still moves `told_through_us`;
	- a worker seen for the first time gets no backlog;
	- each worker gets only their domains, and a worker who lost the permissions gets nothing;
	- `photo_removal` items never appear;
	- no reporter address or message in any email;
	- a mail failure records an admin alert and still moves that worker's stamps;
	- the purge follows the setting, and keeps pending items and claims.
- [x] 3.7 **Photo removal joins the queue** (OQ2): `PhotoRemovalRequestHelper::Send` also inserts a `photo_removal` report, with the event or series as its target and the photo named. The email goes exactly as today. A curator takes the photo down in the event editor, then resolves the item. **Tests:** CM3's tests unchanged, plus the stored row, and the row stored even when every email fails. *(v0.6: the event and series pages now pass their id through the gallery to the form. Before that, no request was queued.)*
- [x] 3.8 **`feedback_settings.{h,cpp}`:** `Feedback::LoadFeedbackSettings` and `SaveFeedbackSettings`, as `Events::LoadGallerySettings` does it (`config_secrets`, keys in `app_secret_keys.h`):
	- `feedback_keep_days`: 365 by default, 30 to 1,825 (pin-down 13), else `KEEP_DAYS_OUT_OF_RANGE`;
	- `feedback_accept_signed_out`: true by default (pin-down 5);
	- `feedback_message_max_length`: 2,000 by default, 200 to 5,000 (pin-down 4);
	- `feedback_signed_out_visitor_hourly` (5, from 1 to 50), `feedback_signed_out_site_hourly` (60, from 10 to 1,000) and `feedback_member_hourly` (20, from 1 to 100) (pin-down 6).

	Each out-of-range value has its own `…_OUT_OF_RANGE` code naming the field. A missing or malformed value reads as the default. **Tests:** the defaults, a bad stored value, each end of the range, and saving one setting leaving the other alone.

### 4. endpoints

All thin: check, authorize, call business_logic. Each TU is anchored in `RegisterAllEndpoints()` with the `volatile` anchor.
- [x] 4.1 **`listing_reports.{h,cpp}`:**
	- `POST /api/listing_reports`: public, with the CSRF exemption for this path only and `Auth::ResolveClientIp` as the visitor. It **never reads the session**: it always sends as signed out, even when the visitor is signed in (v0.4);
	- `POST /api/listing_reports/mine`: the same body, sent as the signed-in member, through the CSRF check (401 signed out). The owner kinds come only this way. The form posts here when signed in (v0.4);
	- `GET /api/listing_reports/policy`: public, `{ accepts_signed_out, message_max_length }`, so the form knows what to show (pin-downs 4 and 5);
	- `GET /api/listing_reports/mine`;
	- `PATCH /api/listing_reports/<int>`;
	- `DELETE /api/listing_reports/<int>`.

	**Tests:** sent signed out and signed in; signed out with the switch off (401 with `SIGN_IN_REQUIRED`); the policy route both ways; past the CSRF guard on this route and nowhere else; the spam trap; the rate limit (429 with `RATE_LIMITED`); a 400 naming the field; and someone else's report is a 404.
- [x] 4.2 **`listing_claims.{h,cpp}`:**
	- `POST /api/listing_claims`;
	- `GET /api/listing_claims/mine`;
	- `PATCH /api/listing_claims/<int>`;
	- `DELETE /api/listing_claims/<int>`.

	**Tests:** signed-out is a 401; an unconfirmed email is refused; edit and delete only your own.
- [x] 4.3 **`admin_feedback.{h,cpp}`:**
	- `GET /api/admin/feedback/reports?status=&members_only=&limit=&offset=`;
	- `POST /api/admin/feedback/reports/<int>/resolve`;
	- `POST /api/admin/feedback/reports`: a curator adds a tip by hand (OQ10);
	- `GET /api/admin/feedback/claims`;
	- `POST /api/admin/feedback/claims/<int>/review`;
	- `GET /api/admin/feedback/summary`;
	- `GET` and `PUT /api/admin/feedback/email_pace`: the caller's own pace (pin-down 12).

	Each needs `manage_events` or `manage_guide`, and the helpers filter by domain.
	- `GET` and `PATCH /api/admin/feedback/settings`: the keeping period and the signed-out switch (§3.8). These need `admin_portal`, as honuware's upload-limit setting does, because they're site policy.

	**Tests:** a member is a 403; each kind of curator sees and decides only their items; an admin sees all; a curator can set their own pace but not another's; a curator is a 403 on the settings, and an out-of-range period is a 400 naming the field.
- [x] 4.4 **The job routes:** `POST /api/admin/notify_feedback_queue` and `POST /api/admin/purge_old_feedback`, gated by `run_scheduled_jobs` like EV4's. **Tests:** the permission, and the counts returned.
- [x] 4.5 **Tests across the routes:** `FeedbackRoutesAreAnchored` (each route answers in a Release-style build, which the test-count floor also guards). *(Done another way, v0.4: each route's own test file fails with a 404 if its TU isn't linked, so there's no separate anchor test.)*
- [x] 4.6 **The scheduler:** two rows in the helper's job catalog (EV4 §4's table): `notify_feedback_queue` every 300 seconds (pin-down 12) and `purge_old_feedback` every 86,400. **Tests:** the catalog test lists both.

### 5. client

- [x] 5.1 **The seam:** `core/feedback-access/feedback-access.ts` (abstract), `.http.ts` and `.mock.ts`, wired in `app-access-providers.ts` and `.mock.ts`. The mock keeps reports, claims, the worker's email pace and the two settings in memory so the offline demo works. **Specs:** each call over HTTP; the mock's rules match the server's.
- [x] 5.2 **`shared/components/report-listing`** (`app-report-listing`), modeled on `app-photo-removal-form`.
	- A link, "Something wrong or out of date? Tell us", opens a short form in place: the four kinds as radio buttons, "Since when?" through `hw-simple-date` for `closed` and `moved`, the message, the optional reply address, the hidden `website` field, Send and Cancel.
	- It checks the server's rules first, with the same words. When sent, it says "Thanks. We'll check it." If sending fails, it shows the site's address with the report written out.
	- Signed out, the form carries "Sign in to follow this report and see our answer" (`returnUrl` back to the page). While the switch is off, a signed-out visitor sees only "Sign in to tell us" (pin-down 5).
	- **Where it goes:**
		- inside `app-freshness-footer`, which gains optional `targetType`, `targetId` and `pageTitle` inputs. With them, the footer shows the link. One line per page passes them: venue, organization, place, guide article, scene landing, neighborhood and series;
		- on the event page directly, since it has no footer;
		- on each card of `/guide/services`.

	**Specs:** each kind, the date shown only for two kinds, the server's errors, the fallback, signed out with the switch on and off, the footer with and without a target, and each page passing its target.
- [x] 5.3 **`/tips`:** a page with the tip form and the "events go through the submit form" link. It's linked from the site footer (one line in Stream C's chrome). **Specs.**
- [x] 5.4 **Claims:**
	- "Is this yours? Claim it" on the venue, organization and series pages and on each services card.
	- It opens a short form: relationship, which of the three checks they can do (pin-down 8), and Send. Signed out, it sends the visitor to sign in and back (`returnUrl`, as `/events/submit` does).

	**Specs.**
- [x] 5.5 **`/account/contributions`** ("Your contributions"), with two tabs:
	- **Reports & tips:** each with its status; edit and withdraw while `new`.
	- **Listings you manage:** pending claims (edit, withdraw), approved ones ("Send an update", "Everything's still right", "Stop managing this"), and rejected or revoked ones with the curator's note. A series' update can pick one of its upcoming dates.

	The header's account menu gains "Your contributions". **Specs:** each state, and the empty states.
- [x] 5.6 **`/admin/feedback`,** behind `AdminAreaGuard`, with two tabs:
	- **Reports & tips:** filter by status, and "Members only". Each row shows its kind, the listing (linking to its public page), the message, "from the listing's owner" or "from a member" when it is, and the reply address for curators only. Resolve and Dismiss open the notes box and the two ticks (pin-down 9). "Add a tip" covers OQ10. A photo-removal row names the photo and links to the event editor.
	- **Claims:** approve, reject or revoke, with notes.
	- **"Email me about new items"** at the top: Each one · At most hourly · At most daily · Never (I'll check the site). It saves at once (pin-down 12). Under it, for `manage_events` holders: "Photo-removal requests still email you at once" (OQ12).

	**Specs:** each action, the filter, the pace control, and a curator seeing only their own items. The server filters; the spec checks the page shows what it's given.
- [x] 5.7 **The dashboard:** a "Feedback" tile for everyone the admin door lets in, with a count of new items from `/api/admin/feedback/summary`. **Specs:** the tile per role and the count.
- [x] 5.8 **Site settings** (`/admin/settings`, admins only): a "Feedback" card beside the upload limit, with honuware controls first.
	- "Keep decided reports and tips for [365] days" (30 to 1,825). Shortening it says older decided items go at the next nightly clean-up.
	- "Accept reports and tips from people who aren't signed in" (on).
	- The message length and the three hourly limits (pin-downs 4 and 6).

	**Specs:** loading, saving each, the range errors, and the mock keeping them all.

### 6. test_helper

- [x] 6.1 Commands (short aliases chosen so none collide): *(Built with snake_case flags such as `--target_type` and `--person_id`, a few extra flags, and the aliases `cr`, `lr`, `rr`, `cc`, `rc` and `ep`; see v0.5.)*
	- `create-report --kind --target-type --target-id [--message] [--person]`;
	- `list-reports [--status]`;
	- `resolve-report --id [--dismiss] [--verify]`;
	- `create-claim --person --target-type --target-id`;
	- `review-claim --id --decision`;
	- `set-email-pace --person --pace`.

	**Tests:** registration, aliases and each command's output.

### 7. Gates

- [x] 7.1 Docker plus Windows green after each server slice ("Windows: N passed. Linux: M passed."). Raise the floor at the end. *(12/5: Windows: 2,799 passed. Linux: 2,799 passed. Floor raised from 2,562 to 2,789 in `build_and_test.sh`. 12/5, after the walkthrough's three server fixes: Windows: 2,802 passed. Linux: 2,802 passed, at the pinned SHA. Floor raised to 2,792.)*
- [x] 7.2 Vitest green with the count. `ng build` for local, development and production. *(12/4: 84 files, 703 tests; all three builds succeed. Production's initial-bundle budget warning predates CM1, at 913.92 kB against 911 kB on 11/12. 12/5, after the walkthrough fixes: 84 files, 713 tests; all three builds succeed, and production's initial bundle is 914.26 kB, with the same budget warning.)*
- [ ] 7.3 Live seed check after §1 (destructive, announced; Mason runs it).
- [ ] 7.4 **Manual loop (Mason), on a phone as well as desktop:** *(12/5: Claude ran every step below in Playwright against a throwaway database, at desktop (1440×900) and phone (390×844) sizes, and fixed the bugs it found (v0.6). Mason's click-by-click steps, with screenshots, are in [[#7.4 Manual verification steps]] below.)*
	- signed out, report a venue closed with a date; it appears in the queue;
	- resolve it with "mark verified"; the venue's "Verified" month changes;
	- send a tip; it says events go to the submit form;
	- report a health listing while signed in; it isn't under "Your contributions";
	- claim an organization, approve it in the queue, get the email, send "Everything's still right", and see it marked "from the listing's owner";
	- claim a series, approve it, and report one of its dates cancelled; it's marked "from the listing's owner";
	- an events curator and a guide curator each see only their own items;
	- try each email pace: "Each one" mails within five minutes per item; "At most hourly" sends one list, then stays quiet for the hour; "Never" sends nothing. No email shows a reporter's address or words;
	- send a photo-removal request: its email arrives at once as today, and it's in the queue until resolved;
	- turn off signed-out reports on Site settings: a signed-out visitor sees "Sign in to tell us"; turn it back on.

#### 7.4 Manual verification steps

These are Mason's click-by-click steps for §7.4. On 12/5, Claude ran every one of them in Playwright, at desktop (1440×900) and phone (390×844) sizes. The run used a throwaway copy of the database, and a local catcher took all the mail. The bugs it found are fixed (v0.6), so these steps describe what the screen shows now. The pictures come from that run.

**Phone checks:** use your phone on the same network, or Chrome's device toolbar (F12, then the phone icon, then "iPhone 12 Pro", which is 390×844). Each step below is the same at both sizes unless it says otherwise. Your **account menu** is your first name, at the right of the purple header. It holds My account, My submissions, Your contributions and Logout, and for admins and curators **Admin Dashboard** and **Manage Data** too.

##### Before you start

- **Your database needs CM1's tables first.** As of 12/5 your `communityfinder` database has none (no `listing_reports`), so the server's startup check will say the database is older than the build. Run the §7.3 live check first: `communityfinder_database_helper.exe --recreate_database --populate_sample_data`, with `HONUWARE_ALLOW_DESTRUCTIVE=1`. **It wipes the database.** The sample data has the listings these steps name (Queer Craft Fair with its photos, Board Game Night, Neighborhood Health Clinic, Night Owls Book Club).
- **Run the app:** start the server from Visual Studio (port 18081), then `ng serve` in `ui` (port 4201). Open http://localhost:4201.
- **Email is real.** Your dev Gmail sends real mail, and it can land in spam. For the test accounts, use plus-addresses of your own Gmail (`you+riley@…`, `you+casey@…`, `you+gale@…`) so every email comes to you.
- **The other admins get curator email too.** Everyone holding the events or guide permission with a confirmed email gets the queue emails (§7.4.8) and photo-removal emails (§7.4.9). On your database that includes the two other admin accounts. To keep them out of it, run these steps on a copy of the database.
- **Three test accounts.** Register each from the header's **Register**, then click the link in its confirmation email:
	- **Riley**, a member (§7.4.4–7.4.6);
	- **Casey**, who becomes an events curator (§7.4.7);
	- **Gale**, who becomes a guide curator (§7.4.7).
- **Use a private window for "signed out"**, so you stay signed in as admin in the main one.
- **Rate limits.** One visitor can send 5 signed-out reports and 3 photo-removal requests an hour. Restarting the server clears both.
- **Queue emails (§7.4.8) come from the `notify_feedback_queue` job.** Run it either way:
	- **The scheduler, `communityfinder_helper.exe`** (`src\scheduler`). Start it from Visual Studio's startup list, with the server running. It signs in as the scheduler account and calls the server's job route every five minutes, so expect to wait up to five minutes.
	- **Or right away with the test helper.** In a terminal, in `server\communityfinder_server\out\build\x64-Debug\src\test_helper`, run `communityfinder_test_helper.exe --command=run-job --name=notify_feedback_queue`. The test helper isn't the scheduler and doesn't call the server. It runs the job's own code once, straight against your `communityfinder` database, and sends the emails itself. It prints what it did, for example `notify_feedback_queue: {"emails_sent":4,"items_told":8,"workers":5}`. Its default database settings match yours, so it needs no setup.
	- **Using both is fine.** The job records in the database what it has told each person, so a run after another run finds nothing new.

##### 7.4.1 Report a venue closed, signed out

1. In the private window, open **Guide**, then **Venues**, then a venue whose page ends with "Verified" and a month **before** this one. §7.4.2 changes that month, so a venue already verified this month shows nothing.
2. At the bottom of the page, under the "Verified …" line, click **Something wrong or out of date? Tell us**.
	- *You'll see:* a card headed "Something wrong with *venue*?", the line "Sign in to follow this report and see our answer. Sent without signing in, it can't be changed or taken back later.", and **What's changed?** with four choices: It's closed, It moved, Something here is wrong or out of date, There's something new.
3. Click **It's closed**.
	- *You'll see:* a **Since when? (optional)** box with a calendar button.
4. Click the calendar button and pick a date earlier this month.
5. Type in **What did you notice?**. In **Your email (optional)**, type an address you can read. The hint under it says "If you'd like to hear back."
6. Click **Send**.
	- *You'll see:* "Thanks. We'll check it." and a **Close** button.

![[cm1-mv-venue-report-phone.png|320]]

**Also try:** click Send with **What did you notice?** empty. You'll get an error. Start typing and the error goes away at once.

##### 7.4.2 Resolve it, and mark the venue verified

1. In the main window, as admin, open **Admin Dashboard** from your account menu.
	- *You'll see:* a **Feedback** tile, "Reports, tips and claims about listings", with "*N* waiting".
2. Click **Feedback**.
	- *You'll see:* an **Email me about new items** card, then the tabs **Reports & tips** and **Claims**. Under them are the filters **New / Done / Dismissed / All**, a **Members only** switch and an **Add a tip** button.
3. Find your report's card. It shows "Waiting for a look", "It's closed · Venue · Sent *date* · Since *date*", your message, and "Reply to *address*".
4. Click **Resolve**.
	- *You'll see:* a **Notes** box with the hint "What you checked, and what you did. If you let them know, the email carries these words.", then **I checked the facts: mark the listing verified today** (not ticked) and **Let them know** (ticked).
5. Type a note, tick **I checked the facts…**, and click **Resolve it**.
	- *You'll see:* the toast "Resolved. We let them know." The card now says **Done**, and it stays where it is until you reload or change the filter. That's by design.
6. Open the venue's page again. The bottom line now says **Verified** and this month.
7. The reply address gets "About your note on *venue*": "Thanks for telling CommunityFinder about *venue*. We looked into it. We've acted on it. What we found: *your note*."

![[cm1-mv-resolve-phone.png|320]]
![[cm1-mv-verified-desktop.png|640]]

##### 7.4.3 Send a tip, signed out

1. In the private window, scroll to the footer and click **Tell us what we're missing**.
	- *You'll see:* "Know a bar, a group, a place or a service we don't list?…", then **Know of an event?** "Events go through the event submission form instead, so we can list its date and details.", and a **Your tip** card.
2. Type in **What is it, and where?** and click **Send**.
	- *You'll see:* "Thanks. We'll check it."
3. As admin, it's on Feedback as **A tip**.

##### 7.4.4 A member's reports

1. Sign in as Riley (private window). Open **Guide**, then **Services**. On a health listing's card (in the sample data, "Neighborhood Health Clinic"), click **Something wrong or out of date? Tell us**.
2. Choose **Something here is wrong or out of date**, type, and click **Send**.
	- *You'll see:* "Thanks. We'll check it. We don't keep reports about health services with your account, so this one won't be under Your contributions."
3. Open an organization (**Guide**, then **Organizations**), report **There's something new**, and Send.
	- *You'll see:* "Thanks. We'll check it. You'll find it under Your contributions."
4. Open **Your contributions** from Riley's account menu.
	- *You'll see:* the organization report, with **Edit** and **Withdraw**. The health report isn't there. The page says "Reports about health services aren't kept with your account, so they don't show here."
5. Click **Edit** and change the kind to **It's closed**. Pick a date, change the message, and click **Save**. The card shows the new kind and date.
6. Click **Withdraw**, then **Keep it**. Nothing changes. Click **Withdraw**, then **Withdraw it**, and the card goes.
7. As admin, the health report's card says **From a member**. Click **Dismiss**: there is **no** "Let them know" box, because no account or address goes with a health report.

##### 7.4.5 Claim an organization, approve it, and use the owner tools

1. As Riley, open an organization and click **Is this yours? Claim it**.
	- *You'll see:* "Is *name* yours?" and **How are you connected to it?** (I own it, I manage it, I organize it, I work there, Something else). Then **How can we check? Tick any you can do.**, with three boxes, and **Anything else that helps us check (optional)**.
2. Click **Send** with nothing chosen. You'll see the error "How are you connected to it?". Pick **I organize it** and the error goes.
3. Tick **The business can answer your message at its listed contact**, type a note, and click **Send**.
	- *You'll see:* "Thanks. We'll check and email you either way. You'll find it under Your contributions."
4. As admin, go to **Feedback**, then the **Claims** tab. The filters are **Waiting / Approved / Declined / Ended / All**; on a phone they fit on one line. The card shows the listing, "Waiting for a look", "Organization · Claimed *date*", "Riley … (*email*) · I organize it", the ticked ways as a bulleted list, and Riley's note under them.
5. Click **Approve**, type **Notes** (the hint says "What you checked. The email to them carries these words."), and click **Approve it**.
	- *You'll see:* the toast "Approved. We've emailed them."
6. Riley gets "Your claim on *name* is approved": "Hi Riley, We've approved your claim on *name*. From Your contributions you can now send us updates about it, or tell us everything's still right… What we checked: *your notes*."
7. As Riley, open **Your contributions**, then the **Listings you manage** tab. The card says **Approved**, shows "Our note: …", and has **Send an update**, **Everything's still right** and **Stop managing this**.
8. Click **Everything's still right**. Toast: "Thanks. We've noted it's all still right."
9. Click **Send an update**, type in **What changed?**, and click **Send**. Toast: "Sent. We'll take a look and update the listing."
10. As admin, Feedback has two new cards for it, "Everything's still right · Organization" and "An update from the owner · Organization". Each says **From the listing's owner**.

![[cm1-mv-claim-desktop.png|640]]
![[cm1-mv-approve-phone.png|320]]

##### 7.4.6 Claim a series, and report one of its dates

1. As Riley, open a series (**Events**, then **Recurring**, then a series such as "Board Game Night"). Claim it as in §7.4.5. As admin, approve it.
2. As Riley, on the series page, open one of its **Upcoming dates**. Click **Something wrong or out of date? Tell us**.
	- *You'll see:* the first choice reads **It's cancelled**, not "It's closed". Choosing it shows **no** "Since when?" box, because an event is a single date.
3. Choose **It's cancelled**, type, and click **Send**. You'll see "Thanks. We'll check it. You'll find it under Your contributions."
4. In **Your contributions**, open **Listings you manage**, then the series card, then **Send an update**. There's an **About** list, with **The whole series** and then **Just** *each upcoming date*. Pick a date, type, and click **Send**.
5. As admin, Feedback shows "It's cancelled · Event" and "An update from the owner · Event". Both say **From the listing's owner**.

![[cm1-mv-event-cancelled-phone.png|320]]
![[cm1-mv-about-date-phone.png|320]]

##### 7.4.7 Each curator sees only their own items

Casey gets the existing **curator** role (events). Gale gets a new **Guide Curator** role (guide).

1. **Make the role.** Open **Manage Data** from your account menu. In the **Table** list, choose **Roles**, then click **New Item**. Enter Name "Guide Curator" and a description, then click **Create**.
	- The page stays on the form, with no message. That's honuware's page. To check that it worked, choose **Roles** in the Table list again: Guide Curator is now a row.
2. **Give it the permission.** On the **Guide Curator** row, click the **Role Permissions** chip, then **New Item**. If **Role** isn't already filled in, pick **Guide Curator**. For **Permission**, type `manage_guide` and pick it. Click **Create**. Back on Role Permissions, the role's list shows "Guide Curator · manage_guide".
3. **Give out the roles.** Open **Admin Dashboard**, then the **Roles & Permissions** tile. Under **Role**, choose **curator**. In **Add a person**, type "casey", pick Casey, and click **Add**. Then choose **Guide Curator** and add Gale the same way.
4. **Casey.** Sign in fresh, in a private window, so the new role takes effect. Open **Admin Dashboard** from Casey's account menu.
	- *You'll see:* the tiles **Events**, **Feedback** ("*N* waiting") and **Manage Data** ("Browse and edit the events tables").
	- On Feedback: event reports, venue reports and tips, but no organization or service reports. The pace card ends "Photo-removal requests still email you at once." **Claims** shows series and venue claims, but no organization or service claims.
5. **Gale.** Sign in fresh. The tiles are **Feedback** and **Manage Data** ("Browse and edit the guide tables").
	- On Feedback: organization, service and venue reports and tips, with no event reports and no photo-removal line. **Claims** shows organization, venue and service claims, and no series claims. A venue belongs to both kinds of curator, so its reports and claims show for both.

![[cm1-mv-role-permission-desktop.png|640]]
![[cm1-mv-curator-dashboard-phone.png|320]]
![[cm1-mv-guide-claims-phone.png|320]]

##### 7.4.8 Email paces

1. At the top of Feedback, each curator picks a pace under **Email me about new items**: **Each one**, **At most hourly**, **At most daily**, or **Never (I'll check the site)**. Each change shows the toast "Saved."
	- Picking a pace starts it from now, so you won't get a backlog. Neither does a curator the job meets for the first time.
2. Set **Casey** to **Each one** and **Gale** to **Never**. Leave yourself on **At most hourly**.
3. In a private window, send two signed-out reports: one on an event, and one on an organization. Put an address in **Your email (optional)** and use words you'll recognize.
4. Wait up to five minutes for the scheduler (`communityfinder_helper.exe`), or run the job at once with the test helper (both are in "Before you start").
	- **Casey:** one email per event item, "New on Feedback: Something out of date: *event*", ending "You get these emails for each new item."
	- **You:** one email, "2 new on Feedback", listing both and ending "You get these emails at most once an hour."
	- **Gale:** nothing.
	- **No email** contains the reporter's address or words. Each has only the kind and the listing's name, and an **Open Feedback** link.
5. Send one more event report and run the job again. Casey gets another email. You get nothing until an hour has passed since your last one; after that, a single item reads "New on Feedback: …" and still says "at most once an hour".

##### 7.4.9 Photo removal

1. In a private window, open an event with photos (in the sample data, "Queer Craft Fair"). Click a photo.
	- *You'll see:* the photo full size, its caption, and under it "2 of 3" and **Ask us to remove this photo**.
2. Click **Ask us to remove this photo**.
	- *You'll see:* "About photo 2 of 3 ("…") on *event*.", **Anything we should know (optional)** and **Your email (optional)**.
3. Type, add an address, and click **Send**. You'll see: "Thanks. Your request has gone to the people who look after this site. If the photo shouldn't be up, we'll take it down."
4. The email arrives **at once**, whatever anyone's pace is, even Never. It goes to the site address and every events curator. The subject is "Photo removal request: *event*", and it gives which photo, their message, the reply address, and where to take the photo down.
5. As admin, Feedback has a card, "Remove a photo · Event", with "Photo: photo 2 of 3 (…)" and "Take the photo down in **the event editor**, then resolve this." Click **the event editor**. The Events page opens on **Edit Event** with that event loaded, and its **Gallery** has a **Remove** button on each photo.
6. Back on Feedback, click **Resolve**, leave **Let them know** ticked, and click **Resolve it**. Toast: "Resolved. We let them know." The requester gets "About your note on *event*".
7. **Also try:**
	- **Ask us to remove a photo**, under the grid. Its box reads "Which photo, and anything we should know", and you have to fill it in.
	- A fourth request within the hour shows "You've sent several requests in the last hour. Please email us at *address* instead."

![[cm1-mv-photo-viewer-phone.png|320]]
![[cm1-mv-photo-queue-phone.png|320]]

##### 7.4.10 The signed-out switch

1. As admin, open **Admin Dashboard**, then the **Site settings** tile. In the **Feedback** card, turn off **Accept reports and tips from people who aren't signed in**. Click **Save**; the toast says "Saved."
2. In a private window, on any guide page, click **Something wrong or out of date? Tell us**. You'll see only **Sign in to tell us** and **Cancel**. **Tell us what we're missing** shows **Your tip** with **Sign in to tell us**. **Ask us to remove a photo** still opens its form.
3. Click **Sign in to tell us**. It goes to the sign-in page, and after you sign in it brings you back to the page you were on.
4. Turn the switch back on and click **Save**.

![[cm1-mv-sign-in-only-phone.png|320]]
![[cm1-mv-settings-phone.png|320]]

##### Things you may notice that are expected

- A decided card stays where it was, showing its new status, until you reload or change the filter.
- The curators' email calls an event report "Reported closed: *event*". The site says "It's cancelled".
- Manage Data's **Create** gives no confirmation (§7.4.7).
- The browser console shows `get_scaled_photo` 400/404 errors for accounts with no profile photo. This predates CM1.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

*Mason answered all eleven on 12/4, then the follow-ups on OQ1 and OQ3 and the new OQ12 the same day. All twelve are decided.*

1. **Who works the queue?** Reports are about things that belong to two streams.
	- *Rec: whoever can edit the thing, with no new permission.* `manage_events` holders get events and series. `manage_guide` holders get the guide's listings. Both get venues and tips. Admins get everything. The person who gets the report can fix it.
	- *Alternative:* a new `manage_community` permission and a "Community moderator" role, so someone can work the queue without editing listings. Then that person needs a curator to make every fix.
	- **What I need from you:** "agreed", or "new permission".
	- Mason- Is this just approving things that are submitted to the queue without editing them?
	- **Answer to Mason's question (12/4): under my recommendation, no. The person who works the queue also fixes the listing.**
		- **Nothing in the queue is "approved" onto the site.** A report is a lead (pin-down 1), for example "Rosie's closed in October." The curator checks it, marks Rosie's closed in the admin editor, then resolves the report. Approving a claim changes no listing either. It only marks the owner's later updates as theirs.
		- So the real work is the edit, and under the recommendation the same person does both.
		- **The alternative is the "queue only" role you describe.** A `manage_community` holder could read reports, resolve or dismiss them, approve or reject claims, and add tips, but couldn't change a listing.
			- Every real fix would go to a curator, so each report is handled twice.
			- "I checked the facts" would let someone who can't correct a wrong fact stamp the listing verified.
		- **It earns its place only if you want people triaging whom you wouldn't trust to edit,** such as a brand-new volunteer. It can be added later: a seed line, a role, and the queue's domain filter learning "everything". Nothing in the tables depends on it.
	- **What I need from you now:** "agreed" (curators work the queue) or "new permission".
	- Mason- Let's just keep it based on a permission that can actually resolve the issues. Having a triage permission that can't actually make the changes seems unnecessary.
	- **Decided (12/4): whoever can edit the thing works its queue items,** with no new permission (pin-down 10). The "if OQ1 goes the other way" line is gone from both this doc's and CM2's shared section.
2. **Should photo-removal requests join the queue?** Today the email is the request: nothing is stored, so nobody can see whether a request was handled. The photo policy promises a day.
	- *Rec: yes.* The form, the route and the email stay exactly as they are. The request is also stored as a `photo_removal` report, so it shows in the queue until someone resolves it.
	- *Alternative:* leave photo removal as email only.
	- **What I need from you:** "yes" or "leave it".
	- Mason- I like the idea of putting them in the queue
	- **Decided (12/4): yes.** Planned as §3.7. The form, the route and the email stay as they are, and the request is also stored, so it shows in the queue until resolved. Whether a worker who picks "Never" still gets its email is OQ12.
3. **Should reporting need an account?**
	- *Rec: no for reports and tips, yes for claims and owner updates.* The person who notices a closed bar is rarely a member. The spam trap and rate limits keep floods out, as they do for photo removal.
	- *Alternative:* sign-in for everything, which stops drive-by abuse but loses most reports.
	- **What I need from you:** "agreed" or "sign-in for everything".
	- Mason- I'm on the fence here. I frequently avoid participating in community things on sites that require an account, but I also really want to push towards an account based model and unauthenticated things can be abused.
	- **Reply (12/4): all three concerns can be met at once.** Keep the door open, make the account clearly the better way in, and keep a switch for the day abuse shows up. Pin-downs 5 and 6 now say this:
		- **Anyone can report or tip,** so people who avoid accounts, you included, still tell us a bar closed.
		- **The account earns its keep.**
			- The form says "Sign in to follow this report and see our answer."
			- Signed in, you can see, edit and withdraw what you sent, and hear back without typing an address.
			- Members get their own rate limit (20 an hour), outside the cap that a flood of anonymous spam would fill.
		- **Abuse has a one-click answer:** an admin switch on Site settings, "Accept reports and tips from people who aren't signed in", on by default. Turned off, a signed-out visitor sees "Sign in to tell us". No deploy is needed.
		- **Curators can tell them apart:** the queue marks members' items and can show those alone.
		- **The abuse risk is small to start with.** A report changes nothing on the site by itself (pin-down 1), so the worst an abuser can do is fill the queue, and the spam trap and rate limits cap that.
		- **One cost if the switch is ever off:** CM2 sends suggestions of health services through an anonymous tip. With the switch off, that tip needs an account and is linked to it, because a tip names no listing for pin-down 11 to recognize as health. CM2 would need its own answer then.
	- *Rec: open, with the switch.*
	- *Alternative:* sign-in for everything. It's the same build with the switch starting off.
	- *Alternative:* open with no switch, as first drafted.
	- **What I need from you now:** "open with the switch", "sign-in for everything", or "open, no switch".
	- Mason- Open with the switch.
	- **Decided (12/4): open, with the switch,** as pin-downs 5 and 6 describe. Following Mason's CM2 instruction that numbers like these be settings, the three hourly limits are admin settings too (§3.8).
		- CM2 left health services out of recommendations entirely (its OQ2), but its health-service suggestions still come here as tips, so the cost noted above stands if the switch is ever turned off.
4. **How should the queue's workers hear about new items?**
	- *Rec: one email an hour at most, per worker, listing what's new for them.* Photo removal keeps its own email at once, because it's urgent.
	- *Alternative:* an email for every item, as photo removal does. That's simple but noisy once reports flow.
	- *Alternative:* no email, only the dashboard's count.
	- **What I need from you:** "hourly", "every item", or "dashboard only".
	- Mason- I'd like individual moderators to be able to configure this and have the option between email per item, one a day, one an hour, and none / login to site.
	- **Decided (12/4): each worker picks one of four paces: each item, at most hourly, at most daily, or never.** Hourly until they choose. Planned as pin-down 12, §1.3, §3.6 and the control on `/admin/feedback` (§5.6).
		- One job running every five minutes does all four, so "each item" arrives within five minutes and nobody waits on email while sending a report.
		- Each worker's stamps are kept in their own row, so changing pace never re-sends old items.
5. **What can be claimed?**
	- *Rec: venues, organizations and service listings at launch.* Those are the businesses and groups with someone to claim them.
	- *Alternative:* series too, for organizers of recurring nights. Series are Stream A's, and their organizer often isn't the venue. It's a small addition later.
	- **What I need from you:** "agreed" or "add series".
	- Mason- Let's add the series.
	- **Decided (12/4): venues, organizations, service listings and series.** `listing_claims` gains `series_id` (§1.2), and the claim link goes on series pages (§5.4).
		- Series claims go to `manage_events` holders, who edit series.
		- A series claim covers its dates: an organizer's update can name one night ("this Friday is cancelled"), and their reports on its events are marked "from the listing's owner" (pin-down 8).
6. **What does an approved claim give, and does the public see it?**
	- *Rec:* the owner can send updates and "everything's still right", marked for curators, and sees their listings. **No public badge at launch:** "Claimed" can read like an endorsement, and the listing policy says listings are editorial.
	- *Alternative:* a quiet "Managed with its team" line on the listing, which RT5's outreach kit could use ("claim your listing").
	- **What I need from you:** "agreed" or "show the line".
	- Mason- Agreed
	- **Decided (12/4): as recommended.** Owners' updates are marked for curators, and there's no public badge.
7. **How does a curator check a claim?**
	- *Rec: the curator's judgment, with what they checked written in the notes.* Good signs: the claimant's confirmed email is at the business's own domain; or they post a code we give them from the business's official account; or the business answers our message at its listed contact. The form asks which they can do.
	- *Alternative:* a phone call to the listed number for every claim. That's surer, but slow for a volunteer team.
	- **What I need from you:** "agreed", or what you'd require.
	- Mason- Let's go with the recommendation. Phone calls are a pain in the ass.
	- **Decided (12/4): the curator's judgment, with what they checked written in the notes.** No phone calls. The form asks which of the three checks the claimant can do (pin-down 8).
8. **Should resolving a report mark the listing verified?** GD1 says only a human check stamps "Verified".
	- *Rec: only when the curator ticks "I checked the facts".* A dismissed report never stamps.
	- *Alternative:* never from the queue; verifying stays in the admin editor only.
	- **What I need from you:** "agreed" or "never".
	- Mason- Agreed
	- **Decided (12/4): only when the curator ticks "I checked the facts".** Dismissing never stamps.
9. **How long should decided items be kept?**
	- *Rec: a year after they're decided, then deleted by the daily job.* That's long enough to see a pattern ("this bar keeps getting reported"), with nothing kept forever. Pending items and claims stay.
	- *Alternative:* 90 days, or forever.
	- **What I need from you:** "a year", or another period.
	- Mason- Let's make this a setting in the admin panel but default to a year.
	- **Decided (12/4): a setting, 365 days by default.** It goes on the admin-only Site settings page, beside the upload limit (§3.8, §5.8).
		- The range is 30 days to five years. "Keep forever" isn't offered, which holds the draft's "nothing kept forever".
		- Pending items and claims are kept whatever it says.
10. **Newsletter replies as tips (before RT3 exists).** The brainstorm's tips lane is "from newsletter replies". There's no newsletter yet.
	- *Rec:* `/tips` now, plus "Add a tip" in the queue, so a curator can paste in a reply or an email with `source` set to `newsletter` or `email`. Automatic intake waits for RT3's provider.
	- *Alternative:* wait for RT3 before building tips at all.
	- **What I need from you:** "agreed" or "wait".
	- Mason- I'll go with the recommendation.
	- **Decided (12/4): `/tips` now, plus "Add a tip" in the queue** for pasted replies and emails. Automatic intake waits for RT3.
11. **Reports about health services.** Pin-down 11 never ties a health-listing report to an account. The reporter can still leave an address on purpose.
	- *Rec: keep that rule, and add it to RT2's counsel question list* with CM2's health question.
	- *Alternative:* treat health reports like any other, which is simpler but ties an account to a clinic.
	- **What I need from you:** "agreed" or "treat them the same".
	- Mason- Agreed.
	- **Decided (12/4): keep the rule.** RT2 has no doc yet, so the outline's RT2 entry now names this question for its counsel review. CM2's own health question went away when its OQ2 chose "never". RT2's entry carries CM2's §0.2 questions instead.

*Added 12/4 from the answers to OQ2 and OQ4.*

12. **Should a worker who picks "Never" still get photo-removal emails?**
	- **Background:**
		- CM3 emails every photo-removal request at once to the site address and to everyone holding `manage_events`, because the photo policy promises a picture comes down within a day. OQ2 kept that email as it is.
		- OQ4 lets each worker choose "Never (I'll check the site)".
		- Photo-removal items are already left out of the paced emails, so nobody gets a request twice.
	- *Rec: yes. The photo-removal email ignores the pace.* It's rare and urgent, and it's about a real person's picture. The pace control says so: "Photo-removal requests still email you at once."
	- *Alternative:* it follows each worker's pace, and the site address still gets every request at once, so someone always hears. That works only if someone reads the site inbox every day, which was CM3 OQ11's worry.
	- **What I need from you:** "yes" or "follow the pace".
	- Mason- Yes
	- **Decided (12/4): yes.** The photo-removal email ignores the pace, and the pace control says so for `manage_events` holders (§5.6).

# Change Log

- **12/4/2026 (v0.1)** — Initial draft from the outline's CM1 blurb, the brainstorm's Pillar 5 and freshness architecture, GD1 §5 and §8, GD2's listing tables, GD3's pages, and CM3's photo-removal form (OQ8, Phase 2 §12). Written together with [[Bucket CM2 — Crowd recommendations]]: the shared tables, targets, permission rule, pages, client seam and rate limiter are pinned identically in both. One finding: GD1 §8.5's report mailto was never built, so no listing page has a report path today. No honuware change is needed. Eleven open questions.
- **12/4/2026 (v0.2)** — **Mason's answers.** Nine decided; OQ1 and OQ3 still open with replies; OQ12 new.
	- **OQ2:** photo removal is also stored as a queue item (§3.7). Its email is unchanged.
	- **OQ4:** each worker picks their own email pace (each item, hourly, daily, never). A new table, `feedback_email_paces` (§1.3), holds each worker's choice and stamps. The job now runs every five minutes, and the global `config_secrets` stamp is gone.
	- **OQ5:** series are claimable (`listing_claims.series_id`). A series claim covers its dates.
	- **OQ9:** the keeping period is a Site settings value, 365 days by default (§3.8, §5.8).
	- **OQ6, OQ7, OQ8, OQ10, OQ11:** as recommended. OQ11's question is now listed on the outline's RT2 entry.
	- **OQ1:** answered Mason's question (the queue's worker also makes the fix; a queue-only role is the alternative).
	- **OQ3:** a new recommendation written into pin-downs 5 and 6: open to everyone, with an admin switch to require sign-in, a member rate limit outside the anonymous cap, and `from_member` so the queue can show members' items alone.
	- Also fixed: §3.3 no longer handles `photo_removal`, which only ever comes through CM3's route (§3.7).
- **12/4/2026 (v0.3)** — **The last three decided.** Every open question is now answered.
	- **OQ1:** curators work the queue, with no new permission. The conditional `manage_community` line is gone from the shared section, here and in CM2. CM2's items now include organizations, still `manage_guide`'s.
	- **OQ3:** open, with the switch (pin-downs 5 and 6 as written in v0.2).
	- **OQ12:** the photo-removal email ignores the pace (§5.6 says so).
	- **More settings,** following Mason's CM2 instruction that numbers like these default to admin settings: the message length (2,000; the database allows 5,000) and the three hourly limits (§3.8, §5.8), plus `messageMaxLength` on the policy route.
- **12/4/2026 (v0.4)** — **Server built (§1–§4).** What changed from the plan while building it:
	- **The signed-in report gets its own route (security).** The plan had the CSRF-exempt `POST /api/listing_reports` also attach the signed-in person. That would let another site forge a report under a member's name, and honuware's `AllowWithoutToken` contract says an exempt route must not act for a signed-in person. So the public route never reads the session and always sends as signed out, and members post to `POST /api/listing_reports/mine`, which keeps the CSRF check (§4.1). §5.2's form picks the route by whether the visitor is signed in.
	- **API names are snake_case** like every other route: the policy route returns `accepts_signed_out` and `message_max_length`, and the settings route uses each setting's config key (`feedback_keep_days`, …) as its field name.
	- **A reporter's own view leaves out the curator's notes; a claimant's view includes them,** since OQ7 makes the note the claimant's answer.
	- **Table helpers gained** `CountNew(domains)`, an upper bound on `ListNewSince`, `ListPendingSince` and `CountPending` for claims, a `fromStatus` guard on `Decide` (so two curators can't both decide one item), and `MoveToldThrough`.
	- **The told-through stamp moves to the newest item told, not to "now",** so an item committed during a run is still found by the next one.
	- **More error codes:** `BAD_KIND`, `BAD_DATE`, `BAD_VALUE`, `NOT_FOUND`, `EMAIL_NOT_CONFIRMED` and `ALREADY_CLAIMED`, shared through `feedback_result.h`. Status codes: 401 `SIGN_IN_REQUIRED`, 403 `EMAIL_NOT_CONFIRMED` and `NOT_OWNER`, 404 `NOT_FOUND`, 429 `RATE_LIMITED`, 400 for the rest.
	- **Three more CHECKs** than §1 lists, so the database holds the limits the helpers check: `listing_reports_effective_date_check` (a date only on `closed` and `moved`), `listing_reports_lengths_check` (path 300, title 200, message 5,000, photo 500, reply address 254) and `listing_claims_how_to_verify_check` (1,000 at most).
	- **§4.5:** no separate anchor test. Every route is exercised through the app's routes in its own test file, which fails with a 404 if its TU isn't linked, and the test-count floor guards Release.
	- **The photo-removal form** now sends `target_type` and `target_id` (§3.7), so its queue item names the event or series. Without them it's emailed as before and not queued.
- **12/4/2026 (v0.5)** — **Client built (§5) and the test_helper commands (§6).** What changed from the plan while building them:
	- **The queue fails closed on an unseeded permission (server fix).** `ActiveUserHasPermission` throws when a permission isn't seeded (the test harness seeds none), which turned the admin routes into 500s. `admin_feedback.cpp` now treats that as "doesn't hold it", as `get_event_detail` does.
	- **Each form is split from its link.** `app-report-listing` and `app-claim-listing` are just the links. They open `app-report-listing-form` and `app-claim-listing-form`, which hold the forms and their services. So the listing pages' specs don't need the sign-in plumbing.
	- **Sign-in returns to more places.** `returnUrlAllowlist` gained `/events`, `/guide`, `/tips` and `/`, so "Sign in to tell us" and "Sign in to claim it" come back to the listing.
	- **`/tips` and `/account/contributions` load lazily.** Their forms bring the date picker, which added about 330 kB to the first download when they were eager.
	- **The dashboard tile counts new reports plus waiting claims** ("5 waiting"), and shows no count when nothing waits or the count can't load.
	- **A series' photo-removal row links to Gallery Photos** in Manage Data, matching the curators' email. An event's row opens the event editor.
	- **The Site settings card is the app's own,** since `@honuware/ui` has no ranged-number control yet. It follows the gallery-settings card: each number shows its default and range from the server, Save sends only what changed, and "Reset to defaults" fills them in.
	- **The test_helper flags are snake_case** like the other commands' (`--target_type`, `--target_id`, `--person_id`). A few more flags: `--notes` and `--notify` on resolve-report, `--notes` on review-claim, `--reply_email` on create-report, `--relationship` and `--how_to_verify` on create-claim, and `--members_only` on list-reports. resolve-report and review-claim need a login, so the decision records who made it, as add-gallery-photo does. Aliases: `cr`, `lr`, `rr`, `cc`, `rc`, `ep`.
- **12/5/2026 (v0.6)** — **Live walkthrough (§7.4).** Claude ran every manual step in Playwright against a throwaway database, at desktop and phone sizes. Mail went to a local catcher, so nothing reached a real inbox. These were found and fixed, with a test for each change in behavior:
	- **"Mark verified" on a venue didn't change the venue page.** The page shows the guide profile's date, which wasn't stamped. `StampVerified` now stamps both (§3.2). *(Server.)*
	- **A health report's thanks pointed to Your contributions,** where it never appears (pin-down 11). The server now says whether a report was `kept_with_account`, and the thanks follows it: a signed-in health report says it isn't kept there. *(Server and client.)*
	- **"Let them know" was offered with no one to tell.** A member's health report has no account behind it, so the email couldn't go. Each queue row now carries `can_notify` (§3.5), and the checkbox shows only then. *(Server and client.)*
	- **The curators' email misnamed the pace.** A one-item email to an hourly worker said "for each new item", and a list said "an hour or a day, as you chose". It now names their pace (§3.6). *(Server.)*
	- **Photo-removal requests were emailed but never queued.** The server side of §3.7 was built, but the gallery never passed its event or series to the form. The event and series pages now pass it. *(Client.)*
	- **An event report said "It's closed" and asked "Since when?".** An event is one date, so on an event the choice reads "It's cancelled" and asks for no date. The stored kind stays `closed`, and the queue and Your contributions use the same words. *(Client.)*
	- **An error stayed after it was fixed** in the report, claim and photo-removal forms and the Your contributions edit. Each now clears as soon as the form changes. *(Client.)*
	- **A claim's ways to check showed as raw "- " lines.** The queue and Your contributions now show them as a list, with the note under it. *(Client.)*
	- **On a phone, the Claims filters cut off "All".** The filter toggles now scroll and pad less on narrow screens (`.filter-toggles` in `styles.scss`). *(Client.)*
	- **On a phone, long field labels were cut off:** the queue's two Notes fields, "Your email, if you'd like to hear back (optional)" in the visitors' forms, and Add a tip's reply address. Each now has a short label ("Notes", "Your email (optional)", "Their email (optional)"), with the rest as a hint. *(Client.)*

	Noticed and left alone:
	- A decided card stays where it was, with its new status, until the page reloads or the filter changes. This is by design, so a curator sees what they just did.
	- The curators' email still calls a closed report on an event "Reported closed". It's email-only wording; the queue says "It's cancelled".
	- Manage Data's Create (honuware's page) stays on the form with no confirmation. Making the Guide Curator role there works, but looks as if nothing happened.
	- The header asks for a profile photo for people without one (`get_scaled_photo` 400/404 in the console). This predates CM1.
	- Photo-removal requests are limited to 3 per visitor per hour, and signed-out reports to 5. A manual run has to stay under those, or wait.

	Gates after the fixes: Windows: 2,802 passed. Linux: 2,802 passed (pinned SHA, floor 2,792). Vitest: 84 files, 713 tests. `ng build` succeeds for local, development and production.
