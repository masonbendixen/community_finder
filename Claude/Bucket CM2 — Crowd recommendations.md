---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.4
tags:
---

# Bucket CM2 — Crowd recommendations

**Track:** CM — Community · **Size:** M · **Stream:** D (owner: Mason or John-Michael)
**Needs:**
- **PL5 Phase 1**, so a slot can build and walk CommunityFinder.
- CM1, GD2, GD3 and AD1 (all built): claims, the queue page, the contributions page, the services and organization pages, and the curator editors.
- **Before it's turned on, not before it's built:** your design review and counsel's three answers. See Your steps.

**Feeds:**
- **The guide's services layer:** the GSBA gap ("who's actually good"), which editorial can't keep up with alone.
- **RT2:** its counsel engagement takes CM2's three questions.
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

# Status

- **Built:** nothing in this bucket yet. What it stands on is built (listed at the top of the plan).
- **Left:** three phases. 1: service trades. 2: recommending. 3: tips and suggesting a business.
- **Off until you say so:** Phases 2 and 3 ship behind **Members can recommend listings**, which is off. Phase 1 is plain guide data and needs no switch.
- **Decided:** all twelve open questions (12/4).
- **Waits on Mason, before turning it on:** the design review, counsel's three questions, and a look over the health boxes. See Your steps.

# Scope

**In:**
- one switch, off by default, over everything but the trades;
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

1. **Namespaces (outline Contract 5).** Stream D's routes: `/api/listing_recommendations*`, `/api/business_suggestions*`, `/api/admin/feedback/recommendations*` and `/api/admin/feedback/suggestions*`. `/api/guide/trades` is the guide's. On the client, tabs on CM1's two pages.
2. **Shared-file etiquette (Contract 4).** One-line additions to `create_app_tables.cpp`, `web_app.cpp` and the CMakeLists.
	- **The trades tables are guide vocabulary, so they're Stream B's** (GD2). They're built here (Phase 1). `service_listings.service_kind` is unchanged.
	- **The guide's public routes are Stream B's** (GD3): `/api/guide/trades` is new, and `/api/guide/services` gains each listing's trades.
	- **The services and organization pages are GD3's:** the button and the trade line are one-line additions to each.
3. **The listing policy (GD1 §8).** Listings are free and editorial. Recommendations sit beside the editorial listing and never decide whether something is listed.
4. **Privacy (brainstorm, MHMDA).** No public names. No IP address stored. No recommendation is ever stored for a health service, or for a recovery, community-support or 18+ group (pin-down 6).

# Shared with CM1 (pinned identically in both docs)

- **Tables:** CM1 creates `listing_reports` and `listing_claims`. CM2 creates `listing_recommendations`, `listing_recommendation_tips` and `business_suggestions`.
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
2. **Who may recommend** (anti-gaming, confirmed by Mason's answers on 12/4):
	- signed in, with a confirmed email;
	- an account at least **14 days** old by default (`people.created_at`; OQ4, a setting);
	- **not someone with an approved claim on that listing** (`HasApprovedClaim`);
	- **one per account per listing** (a unique constraint);
	- **at most 20 new recommendations a day** per account by default (a setting), so a new account can't mass-vote the moment it's old enough.
3. **When a claim is approved, that person's recommendation of the listing is withdrawn** (OQ10). Their tip goes with it, and they're told why in the claim email. That closes "recommend yourself, then claim it". It's the same for a service listing and an organization.
4. **The public count** (OQ5): "Recommended by 7 members", shown from **3** up by default (a setting). Below the floor the card shows nothing, so one person's choice can't be picked out. The number counts recommendations, not tips.
5. **Order doesn't change** (OQ7). Cards stay in their editorial order. A count is information, not a ranking.
6. **Health: never** (OQ2).
	- A service listing with `is_health` takes no recommendation and no tip, and shows no count. No row is ever stored for one. The database itself refuses it (Phase 2).
	- **A listing that becomes one of these later** loses its recommendations and tips in the same save, for good. A curator can turn on **Health care** or **18+**, or change a group's kind, at any time.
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
8. **Words** (counsel checks them; see Your steps): "Recommend" and "Recommended by N members", never "best", "top" or "rated". Each card with a count carries one line:
	- a service: "Members' recommendations. We list businesses for free and don't check every job.";
	- a group: "Members' recommendations. We list groups for free and don't vouch for any of them."
9. **Suggest a business** (OQ9):
	- signed-in members, with the same age and confirmed-email rules;
	- fields: name, its trade (an enabled trade, or "Something else"; pin-down 12), website or phone, neighborhood, why, and "I recommend them" (ticked by default);
	- **non-health businesses only.** A health service goes through CM1's tip, and so does a group: this form is for businesses;
	- it lands in the queue's "Suggestions" tab. A curator checks it, adds the listing in `/admin/edit/services`, and links the suggestion to it (`accepted`), or declines it, or marks it a duplicate of an existing listing. One that turns out to be a health service is deleted, so nothing ties the member to it;
	- if "I recommend them" was ticked, the recommendation is added when it's accepted, **if the person still passes pin-down 2;**
	- the suggester can edit or withdraw it while it's pending (full CRUD).
10. **Taking it back** (full CRUD): "Recommendations" under "Your contributions" lists each one with its tip and the tip's status. The person can withdraw a recommendation, or edit or delete its tip. A curator can remove a tip, with its recommendation, from the queue page, without seeing who wrote it. The tables are in no admin list, so not even Manage Data shows who recommended what.
11. **The settings** (OQ4, OQ5, OQ8). Mason: *"I want to be able to change this based on usage without needing to change code."* One switch and five numbers, on the admin-only Site settings page, stored in `config_secrets`:

	| Setting | Default | Range |
	|---|---|---|
	| Members can recommend listings | off | on or off |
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
	- **Seeded with nine:** `barber-salon`, `realtor`, `contractor-trades`, `massage-bodywork`, `tattoo-piercing`, `photographer`, `fitness-trainer`, `legal-financial`, `pet-care`. A listing with no trade keeps today's "Everyday services".
	- **`manage_guide` holders add, rename, reorder, switch off and delete trades at `/admin/edit/service-trades`** (full CRUD; Manage Data became a developer tool with AD1). Switching one off hides it from the suggestion form and the cards without unfiling anything. One still in use can't be deleted there: switch it off, or unfile its listings first.
	- `service_kind` is unchanged: `everyday-service` still means "not health", and the trades say which kind.
	- **A suggestion keeps the trade it named as text** (`trade_slug`), not a foreign key, so deleting a trade never deletes someone's suggestion.
	- GD4's services load can file listings under trades once Phase 1 is in.
13. **Accounts.**
	- Deleting an account deletes its recommendations, tips and suggestions (cascading foreign keys). Deleting a curator's account never deletes what they decided: reviewer columns are plain ids.
	- **honuware's account merge** (not in CF's pin yet; it arrives with PL5 Phase 2) moves every row that points at a person, and drops one the kept account already has. It refuses the whole merge when a unique index on a person column has a `WHERE` and the table has no rule. So CM2 uses plain unique constraints only.
	- A merge can leave a recommendation beside an approved claim on the same listing. Counts and tips leave out anyone with an approved claim, so it never shows.

## Sketches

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

# Implementation plan

Three phases, in order. The words **"left-out listing"** below mean any listing that never takes a recommendation (pin-down 6): a service listing with `is_health` true, or an organization whose `org_kind` is `recovery` or `community-support`, or whose `adult` is true.

**Already built, and used here** (CM1, GD2, GD3, AD1; read before starting):
- `Feedback::ListingTarget`, `ParseTarget` and `ColumnFor` (`business_logic/feedback/listing_target.h`);
- `TableHelpers::ListingClaims::HasApprovedClaim` and `Feedback::ClaimHelper::Review` (`claim_helper.cpp`), which approves a claim and emails the claimant;
- the settings pattern (`feedback_settings.h`: `FeedbackNumberSetting`, `Load…`, `Save…`) and its card (`feedback-settings-card.ts`);
- the queue page (`pages/admin/admin-feedback.ts`), "Your contributions" (`pages/account/contributions.ts`) and the curator editors (`pages/admin/curation/curation-kinds.ts`);
- the sample data (`--populate_sample_data`): **Northside Barbers** (a non-health service), **Eastlake Run Club** (a sports league), **Clear Path Recovery Circle** (recovery) and **Pacific Leather Collective** (18+).

### Phase 1 — Service trades

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds) · migration: app · depends on: PL5 1

A curator can say what kind of everyday service a listing is: a barber, a realtor, a photographer. Visitors see the trade on each card on `/guide/services` and can narrow the everyday services to one trade. Curators add, rename, reorder and retire trades in the admin portal. There is no setting: with nothing filed under a trade, the page looks as it does today.

#### 1.1 Schema
- [ ] **`service_trades`** (`db_schema/service_trades.{h,cpp}`, built like `categories`): `id`, `slug` (unique), `display_name`, `description` (`''`), `sort_order`, `enabled` (default true), `created_us`, `updated_us`.
- [ ] **`service_listing_trades`** (`db_schema/service_listing_trades.{h,cpp}`): `id`, `service_listing_id` and `service_trade_id` (both NOT NULL foreign keys, ON DELETE CASCADE), `created_us`, and a unique constraint on the pair. There is no `trade_id` on `service_listings`: honuware's foreign keys always delete their children, so that column would delete a trade's listings with it.
- [ ] **Seed the nine trades** in `PopulateVocabularies`, in this order, `sort_order` in steps of 10: `barber-salon` "Barbers & salons", `realtor` "Realtors", `contractor-trades` "Contractors & trades", `massage-bodywork` "Massage & bodywork", `tattoo-piercing` "Tattoo & piercing", `photographer` "Photographers", `fitness-trainer` "Fitness trainers", `legal-financial` "Legal & financial", `pet-care` "Pet care".
- [ ] **`create_app_tables.cpp`:** both tables in `AppTableCreationOrder` (after `service_listings`), with labels, hints, display templates and admin registration; `service_listing_trades` nested; both in `kManageGuideTables`, so a guide curator can edit them. Neither is in `PopulateAllowedTables`.
- [ ] **The app migration** (the build claims the number), `…_service_trades`: when `service_trades` is missing, creates both tables, seeds the nine trades, and adds the same admin rows and `manage_guide` grants. When it's there, it changes nothing, so a trade a curator deleted doesn't come back. Test: `AppMigrationsTest.ServiceTradesMigrationRunsTwice`.
- [ ] **Sample data:** `SampleDataWriter::AddService` files **Northside Barbers** under `barber-salon`.
- [ ] Tests, `ServiceTradesSchemaTest`: a listing is filed under a trade once (`OneFilingPerListingPerTrade`); deleting a trade removes its filings and leaves every listing (`DeletingATradeKeepsItsListings`); deleting a listing removes its filings; the seed holds the nine in order.

#### 1.2 Table helpers
- [ ] **`TableHelpers::ServiceTrades`:** `ListEnabled` (by `sort_order`, then `display_name`), `GetBySlug`, `TradesForListings(listingIds)` (one query for a whole page), `File(listingId, tradeId)` (twice is one row), `Unfile`. Tests: each, including a retired trade missing from `ListEnabled`.

#### 1.3 Business logic
- [ ] **`Guide::GuideHelper`:** `GuideService` gains `trades` (each `slug` and `display_name`, enabled ones only, in order), filled by one query per request. `GetTrades` returns the enabled trades. Tests in `guide_helper_test.cpp`, named `GuideHelperTest.ServiceTrades…`: two trades on one listing, a retired trade absent, a listing with none.

#### 1.4 Endpoints
- [ ] **`GET /api/guide/trades`** (new, `get_guide_trades.{h,cpp}`, public): `{"items": [{"slug", "display_name", "description"}]}`, enabled only.
- [ ] **`GET /api/guide/services`:** each item gains `"trades": [{"slug", "display_name"}]`. A health service never has any: the server sends `[]` for one even when it was filed.
- [ ] Anchor the new file in `web_app.cpp`. Add its row to `app_permission_matrix_test.cpp` (public) and to `app_public_routes_test.cpp`.
- [ ] Tests, `GuideTradesEndpointTest`: signed out is 200; a retired trade is in neither route; a filed health service sends `[]`.

#### 1.5 UI
- [ ] **`/admin/edit/service-trades`** (a new kind in `curation-kinds.ts`, group `guide`, audience `guide`, plural "Service trades"): Name, Slug, Description, Sort order, **Offered in pickers and filters**. A delete is refused while any service is filed under it, as the other lists do (`dependent('service_listing_trades', …)`), and points to unticking **Offered in pickers and filters** instead.
- [ ] **`/admin/edit/services`:** a **Trades** set of checkboxes, saved to `service_listing_trades` as scene tags are saved. Widen `CurationTagSet`'s `tagColumn` and `vocabulary` to take `service_trade_id` and `service_trades`.
- [ ] **`/guide/services`:** each card's kind line shows its trades instead of "Everyday services" ("Barbers & salons · Capitol Hill"); one with none keeps "Everyday services". Above the everyday group, one button per trade that has a listing narrows that group, kept in the address as `?trade=barber-salon`. Pressing it again clears it. An unknown or empty trade in the address shows every service. The health groups never change.
- [ ] The guide's mock data has two everyday services under different trades. Vitest specs: the card line, the filter and its address, an unknown trade, the curator kind, the refused delete.

#### 1.6 Walkthrough
On a blank seeded database with `--populate_sample_data`. One window, signed in as Mason (a seeded administrator) where it says so.

**Part A: a trade on a card**
- A1. Signed out, open `/guide/services`.
  - Expect: Under **Everyday services**, **Northside Barbers** shows "Barbers & salons".
  - Expect: A **Barbers & salons** button sits above that group.
- A2. Click **Barbers & salons**.
  - Expect: The address ends in `?trade=barber-salon`, and the health groups are still listed.
- A3. Set the window to 390×844.
  - Expect: The trade buttons wrap, and nothing scrolls sideways.

**Part B: a curator adds one**
- B1. Sign in as Mason. Open `/admin/edit/service-trades` and click **Add**. Type `Tailors` in **Name** and save.
  - Expect: **Tailors** is in the list.
- B2. Open `/admin/edit/services`, open **Northside Barbers**, tick **Tailors** under **Trades** and save.
  - Expect: On `/guide/services` the card shows both trades.
- B3. Open `/admin/edit/service-trades`, open **Tailors** and try to delete it.
  - Expect: The page refuses, says one service is filed under it, and says to untick **Offered in pickers and filters**.
- B4. Untick **Offered in pickers and filters** and save. Open `/guide/services`.
  - Expect: **Tailors** is gone from the card and the buttons. **Northside Barbers** is still listed.

#### 1.7 Decisions
- A trade in use can't be deleted on the curator page, as with categories; the database would only unfile the listings. (setting: none, an engineering choice)
- The trade filter covers everyday services only; health services keep their kinds. (setting: none, an engineering choice)
- The trades are data curators edit, seeded with nine. (setting: Service trades in the admin portal, default the nine)

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ServiceTrade*:*GuideTrades*` passes. The tests cover:
  - deleting a trade leaves its listings;
  - a retired trade is in no public answer;
  - the migration run twice adds nothing.
- C3 *(judge, hard)* No path deletes or hides a service listing because of a trade: deleting, retiring or renaming one changes only filings and labels.
- C4 *(command)* `communityfinder_tests --gtest_filter=RouteCensus*:*PublicRoutes*` passes. The new route is in the matrix and the public list.
- C5 *(command)* The latest walkthrough run's Expects all held.
- C6 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Recommending

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds) · migration: app · depends on: CM2 1, PL5 1

A signed-in member can press **Recommend** on an everyday service or a group, and take it back. Once enough members have, the card says "Recommended by 7 members". Nobody's name is ever shown. It all waits behind **Members can recommend listings** on Site settings, which is **off**: off, there's no button and no count, and nothing can be stored. Health services, recovery groups, community-support groups and 18+ groups never take a recommendation, whatever the settings say.

#### 2.1 Schema
- [ ] **`listing_recommendations`** (`db_schema/listing_recommendations.{h,cpp}`):
  - `id`; `person_id` (NOT NULL foreign key to `people`, ON DELETE CASCADE); `service_listing_id` and `organization_id` (nullable foreign keys, ON DELETE CASCADE); `created_us`.
  - CHECK `listing_recommendations_one_target`: `num_nonnulls(service_listing_id, organization_id) = 1`.
  - Two **plain** unique constraints, (`person_id`, `service_listing_id`) and (`person_id`, `organization_id`), made with `AddUniqueConstraint`. Postgres treats nulls as different, so no `WHERE` is needed. A plain one also exists in the test schema, and honuware's account merge can move the rows without a rule (see "Accounts" in the pin-downs).
  - No IP address, no reason, no rating, no `updated_us`.
- [ ] **The database refuses a left-out listing** (`CreateListingRecommendationsGuards(transaction)`, called from `CreateAppTables` and the migration, idempotent). A curator's save goes through honuware's generic update, which has no hook for the app, so this has to live in the database:
  - a `BEFORE INSERT OR UPDATE` trigger on `listing_recommendations` that locks the listing's row (`FOR SHARE`) and raises when the listing is left out;
  - an `AFTER UPDATE` trigger on `service_listings` and one on `organizations` that delete the listing's recommendations in the same transaction when it becomes left out.
- [ ] **Account merge:** if PL5 Phase 2 has merged, its merge coverage test passes with this table in it, stating that the default (move, and drop a duplicate) is right.
- [ ] **Private table:** `listing_recommendations` joins no admin list: no `admin_top_level_tables`, no nested, no `admin_table_permissions`, no `allowed_tables`. So nobody, a developer in Manage Data included, can read who recommended what through the site. Add `PrivateAppTables()` to `create_app_tables.h` naming it. `RegistersEveryAppTableWithTheAdminEditor` and `DescribesEveryColumnOfEveryAppTable` skip the tables it names, and a new `CreateAppTablesTest.PrivateTablesAreInNoAdminList` asserts each is in none of those lists.
- [ ] **The app migration** `…_listing_recommendations` creates the table when it's missing, and the guards. Test: `AppMigrationsTest.ListingRecommendationsMigrationRunsTwice`, which also finds the three triggers in `pg_trigger`.
- [ ] Correct the comment on `kServiceListingsIsHealth` in `db_schema/service_listings.h`: it still says CM2 shows health counts. Health listings take no recommendation at all.
- [ ] Tests, `ListingRecommendationsSchemaTest` (each calls `CreateListingRecommendationsGuards` first):
  - `OneRecommendationPerPersonPerListing`, for both targets; `ExactlyOneTarget`;
  - `NoRowForAHealthService`, `NoRowForARecoveryGroup`, `NoRowForACommunitySupportGroup`, `NoRowForAnAdultGroup`: a raw `INSERT` throws;
  - `BecomingHealthDeletesItsRecommendations`, and the same for an organization changed to `recovery`, to `community-support` and to `adult`;
  - deleting the person, the service or the organization deletes the row;
  - `UniqueIndexesArePlain`: every unique index with `person_id` has `indpred` and `indexprs` null in `pg_index`.

#### 2.2 Table helpers
- [ ] **`TableHelpers::ListingRecommendations`:** `Add` (one statement, `ON CONFLICT DO NOTHING`, returns the row's id either way), `GetById`, `FindForPerson(personId, target)`, `DeleteOwn(id, personId)`, `DeleteForPersonAndTarget`, `ListForPerson`, `CountCreatedByPersonSince`, and `CountForTargets(serviceIds, organizationIds)`, one query. `CountForTargets` leaves out left-out listings, closed and moved ones, and any recommendation whose person has an **approved** claim on that listing.
- [ ] Tests, `ListingRecommendationsTest`: each method for both targets; an approved claimant's row isn't counted (what an account merge can leave behind); a second `Add` returns the first id.

#### 2.3 Business logic (`business_logic/recommendations/`)
- [ ] **`recommendation_settings.{h,cpp}`**, on the model of `feedback_settings`. A missing or malformed value reads as the default; an out-of-range save writes nothing and names the field:

  | Label on the card | Key | Default | Range |
  |---|---|---|---|
  | Members can recommend listings | `recommendations_enabled` | off | on, off |
  | Account age before recommending (days) | `recommendation_min_account_days` | 14 | 0 to 90 |
  | Count shown from | `recommendation_count_floor` | 3 | 1 to 10 |
  | New recommendations per account per day | `recommendation_daily_limit` | 20 | 1 to 100 |

- [ ] **`recommendation_rules.{h,cpp}`**, `CheckCanRecommend(transaction, settings, personId, target, nowUs)` returns the first broken rule, in this order: `RECOMMENDATIONS_OFF`; `EMAIL_NOT_CONFIRMED`; `NOT_RECOMMENDABLE` (another target type, no such row, or a status other than `open` or `seasonal`); `HEALTH_LISTING` (health, recovery, community-support); `ADULT_GROUP`; `OWN_LISTING` (`HasApprovedClaim`); `ACCOUNT_TOO_NEW`, with the time the account can start (`people.created_at` plus the setting); `DAILY_LIMIT` (rows this person added in the last 24 hours).
- [ ] **`recommendation_helper.{h,cpp}`:** `Recommend` (locks the person's row, so two requests at once can't pass the daily limit; recommending twice is success with the same id), `Withdraw`, `ListOwn`, and `PublicSummary(serviceIds, organizationIds)`: one entry per recommendable listing, `count` null below the floor. `Withdraw` and `ListOwn` work with the setting off, so a member can always take a recommendation back.
- [ ] **An approved claim withdraws the claimant's own recommendation** (OQ10): `ClaimHelper::Review` calls `DeleteForPersonAndTarget` on approval, in the same transaction. When a row went, the approval email adds: "You'd recommended it before, so we've taken that recommendation off: owners don't recommend their own listing."
- [ ] Logs name the target and the rule, never the person with the target.
- [ ] Tests, `RecommendationSettingsTest`, `RecommendationRulesTest`, `RecommendationHelperTest` and `ClaimHelperTest.ApprovalWithdrawsTheClaimantsRecommendation`:
  - the code's defaults match `app_secret_values.cpp`; a bad stored value; each end of each range;
  - one test per rule code, for both target types where it applies;
  - with the setting off, nothing is stored;
  - each kind of left-out listing refused, with no row stored;
  - a count of 2 is null and 3 shows; with the floor at 2, 2 shows;
  - an approved claim withdraws the row, for a service and for an organization, and a rejected one doesn't.

#### 2.4 Endpoints
- [ ] **`listing_recommendations.{h,cpp}`:**
  - `POST /api/listing_recommendations` with `{"target_type": "service_listing" | "organization", "target_id"}`: `{"id"}`;
  - `DELETE /api/listing_recommendations/<int>`: `{"deleted": true}`; someone else's or a missing one is 404;
  - `GET /api/listing_recommendations/mine`: `{"items": [{"id", "target_type", "target_id", "target_name", "target_path", "created_us"}]}`, newest first;
  - `GET /api/listing_recommendations/summary?service_listing_ids=1,2&organization_ids=3`, public: `{"items": [{"target_type", "target_id", "count"}]}`. A left-out or closed listing has no entry at all, and with the setting off the list is empty. More than 200 ids, or one that isn't a number, is a 400;
  - `GET /api/listing_recommendations/policy`, public: `{"enabled"}`.
- [ ] Signed out is 401 on the first three. A broken rule is 403 with its `error_code`, and `ACCOUNT_TOO_NEW` adds `can_recommend_from_us`; a bad target is 400 `NOT_RECOMMENDABLE`. A signed-in answer carries `Cache-Control: no-store`.
- [ ] **`GET` and `PATCH /api/admin/feedback/recommendations/settings`**, `admin_portal` only, in the shape of `/api/admin/feedback/settings`.
- [ ] Anchors, matrix rows (the `DELETE` as an `OwnedRow`, not found to another member) and the two public routes with their reasons. For its owned row, the census's seed function also turns `recommendations_enabled` on.
- [ ] Tests, `ListingRecommendationsEndpointTest`: each code; `SummaryNamesNobody` (no name, no email, no person id and no exact count below the floor anywhere in the body); the settings are 403 for both kinds of curator; `GenericReadIsRefused` (`get_table_rows` on `listing_recommendations` is not 200 for an administrator who is also a developer).

#### 2.5 UI
- [ ] **`core/recommendations-access/`** (interface, HTTP, mock), in both `app-access-providers` files. The mock has the feature on, with counts on one service and one group.
- [ ] **`shared/components/recommend-button`** (`app-recommend-button`), on each non-health card on `/guide/services`, each card on `/guide/orgs` for a group that takes recommendations, and that group's page. A page asks for the summary once, not once per card.
  - "Recommended by 7 members" when the server sends a count, and nothing when it doesn't;
  - **Recommend**, or **Recommended** (pressed, `aria-pressed`) when it's yours; pressing it again takes it back;
  - signed out, **Recommend** goes to sign in and back to the page;
  - a refusal shows in words under the button: "Confirm your email address first."; "Your account can recommend from Jan 5."; "You manage this listing, so you can't recommend it."; "That's the most for one day. Try again tomorrow.";
  - under a count, one line. A service: "Members' recommendations. We list businesses for free and don't check every job." A group: "Members' recommendations. We list groups for free and don't vouch for any of them."
- [ ] A left-out listing shows nothing from this feature: no button, no count, no disabled control. With the setting on, `/guide/services` says once, above the first health group: "To keep your health private, we don't collect recommendations for health services."
- [ ] The words "best", "top" and "rated" appear nowhere in the feature. Cards keep their editorial order.
- [ ] **"Your contributions"** gains a **Recommendations** tab (`?tab=recommendations`): each listing with its link and date, and **Take it back**. Empty: "You haven't recommended anything yet." With the setting off, the tab shows only when the member has some.
- [ ] **Site settings** gains a **Recommendations** card with the four settings and **Reset to defaults**. A count floor under 3 warns: "Below 3, people may be able to tell who recommended a listing." Turning the switch on asks first: "Turn this on only after the design review and the lawyer's answers in the plan."
- [ ] Vitest specs: each state and refusal, both notices, the health note, each left-out listing rendering nothing, the tab, the card and its warning.

#### 2.6 Walkthrough
On a blank seeded database with `--populate_sample_data`. The build adds two test helper commands: `create-member --first_name --last_name --email [--days_old N]` (a confirmed member; skip it if the helper has one by now) and `recommend --person_id --target_type --target_id`, which goes through the same rules as the site. Make three members, Ana, Ben and Cal, each 30 days old. Mason, Levi and Caleb are the seeded administrators; their accounts are new.

**Part A: off**
- A1. In Ana's window, sign in and open `/guide/services`.
  - Expect: No card has a **Recommend** button, and nothing on the page mentions recommendations for health services.

**Part B: on**
- B1. In Mason's window, sign in and open **Site settings**. On the **Recommendations** card, turn on **Members can recommend listings**, confirm, and click **Save**.
  - Expect: The page says it saved.
- B2. In Ana's window, reload `/guide/services`.
  - Expect: **Northside Barbers** has **Recommend**, with no count.
  - Expect: No health service has the button. One line above them says "To keep your health private, we don't collect recommendations for health services."
- B3. Click **Recommend** on **Northside Barbers**.
  - Expect: It reads **Recommended**, and there's still no count.
- B4. With the test helper, recommend it as Ben. Reload Ana's page.
  - Expect: Still no count.
- B5. With the test helper, recommend it as Cal. Reload Ana's page.
  - Expect: "Recommended by 3 members", with the businesses line under it, and nobody's name.

**Part C: who can't, and what can't**
- C1. In Mason's window, open `/guide/services` and click **Recommend** on **Northside Barbers**.
  - Expect: "Your account can recommend from" and a date 14 days from today.
- C2. In Ana's window, open `/guide/orgs`.
  - Expect: **Eastlake Run Club** has the button.
  - Expect: **Clear Path Recovery Circle** and **Pacific Leather Collective** have none.
- C3. In Mason's window, open `/admin/edit/organizations`, open **Eastlake Run Club**, set **Kind** to **Community support** and save. In Ana's window, reload `/guide/orgs`.
  - Expect: **Eastlake Run Club** has no button any more.

**Part D: taking it back, and claiming**
- D1. In Ana's window, open **Your contributions** and click the **Recommendations** tab.
  - Expect: **Northside Barbers** is listed.
- D2. Click **Take it back**, then open `/guide/services` at 390×844.
  - Expect: The count is gone, the button reads **Recommend**, and nothing scrolls sideways.
- D3. In Ana's window, click **Recommend** again. With the test helper, run `create-claim` for Cal on Northside Barbers. In Mason's window, open **Feedback**, then **Claims**, and approve it.
  - Expect: On `/guide/services`, the count is gone again (two are left).
  - Expect: The mail sink has the approval email to Cal, and it says their recommendation was taken off.

#### 2.7 Decisions
- Recommending ships off. (setting: Members can recommend listings, default off)
- `POST` and `DELETE` instead of a toggle, so a double click can't undo itself. (setting: none, an engineering choice)
- The rule for left-out listings is in the business logic and in database triggers, because a curator's edit goes through honuware's generic update. (setting: none, an engineering choice)
- Marking a listing as health, recovery, community-support or 18+ deletes its recommendations for good. Unmarking it starts from zero. (setting: none; OQ2 and OQ12 decided "never")
- The table is in no admin list, so no page shows who recommended what. (setting: none, an engineering choice)
- The account age, count floor and daily limit. (setting: the Recommendations card, defaults 14 days, 3 and 20)
- With the feature turned off again, stored recommendations stay, hidden, and members can still take theirs back. (setting: none, an engineering choice)

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*Recommendation*:ClaimHelperTest*:CreateAppTablesTest*` passes. The tests cover:
  - a health service, and a recovery, community-support and 18+ group each refuse a raw `INSERT`, and lose their rows when they become one;
  - with the setting off, nothing is stored;
  - an approved claim withdraws the claimant's recommendation;
  - deleting a person deletes their recommendations.
- C3 *(judge, hard)* No recommendation row can exist for a health service, or for a recovery, community-support or 18+ group, by any path: the site, the test helper, a raw insert, or a curator changing the listing later. Name each path and what stops it.
- C4 *(judge, hard)* No response, page, email, log line or admin table says which member recommended a listing, except to that member. Below the floor, no public answer gives the number.
- C5 *(command)* `communityfinder_tests --gtest_filter=RouteCensus*:*PublicRoutes*` passes. The new routes are in the matrix, and only the summary and the policy are public.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — Tips and suggesting a business

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds) · migration: app · depends on: CM2 2, PL5 1

A member can add a short tip to their recommendation ("Ask for Marco"). A guide curator checks it before anyone sees it, and it shows unsigned. A member can also suggest a business the guide doesn't list, and a curator adds it or declines. Both follow **Members can recommend listings** from Phase 2, which is off, and nothing here is ever kept about a health service.

#### 3.1 Schema
- [ ] **`listing_recommendation_tips`** (`db_schema/listing_recommendation_tips.{h,cpp}`): `id`; `recommendation_id` (NOT NULL foreign key to `listing_recommendations`, ON DELETE CASCADE, unique); `tip_text` (CHECK 1 to 1,000 characters); `status` (CHECK in `pending`, `approved`, `rejected`; default `pending`); `submitted_us`; `reviewed_by_person_id` (a plain BIGINT, as `listing_claims` has it, so deleting a curator never deletes a tip), `reviewed_us`, `review_notes`; `created_us`, `updated_us`. One table per thing: taking back a recommendation deletes its tip.
- [ ] **`business_suggestions`** (`db_schema/business_suggestions.{h,cpp}`):
  - `id`; `person_id` (NOT NULL foreign key, ON DELETE CASCADE); `name` (1 to 200);
  - `trade_slug` (`''` means "Something else"; plain text, no foreign key, so deleting a trade never deletes a suggestion);
  - `url` (500 at most), `phone` (40 at most), with a CHECK that one of them is given; `neighborhood_id` (nullable foreign key); `details` (1,000 at most); `recommend_on_accept` (default true);
  - `status` (CHECK in `pending`, `accepted`, `declined`, `duplicate`; default `pending`); `service_listing_id` (nullable foreign key), with a CHECK that it's set exactly when the status is `accepted` or `duplicate`;
  - `reviewed_by_person_id` (plain BIGINT), `reviewed_us`, `review_notes`, `created_us`, `updated_us`.
- [ ] Both join `PrivateAppTables()` and no admin list. If PL5 Phase 2 has merged, its merge coverage test covers `business_suggestions.person_id`.
- [ ] **The health trigger on `service_listings`** also deletes `business_suggestions` rows linked to a listing when it becomes health, and a `BEFORE INSERT OR UPDATE` trigger refuses to link a suggestion to a health listing.
- [ ] **The app migration** `…_tips_and_suggestions` creates both tables and replaces the triggers. Test: `AppMigrationsTest.TipsAndSuggestionsMigrationRunsTwice`.
- [ ] Tests, `RecommendationTipsSchemaTest` and `BusinessSuggestionsSchemaTest`: each CHECK; one tip per recommendation; the cascades from the recommendation, the listing and the person; `NoSuggestionLinkedToAHealthListing`; `BecomingHealthDeletesItsSuggestions`; every unique index is plain.

#### 3.2 Table helpers
- [ ] **`TableHelpers::ListingRecommendationTips`:** `Set` (insert or replace, back to `pending`, moves `submitted_us`), `DeleteForRecommendation`, `Decide(id, fromStatus, toStatus, reviewerId, notes)` (false when it has moved on, so two curators can't both decide), `ListForQueue(status)`, `CountPending`, `ApprovedForTargets(serviceIds, organizationIds, perTarget)` (newest first, under the same exclusions as `CountForTargets`). Tests: `ListingRecommendationTipsTest`, each.
- [ ] **`TableHelpers::BusinessSuggestions`:** `Insert`, `GetById`, `ListForPerson`, `ListForQueue(status)`, `CountPending`, `UpdatePending(id, personId, …)`, `DeleteOwnPending`, `Delete`, `Decide`, `DeleteDecidedBefore`. Tests: `BusinessSuggestionsTest`, each, including an edit refused once decided.

#### 3.3 Business logic (`business_logic/recommendations/`)
- [ ] **Two more settings** on the same card: **Tip length** (`recommendation_tip_max_length`, 280 characters, 50 to 1,000; a shorter one applies to new and edited tips only) and **Tips shown per card** (`recommendation_tips_per_card`, 3, 1 to 10).
- [ ] **`tip_helper.{h,cpp}`:** `SetTip` (your own recommendation only, trimmed, counted with `CharacterCount`; an empty tip deletes it; an edit to an approved tip goes back to `pending` and leaves the page at once), `DeleteTip`, `ListForQueue`, and `Decide`: `approve`, `reject` with a note, or `remove`, which deletes the whole recommendation and works on an approved tip too.
- [ ] `PublicSummary` adds up to the setting's number of approved tips, **only when the count is at or above the floor**, so a tip can't show that a listing has one fan.
- [ ] **`suggestion_helper.{h,cpp}`:** `Submit` (the member rules of `CheckCanRecommend`: the setting, a confirmed email, the account age; an enabled trade or `''`; a web address or a phone; at most the daily limit of suggestions in 24 hours, `DAILY_LIMIT`), `UpdateOwn`, `DeleteOwn` (while pending), `ListOwn`, and `Decide`:
  - `accept` and `duplicate` name an existing, non-health service listing (400 `HEALTH_LISTING` otherwise);
  - on `accept` with `recommend_on_accept`, the member's recommendation is added through `Recommend`, only if they still pass every rule; if not, the suggestion is still accepted and the curator is told why in words ("They manage this listing now.");
  - `decline`, with a note the member sees;
  - **`health`, "It's a health service": deletes the suggestion**, so nothing ties the member to it. The member isn't told more than its absence.
- [ ] **CM1's queue mail and clean-up:** `notify_feedback_queue` tells guide workers about new tips ("A tip to check: Northside Barbers") and suggestions ("A business suggestion"), from `submitted_us` and `created_us`, never with the words or the sender. `purge_old_feedback` also deletes decided suggestions older than the feedback keeping period.
- [ ] Tests, `RecommendationTipHelperTest`, `BusinessSuggestionHelperTest` and `FeedbackNotificationsTest.TipsAndSuggestions…`: a pending or rejected tip is never in the summary; an edited tip goes back to pending; a tip over the setting is `TOO_LONG`; tips hidden under the floor; someone else's recommendation is not found; accept adds the recommendation, and skips it for a member who has since claimed the listing; `health` leaves no row; the purge; the mail names no member.

#### 3.4 Endpoints
- [ ] `PUT` and `DELETE /api/listing_recommendations/<int>/tip`. `/mine` items gain `tip_text`, `tip_status` and `tip_review_notes`; the policy gains `tip_max_length`; the summary's items gain `tips` (text only: no id, no date).
- [ ] **`business_suggestions.{h,cpp}`:** `POST /api/business_suggestions`, `GET /api/business_suggestions/mine`, `PATCH` and `DELETE /api/business_suggestions/<int>`.
- [ ] **In the queue's area**, needing `manage_guide`: `GET /api/admin/feedback/recommendations/tips?status=`, `POST /api/admin/feedback/recommendations/tips/<int>/decide`, `GET /api/admin/feedback/suggestions?status=`, `POST /api/admin/feedback/suggestions/<int>/decide`. Items carry no name, email or person id. `GET /api/admin/feedback/summary` gains `pending_tips` and `pending_suggestions`, both 0 for an events curator.
- [ ] Signed out is 401, a member or an events-only curator 403, and another member's tip or suggestion 404. Anchors, matrix rows and `OwnedRow`s for all of them; none is public. The census's staff caller holds only the events role, so these four queue routes take an `Access{SignIn, Forbidden, Forbidden, Allowed}` row.
- [ ] Tests, `RecommendationTipsEndpointTest` and `BusinessSuggestionsEndpointTest`, including `QueueShowsNoAuthor`.

#### 3.5 UI
- [ ] **After recommending, "Add a tip?"** opens a box with a counter from the policy: "Something useful: who to ask for, when to go. We check each tip before it shows, and it's never signed." Saved: "Thanks. We'll check it first."
- [ ] Approved tips show under the count, in quotes, with "a member" after each.
- [ ] **"Suggest a business"** on `/guide/services`, only with the setting on: Name, Trade (from `/api/guide/trades`, or **Something else**), Website, Phone, Neighborhood, Why, and **I recommend them** (ticked). Above it: "For everyday businesses. For a health service or a group, send a tip instead", linking to `/tips`. Signed out, it goes to sign in and back.
- [ ] **"Your contributions":** the Recommendations tab shows each tip with **Waiting for a check**, **Showing** or **Not used** and the curator's note, with edit and delete. A **Suggestions** tab lists each with its status, edit and withdraw while pending, and the note once decided.
- [ ] **`/admin/feedback`**, for `manage_guide` holders, two more tabs. **Recommendation tips**: the listing, the words, **Approve**, **Reject** (with a note) and **Remove the recommendation**, with a filter for approved ones, and the rule above it: "Positive or practical only. Reject a tip that criticizes anyone, or says anything about someone's health." **Suggestions**: **Accept** (pick a service listing, or **Add it now**, which opens `/admin/edit/services/new` in a new tab), **Duplicate of…**, **Decline**, **It's a health service**. The Feedback tile counts both.
- [ ] Vitest specs: the counter, each status, the two queue tabs without an author, the form's checks, an events curator seeing neither tab, and the mock.

#### 3.6 Walkthrough
On a blank seeded database with `--populate_sample_data`. With the test helper, make Ana, Ben and Cal (30 days old), and recommend Northside Barbers as Ben and Cal. In Mason's window, turn on **Members can recommend listings**.

**Part A: a tip**
- A1. In Ana's window, open `/guide/services` and click **Recommend** on **Northside Barbers**. Click **Add a tip?**, type `Ask for Marco. Best fade on the Hill.` and save.
  - Expect: "Thanks. We'll check it first." The count is 3 and no tip shows.
- A2. In Mason's window, open **Feedback**, then **Recommendation tips**.
  - Expect: The tip is there with the listing's name, and Ana's name is nowhere on the page.
- A3. Click **Approve**. In Ana's window, reload.
  - Expect: The tip shows in quotes with "a member" after it.
- A4. In Ana's window, open **Your contributions**, then **Recommendations**, edit the tip and save. Open `/guide/services`.
  - Expect: The tip no longer shows, and its status is **Waiting for a check**.
- A5. In Mason's window, set **Count shown from** to 4 on Site settings and save. Approve the tip. In Ana's window, reload `/guide/services`.
  - Expect: Neither the count nor the tip shows.

**Part B: a suggestion**
- B1. In Mason's window, set **Count shown from** to 1 and save. In Ana's window, click **Suggest a business**. Fill in `Emerald Tailors`, **Something else** and a phone number, leave **I recommend them** ticked, and send.
  - Expect: **Your contributions**, **Suggestions** lists it as pending.
- B2. In Mason's window, open **Feedback**, then **Suggestions**, and click **Add it now**. Add the service with **Health care** unticked, and save. Back on **Suggestions**, click **Accept** and pick **Emerald Tailors**.
  - Expect: The page says it was accepted and the member's recommendation was added.
- B3. In Ana's window at 390×844, open `/guide/services`.
  - Expect: **Emerald Tailors** says "Recommended by 1 member", and nothing scrolls sideways.
- B4. In Ana's window, suggest `Harbor Clinic` with a phone number. In Mason's window, click **It's a health service** on it and confirm.
  - Expect: It's gone from the queue. In Ana's window it's gone from **Suggestions**.

#### 3.7 Decisions
- Tips are in their own table rather than columns on the recommendation, so an existing database needs no altered table. (setting: none, an engineering choice)
- The tip length and tips per card. (setting: Recommendations card, defaults 280 characters and 3)
- Tips are hidden while the count is under the floor. (setting: Count shown from, default 3)
- Suggesting a business follows the recommending switch and its age and daily limits. (setting: Members can recommend listings, default off)
- A suggestion for a health service is deleted, not declined, so no record ties the member to it. (setting: none, an engineering choice)
- Decided suggestions go when old reports do. (setting: the feedback keeping period, default 365 days)

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*Recommendation*:*BusinessSuggestion*:FeedbackNotifications*` passes. The tests cover:
  - a tip that isn't approved is in no public answer, and an edited one goes back to pending;
  - tips stay hidden under the floor;
  - a health suggestion leaves no row, and a health listing can't be linked;
  - accepting adds the recommendation only when the member still passes every rule.
- C3 *(judge, hard)* Nothing a member wrote is public before a curator approves it, and no public page, queue tab, answer or email says who wrote a tip or sent a suggestion.
- C4 *(judge, hard)* After Phase 3, no row of any CM2 table ties a person to a health service, or to a recovery, community-support or 18+ group, once a curator has said what the listing is. Name each path that could and what stops it.
- C5 *(command)* `communityfinder_tests --gtest_filter=RouteCensus*:*PublicRoutes*` passes. The new routes are in the matrix, and no new one is public.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

## Your steps

Nothing here blocks the build. Do these before you turn on **Members can recommend listings** on the live site.

- **Read the pin-downs and sketches as built, and try the feature** with the setting on in a test site (the old §0.1 design review).
- **Counsel, with RT2's review** (OQ11; the old §0.2). Three questions:
  - are the words in pin-down 8 right, for businesses and for groups?
  - do tips need terms the member agrees to?
  - do "no self-recommendation" and the limits meet the FTC's endorsement expectations?
- **Check the health boxes.** Look down `/admin/edit/services` and `/admin/edit/organizations`: every health service has **Health care** ticked, and every group's **Kind** and **18+** are right. The feature trusts them.
- **Turn it on:** Site settings, **Recommendations**, **Members can recommend listings**.
- Already done: the anti-gaming basics (the old §0.3), confirmed by your answers on 12/4.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

*Mason answered all eleven on 12/4, then OQ12 (raised by OQ1 and OQ2 together) the same day. All twelve are decided.*

*Section numbers below are the old layout's: §0.1 and §0.2 are now Your steps, §1 to §6 are the phases. Where an answer says Manage Data, curators now use `/admin/edit` (AD1).*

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

- **12/22/2026 (v0.4)** — **Recut into three phases for the agentic pipeline.** No decision changed.
	- The gates in §0 no longer block the build. Phases 2 and 3 ship behind **Members can recommend listings**, off by default, and the gates are Your steps before turning it on.
	- **Health is now enforced in the database.** A curator's save goes through honuware's generic update, which the app can't hook, so a listing marked as health later would have kept its rows. Triggers refuse a new row and delete old ones.
	- Tips have their own table. The unique indexes are plain constraints, because honuware's account merge refuses partial ones. Reviewer columns are plain ids, so deleting a curator's account deletes nothing they decided.
	- The recommendation, tip and suggestion tables are in no admin list. v0.3 let admins read them in Manage Data.
	- Corrected for AD1: curators edit trades at `/admin/edit/service-trades`, not in Manage Data.
	- `POST` and `DELETE` replace the toggle route. A suggestion for a health service is deleted rather than declined.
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
