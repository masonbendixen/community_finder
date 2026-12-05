---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/4/2026
Version: 0.1
tags:
---

# Bucket CM2 — Crowd recommendations

**Track:** CM — Community · **Size:** M · **Stream:** D (owner: Mason or John-Michael)
**Needs:**
- **The three gates in §0, before any code:** a design review with Mason, a counsel touch on the referral framing, and the anti-gaming thresholds confirmed.
- **CM1 §1–§3:** `listing_claims` and `HasApprovedClaim` (no self-recommendation), `ListingTarget`, the rate limiter, and the `/admin/feedback` and `/account/contributions` pages that CM2 adds tabs to.
- GD2 and GD3 (done): `service_listings`, its `is_health` flag, and the `/guide/services` page.
- Accounts (done): a confirmed email and the account's age (`people.created_at`).

**Feeds:**
- **The guide's services layer:** the GSBA gap ("who's actually good"), which editorial can't keep up with alone.
- **RT2:** its counsel engagement takes CM2's questions (§0.2).
- **M5:** free-text reviews stay a separate go/no-go there, built on what CM2 learns.

# Context

Implements [[Initial Project Implementation Outline]] bucket CM2 and its OQ7. It started as Mason's comment on the brainstorm's services layer (Pillar 2.4, 8/5): *"there is an opportunity here to make this crowd sourced where we have people provide suggestions and actually do a vote. Possibly do reviews."* [[Brainstorming on the website]]

Mason's caution in OQ7: *"I definitely want to have a referral area but we need to be very careful to how we do this."* So this bucket is built around three rules:
- **Votes, not reviews.** A recommendation is positive by construction. There's no star rating, no thumbs-down and no free-text review. Negative reviews of named small businesses are the defamation and moderation risk, and they're a separate go/no-go with counsel (M5).
- **Health stays unattributed.** A recommendation of a health service can suggest something about the person's health, which Washington's My Health My Data Act covers. No name ever attaches to one, and §0.2 asks counsel how to store them at all (OQ2).
- **Hard to game.** One recommendation per account per listing, an account-age threshold, and no recommending a listing you've claimed.

**What already exists:**
- `service_listings` (GD2): `service_kind`, `is_health`, the freshness columns, and `/guide/services`, which shows them as cards.
- **One gap:** every non-health trade is one kind, `everyday-service`. A barber and a realtor can't be told apart (OQ3).
- From CM1: the claims, the shared target list, the queue page and the contributions page.

# Scope

**In:**
- the §0 gates;
- one-click "Recommend" on service listings, with a public count;
- a short tip with a recommendation, moderated before anyone sees it;
- "Suggest a business" for signed-in members, through the queue;
- "Recommendations" and "Suggestions" tabs on the contributions page, and the two moderation tabs on the queue page;
- the health rules, built but switched off until counsel clears them (OQ2).

**Out:**
- **free-text reviews, star ratings and thumbs-down** (M5's go/no-go);
- **recommendations on venues and organizations** (OQ1);
- **names on recommendations or tips** (OQ6);
- **sorting by count** (OQ7). Listing order stays editorial;
- **paid anything.** Money never buys a recommendation, a count or a position (the listing policy's bright line);
- **suggestions of health services** through this flow. Those go through CM1's anonymous tips (pin-down 9).

# Interface contracts this bucket must honor

1. **Namespaces (outline Contract 5).** Stream D's routes: `/api/listing_recommendations*`, `/api/business_suggestions*`, `/api/admin/feedback/recommendations*` and `/api/admin/feedback/suggestions*`. On the client, tabs on CM1's two pages.
2. **Shared-file etiquette (Contract 4).** One-line additions to `create_app_tables.cpp`, `web_app.cpp` and the CMakeLists. **`service_listings.service_kind` is Stream B's** (GD2). OQ3's new values are a cross-stream ping, with Mason owning Stream B.
3. **The listing policy (GD1 §8).** Listings are free and editorial. Recommendations sit beside the editorial listing and never decide whether something is listed.
4. **Privacy (brainstorm, MHMDA).** No public names. No IP address stored. Health handled as in pin-down 6.

# Shared with CM1 (pinned identically in both docs)

- **Tables:** CM1 creates `listing_reports` and `listing_claims`. CM2 creates `listing_recommendations` and `business_suggestions`.
- **Targets:** `target_type` and `target_id` in the API, from one list: `venue`, `organization`, `place`, `service_listing`, `guide_page`, `series`, `event`. In the database, each target is its own nullable foreign-key column, ON DELETE CASCADE. CM2 uses only `service_listing` at launch (OQ1), through `Feedback::ListingTarget` (`business_logic/feedback/listing_target.h`).
- **The claim check:** `TableHelpers::ListingClaims::HasApprovedClaim(transaction, personId, target)`.
- **Permissions: no new one** (CM1 OQ1). Each item goes to whoever can edit what it's about. CM2's items are about service listings, so they belong to **`manage_guide`** holders and admins. If CM1 OQ1 goes the other way, both docs switch to one new permission named **`manage_community`**.
- **Pages:**
	- `/admin/feedback`: CM1's "Reports & tips" and "Claims", plus CM2's "Recommendation tips" and "Suggestions".
	- `/account/contributions`: CM1's "Reports & tips" and "Listings you manage", plus CM2's "Recommendations" and "Suggestions".
- **The client seam:** `core/feedback-access/` (CM1) and `core/recommendations-access/` (CM2).
- **The rate limiter:** `Feedback::VisitorRateLimiter`.

# Design pin-downs

1. **A recommendation is one account's "I'd send a friend here"** for one listing. Pressing "Recommend" again takes it back. Nothing else is recorded: no rating and no reason, unless the person adds a tip.
2. **Who may recommend** (anti-gaming, confirmed in §0.3):
	- signed in, with a confirmed email;
	- an account at least **14 days** old (`people.created_at`; OQ4);
	- **not someone with an approved claim on that listing** (`HasApprovedClaim`);
	- **one per account per listing** (a unique index);
	- **at most 20 new recommendations a day** per account, so a new account can't mass-vote the moment it's old enough.
3. **When a claim is approved, that person's recommendation of the listing is withdrawn** (OQ10). Their tip goes with it, and they're told why in the claim email. That closes "recommend yourself, then claim it".
4. **The public count** (OQ5): "Recommended by 7 members", shown from **3** up. Below 3 the card shows nothing, so one person's choice can't be picked out. The number counts recommendations, not tips.
5. **Order doesn't change** (OQ7). Cards stay in their editorial order. A count is information, not a ranking.
6. **Health listings** (`is_health`; OQ2). They're off at launch behind a setting, `recommendations_health_enabled` in `config_secrets` (default false), until §0.2's counsel answer. When counsel clears them:
	- **No `person_id` is stored.** The row holds a **keyed hash** of the person and the listing instead (`voter_key`): libsodium's `crypto_generichash` with a server key from `config_secrets`. The hash enforces one per account, and lets the person take theirs back, without storing who.
	- **No tips** on health listings.
	- **Deleting an account can't remove its health recommendations,** because nothing links them. Counsel's answer covers that too.
	- The count is all anyone sees, from 3 up, like the others.
7. **Tips** (OQ8):
	- 280 characters at most, one per recommendation, optional;
	- **moderated before anyone sees them**: `pending` → `approved` or `rejected`, by a `manage_guide` holder;
	- shown unsigned ("A member says: Ask for Marco. Best fade on the Hill."), up to three per card, newest first;
	- editing an approved tip sends it back to `pending`;
	- the moderation rule is **positive or practical only.** A tip that criticizes anyone (the business, staff or another business) is rejected. That keeps the "votes, not reviews" line.
8. **Words** (§0.2 checks them): "Recommend" and "Recommended by N members", never "best", "top" or "rated". Each services card with a count carries one line: "Members' recommendations. We list businesses for free and don't check every job."
9. **Suggest a business** (OQ9):
	- signed-in members, with the same age and confirmed-email rules;
	- fields: name, what they do (the trade, per OQ3), website or phone, neighborhood, why, and "I recommend them" (ticked by default);
	- **non-health trades only.** A health service goes through CM1's anonymous tip;
	- it lands in the queue's "Suggestions" tab. A curator checks it, adds the listing in the admin editor, and links the suggestion to it (`accepted`), or declines it, or marks it a duplicate of an existing listing;
	- if "I recommend them" was ticked, the recommendation is added when it's accepted, **if the person still passes pin-down 2;**
	- the suggester can edit or withdraw it while it's pending (full CRUD).
10. **Taking it back** (full CRUD): "Recommendations" under "Your contributions" lists each one with its tip and the tip's status. The person can withdraw a recommendation, or edit or delete its tip. A curator can remove any recommendation or tip that breaks the rules (Manage Data, admins only).

# Layered work items

### 0. Gates before any code

- [ ] 0.1 **Design review with Mason.** He reads this doc's pin-downs and the sketch below, and answers the open questions. **Nothing is built until this is ticked.**

	```
	┌─ Rainier Barbers ───────────────── Capitol Hill ─┐
	│ Barber · rainierbarbers.com · (206) 555-0100      │
	│ ♥ Recommended by 7 members        [ Recommend ]   │
	│ "Ask for Marco. Best fade on the Hill." – a member│
	│ Members' recommendations. We list businesses for  │
	│ free and don't check every job.                   │
	│ Verified Nov 2026 · Something wrong? · Yours?     │
	└───────────────────────────────────────────────────┘
	```
- [ ] 0.2 **A counsel touch on the referral framing,** added to RT2's engagement so it's one bill. The questions:
	- the words in pin-down 8;
	- whether health recommendations may exist at all, and whether the keyed hash is enough (pin-down 6);
	- whether tips need terms the member agrees to;
	- whether "no self-recommendation" plus the thresholds meet the FTC's endorsement expectations.

	**The health setting stays off until counsel answers.**
- [ ] 0.3 **The anti-gaming basics confirmed:** one per account per listing, the account age (OQ4), no self-recommendation (OQ10), the daily cap, and the count's floor (OQ5).

### 1. db_schema

- [ ] 1.1 **`listing_recommendations`** (`db_schema/listing_recommendations.{h,cpp}`):

	| Column | Type | Notes |
	|---|---|---|
	| `id` | BIGSERIAL | |
	| `service_listing_id` | BIGINT NOT NULL | FK, ON DELETE CASCADE. The target column for the one type CM2 takes (OQ1) |
	| `person_id` | BIGINT NULL | FK → `people`, ON DELETE CASCADE; NULL for a health listing |
	| `voter_key` | TEXT NULL | the keyed hash, health listings only |
	| `tip_text` | TEXT | `''` default; 280 at most |
	| `tip_status` | TEXT | CHECK in (`none`, `pending`, `approved`, `rejected`), default `none` |
	| `tip_reviewed_by`, `tip_reviewed_us`, `tip_review_notes` | | the reviewer trio, for the tip |
	| `created_us`, `updated_us` | BIGINT | |

	- **CHECK `listing_recommendations_one_voter`:** exactly one of `person_id` and `voter_key`.
	- **CHECK:** `tip_status` is `none` exactly when `tip_text` is empty.
	- **Unique:** (`person_id`, `service_listing_id`) and (`voter_key`, `service_listing_id`), each partial on its column being set.
	- **Index:** (`service_listing_id`).
- [ ] 1.2 **`business_suggestions`** (`db_schema/business_suggestions.{h,cpp}`):

	| Column | Type | Notes |
	|---|---|---|
	| `id` | BIGSERIAL | |
	| `person_id` | BIGINT NOT NULL | FK → `people`, ON DELETE CASCADE |
	| `name` | TEXT NOT NULL | 200 at most |
	| `service_kind` | TEXT NOT NULL | CHECK in the non-health trades from OQ3 |
	| `url`, `phone` | TEXT | at least one given |
	| `neighborhood_id` | BIGINT NULL | FK → `neighborhoods` |
	| `details` | TEXT | 1,000 at most |
	| `recommend_on_accept` | BOOLEAN | true |
	| `status` | TEXT | CHECK in (`pending`, `accepted`, `declined`, `duplicate`), default `pending` |
	| `service_listing_id` | BIGINT NULL | FK, ON DELETE CASCADE; set when `accepted` or `duplicate` |
	| `reviewed_by`, `reviewed_us`, `review_notes` | | the reviewer quartet |
	| `created_us`, `updated_us` | BIGINT | |

	**CHECK:** `service_listing_id` is set exactly when the status is `accepted` or `duplicate`.
- [ ] 1.3 **`create_app_tables.cpp`:** the three places, admin labels, admin enums for the CHECK lists, and the two tables admin-only in Manage Data. The `recommendations_health_enabled` setting defaults to false.
- [ ] 1.4 **OQ3's trades,** if agreed: new `service_kind` values in GD2's CHECK and its admin enum, one line each, as a ping to Stream B. **Tests:** GD2's CHECK test gains the values.
- [ ] 1.5 **Tests:**
	- `OneRecommendationPerPersonPerListing` and the same for `voter_key`;
	- `RecommendationHasExactlyOneVoter`;
	- `TipStatusMatchesTipText`;
	- `SuggestionListingMatchesStatus`;
	- cascades from the listing and from the person.

	Then the live seed check (Mason).

### 2. table_helpers

- [ ] 2.1 `TableHelpers::ListingRecommendations`:
	- `Insert`;
	- `Delete(id)`;
	- `FindForPerson(personId, listingId)` and `FindForVoterKey(key, listingId)`;
	- `ListForPerson(personId)`;
	- `CountForListings(listingIds)`, one query for a whole page of cards;
	- `ApprovedTipsForListings(listingIds, perListing)`;
	- `CountCreatedByPersonSince(personId, sinceUs)`, for the daily cap;
	- `SetTip`, `ClearTip`, `DecideTip`;
	- `ListPendingTips`.

	**Tests:** each, including the counts ignoring tips and the cap counting only that person's recent ones.
- [ ] 2.2 `TableHelpers::BusinessSuggestions`: `Insert`, `GetById`, `ListForPerson`, `ListPending`, `UpdatePending(id, personId, …)`, `DeleteOwnPending(id, personId)`, `Decide(id, status, listingId, reviewer, notes)`. **Tests:** each, including editing refused once decided.

### 3. business_logic (`business_logic/recommendations/`)

- [ ] 3.1 **`recommendation_rules.{h,cpp}`:** `CheckCanRecommend(transaction, viewer, listing, nowUs)` returns the first broken rule from pin-down 2 as a code:
	- `NOT_SIGNED_IN`, `EMAIL_NOT_CONFIRMED`, `ACCOUNT_TOO_NEW`;
	- `OWN_LISTING`;
	- `DAILY_LIMIT`;
	- `HEALTH_OFF`, and `NOT_RECOMMENDABLE` for a closed listing (only `open` and `seasonal` listings take recommendations);
	- the age and cap come from constants (14 days, 20 a day) until §0.3 says otherwise.

	**Tests:** one per code, and an eligible person passing.
- [ ] 3.2 **`voter_key.{h,cpp}`:** `MakeVoterKey(secrets, transaction, personId, listingId)`. The key lives in `config_secrets` (`recommendation_voter_key`) and is generated on first use. **Tests:** stable for the same pair, different across people and across listings, and never equal to the plain id.
- [ ] 3.3 **`recommendation_helper.{h,cpp}`:**
	- `Toggle(transaction, viewer, listingId, nowUs)`: adds or removes; health goes through the voter key;
	- `SetTip` and `DeleteTip`: not on health; an edit sends an approved tip back to `pending`;
	- `ListOwn`;
	- `PublicSummary(listingIds)`: counts from 3 up, plus up to three approved tips, for the page;
	- `ModerateTip(id, decision, notes, reviewer)`;
	- `WithdrawForApprovedClaim(transaction, personId, target)`: CM1's `ClaimHelper::Review` calls it when a claim is approved (pin-down 3).

	**Tests:**
	- add, then take back;
	- each rule refused;
	- a health toggle storing no `person_id`, and taking it back through the key;
	- a summary hiding a count of 2 and showing 3;
	- unapproved tips never in the summary;
	- an edited tip back to `pending`;
	- claim approval withdrawing the recommendation and its tip.
- [ ] 3.4 **`suggestion_helper.{h,cpp}`:** `Submit` (the same eligibility rules, a non-health kind, a URL or phone), `UpdateOwn`, `DeleteOwn`, `ListOwn`, and `Decide(id, decision, listingId, notes, reviewer)`. On `accepted` with `recommend_on_accept`, it calls `Toggle` for the suggester, **only if they still pass the rules**, and says in the notes if they didn't. **Tests:** each, including the recommendation added on accept, and skipped for an account that has since claimed the listing.

### 4. endpoints

Thin, each TU anchored in `RegisterAllEndpoints()`.
- [ ] 4.1 **`listing_recommendations.{h,cpp}`:**
	- `POST /api/listing_recommendations/toggle` with `{target_type: "service_listing", target_id}`;
	- `PUT /api/listing_recommendations/<int>/tip`;
	- `DELETE /api/listing_recommendations/<int>/tip`;
	- `GET /api/listing_recommendations/mine`;
	- `GET /api/listing_recommendations/summary?ids=…`: public, for the services page.

	**Tests:** signed out is a 401 except the summary; each rule's code in a 403 body; your own only; the summary shows no person.
- [ ] 4.2 **`business_suggestions.{h,cpp}`:** `POST /api/business_suggestions`, `GET /mine`, `PATCH /<int>`, `DELETE /<int>`. **Tests:** as CM1's claims.
- [ ] 4.3 **The admin routes,** in CM1's `admin_feedback.cpp` area:
	- `GET /api/admin/feedback/recommendations/tips` and `POST …/tips/<int>/decide`;
	- `GET /api/admin/feedback/suggestions` and `POST …/suggestions/<int>/decide`.

	They need `manage_guide`. CM1's `summary` gains the two pending counts. **Tests:** a member and an events-only curator are a 403; a guide curator and an admin succeed.
- [ ] 4.4 **The health setting:** `recommendations_health_enabled` is admin-only. It's on CF's Site settings page (`/admin/settings`), which stays `AdminGuard`-only, and the card says "Leave off until counsel has answered (CM2 §0.2)". **Tests:** a non-admin can't change it, and toggling it changes `HEALTH_OFF`.

### 5. client

- [ ] 5.1 **The seam:** `core/recommendations-access/` (abstract, HTTP, mock), wired in both `app-access-providers` files. The mock seeds a few counts and tips so the offline demo shows the card. **Specs.**
- [ ] 5.2 **`shared/components/recommend-button`** (`app-recommend-button`) on each `/guide/services` card:
	- the count line (pin-down 4);
	- the toggle, pressed when it's yours;
	- signed out, it sends the visitor to sign in and back;
	- when not allowed, it explains why in plain words ("Your account can recommend from Dec 18", "You manage this listing");
	- after recommending, "Add a tip?" opens a 280-character box. It says the tip is checked before it shows, and it's never signed.

	The approved tips and the one-line notice (pin-down 8) sit under it. Health cards show the count only, with no button, while the setting is off. **Specs:** each state, each refusal's words, the tip flow, and the health card.
- [ ] 5.3 **"Suggest a business"** on `/guide/services`: a short form (pin-down 9). Signed out, it sends the visitor to sign in. A note points health services to `/tips`. **Specs.**
- [ ] 5.4 **"Your contributions",** two more tabs:
	- **Recommendations:** each listing, withdraw, and the tip with its status (edit, delete);
	- **Suggestions:** status, edit and withdraw while pending, and the curator's note once decided.

	**Specs.**
- [ ] 5.5 **The queue page,** two more tabs:
	- **Recommendation tips:** approve or reject with a note, showing the listing and the tip, but never who wrote it;
	- **Suggestions:** accept by picking the listing a curator just added (or "add it now" in a new tab to Manage Data), decline, or mark a duplicate of an existing listing.

	The Feedback tile's count includes them. **Specs.**

### 6. test_helper

- [ ] 6.1 Commands:
	- `recommend --person --listing [--tip]`;
	- `age-account --person --days`: moves `people.created_at` back, for the age rule, like EV4's `age-event`;
	- `create-suggestion --person --name --kind`;
	- `decide-tip --id --decision`.

	**Tests:** registration, aliases and output.

### 7. Gates

- [ ] 7.1 Docker plus Windows green after each server slice ("Windows: N passed. Linux: M passed."). Raise the floor at the end.
- [ ] 7.2 Vitest green with the count. `ng build` for local, development and production.
- [ ] 7.3 Live seed check (destructive, announced; Mason runs it).
- [ ] 7.4 **Manual loop (Mason), on a phone as well as desktop:**
	- a new account can't recommend and is told when it can; after `age-account`, it can;
	- three accounts recommend one barber; the count appears at 3, and not at 2;
	- a tip waits for approval, then shows unsigned;
	- claim that barber with one of the three accounts; once approved, its recommendation is gone and the count drops;
	- a suggestion is accepted, the listing added, and the suggester's recommendation counted;
	- a health card has no button while the setting is off;
	- an events-only curator can't see the CM2 tabs.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

1. **Which listings take recommendations?**
	- *Rec: service listings only, at launch.* That's the gap the idea came from: "who to hire". Bars and leagues already have their editorial profile, and "recommended" on a bar invites a popularity contest.
	- *Alternative:* organizations too (a recommended league or chorus), using the same table with an `organization_id` column. It's a small addition later.
	- **What I need from you:** "agreed" or "add organizations".
	- Mason- Add organizations
2. **Health services: recommend them at all?** The outline says counts only, never names. But even an unnamed record that an account recommended an HIV clinic is health data under MHMDA, because we could tie it back.
	- *Rec: build the keyed-hash design (pin-down 6), but leave it switched off until counsel answers (§0.2).* The rest of CM2 doesn't wait on it.
	- *Alternative:* never take recommendations on health services; editorial covers them.
	- *Alternative:* store them like the others, with a consent step and privacy-policy language. Counsel would have to bless that, and it's the most exposure.
	- **What I need from you:** "agreed", "never", or "with consent".
	- Mason- Never seems like the safer option legally.
3. **How do we tell a barber from a realtor?** Every non-health trade is `everyday-service` today, so the page can't group them and a suggestion can't say what it is.
	- *Rec: add trade values to `service_kind`:* `barber-salon`, `realtor`, `contractor-trades`, `massage-bodywork`, `tattoo-piercing`, `photographer`, `fitness-trainer`, `legal-financial`, `pet-care`, keeping `everyday-service` as "other". It's Stream B's list and you own Stream B, so it's one ping. GD4's entry uses them from the start.
	- *Alternative:* a separate trades vocabulary table, which an admin can add to without a code change, but which is one more table and join.
	- **What I need from you:** "agreed" (and any trades to add or drop), or "a table".
	- Mason- The table sounds more flexible. Let's do that.
4. **How old must an account be before it can recommend?**
	- *Rec: 14 days, plus a confirmed email.* That's long enough to make fake accounts a chore, and short enough that a real newcomer isn't put off.
	- *Alternative:* 30 days, or no age rule and rely on the daily cap.
	- **What I need from you:** a number of days.
	- Mason- Let's make this an admin setting but default to 14 days.
5. **When does a count show?**
	- *Rec: from 3 up.* One or two recommendations could point to a person ("my ex is the only one who'd recommend that tattoo artist"), and a "1" looks weak anyway.
	- *Alternative:* any count from 1.
	- **What I need from you:** "3", or another number.
	- Mason- Let's make this and admin configurable setting and default to 3. In general, please add a memory for these kinds of things to default to admin configurable with a sensible default.
6. **Do names ever show?**
	- *Rec: never.* Counts are unnamed, and tips say "a member". On a gay site, which barber you recommend can say more than it seems.
	- *Alternative:* a first name and last initial on non-health tips, which reads warmer.
	- **What I need from you:** "never" or "first name".
	- Mason- Never
7. **Should counts change the order of the cards?**
	- *Rec: no.* Order stays editorial. Sorting by count makes the count worth gaming, and it drifts toward the ranked directory the listing policy says we're not.
	- *Alternative:* a "Most recommended" sort the visitor can choose, never the default.
	- **What I need from you:** "no" or "an optional sort".
	- Mason- I'll go with your recommendation. These things are too easy to game.
8. **Tips: how long, and how strict?**
	- *Rec: 280 characters, checked before they show, positive or practical only, no tips on health listings.* "Positive or practical only" keeps tips from becoming the reviews we're not doing yet.
	- *Alternative:* no tips at all in v1. Just the count.
	- **What I need from you:** "agreed" or "no tips".
	- Mason- Let's make this configurable and default to 280 characters. In general, I want to be able to change this based on usage without needing to change code.
9. **Who can suggest a business, and does suggesting count as recommending?**
	- *Rec: signed-in members who pass the recommendation rules. "I recommend them" is ticked by default, and counts only once the listing exists and the rules still pass.* Anyone can still send an anonymous tip through CM1.
	- *Alternative:* suggestions never recommend. The person has to come back and press the button.
	- **What I need from you:** "agreed" or "never automatic".
	- Mason- Agreed
10. **What happens to an owner's recommendation when their claim is approved?**
	- *Rec: it's withdrawn, with its tip, and the claim email says why.* Otherwise "recommend, then claim" gets around the self-recommendation rule.
	- *Alternative:* keep recommendations made before the claim.
	- **What I need from you:** "agreed" or "keep them".
	- Mason- Agreed.
11. **One counsel engagement or two?** RT2 already plans a counsel review before launch.
	- *Rec: add §0.2's four questions to RT2's engagement.* It's one bill, and CM2's answer then arrives when RT2's does.
	- *Alternative:* a separate engagement just for CM2, so it isn't tied to RT2's timing.
	- **What I need from you:** "with RT2" or "separate".
	- Mason- Go with recommendation.

# Change Log

- **12/4/2026 (v0.1)** — Initial draft from the outline's CM2 blurb and OQ7, the brainstorm's services layer (Pillar 2.4), its MHMDA notes and its Ads & money bright line, GD1 §4 and §8, and GD2's `service_listings`. Written together with [[Bucket CM1 — Feedback loops]]: the shared tables, targets, claim check, permission rule, pages, client seam and rate limiter are pinned identically in both. The design review, the counsel touch and the anti-gaming thresholds are §0, before any code. One gap found: every non-health trade is one `service_kind` (OQ3). No honuware change is needed: libsodium is already one of CF's own Conan packages. Eleven open questions.
