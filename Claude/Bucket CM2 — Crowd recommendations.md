---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/4/2026
Version: 0.3
tags:
---

# Bucket CM2 — Crowd recommendations

**Track:** CM — Community · **Size:** M · **Stream:** D (owner: Mason or John-Michael)
**Needs:**
- **The three gates in §0, before any code:** a design review with Mason, a counsel touch on the referral framing, and the anti-gaming thresholds confirmed (done 12/4).
- **CM1 §1–§3:** `listing_claims` and `HasApprovedClaim` (no self-recommendation), `ListingTarget`, the rate limiter, and the `/admin/feedback` and `/account/contributions` pages that CM2 adds tabs to.
- GD2 and GD3 (done): `service_listings` and its `is_health` flag, `organizations` and its `org_kind` and `adult` flag, and the `/guide/services` and `/guide/orgs` pages.
- **Stream B (Mason):** the trades vocabulary (§1.3) is guide data, built here with a ping.
- Accounts (done): a confirmed email and the account's age (`people.created_at`).

**Feeds:**
- **The guide's services layer:** the GSBA gap ("who's actually good"), which editorial can't keep up with alone.
- **RT2:** its counsel engagement takes CM2's questions (§0.2).
- **M5:** free-text reviews stay a separate go/no-go there, built on what CM2 learns.

# Context

Implements [[Initial Project Implementation Outline]] bucket CM2 and its OQ7. It started as Mason's comment on the brainstorm's services layer (Pillar 2.4, 8/5): *"there is an opportunity here to make this crowd sourced where we have people provide suggestions and actually do a vote. Possibly do reviews."* [[Brainstorming on the website]]

Mason's caution in OQ7: *"I definitely want to have a referral area but we need to be very careful to how we do this."* So this bucket is built around three rules:
- **Votes, not reviews.** A recommendation is positive by construction. There's no star rating, no thumbs-down and no free-text review. Negative reviews of named small businesses are the defamation and moderation risk, and they're a separate go/no-go with counsel (M5).
- **Health is left out.** A recommendation of a health service can suggest something about the person's health, which Washington's My Health My Data Act covers. So health services take no recommendations at all, and neither do recovery groups (OQ2).
- **Hard to game.** One recommendation per account per listing, an account-age threshold, and no recommending a listing you've claimed.

**What already exists:**
- `service_listings` (GD2): `service_kind`, `is_health`, the freshness columns, and `/guide/services`, which shows them as cards.
- `organizations` (GD2): `org_kind`, `adult`, and `/guide/orgs` with a page per group.
- **One gap:** every non-health trade is one kind, `everyday-service`. A barber and a realtor can't be told apart. A trades table fixes it (OQ3, pin-down 12).
- From CM1: the claims, the shared target list, the queue page and the contributions page.

# Scope

**In:**
- the §0 gates;
- one-click "Recommend" on service listings and organizations, with a public count (OQ1);
- a short tip with a recommendation, moderated before anyone sees it;
- "Suggest a business" for signed-in members, through the queue;
- a trades vocabulary, so a barber and a realtor can be told apart (OQ3);
- the anti-gaming numbers and the tip limits as admin settings (OQ4, OQ5, OQ8);
- "Recommendations" and "Suggestions" tabs on the contributions page, and the two moderation tabs on the queue page.

**Out:**
- **free-text reviews, star ratings and thumbs-down** (M5's go/no-go);
- **recommendations on venues, places, guide pages, series and events** (OQ1);
- **recommendations on health services** (OQ2), **and on recovery, community-support and 18+ groups** (OQ12);
- **names on recommendations or tips** (OQ6);
- **sorting by count** (OQ7). Listing order stays editorial;
- **paid anything.** Money never buys a recommendation, a count or a position (the listing policy's bright line);
- **suggestions of health services or groups** through this flow. Those go through CM1's tips (pin-down 9).

# Interface contracts this bucket must honor

1. **Namespaces (outline Contract 5).** Stream D's routes: `/api/listing_recommendations*`, `/api/business_suggestions*`, `/api/admin/feedback/recommendations*` and `/api/admin/feedback/suggestions*`. On the client, tabs on CM1's two pages.
2. **Shared-file etiquette (Contract 4).** One-line additions to `create_app_tables.cpp`, `web_app.cpp` and the CMakeLists.
	- **The trades tables are guide vocabulary, so they're Stream B's** (GD2). They're built here, with a ping to Mason, who owns Stream B. `service_listings.service_kind` is unchanged.
	- **The guide's public routes are Stream B's** (GD3): `/api/guide/trades` is new, and `/api/guide/services` gains each listing's trades.
	- **The services and organization pages are GD3's:** the button and the trade line are one-line additions to each.
3. **The listing policy (GD1 §8).** Listings are free and editorial. Recommendations sit beside the editorial listing and never decide whether something is listed.
4. **Privacy (brainstorm, MHMDA).** No public names. No IP address stored. No recommendation is ever stored for a health service or a recovery group (pin-down 6).

# Shared with CM1 (pinned identically in both docs)

- **Tables:** CM1 creates `listing_reports` and `listing_claims`. CM2 creates `listing_recommendations` and `business_suggestions`.
- **Targets:** `target_type` and `target_id` in the API, from one list: `venue`, `organization`, `place`, `service_listing`, `guide_page`, `series`, `event`. In the database, each target is its own nullable foreign-key column, ON DELETE CASCADE. CM2 uses `service_listing` and `organization` (OQ1), through `Feedback::ListingTarget` (`business_logic/feedback/listing_target.h`).
- **The claim check:** `TableHelpers::ListingClaims::HasApprovedClaim(transaction, personId, target)`.
- **Permissions: no new one** (CM1 OQ1, decided 12/4). Each item goes to whoever can edit what it's about. CM2's items are about service listings and organizations, so they belong to **`manage_guide`** holders and admins.
- **Pages:**
	- `/admin/feedback`: CM1's "Reports & tips" and "Claims", plus CM2's "Recommendation tips" and "Suggestions".
	- `/account/contributions`: CM1's "Reports & tips" and "Listings you manage", plus CM2's "Recommendations" and "Suggestions".
- **The client seam:** `core/feedback-access/` (CM1) and `core/recommendations-access/` (CM2).
- **The rate limiter:** `Feedback::VisitorRateLimiter`.

# Design pin-downs

1. **A recommendation is one account's "I'd send a friend here"** for one service listing or organization. Pressing "Recommend" again takes it back. Nothing else is recorded: no rating and no reason, unless the person adds a tip.
2. **Who may recommend** (anti-gaming, confirmed in §0.3):
	- signed in, with a confirmed email;
	- an account at least **14 days** old by default (`people.created_at`; OQ4, a setting);
	- **not someone with an approved claim on that listing** (`HasApprovedClaim`);
	- **one per account per listing** (a unique index);
	- **at most 20 new recommendations a day** per account by default (a setting), so a new account can't mass-vote the moment it's old enough.
3. **When a claim is approved, that person's recommendation of the listing is withdrawn** (OQ10). Their tip goes with it, and they're told why in the claim email. That closes "recommend yourself, then claim it". It's the same for a service listing and an organization.
4. **The public count** (OQ5): "Recommended by 7 members", shown from **3** up by default (a setting). Below the floor the card shows nothing, so one person's choice can't be picked out. The number counts recommendations, not tips.
5. **Order doesn't change** (OQ7). Cards stay in their editorial order. A count is information, not a ranking.
6. **Health: never** (OQ2).
	- A service listing with `is_health` takes no recommendation and no tip, and shows no count. No row is ever stored for one.
	- **Some groups are left out the same way** (OQ12):
		- recovery groups (`org_kind` `recovery`), because recovering from addiction is health;
		- community-support groups (`community-support`), which include HIV, mental-health and transition support;
		- every 18+ group (`adult`), because a recommendation records something about a person's sex life.
	- The services page says why once, where it lists health services: "To keep your health private, we don't collect recommendations for health services."
	- `is_health` defaults to true (GD2), so a new listing can't take recommendations until a curator says it isn't health.
7. **Tips** (OQ8):
	- **280 characters by default** (a setting), one per recommendation, optional. A shorter limit applies to new and edited tips. Approved tips keep their words;
	- **moderated before anyone sees them**: `pending` → `approved` or `rejected`, by a `manage_guide` holder;
	- shown unsigned ("A member says: Ask for Marco. Best fade on the Hill."), up to **three** per card by default (a setting), newest first;
	- editing an approved tip sends it back to `pending`;
	- the moderation rule is **positive or practical only.** A tip that criticizes anyone (the business, staff or another business) is rejected. That keeps the "votes, not reviews" line.
8. **Words** (§0.2 checks them): "Recommend" and "Recommended by N members", never "best", "top" or "rated". Each card with a count carries one line:
	- a service: "Members' recommendations. We list businesses for free and don't check every job.";
	- a group: "Members' recommendations. We list groups for free and don't vouch for any of them."
9. **Suggest a business** (OQ9):
	- signed-in members, with the same age and confirmed-email rules;
	- fields: name, its trade (an enabled trade, or "Something else"; pin-down 12), website or phone, neighborhood, why, and "I recommend them" (ticked by default);
	- **non-health businesses only.** A health service goes through CM1's tip, and so does a group: this form is for businesses;
	- it lands in the queue's "Suggestions" tab. A curator checks it, adds the listing in the admin editor, and links the suggestion to it (`accepted`), or declines it, or marks it a duplicate of an existing listing;
	- if "I recommend them" was ticked, the recommendation is added when it's accepted, **if the person still passes pin-down 2;**
	- the suggester can edit or withdraw it while it's pending (full CRUD).
10. **Taking it back** (full CRUD): "Recommendations" under "Your contributions" lists each one with its tip and the tip's status. The person can withdraw a recommendation, or edit or delete its tip. A curator can remove any recommendation or tip that breaks the rules (Manage Data, admins only).
11. **The settings** (OQ4, OQ5, OQ8). Mason: *"I want to be able to change this based on usage without needing to change code."* Five numbers, on the admin-only Site settings page, stored in `config_secrets` (§3.2):

	| Setting | Default | Range |
	|---|---|---|
	| Account age before recommending | 14 days | 0 (no age rule) to 90 |
	| Count shown from | 3 | 1 to 10 |
	| New recommendations per account per day | 20 | 1 to 100 |
	| Tip length | 280 characters | 50 to 1,000 |
	| Tips shown per card | 3 | 1 to 10 |

	- The database allows a tip up to 1,000 characters, the top of the range.
	- Setting the count floor below 3 brings back the risk pin-down 4 guards against, and the card says so.
12. **Trades** (OQ3): a vocabulary table, `service_trades`, built like EV1's `categories` (slug, display name, description, sort order, and an `enabled` switch).
	- **A listing is filed under trades through a join table,** `service_listing_trades`, so it can have more than one (a salon that also pierces).
	- **Why a join table:** every honuware foreign key deletes its children (ON DELETE CASCADE). With a `trade_id` column on `service_listings`, deleting a trade would delete every listing under it. Through the join, deleting a trade only unfiles its listings.
	- **Seeded with nine:** `barber-salon`, `realtor`, `contractor-trades`, `massage-bodywork`, `tattoo-piercing`, `photographer`, `fitness-trainer`, `legal-financial`, `pet-care`. A listing with no trade reads as "Other services".
	- **`manage_guide` holders add, rename, reorder, switch off and delete trades in Manage Data** (full CRUD). Switching one off hides it from the suggestion form and the cards without unfiling anything.
	- `service_kind` is unchanged: `everyday-service` still means "not health", and the trades say which kind.
	- **A suggestion keeps the trade it named as text** (`trade_slug`), not a foreign key, so deleting a trade never deletes someone's suggestion.
	- GD4's services load can file listings under trades from the start.

# Layered work items

### 0. Gates before any code

- [ ] 0.1 **Design review with Mason.** He reads this doc's pin-downs and the sketches below, and answers the open questions. **Nothing is built until this is ticked.**
	- *12/4:* all twelve open questions answered. What's left is Mason's read of the pin-downs and sketches as they now stand.

	```
	┌─ Rainier Barbers ───────────────── Capitol Hill ─┐
	│ Barber · rainierbarbers.com · (206) 555-0100      │
	│ ♥ Recommended by 7 members        [ Recommend ]   │
	│ "Ask for Marco. Best fade on the Hill." – a member│
	│ Members' recommendations. We list businesses for  │
	│ free and don't check every job.                   │
	│ Verified Nov 2026 · Something wrong? · Yours?     │
	└───────────────────────────────────────────────────┘

	┌─ Cascade Queer Kickball ───────────── Countywide ─┐
	│ Sports league · Sundays, April to September       │
	│ ♥ Recommended by 12 members       [ Recommend ]   │
	│ "Every skill level welcome." – a member           │
	│ Members' recommendations. We list groups for free │
	│ and don't vouch for any of them.                  │
	│ Verified Oct 2026 · Something wrong? · Yours?     │
	└───────────────────────────────────────────────────┘
	```
- [ ] 0.2 **A counsel touch on the referral framing,** added to RT2's engagement so it's one bill (OQ11). The questions:
	- the words in pin-down 8, for businesses and for groups;
	- whether tips need terms the member agrees to;
	- whether "no self-recommendation" plus the thresholds meet the FTC's endorsement expectations.

	*(12/4: the health question is gone. Health services take no recommendations, OQ2.)*
- [x] 0.3 **The anti-gaming basics confirmed:** one per account per listing, the account age (OQ4), no self-recommendation (OQ10), the daily cap, and the count's floor (OQ5). ✅ 12/4, by Mason's answers. The age, the floor and the daily cap are admin settings (pin-down 11), so their numbers can change without code.

### 1. db_schema

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds) · migration: none · depends on: CM2 0, GD4 1

- [ ] 1.1 **`listing_recommendations`** (`db_schema/listing_recommendations.{h,cpp}`):

	| Column | Type | Notes |
	|---|---|---|
	| `id` | BIGSERIAL | |
	| `service_listing_id`, `organization_id` | BIGINT NULL | exactly one set; FKs, ON DELETE CASCADE (OQ1) |
	| `person_id` | BIGINT NOT NULL | FK → `people`, ON DELETE CASCADE |
	| `tip_text` | TEXT | `''` default; 1,000 at most in the database, and the setting's limit on save (pin-down 11) |
	| `tip_status` | TEXT | CHECK in (`none`, `pending`, `approved`, `rejected`), default `none` |
	| `tip_reviewed_by`, `tip_reviewed_us`, `tip_review_notes` | | the reviewer trio, for the tip |
	| `created_us`, `updated_us` | BIGINT | |

	- **CHECK `listing_recommendations_one_target`:** exactly one of `service_listing_id` and `organization_id`.
	- **CHECK:** `tip_status` is `none` exactly when `tip_text` is empty.
	- **CHECK:** `tip_text` is 1,000 characters at most.
	- **Unique:** (`person_id`, `service_listing_id`) and (`person_id`, `organization_id`), each partial on its target being set.
	- **Indexes:** each target column.
	- The database can't see `is_health` or `org_kind`, so the health and recovery rule lives in §3.1.
- [ ] 1.2 **`business_suggestions`** (`db_schema/business_suggestions.{h,cpp}`):

	| Column | Type | Notes |
	|---|---|---|
	| `id` | BIGSERIAL | |
	| `person_id` | BIGINT NOT NULL | FK → `people`, ON DELETE CASCADE |
	| `name` | TEXT NOT NULL | 200 at most |
	| `trade_slug` | TEXT | `''` default, meaning "Something else"; an enabled trade's slug when saved, and no FK (pin-down 12) |
	| `url`, `phone` | TEXT | at least one given |
	| `neighborhood_id` | BIGINT NULL | FK → `neighborhoods` |
	| `details` | TEXT | 1,000 at most |
	| `recommend_on_accept` | BOOLEAN | true |
	| `status` | TEXT | CHECK in (`pending`, `accepted`, `declined`, `duplicate`), default `pending` |
	| `service_listing_id` | BIGINT NULL | FK, ON DELETE CASCADE; set when `accepted` or `duplicate` |
	| `reviewed_by`, `reviewed_us`, `review_notes` | | the reviewer quartet |
	| `created_us`, `updated_us` | BIGINT | |

	**CHECK:** `service_listing_id` is set exactly when the status is `accepted` or `duplicate`.
- [ ] 1.3 **The trades** (pin-down 12; a Stream B ping):
	- **`service_trades`** (`db_schema/service_trades.{h,cpp}`), as `categories`: `id`, `slug` (unique), `display_name`, `description`, `sort_order`, `enabled` (true), `created_us`, `updated_us`.
	- **`service_listing_trades`** (`db_schema/service_listing_trades.{h,cpp}`): `id`, `service_listing_id` and `service_trade_id` (both NOT NULL FKs, ON DELETE CASCADE), `created_us`, unique on the pair.
	- The nine trades are seeded in `PopulateAppTables`.
	- Both are added to the guide tables `manage_guide` can edit in Manage Data (GD2 OQ3).
- [ ] 1.4 **`create_app_tables.cpp`:** the three places for all four tables, admin labels, admin enums for the CHECK lists, and `listing_recommendations` and `business_suggestions` admin-only in Manage Data. Also fix the `is_health` comment in `db_schema/service_listings.h`, which still says CM2 shows health counts.
- [ ] 1.5 **Tests:**
	- `OneRecommendationPerPersonPerListing`, for both targets;
	- `RecommendationHasExactlyOneTarget`;
	- `TipStatusMatchesTipText` and `TipAtMost1000`;
	- `SuggestionListingMatchesStatus`;
	- `OneFilingPerListingPerTrade`;
	- deleting a trade unfiles its listings and leaves them in place;
	- cascades from the service listing, the organization and the person.

	Then the live seed check (Mason).

### 2. table_helpers

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: CM2 1

- [ ] 2.1 `TableHelpers::ListingRecommendations`:
	- `Insert`;
	- `Delete(id)`;
	- `FindForPerson(personId, target)`;
	- `ListForPerson(personId)`;
	- `CountForTargets(targets)`, one query for a whole page of cards;
	- `ApprovedTipsForTargets(targets, perTarget)`;
	- `CountCreatedByPersonSince(personId, sinceUs)`, for the daily cap;
	- `SetTip`, `ClearTip`, `DecideTip`;
	- `ListPendingTips`.

	**Tests:** each, for both target types, including the counts ignoring tips and the cap counting only that person's recent ones.
- [ ] 2.2 `TableHelpers::BusinessSuggestions`: `Insert`, `GetById`, `ListForPerson`, `ListPending`, `UpdatePending(id, personId, …)`, `DeleteOwnPending(id, personId)`, `Decide(id, status, listingId, reviewer, notes)`. **Tests:** each, including editing refused once decided.
- [ ] 2.3 `TableHelpers::ServiceTrades`: `ListEnabled()` in sort order, `GetBySlug`, `TradesForListings(listingIds)`, `File(listingId, tradeId)` and `Unfile(listingId, tradeId)`. **Tests:** each, including a switched-off trade missing from `ListEnabled` but still on its listings.

### 3. business_logic (`business_logic/recommendations/`)

**Touches:** repos: communityfinder · hot files: app_secret_keys.h (adds) · migration: none · depends on: CM2 2

- [ ] 3.1 **`recommendation_rules.{h,cpp}`:** `CheckCanRecommend(transaction, viewer, target, nowUs)` returns the first broken rule from pin-down 2 as a code:
	- `NOT_SIGNED_IN`, `EMAIL_NOT_CONFIRMED`, and `ACCOUNT_TOO_NEW` with the date the account can start;
	- `OWN_LISTING`;
	- `DAILY_LIMIT`;
	- `NOT_RECOMMENDABLE`: a target type other than the two, or a closed one (only `open` and `seasonal` take recommendations);
	- `HEALTH_LISTING`: a health service, or a recovery or community-support group; `ADULT_GROUP`: an 18+ group (pin-down 6);
	- the age and the daily cap come from the settings (§3.2).

	**Tests:** one per code, the age and cap following a changed setting, and an eligible person passing for each target type.
- [ ] 3.2 **`recommendation_settings.{h,cpp}`:** `Recommendations::LoadRecommendationSettings` and `SaveRecommendationSettings`, as `Events::LoadGallerySettings` does it (`config_secrets`, keys in `app_secret_keys.h`).
	- The five settings in pin-down 11, each with its range and an `…_OUT_OF_RANGE` code naming the field.
	- A missing or malformed value reads as the default.

	**Tests:** the defaults, a bad stored value, each end of each range, and saving one setting leaving the others alone.
- [ ] 3.3 **`recommendation_helper.{h,cpp}`:**
	- `Toggle(transaction, viewer, target, nowUs)`: adds or removes;
	- `SetTip` and `DeleteTip`: the length from the settings; an edit sends an approved tip back to `pending`;
	- `ListOwn`;
	- `PublicSummary(targets)`: counts from the floor up, plus approved tips up to the per-card setting, for the page;
	- `ModerateTip(id, decision, notes, reviewer)`;
	- `WithdrawForApprovedClaim(transaction, personId, target)`: CM1's `ClaimHelper::Review` calls it when a claim is approved (pin-down 3).

	**Tests:**
	- add, then take back, for each target type;
	- each rule refused;
	- a health service, a recovery group, a community-support group and an 18+ group refused, with no row stored;
	- a summary hiding a count of 2 and showing 3, and showing 2 once the floor is 2;
	- a tip longer than the setting refused;
	- unapproved tips never in the summary;
	- an edited tip back to `pending`;
	- claim approval withdrawing the recommendation and its tip, for a service listing and for an organization.
- [ ] 3.4 **`suggestion_helper.{h,cpp}`:** `Submit` (the same eligibility rules, an enabled trade or "Something else", a URL or phone), `UpdateOwn`, `DeleteOwn`, `ListOwn`, and `Decide(id, decision, listingId, notes, reviewer)`. On `accepted` with `recommend_on_accept`, it calls `Toggle` for the suggester, **only if they still pass the rules**, and says in the notes if they didn't. **Tests:** each, including the recommendation added on accept, and skipped for an account that has since claimed the listing.

### 4. endpoints

**Touches:** repos: communityfinder · hot files: web_app.cpp (adds), app_public_routes_test.cpp (adds) · migration: none · depends on: CM2 3

Thin, each TU anchored in `RegisterAllEndpoints()`.
- [ ] 4.1 **`listing_recommendations.{h,cpp}`:**
	- `POST /api/listing_recommendations/toggle` with `{target_type: "service_listing" | "organization", target_id}`;
	- `PUT /api/listing_recommendations/<int>/tip`;
	- `DELETE /api/listing_recommendations/<int>/tip`;
	- `GET /api/listing_recommendations/mine`;
	- `GET /api/listing_recommendations/summary?service_listing_ids=…&organization_ids=…`: public, for the services and organization pages;
	- `GET /api/listing_recommendations/policy`: public, `{ tipMaxLength }`, so the tip box counts down the right way.

	**Tests:** signed out is a 401 except the summary and the policy; each rule's code in a 403 body; a health listing's toggle is `HEALTH_LISTING`; your own only; the summary shows no person.
- [ ] 4.2 **`business_suggestions.{h,cpp}`:** `POST /api/business_suggestions`, `GET /mine`, `PATCH /<int>`, `DELETE /<int>`. **Tests:** as CM1's claims.
- [ ] 4.3 **The admin routes,** in CM1's `admin_feedback.cpp` area:
	- `GET /api/admin/feedback/recommendations/tips` and `POST …/tips/<int>/decide`;
	- `GET /api/admin/feedback/suggestions` and `POST …/suggestions/<int>/decide`.

	They need `manage_guide`. CM1's `summary` gains the two pending counts. **Tests:** a member and an events-only curator are a 403; a guide curator and an admin succeed.
- [ ] 4.4 **The settings:** `GET` and `PATCH /api/admin/feedback/recommendations/settings` (§3.2). They need `admin_portal`, as CM1's settings and honuware's upload limit do. **Tests:** a curator is a 403, and an out-of-range value is a 400 naming the field.
- [ ] 4.5 **The trades** (Stream B's routes, a ping): `GET /api/guide/trades` (public, enabled trades in order), and `/api/guide/services` gains each listing's trades. **Tests:** a switched-off trade is missing from the list but still on its listings.

### 5. client

**Touches:** repos: communityfinder · hot files: app-access-providers.ts (adds), app-access-providers.mock.ts (adds), site-settings.ts (adds) · migration: none · depends on: CM2 4

- [ ] 5.1 **The seam:** `core/recommendations-access/` (abstract, HTTP, mock), wired in both `app-access-providers` files. The mock seeds a few counts and tips, on a service and on a group, so the offline demo shows both cards. **Specs.**
- [ ] 5.2 **`shared/components/recommend-button`** (`app-recommend-button`):
	- **Where:** each non-health `/guide/services` card, each `/guide/orgs` card for a group that takes recommendations, and the organization page;
	- the count line (pin-down 4);
	- the toggle, pressed when it's yours;
	- signed out, it sends the visitor to sign in and back;
	- when not allowed, it explains why in plain words ("Your account can recommend from Dec 18", "You manage this listing");
	- after recommending, "Add a tip?" opens a box sized by the policy route. It says the tip is checked before it shows, and it's never signed.

	The approved tips and the one-line notice for a business or a group (pin-down 8) sit under it.
	- Health cards and left-out groups show nothing from CM2. The services page says why once, where it lists health services (pin-down 6).
	- Each services card also shows its trades, one line (GD3's page, a ping).

	**Specs:** each state, each refusal's words, the tip flow, both notices, the health card, the trade line.
- [ ] 5.3 **"Suggest a business"** on `/guide/services`: a short form (pin-down 9), with the trade picked from `/api/guide/trades` or "Something else". Signed out, it sends the visitor to sign in. A note points health services and groups to `/tips`. **Specs.**
- [ ] 5.4 **"Your contributions",** two more tabs:
	- **Recommendations:** each listing, withdraw, and the tip with its status (edit, delete);
	- **Suggestions:** status, edit and withdraw while pending, and the curator's note once decided.

	**Specs.**
- [ ] 5.5 **The queue page,** two more tabs:
	- **Recommendation tips:** approve or reject with a note, showing the listing and the tip, but never who wrote it;
	- **Suggestions:** accept by picking the listing a curator just added (or "add it now" in a new tab to Manage Data), decline, or mark a duplicate of an existing listing.

	The Feedback tile's count includes them. **Specs.**
- [ ] 5.6 **Site settings** (`/admin/settings`, admins only): a "Recommendations" card with the five settings (pin-down 11), honuware controls first. Setting the count floor below 3 shows the warning. **Specs:** loading, saving each, the range errors, the warning, and the mock keeping them.

### 6. test_helper

**Touches:** repos: communityfinder · hot files: command_runner.cpp (adds), main.cpp (adds) · migration: none · depends on: CM2 3

- [ ] 6.1 Commands:
	- `recommend --person --target-type --target-id [--tip]`;
	- `age-account --person --days`: moves `people.created_at` back, for the age rule, like EV4's `age-event`;
	- `create-suggestion --person --name [--trade]`;
	- `decide-tip --id --decision`;
	- `file-trade --listing --trade`.

	**Tests:** registration, aliases and output.

### 7. Gates

**Touches:** repos: communityfinder · hot files: build_and_test.sh · migration: none · depends on: CM2 5, CM2 6

- [ ] 7.1 Docker plus Windows green after each server slice ("Windows: N passed. Linux: M passed."). Raise the floor at the end.
- [ ] 7.2 Vitest green with the count. `ng build` for local, development and production.
- [ ] 7.3 Live seed check (destructive, announced; Mason runs it).
- [ ] 7.4 **Manual loop (Mason), on a phone as well as desktop:**
	- a new account can't recommend and is told when it can; after `age-account`, it can;
	- three accounts recommend one barber; the count appears at 3, and not at 2; with the floor set to 2 on Site settings, it shows at 2;
	- recommend a sports league from its page and see the count on its directory card;
	- a tip waits for approval, then shows unsigned; with the tip length set to 50, a longer tip is refused;
	- claim that barber with one of the three accounts; once approved, its recommendation is gone and the count drops;
	- a suggestion is accepted, the listing added, and the suggester's recommendation counted;
	- add a trade in Manage Data and it's in the suggestion form; switch it off and it's gone; delete a trade and its listings stay;
	- a health card, a recovery group and an 18+ group have no button and no count;
	- an events-only curator can't see the CM2 tabs.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

*Mason answered all eleven on 12/4, then OQ12 (raised by OQ1 and OQ2 together) the same day. All twelve are decided.*

1. **Which listings take recommendations?**
	- *Rec: service listings only, at launch.* That's the gap the idea came from: "who to hire". Bars and leagues already have their editorial profile, and "recommended" on a bar invites a popularity contest.
	- *Alternative:* organizations too (a recommended league or chorus), using the same table with an `organization_id` column. It's a small addition later.
	- **What I need from you:** "agreed" or "add organizations".
	- Mason- Add organizations
	- **Decided (12/4): service listings and organizations.** `listing_recommendations` gains `organization_id` (§1.1), and the button goes on the organization page and the directory cards (§5.2). Recovery groups are out by OQ2. Which other groups are out is OQ12.
2. **Health services: recommend them at all?** The outline says counts only, never names. But even an unnamed record that an account recommended an HIV clinic is health data under MHMDA, because we could tie it back.
	- *Rec: build the keyed-hash design (pin-down 6), but leave it switched off until counsel answers (§0.2).* The rest of CM2 doesn't wait on it.
	- *Alternative:* never take recommendations on health services; editorial covers them.
	- *Alternative:* store them like the others, with a consent step and privacy-policy language. Counsel would have to bless that, and it's the most exposure.
	- **What I need from you:** "agreed", "never", or "with consent".
	- Mason- Never seems like the safer option legally.
	- **Decided (12/4): never.** Health services take no recommendation, no tip and no count, and no row is ever stored for one (pin-down 6). Recovery groups are treated the same way.
		- Removed: the keyed-hash design (`voter_key`), the health setting, and counsel's health question (§0.2).
		- CM2 needs no libsodium now.
3. **How do we tell a barber from a realtor?** Every non-health trade is `everyday-service` today, so the page can't group them and a suggestion can't say what it is.
	- *Rec: add trade values to `service_kind`:* `barber-salon`, `realtor`, `contractor-trades`, `massage-bodywork`, `tattoo-piercing`, `photographer`, `fitness-trainer`, `legal-financial`, `pet-care`, keeping `everyday-service` as "other". It's Stream B's list and you own Stream B, so it's one ping. GD4's entry uses them from the start.
	- *Alternative:* a separate trades vocabulary table, which an admin can add to without a code change, but which is one more table and join.
	- **What I need from you:** "agreed" (and any trades to add or drop), or "a table".
	- Mason- The table sounds more flexible. Let's do that.
	- **Decided (12/4): a table,** `service_trades`, seeded with the nine trades above, which `manage_guide` holders edit in Manage Data (pin-down 12, §1.3).
		- Listings are filed under trades through a join table, `service_listing_trades`. honuware's foreign keys always delete their children, so a `trade_id` column would have deleted every listing under a trade when the trade was deleted. Through the join, deleting a trade only unfiles them, and a listing can have more than one trade.
		- It's guide data, so it's a ping to Stream B, which you own.
4. **How old must an account be before it can recommend?**
	- *Rec: 14 days, plus a confirmed email.* That's long enough to make fake accounts a chore, and short enough that a real newcomer isn't put off.
	- *Alternative:* 30 days, or no age rule and rely on the daily cap.
	- **What I need from you:** a number of days.
	- Mason- Let's make this an admin setting but default to 14 days.
	- **Decided (12/4): a setting, 14 days by default, from 0 (no age rule) to 90** (pin-down 11). It goes on the admin-only Site settings page.
5. **When does a count show?**
	- *Rec: from 3 up.* One or two recommendations could point to a person ("my ex is the only one who'd recommend that tattoo artist"), and a "1" looks weak anyway.
	- *Alternative:* any count from 1.
	- **What I need from you:** "3", or another number.
	- Mason- Let's make this and admin configurable setting and default to 3. In general, please add a memory for these kinds of things to default to admin configurable with a sensible default.
	- **Decided (12/4): a setting, 3 by default, from 1 to 10** (pin-down 11). Below 3, the settings card warns that one person's choice could be picked out. The memory is saved: from now on, a number like this starts as an admin setting with a default.
6. **Do names ever show?**
	- *Rec: never.* Counts are unnamed, and tips say "a member". On a gay site, which barber you recommend can say more than it seems.
	- *Alternative:* a first name and last initial on non-health tips, which reads warmer.
	- **What I need from you:** "never" or "first name".
	- Mason- Never
	- **Decided (12/4): never.** Counts are unnamed, and tips say "a member".
7. **Should counts change the order of the cards?**
	- *Rec: no.* Order stays editorial. Sorting by count makes the count worth gaming, and it drifts toward the ranked directory the listing policy says we're not.
	- *Alternative:* a "Most recommended" sort the visitor can choose, never the default.
	- **What I need from you:** "no" or "an optional sort".
	- Mason- I'll go with your recommendation. These things are too easy to game.
	- **Decided (12/4): no.** Order stays editorial, with no "Most recommended" sort.
8. **Tips: how long, and how strict?**
	- *Rec: 280 characters, checked before they show, positive or practical only, no tips on health listings.* "Positive or practical only" keeps tips from becoming the reviews we're not doing yet.
	- *Alternative:* no tips at all in v1. Just the count.
	- **What I need from you:** "agreed" or "no tips".
	- Mason- Let's make this configurable and default to 280 characters. In general, I want to be able to change this based on usage without needing to change code.
	- **Decided (12/4): tips as recommended, with the length a setting: 280 by default, from 50 to 1,000** (pin-down 11). The database allows up to 1,000.
		- Following "in general", two more numbers are settings too: new recommendations per account per day (20) and tips shown per card (3).
		- Moderation stays "positive or practical only".
9. **Who can suggest a business, and does suggesting count as recommending?**
	- *Rec: signed-in members who pass the recommendation rules. "I recommend them" is ticked by default, and counts only once the listing exists and the rules still pass.* Anyone can still send an anonymous tip through CM1.
	- *Alternative:* suggestions never recommend. The person has to come back and press the button.
	- **What I need from you:** "agreed" or "never automatic".
	- Mason- Agreed
	- **Decided (12/4): as recommended.** Suggestions are for businesses. A group goes through CM1's `/tips` (pin-down 9).
10. **What happens to an owner's recommendation when their claim is approved?**
	- *Rec: it's withdrawn, with its tip, and the claim email says why.* Otherwise "recommend, then claim" gets around the self-recommendation rule.
	- *Alternative:* keep recommendations made before the claim.
	- **What I need from you:** "agreed" or "keep them".
	- Mason- Agreed.
	- **Decided (12/4): withdrawn, with its tip,** for organizations as well as service listings.
11. **One counsel engagement or two?** RT2 already plans a counsel review before launch.
	- *Rec: add §0.2's four questions to RT2's engagement.* It's one bill, and CM2's answer then arrives when RT2's does.
	- *Alternative:* a separate engagement just for CM2, so it isn't tied to RT2's timing.
	- **What I need from you:** "with RT2" or "separate".
	- Mason- Go with recommendation.
	- **Decided (12/4): with RT2.** §0.2's three questions are listed on the outline's RT2 entry, since RT2 has no doc yet.

*Added 12/4 from the answers to OQ1 and OQ2.*

12. **Which groups take recommendations?** Organizations now take them (OQ1), and health never does (OQ2). Organizations have no `is_health` flag. They have a kind, and an `adult` flag for the 18+ groups.
	- **The kinds:** `sports-league`, `chorus-performance`, `club-hobby`, `recovery`, `faith`, `professional`, `community-support`, `social-meetup`.
	- **Recovery is out already.** Recovering from addiction is health.
	- **Community support is mixed:** it includes HIV, mental-health and transition support groups, and also drop-ins and youth centers that aren't health at all.
	- **Adult groups** are the sex-positive ones behind the 18+ gate. A stored recommendation records something about a person's sex life. MHMDA's "sexual health" may reach it, and the outing risk is real even where the law doesn't.
	- Faith groups store religion, which MHMDA doesn't cover. They stay in under every option below.
	- *Rec: leave out `recovery`, `community-support` and every `adult` group.* That still covers leagues, choruses, clubs, faith groups, professional groups and meetups. It errs toward not storing, as OQ2 did, and needs no change to Stream B's tables.
	- *Alternative:* add an `is_health` flag to `organizations`, as service listings have, defaulting to true. Then only flagged groups and adult ones are left out. It's more precise, but it's a Stream B change, and a curator must decide for every group.
	- *Alternative:* leave out recovery only.
	- **What I need from you:** "agreed", "a flag", or "recovery only".
	- Mason- Agreed
	- **Decided (12/4): recovery, community-support and 18+ groups take no recommendations** (pin-down 6). No change to Stream B's tables.

# Change Log

- **12/4/2026 (v0.1)** — Initial draft from the outline's CM2 blurb and OQ7, the brainstorm's services layer (Pillar 2.4), its MHMDA notes and its Ads & money bright line, GD1 §4 and §8, and GD2's `service_listings`. Written together with [[Bucket CM1 — Feedback loops]]: the shared tables, targets, claim check, permission rule, pages, client seam and rate limiter are pinned identically in both. The design review, the counsel touch and the anti-gaming thresholds are §0, before any code. One gap found: every non-health trade is one `service_kind` (OQ3). No honuware change is needed: libsodium is already one of CF's own Conan packages. Eleven open questions.
- **12/4/2026 (v0.2)** — **Mason's answers: all eleven decided, and OQ12 is new.**
	- **OQ1:** organizations take recommendations too (`organization_id`; the organization page and directory cards). A second sketch shows a group's card.
	- **OQ2:** health never. Removed the keyed hash (`voter_key`, §3.2's old helper), the health setting and counsel's health question. Recovery groups are left out the same way. `person_id` is now NOT NULL.
	- **OQ3:** trades become a vocabulary table, `service_trades`, with a join table `service_listing_trades` (§1.3), because honuware's foreign keys always cascade. A suggestion keeps its trade as text. `/api/guide/trades` is new (§4.5). The `service_kind` CHECK is unchanged.
	- **OQ4, OQ5, OQ8:** the account age, the count floor and the tip length are admin settings, and so are the daily cap and tips per card, per Mason's "in general" (pin-down 11, §3.2, §4.4, §5.6).
	- **OQ6, OQ7, OQ9, OQ10, OQ11:** as recommended.
	- **§0.3 ticked** by the answers. §0.1 (the design review) waits on OQ12 and Mason's read of v0.2.
	- **CM1 OQ1 decided** (curators work the queue), so the shared section's "if CM1 OQ1 goes the other way" line is gone from both docs.
- **12/4/2026 (v0.3)** — **OQ12 decided: recovery, community-support and 18+ groups are left out.** Every open question is now answered.
	- Pin-down 6, Scope, §3.1 (a new `ADULT_GROUP` code beside `HEALTH_LISTING`), §3.3's tests and the manual loop follow it.
	- What's left before code is §0.1, Mason's design review, and §0.2, counsel, which rides on RT2's engagement.
