---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen · Levi Kuhn
Last Updated: 12/22/2026
Version: 0.2.0
tags:
---

# Bucket GD4 — Seed registries load

**Track:** GD — Guide & content · **Size:** 8 pipeline phases.

**Needs:** EV1, GD2, GD3 and AD1 (all built) · PL5's slot (its first phase) for every walkthrough.

**Feeds:**
- milestones **M1** ("GD4a seeded": Phase 2) and **M2** ("GD4b seeded": Phase 2 and Phase 3);
- the content buckets (GD5–GD10), whose pages load through Phase 1 and link to these rows by slug;
- EV5 and EV6, which work from the `event_sources` registry.

# Context

Implements [[Initial Project Implementation Outline]] bucket GD4: "The Appendix inventories entered as real data via admin CRUD: ~40 event sources (Wave 1 slice), then venues + orgs + health registries (Wave 2 slice). Content-ops, not code; every entry gets a fresh verification pass on entry." It also carries the outline's **do-first item** (GD2 OQ9 (f), 10/29): switch the admin editor's fixed-value fields to dropdowns before entry starts.

**The raw material** is [[Brainstorming on the website]]'s Appendix A–H (a research snapshot from **7/31/2026**). It is nearly five months old, and the appendix itself flags fast-moving entries:
- Queer/Bar sold 6/2026 and is remodeling;
- Neighbours' building is for sale;
- Club Z's building is for sale;
- Gay City's rename is "in flux";
- the Center was closed for parts of July.

So **nothing is entered from the appendix as-is**. Every row is checked against a primary source on the day it's written, and that check is what sets its "Verified" stamp.

**Definitions this bucket uses, not re-litigates:**
- [[Bucket GD1 — Taxonomy & editorial foundations]] §4 (listing types and fields), §5 (status, `last_verified_at`, tiers), §6 (voice, for the one-line descriptions) and §8 (listing policy: inclusion criteria);
- [[Bucket GD2 — Directory data layer, server]]'s tables;
- [[Bucket EV1 — Events domain, server]]'s `venues`, `event_sources` and `series`.

# Status

- **Built:** the tables, the public pages, and AD1's editors at `/admin/edit/…`, which already show a dropdown for every fixed list a curator edits. No registry row has been entered.
- **Left:** Phase 1, the tools (dropdowns, the loader and the page checker), then two data phases, about 280 rows.
- **Order:** Phase 1 first. Phases 2 and 3 can then run side by side.
- **Waits on Mason:** nothing before the build. Afterwards: load your own database, look at the "Needs a person" list, publish drafts (Your steps).

# Scope

**In:** the last dropdowns; the registry and content loader and its checker; the registries as data files: event sources, recurring series, venues with profiles, organizations, places, services, and "where this scene talks" links.

**Out (explicit non-goals):**
- editorial pages (GD5–GD10; profile `crowd_vibe` here is one to three factual sentences, and GD5 writes the real crowd profiles);
- event entry beyond what a source brings in (events arrive by EV3, EV5 and EV6, or the EV2 editor);
- photos (CM3's consent policy first; none is ever taken from the web);
- changing or deleting a loaded row from a file: after the first load, the editors at `/admin/edit/…` are where rows change;
- individual people as listings (GD1 §6.9).

# Design pin-downs

**What a row is**
- **Every venue gets a `venues` row; only guide-worthy venues get a profile.**
	- **Profile:** every queer venue, adult venue and graveyard entry, plus each mainstream venue that hosts a standing queer night. That's the "venues in this scene" list on scene pages.
	- **Venue row only:** a brewery that hosts one queer trivia a year; the climbing gyms.
- **Slugs are forever** (GD1 §4): kebab-case from the current name. The slugs in the phases below are settled; the content buckets link to them.
- **Descriptions are one to three factual sentences** in the GD1 §6 voice, with every volatile claim dated ("Sold to the Cuff's owners, June 2026").
- **Status:**
	- an appendix item marked UNVERIFIED that can't be confirmed is entered as `unverified` with a note, or left out if it might not exist;
	- something that turns out closed is entered as `closed` with a `closure_note` (the graveyard is a feature);
	- "indefinite pause" (Three Dollar Bill Cinema's 2026 festivals) is `seasonal` with the dated pause in the description.
- **Scene tags:** accurate, not aspirational (GD1 §2): a mixed bar is not `bear` because bears go there. `sapphic`/`trans`/`qtpoc` label shared anchors accurately and never promise curation.
- **The 18+ flag:** set on adult venues' profiles (Steamworks, Club Z), sex-positive orgs (Pan Eros, per GD2 OQ11 (b)) and the Denny Blaine and Howell places.
- **Health flag:** true for every service kind except `everyday-service`, and false there.

**The research rule (Phase 2 and Phase 3, and every content bucket)**
1. The build session reads the web. A row is `verified_on` a date only if a **primary source** was read that day and is listed in `sources`: the place's own site or social account, its provider, or its own calendar. An own-site page counts as proof that it's operating when it shows activity from the last 60 days or current hours. For a closure: a news report (CHS, SGN, The Stranger) or the business's own announcement.
2. Every fact entered (address, URL, meeting cadence, kind) is checked against that source, not the appendix.
3. What can't be confirmed is left out (`left_out`, with the reason), or entered as `unverified` when it clearly exists but its details can't be confirmed. Both go in the item's hand-over under **Needs a person**.
4. Never invent a quote, a price, an hour or a first-person experience. No photo comes from the web. A site that refuses automated reads is not worked around: use another primary source or say so.
5. When the appendix or this doc is wrong, the file has the right fact and the row's `note` says what changed. The brainstorm stays as the historical snapshot; nobody edits it.
6. The repo is public, so a file holds only what could be published. No email addresses.

**Files**
- They live in `server/communityfinder_server/data/`. The build container sees only `server/`, and slot programs see only the build volume, so the CMake build copies the folder beside the programs.
- Each data phase writes its own file, so phases can run side by side.
- A listed row that isn't entered is recorded in `left_out`. So "nothing was lost" is a test, not a promise.

**How a slot walkthrough loads it** (used by GD4–GD10). On a blank seeded database, never one with the sample data:
1. `slot-server.mts helper <slot folder> --command=check_registry`, which reads only the files;
2. `slot-server.mts helper <slot folder> --command=load_registry`, which loads the copy the build made;
3. sign in as the first seeded administrator and open the pages. Guide pages are drafts: an administrator sees them with "Curator preview: this page isn't published."; everyone else gets "Page not found". To publish one, use its editor, or `--command=publish-page --slug=…`.

> **Corrections from the 11/1 feed research** (EV6 §Findings has the evidence). Apply them in Phase 2:
> - **Never link `neighboursnightclub.com`.** It now redirects to a gambling site. Neighbours is Instagram/Facebook-only until a new site appears, and whether it's open needs checking.
> - **CC Attle's is now "CC's Seattle"** at `ccsseattle.com`. Club Z's site is **`thezclub.com`**, not clubzseattle.com (parked).
> - **Dead sites:** `dieselseattle.com` (host error) and `changesinwallingford.com` (no DNS). Pony's certificate expired again on 11/1.
> - **Gone:** The Gay Agenda (shut down), Different Spokes (no Seattle club found) and Team Seattle (dormant since about 2018). Enter them as closed if at all.
> - Of the test Meetup groups, Another Gay Social Club and Seattle Gaymers return "Group not found", and Seattle Queer & Ally Hiking has had no events since 1/31/2026.
> - Kremwerk's feed runs about 9 weeks ahead, not the appendix's 4 months.
> - EverOut's robots.txt no longer blocks crawlers. Its terms still need checking, so it stays human-read until RT5 asks.
> - **Great American Casino Tukwila closed on 11/1/2026, and its domain now redirects to an online-casino affiliate site.** Drop the Royal Flush drag show unless it has moved, and never link the domain.
> - **`comettavern.com` is parked for sale**, and "Caliente Thursdays" wasn't found anywhere. Confirm it with the Comet (Instagram) before entering the series.
> - **The climb-night rotation:**
> 	- Half Moon's queer climb club is every Tuesday, with Queer Mountaineers on the 4th Tuesday, not Monday;
> 	- Edgeworks' Queer Climb Night (2nd Wednesday) was missing from the appendix;
> 	- Vertical World North's site lists no queer night, and Uplift's page shows only a stale date, so confirm both with Queer Mountaineers, which runs every gym's night;
> 	- Climb NORA is in Federal Way.
> - Southgate's and the Seattle Eagle's sites work over plain HTTP only (enter `http://`).

# Already built

- [x] Dropdowns for every fixed list a curator edits, at `/admin/edit/…` (AD1).

# Implementation plan

### Phase 1 — The content tools: dropdowns, the loader and the page checker

**Touches:** repos: communityfinder · hot files: create_app_tables.cpp, app migrations (adds), main.cpp (adds) · migration: app · depends on: PL5 1

Everything the guide's content needs before any is written: fixed lists as dropdowns, one command that loads listings and draft pages from files in the repo, and a checker that holds every page to its rules and evidence.

Build the slices in this order, and commit each once its own tests pass:
1. Dropdowns for the fixed lists
2. The registry and content loader
3. The page checker

#### Slice 1 — Dropdowns for the fixed lists
A developer editing a row in Manage Data picks a status, kind or cadence from a dropdown instead of typing it. The curator editors at `/admin/edit/…` already do this (AD1, `curation-kinds.ts`), so they don't change. The dropdowns are built from the database's own checks, so they can't offer a value it refuses, and a table added later gets its dropdowns without anyone listing them. There is no setting.

#### 1.1 The fixed lists, read from the schema
- [x] New `db_schema/fixed_lists.h/.cpp`: `DbSchema::FixedLists(const DatabaseInfo&, const std::vector<std::string_view>& tables)` returns one `FixedList { table, column, values, nullable }` per check constraint whose whole expression is `column IN ('a', 'b', …)`, with the values in the order written. *As built:* as planned.
- [x] A constraint of any other shape is ignored: `guide_links_exactly_one_parent`, `guide_pages_adult_section_check`, the video-URL checks, and `listing_reports`' `effective_date_us IS NULL OR kind IN (…)`. *As built:* as planned. Any check that is more than one list is ignored.
- [x] Tests (`fixed_lists_test.cpp`, suite `FixedListsTest`): `organizations` gives `org_kind`, `status` and `volatility_tier` with exactly the constants' values in order; each ignored shape gives nothing; `event_submissions.reject_reason` is marked nullable. *As built:* as planned, with cases for quoting and spacing too.

#### 1.2 Seed and migration
- [x] `EnsureAdminEnums(Transaction&, DatabaseHelper, DbSchema::DatabaseInfo)` in `create_app_tables.h/.cpp`: for each fixed list on a table in `AppTableCreationOrder()` whose column is not nullable, one `admin_enums` row named `{table}.{column}`, its `admin_enum_values` (value 0, 1, 2… in order), and one `admin_column_enums` row linking it to the column's `admin_column_data_info` row. It uses honuware's `TableHelpers::AdminEnums`, `AdminEnumValues` and `AdminColumnEnums`, as Knotty Yoga's `PopulateAdminEnums` does. *As built:* as planned, over every not-null fixed list; at least 30.
- [x] A nullable column (`event_submissions.reject_reason` today) keeps its text box: `hw-simple-enum` has no blank choice, so a dropdown couldn't clear it. *As built:* as planned.
- [x] It is safe to run twice: an enum that exists is left as it is, and values its check has gained are added. *As built:* as planned.
- [x] `PopulateAppTables` calls it after `PopulateAdminMetadata`. *As built:* as planned.
- [x] An app migration, `<next>_admin_enums`, calls the same function, so an existing database gets the dropdowns with `--migrate`. It does nothing on a database the seed already gave them. *As built:* `0003_admin_enums`. Where a behind database lacks a column's info row, the migration skips that list so it can finish; the seed still refuses.
- [x] A fixed-list column with no `admin_column_data_info` row fails the seed, naming the column. *As built:* as planned (`AFixedListWithoutItsColumnInfoFailsTheSeedByName`). No column hint types a list out; the reject reason's, the one text box, is read from its check.

#### 1.3 Tests
- [x] `create_app_tables_test.cpp`, `CreateAppTablesTest.EveryFixedListHasItsDropdown`: for every not-null fixed list in `MakeDatabaseInfo`, the enum exists, is linked to that column, and lists exactly the check's values in order. It is generic, like `CheckboxesStartAsTheirColumnDefaults`, so a future column is covered. It asserts at least 30 lists were seen. *As built:* as planned.
- [x] `app_migrations_test.cpp`, `AppMigrationsTest.AdminEnumsMigration…`: adds them to a database without them; a second run changes nothing; a value added to a check is added to an existing enum. *As built:* as planned.
- [x] `crud_test.cpp`: `get_db_schema` for a developer returns `enum_values` for `organizations.org_kind`, holding the eight kinds. A curator is still refused the schema (403). *As built:* as planned (`TheDbSchemaOffersAFixedListsValues`).

#### Slice 2 — The registry and content loader
One command fills a database from files in the repo: listings, event sources, series and links as JSON, and guide pages as Markdown drafts. Another checks the files without a database. A row that's already there is never overwritten. Everything GD4 to GD10 write goes through this, so the file format below is a contract: later phases may add keys, never change one. There is no setting; nothing runs unless someone runs the command.

#### 1.4 Where the files are
- [x] `server/communityfinder_server/data/registry/*.json` and `server/communityfinder_server/data/content/{section}/{slug}.md`. Every `.json` in `registry` is read, in name order; a reference may point to a row in another file. The checker and the loader ignore every other folder in `data`, `content_rules` and `content_evidence` included: slice 3 adds those two and extends the checker to read them. Nothing in them ever reaches a database. *As built:* as planned.
- [x] A CMake target, `communityfinder_data`, replaces the `data` folder beside each of `communityfinder_database_helper`, `communityfinder_test_helper` and `communityfinder_tests` on every build, so an edited or deleted file never leaves a stale copy. The three programs depend on it. It is not a post-build step, which would run only when a program relinks. *As built:* as planned.
- [x] A made-up fixture, `server/communityfinder_server/test/registry_fixture/good` and `…/bad`, each with its own `registry` and `content` folders, copied the same way beside the test helper and the tests as `registry_fixture`. Every name in it starts "Example". It never ships in a release. *As built:* as planned; the fixture never goes beside the database helper, the one program that ships.
- [x] `.gitattributes` pins the data folder's `.json` and `.md` files to LF, and the reader accepts CRLF and a UTF-8 byte order mark. A body is stored with LF. *As built:* as planned.
- [x] `data/registry/blocked-domains.json` starts with the four known bad domains: `neighboursnightclub.com`, `clubzseattle.com`, `comettavern.com` and `thegayagenda.fyi`, each with its reason. *As built:* as planned, held by `TheKnownBadDomainsAreBlocked`.

#### 1.5 The JSON shape
- [x] Each file is one object holding any of these keys, each an array: `venues`, `organizations`, `places`, `services`, `event_sources`, `series`, `scene_links`, `left_out`, `blocked_domains`. An unknown key, at any level, is an error that names it. *As built:* as planned. A key given twice in one object is an error too.
- [x] **Every listing row** (the first six) has: *As built:* as planned.

	| Key | Rule |
	|---|---|
	| `slug` | required, kebab-case (`a-z`, `0-9`, single hyphens), unique in its array across all files |
	| `verified_on` | `YYYY-MM-DD`, not in the future; required unless `status` is `unverified` |
	| `sources` | array of `http(s)` addresses; at least one whenever `verified_on` is set |
	| `note` | required: what the source showed that day, or what couldn't be confirmed. Never loaded |

- [x] **The other keys by array.** Each is the column of the same name unless said otherwise, and may be left out when marked optional, so the column's default (or the table helper's) applies: *As built:* as planned, all from one table of keys, `ArrayRules()`.

	| Array | Required | Optional |
	|---|---|---|
	| `venues` | `name`, `city` | `description`, `address`, `state` (default `WA`), `zip`, `url`, `latitude`, `longitude`, `neighborhood`, `status`, `volatility_tier`, `profile` |
	| `venues[].profile` | none | `crowd_vibe`, `price_band` (`$`, `$$`, `$$$`), `adult`, `closure_note`, `volatility_tier`, `scene_tags`, `links`, `verified_on` (default: the venue's) |
	| `organizations` | `name`, `org_kind` | `description`, `url`, `meeting_cadence_text`, `neighborhood`, `adult`, `status`, `closure_note`, `volatility_tier`, `scene_tags`, `links` |
	| `places` | `name`, `place_kind` | `description`, `address_text`, `neighborhood`, `adult`, `status`, `volatility_tier`, `scene_tags`, `links` |
	| `services` | `name`, `service_kind` | `description`, `url`, `phone`, `address_text`, `neighborhood`, `is_health`, `status`, `volatility_tier` |
	| `event_sources` | `name`, `kind` | `url`, `venue`, `enabled`, `scan_hints`, `volatility_tier`, `notes`, and the feed keys below |
	| `series` | `title` | `description`, `cadence_text`, `url`, `video_url`, `venue`, `status`, `volatility_tier`, `categories`, `scene_tags` |
	| `scene_links` | `scene`, `label`, `platform`, `url`, `verified_on` | `note` |
	| `left_out` | `kind` (one of the six listing arrays), `slug`, `name`, `reason`, `checked_on` | none |
	| `blocked_domains` | `domain`, `reason` | none |

- [x] `neighborhood`, `scene`, `scene_tags` and `categories` hold vocabulary slugs. `venue` holds a venue's slug. A `links` item is `label`, `platform`, `url`. `service_listings` is filled from `services`. *As built:* as planned.
- [x] **A venue's slug is its profile's slug.** `venues` and `event_sources` have no slug column, so a venue with no `profile`, and every event source, uses its slug only inside the files. *As built:* as planned.
- [x] **Feed keys** on an event source: `feed_format`, `include_text`, `exclude_text`, `default_category_slugs`, `default_scene_tag_slugs`, `feed_permission_note`, all strings. EV6's first phase adds the columns. The loader writes a feed key only when `event_sources` has that column, and otherwise reports "feed settings left out (this database has no feed columns)". So GD4's data can be written before or after EV6. `auto_approve` is not a file key: trusting a source is a person's choice in the editor. *As built:* as planned: loaded when the columns are there, else reported as left out.
- [x] An example, kept in the fixture and in `data/README.md`: *As built:* as planned; a test checks that the README's examples pass.

	```json
	{
	  "venues": [
	    {
	      "slug": "example-tavern", "name": "Example Tavern",
	      "address": "100 Example St", "city": "Seattle", "zip": "98122",
	      "url": "https://example.org/tavern", "neighborhood": "capitol-hill",
	      "verified_on": "2026-12-22", "sources": ["https://example.org/tavern"],
	      "note": "Home page lists hours and a 12/19 event.",
	      "profile": {
	        "crowd_vibe": "A bear bar with a patio.", "price_band": "$$",
	        "scene_tags": ["bear"],
	        "links": [{ "label": "Example Tavern on Instagram", "platform": "instagram", "url": "https://instagram.com/example" }]
	      }
	    }
	  ],
	  "left_out": [
	    { "kind": "venues", "slug": "example-gone", "name": "Example Gone", "reason": "No source found", "checked_on": "2026-12-22" }
	  ]
	}
	```

#### 1.6 The Markdown shape
- [x] A page is front matter between two `---` lines, then the body. Keys: `title`, `slug`, `section`, `adult`, `volatility_tier`, `scene_tags`, `verified_on`, `sources`, `note`. Required: `title`, `slug`, `section`, `verified_on`, `sources` (at least one). `adult` defaults to false and `scene_tags` to none. With no `volatility_tier`, `GuidePages::AddPage` picks it: adult monthly, health semiannual, the rest annual. An unknown key is an error. *As built:* as planned.
- [x] The front matter is a small subset of YAML, parsed by `front_matter.h/.cpp` with no new library: `key: value`, a value plain or in double quotes, `true`/`false`, a list as `[a, b]` or as following `  - item` lines, and whole-line `#` comments. Anything else (nesting, anchors, block text) is an error with its line number. *As built:* as planned.
- [x] The file is `content/{section}/{slug}.md`, and both must match the front matter. *As built:* as planned.
- [x] `sources` and `note` are not stored in the database. The load report prints each draft's file path, which is where a curator finds its sources. *As built:* as planned.
- [x] An example: *As built:* as planned.

	```markdown
	---
	title: "Beating the Seattle Freeze"
	slug: beat-the-freeze
	section: freeze
	adult: false
	volatility_tier: annual
	scene_tags: []
	verified_on: 2026-12-22
	sources:
	  - https://example.org/study
	---

	Pick one thing and show up three times.
	```

#### 1.7 The checker
- [x] New `business_logic/registry/`: `registry_files.h/.cpp` (reads a folder into plain structs), `registry_checker.h/.cpp` (`CheckRegistry(files, vocabulary, databaseInfo, today) → std::vector<RegistryProblem>`), `front_matter.h/.cpp`, `registry_loader.h/.cpp`. None needs a database but the loader. *As built:* as planned, with `content_text` (links and lines) and `registry_command` (what both programs print) beside them.
- [x] It is built to be extended: slice 3 adds page rules beside it, in the same list of problems, and its four lists after them. It reports **every** problem, not the first, one per line: `registry/venues.json venues[3] example-tavern: neighborhood "cap-hill" isn't a neighborhood slug`. A page's line is `content/freeze/x.md:7: …`. *As built:* as planned.
- [x] It checks the shape in 1.5 and 1.6, and: *As built:* as planned. It also refuses two rows the loader couldn't tell apart, and the exact texts `NULL` and `now_us()`, which the table helpers read as SQL.
  - every fixed-list value against `DbSchema::FixedLists` (slice 1), so it can't disagree with the database;
  - vocabulary slugs against the seeded lists, which move from `create_app_tables.cpp`'s private arrays to a function both use, `SeededVocabulary()`;
  - every `venue` reference;
  - a video address against the shapes `db_schema/video_links.h` allows;
  - a `closed` venue with a profile, or a `closed` organization, has a `closure_note`;
  - `is_health` is false for `everyday-service` and true for every other kind;
  - a page in `adult` has `adult: true`;
  - a listing's `description` is at most 600 characters;
  - no address anywhere, bodies included, is on a blocked domain;
  - no email address anywhere;
  - a slug is not both entered and in `left_out` for the same kind.
- [x] **Internal links** in every page body, `description` and `crowd_vibe`: `/guide/venues/…` (a venue with a profile), `/guide/orgs/…`, `/guide/places/…`, `/guide/pages/…`, `/events/series/…` must name a row or page in the files; `/guide/scenes/…` and `/guide/neighborhoods/…` a vocabulary slug; `/guide/sections/…` a section. Allowed as they are, with or without a query: `/`, `/events`, `/events/calendar`, `/events/series`, `/events/submit`, `/guide`, `/guide/venues`, `/guide/orgs`, `/guide/services`, `/guide/neighborhoods`, `/guide/graveyard`, `/guide/onramp`, `/tips`. Any other address starting `/` is an error. A page whose target isn't written yet leaves the link out, and the later page's phase adds it. *As built:* as planned. A page whose target isn't written yet can list it under `wants_links` (1.11). A `description`, `crowd_vibe` or `closure_note` with a Markdown link is refused, since the site shows those as plain text (found by the walkthrough).

#### 1.8 The loader
- [x] `LoadRegistry(Transaction&, DatabaseHelper, files) → RegistryLoadReport`. The caller runs the checker first; a file problem never opens a transaction. The vocabulary is then checked again against the database's own lists, enabled or not. *As built:* as planned.
- [x] Everything is one transaction, in this order: venues and profiles, organizations, places, services, event sources, series, scene links, pages. Any failure rolls all of it back, and the message names the file, row and slug. *As built:* inside a savepoint of the caller's transaction, so a failure undoes the load and nothing else.
- [x] **Insert-only.** A row that's there already is left exactly as it is, with its tags and links. How a row is matched: *As built:* as planned.

	| Row | Already there when |
	|---|---|
	| venue with a profile | a `venue_profiles.slug` matches. Otherwise, a venue with the same name and city (ignoring case) keeps its row, and gains the profile if it has none |
	| venue without a profile | a venue has the same name and city, ignoring case |
	| organization, place, service, series, page | its slug matches |
	| event source | a source has the same name, ignoring case, enabled or not |
	| scene link | the scene has a link with the same address |

- [x] New table-helper reads for that, each tested: `Venues::GetVenueByNameAndCity`, `EventSources::GetSourceByName`. They return the lowest id when two match. *As built:* as planned; upper and lower case count as the same.
- [x] `verified_on` sets `last_verified_at_us` to noon Seattle time that day, so the page shows the right month. Without it the stamp is null ("Not yet verified"). An event source has no stamp, so its date stays in the file. *As built:* as planned.
- [x] A page loads with `draft = true` and `publish_at_us` null. Publishing takes both: a curator unchecks **Draft** and sets **Goes public** in `/admin/edit/guide-pages`. The front matter has no key that can publish. *As built:* as planned. A front matter key that tried to publish is an unknown key.
- [x] Listings have no draft state, so a loaded venue, organization, place, service, series or link is public at once. *As built:* as planned.
- [x] **It refuses a database that holds the sample data:** `HasSampleData(transaction)`, in `populate_sample_data.h/.cpp`, is true when an event source is named "Sample data" (enabled or not) or a venue profile has one of the sample's slugs. The sample shares slugs with real pages (`denny-blaine-park`, `beat-the-freeze`), so a mixed load would keep the made-up ones. *As built:* as planned.
- [x] Tags and links reuse the existing assignment and `GuideLinks` helpers; link order is the file's, in steps of 10. *As built:* as planned.

#### 1.9 The commands
- [x] `communityfinder_database_helper --check_registry=<folder>` and `--load_registry=<folder>`. An empty value (`--load_registry=`) means the `data` folder in the program's own folder. A folder that isn't there: `No registry folder at {path}.`, exit 1. *As built:* as planned. A relative folder that isn't in the current folder is also looked for beside the program.
- [x] `--check_registry` runs alone and never connects to a database. `--load_registry` may follow `--recreate_database`, `--install_schema` or `--migrate` in one run, and can't be combined with `--populate_sample_data`. It needs no `HONUWARE_ALLOW_DESTRUCTIVE`: it only adds. The usage text lists both. *As built:* as planned.
- [x] Test helper commands `check_registry` and `load_registry`, with an optional `--folder=`, sharing the same code and printing the same text. This is how a slot loads it. *As built:* as planned; short names `check-reg` and `load-reg`.
- [x] The test helper's one-shot mode gains the flags `--folder` and `--slug`. `publish-page` needs `--slug` and today can only be run from its interactive prompt. *As built:* as planned.
- [x] **Exit codes:** 0 when the files are good, or the load finished (even if every row was already there); 1 for any problem, refusal or failure. *As built:* as planned.
- [x] **What it prints.** A good check: `Registry files are good: 58 venues, 80 organizations, …, 12 pages. Left out: 9.` A bad one: `Registry files have 3 problems:` and the lines. A load: *As built:* as planned.

	```
	Registry loaded: 61 added, 2 already there.
	  Venues: 56 added, 2 already there
	    the-cuff-complex is different from its file: description, url
	  Organizations: 5 added, 0 already there
	Guide pages: 3 added as drafts, 1 already there.
	  Read and publish: beat-the-freeze (content/freeze/beat-the-freeze.md) …
	Left out on purpose: 9.
	```

	A row that was there and matches its file is only counted. One that differs is named with the columns that differ, so a person can carry a correction over by hand.
- [x] A refusal: `This database holds the sample data, so nothing was loaded. Load the registry into a database without it.` A failure: `Registry not loaded, nothing was changed.` and the problem. *As built:* as planned.
- [x] `data/README.md` documents the format, the research rule and the commands. `CLAUDE.md` gets a short "Registry and content files" section pointing to it. *As built:* as planned, and tests hold the README to every key and every vocabulary slug.

#### 1.10 Tests
- [x] `front_matter_test.cpp` (`FrontMatterTest`): every allowed form, CRLF, a byte order mark, and an error with its line for each forbidden form. *As built:* as planned.
- [x] `registry_checker_test.cpp` (`RegistryCheckerTest`): one test per rule in 1.7, and the bad fixture reports each of its problems in one run. *As built:* as planned.
- [x] `registry_loader_test.cpp` (`RegistryLoaderTest`): the good fixture fills every table, with tags, categories and links; a second load adds nothing and changes nothing; a row edited after the load keeps the edit and is reported as different; a venue a curator already made gains its profile and keeps its own facts; a bad last row leaves the tables empty; `verified_on` gives noon in Seattle on both sides of a clock change, and its absence gives null; a page is a draft with no publish time, and the public page read doesn't return it; sample data is refused, also with its source disabled; a `content_rules` or `content_evidence` folder beside the others is ignored; feed keys without the columns are reported, not failed. *As built:* as planned.
- [x] `registry_data_test.cpp` (`RegistryDataTest.TheRepoFilesAreGood`): the checker passes on the real `data` folder, found through a compile definition naming the copy beside the tests. So a bad row fails the gate. A helper there, `ExpectEnteredOrLeftOut(kind, slugs)`, is what each data phase's own test calls. *As built:* as planned; the helper is in `registry_data_test_support.h`.
- [x] Test helper tests: both commands are registered, `load_registry --folder` fills the test database, and a bad folder returns 1. *As built:* as planned (`RegistryCommandsTest`).

#### Slice 3 — The page checker
`check_registry` (from slice 2) already refuses a page with bad front matter, a missing source or a dead link. This slice makes it also check what a page must contain and that its facts are backed by an excerpt, so a content phase can be tested by a program. **It runs before GD5 Phase 1**, and before any phase of GD6, GD7, GD9 or GD10. Pages with no rules row still load and pass; the checker lists them.

#### 1.11 The two files
- [x] `content_rules/<item>.json`, one file per phase so two items never edit the same one. `pages` rows: `slug`, `section`, `adult`, `volatility_tier`, `scene_tags`, `words` (`min`, `max`), `headings`, `must_say`, `must_not_say`, `must_link`, `must_not_link`, `wants_links`, `allow_words`, `not_a_bar` (used by GD5 Phase 1), `refresh_first` (what to re-check first). `profiles` rows: `slug`, `words`, `short_because`, `must_say`, `must_not_say`. Only `slug` and `words` are required. *As built:* as planned. A `not_a_bar` entry is `{ "slug", "reason" }`. With `short_because`, only the largest word count holds. One row for each page or profile.
- [x] `content_evidence/<slug>.json`, and `venue-<slug>.json` for a profile: `claims` (`text`, `source`, `read_on`, `excerpt`) and `needs_a_person` (`what`, `who`, `how`). *As built:* as planned. `claims` must have at least one entry. A file that no rules row is for is an error.
- [x] An unknown field, a wrong type or invalid JSON is an error naming the file and the field. *As built:* as planned, and so is a blank value.
- [x] `load_registry` ignores both folders: nothing in them reaches a database. *As built:* as planned (`TheCheckersOwnFoldersNeverReachTheDatabase`).

#### 1.12 The rules (`content_rules.{h,cpp}`, beside slice 2's checker)
Each failure names the page, the rule and the line. All failures are reported, not only the first.
- [x] A rules row whose page or profile doesn't exist fails. *As built:* as planned.
- [x] Section, `adult`, tier and scene tags equal the row's. *As built:* each is compared only when the row gives it.
- [x] Word count is within range. Headings, link addresses and front matter aren't counted. *As built:* as planned. A profile's words are `crowd_vibe` and `closure_note` together.
- [x] Every heading in `headings` is there, in that order. Every `must_say` is in the body; no `must_not_say` is (both ignore case and match whole words). *As built:* as planned.
- [x] Every `must_link` is linked; no `must_not_link` is. *As built:* as planned. An address with no path means any page of that site; `must_not_link` also covers everything under the address, and one that names a page that isn't there is an error.
- [x] No image, no raw HTML, and every outside link starts with `https://` or `http://`. *As built:* as planned. Links must be written inline, since a separate address line would hide which paragraph links where.
- [x] These words fail unless `allow_words` lists them: newest, recently, currently, best, notorious, vibrant, "hidden gem", "must-visit", iconic. *As built:* as planned; the title counts, and so do profiles.
- [x] A paragraph, list item or table row with a dollar amount, a percentage or a clock time has a date (`Month YYYY`, `M/YYYY` or `M/D/YYYY`) in it, in the line that introduces its list, or in its table's heading. *As built:* as planned. The line can be a paragraph or a heading right above the list, or the item it's nested in.
- [x] An 18+ page or listing is never linked from a page that isn't 18+. `/guide/sections/adult` may be, only as a paragraph with no other link. *As built:* as planned; the site's own address written in full is caught too.

#### 1.13 The evidence
- [x] A page or profile with a rules row and no evidence file fails. *As built:* as planned.
- [x] Every claim's `text` is in the body word for word (for a profile, in `crowd_vibe` or `closure_note`), its `source` is in the front matter's or row's `sources`, and its `excerpt` is 1 to 40 words. *As built:* as planned; the words must be within one paragraph, list item or table row.
- [x] Every paragraph, list item or table row with a dollar amount, a percentage, a clock time, a phone number or a year holds at least one claim. *As built:* as planned. An "as of" date holds a year, so that paragraph needs a claim too. Help lines (988), seven-digit numbers and times in words (noon) count.
- [x] `verified_on` is the latest `read_on`, and no `read_on` is more than 14 days before it. *As built:* as planned. An unverified venue with no `verified_on` has no date to compare.
- [x] `needs_a_person` entries have all three fields filled. *As built:* as planned.

#### 1.14 The command's report
- [x] After its errors, `check_registry` prints four lists: **Needs a person** (page, what, who, how), **Re-check first** (page and its `refresh_first`), **Links waiting for a page that now exists** (from `wants_links`), and **Pages with no rules**. None of the four changes its exit code; an error does. *As built:* as planned; an empty list prints "none".

#### 1.15 Tests
- [x] `content_rules_test.cpp` (`ContentRulesTest`): a passing page, and one failing case for each rule in 1.11 to 1.13, on small pages written in the test. *As built:* as planned, 27 tests, with `content_blocks_test.cpp` for the Markdown and fact reading under them.
- [x] `content_pages_test.cpp` (`ContentPagesTest.EveryShippedPagePassesItsRules`): runs the checker over the real `data/` folder and prints every failure. With no rules files yet it passes and says it checked 0 pages. *As built:* as planned.
- [x] `ContentPagesTest.EveryRulesRowHasAPage` and `ContentPagesTest.NoContentLoadsFromTheRulesFolders`. *As built:* as planned.

#### 1.16 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

No page to look at in slice 3.

**Slice 1: Dropdowns for the fixed lists.** In Mason's window, signed in as the first seeded administrator, on a blank seeded database.

**Part A: Manage Data offers the lists**
- A1. Open `/admin/tables/organizations/new`.
  - Expect: **Kind**, **Status** and the re-check cadence are dropdowns, not text boxes.
- A2. Open the **Kind** dropdown.
  - Expect: It lists eight kinds, from `sports-league` to `social-meetup`.
- A3. Pick `club-hobby`, type a name and a slug, pick `open` and `annual`, click **Create**, then open `/admin/tables/organizations/view/25/0`.
  - Expect: The new organization is in the table with the kind `club-hobby`.
- A4. Open `/admin/tables/guide_links/new`.
  - Expect: The platform is a dropdown that includes `facebook-group`.
**Part B: the curator editor is unchanged**
- B1. Open `/admin/edit/organizations` and open the new row.
  - Expect: **Kind** shows "Club or hobby".
**Part C: at phone size (390×844)**
- C1. Open `/admin/tables/organizations/new` and open the **Status** dropdown.
  - Expect: The five statuses fit on the screen and can be tapped.

**Slice 2: The registry and content loader.** In Mason's window on a blank seeded database, with a second, signed-out window. The rows are the made-up fixture.

**Part D: check and load**
- D1. Run the test helper: `--command=check_registry --folder=registry_fixture/bad`.
  - Expect: It lists every problem with its file and row, and exits 1.
- D2. Run `--command=load_registry --folder=registry_fixture/good`.
  - Expect: The report says how many rows were added and names the draft pages.
- D3. In the signed-out window, open `/guide/venues`.
  - Expect: "Example Tavern" is listed.
- D4. Open "Example Tavern".
  - Expect: It shows its crowd line, its link, and "Verified" with the month from the file.
- D5. Open `/guide/graveyard`.
  - Expect: The fixture's closed venue shows its closure note.
**Part E: a page is a draft until a curator publishes it**
- E1. In the signed-out window, open the fixture page's address, `/guide/pages/example-page`.
  - Expect: "Page not found".
- E2. In Mason's window, sign in as the first seeded administrator and open the same address.
  - Expect: The page shows "Curator preview: this page isn't published."
- E3. Open `/admin/edit/guide-pages`, open "Example page", uncheck **Draft**, set **Goes public** to yesterday at 10:00 AM, click **Save changes**, then click **Pages** at the top to go back to the list.
  - Expect: The list shows the page as "Published".
- E4. In the signed-out window, reload the page.
  - Expect: The page opens, with no preview banner.
**Part F: loading again changes nothing**
- F1. In `/admin/edit/venues`, change "Example Tavern"'s description and save. Run D2's command again.
  - Expect: The report says 0 added, and names `example-tavern` as different: description.
- F2. Open the tavern's editor again.
  - Expect: Your description is still there.
**Part G: sample data is refused**
- G1. Run `--command=populate_sample_data`, then D2's command again.
  - Expect: "This database holds the sample data, so nothing was loaded."
**Part H: at phone size (390×844)**
- H1. Open `/guide/venues`.
  - Expect: The cards fit the screen with no sideways scrolling.

#### 1.17 Decisions
- The lists are read from the check constraints instead of written out again (setting: none, an engineering choice).
- Nullable columns stay text boxes until honuware's dropdown has a blank choice (setting: none, an engineering choice).
- The curator editors keep their own friendly labels (setting: none, an engineering choice).
- Files for the first load, the admin editors after that (setting: none, an engineering choice; was OQ1).
- A row that's there is skipped and reported, never updated, and there is no force option (setting: none, an engineering choice).
- A listing a curator deleted comes back on the next load; close it, or delete it from its file too (setting: none, an engineering choice).
- Listings go public on load and pages load as drafts (setting: none, the outline's OQ9 check applies to pages).
- Sources stay in the files and are not shown on the site (setting: none, an engineering choice).
- The front matter parser is written by hand for a small subset, so no library is added (setting: none, an engineering choice).
- The checker works from excerpts in the repo and never reads the web, so the gate needs no internet (setting: none, an engineering choice).
- Excerpts stay at 40 words or under, because the repo is public and the text is other people's (setting: none, an engineering choice).
- Pages with no rules row pass, so other buckets can adopt this when they want (setting: none, an engineering choice).
- Rules live in data files, not C++, so a content phase adds no code (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `communityfinder_tests --gtest_filter=*FixedLists*:CreateAppTablesTest.*:AppMigrationsTest.*:*Crud*` passes. The tests cover 1.1's shapes, the seed, the migration run twice, and the schema read.
- C3 *(judge, hard)* Slice 1: No fixed list is typed out a second time on the server: the dropdown values come only from the check constraints, and the migration changes no table's data.
- C4 *(command)* Slice 2: `communityfinder_tests --gtest_filter=*FrontMatter*:*Registry*:*PopulateSampleData*` passes. The tests cover 1.10's lists.
- C5 *(judge, hard)* Slice 2: Loading can't lose or change anything a person entered: every write is an insert, matching follows 1.8's table, and a failure part-way leaves no row behind.
- C6 *(judge, hard)* Slice 2: No file can make a guide page public: every page is inserted with `draft` true and no publish time, and no key in the front matter reaches either column.
- C7 *(judge)* Slice 2: `data/README.md` alone is enough to write a correct file of each kind, and its keys match the parser's.
- C8 *(command)* Slice 3: `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: each rule in 1.11 to 1.13 failing alone, all failures reported at once, and a clean pass over the shipped folder.
- C9 *(judge, hard)* Slice 3: No rule can be passed by accident: a missing file, an empty `claims` list, a misspelled field or a page that doesn't exist is an error, never a silent pass.
- C10 *(judge)* Slice 3: Each failure message names the page, the rule and the line, so a writer can fix it without reading the checker.
- C11 *(command)* The latest walkthrough run's Expects all held.
- C12 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/23/2026** (CF GD4 1 The content tools dropdowns, the loader and the page checker, merged as `2a5f88a`; [the work item's note](obsidian://open?vault=Agent%20Work&file=CF%20GD4%201%20The%20content%20tools%20dropdowns%2C%20the%20loader%20and%20the%20page%20checker) has the screenshots and recording for a month):
- Built:
  - 1.1 to 1.3: Manage Data shows a dropdown for every fixed list, read from the database's own checks, on a new database and, after the upgrade step, on an existing one
  - 1.4 to 1.10: one command checks the listing and page files and another loads them, without changing a row that's already there
  - 1.11 to 1.15: the checker holds every page to its rules and the excerpts behind it, and lists what needs a person
  - 1.12, 1.13: a link's text may be a web address, an email address is refused in the rules and evidence files, and 988, a short phone number and noon need a claim
  - 1.2: when **Create** adds nothing on Manage Data the page says why, and the required dropdowns are marked
  - The checker refuses a Markdown link in a listing's words, which showed as raw text on the venue pages
  - 1.16: the walkthrough's A3 and E3 say how to get back to the list
- Choices made without asking:
  - Markdown links are refused in a listing's description, crowd line and closure note, not turned into links (setting: none, an engineering choice)
  - On a database that lacks a column's details the upgrade skips that dropdown, while a new database refuses to be made (setting: none, an engineering choice)
  - No field's hint types a list of values out, and **Reject Reason** stays a text box (setting: none, an engineering choice)
  - A load that fails undoes only the load (setting: none, an engineering choice)
  - The checker is stricter than the plan: it refuses rows the loader couldn't tell apart, files nothing would read and evidence no rule asks for (setting: none, an engineering choice)
  - A profile's short-because reason lifts only its smallest word count (setting: none, an engineering choice)
  - A paragraph with a year needs a claim, even an as-of date (setting: none, an engineering choice)
  - Help lines such as 988, 911 and 211 count as a phone number wherever they stand (setting: none, an engineering choice)
- Code review:
  - A link whose text is a web address was refused: fixed
  - An email address in the rules or evidence files was never reported: fixed
  - Short phone numbers and times written as words needed no claim: fixed
- Your tweaks: The venues scene and neighborhood are too close together, file a small separate cleanup item: not changed here, and the cleanup item isn't filed yet
- Gates on the merged tree:
  - CommunityFinder Linux (pinned 062db2e): 4407 passed
  - CommunityFinder ui Linux: 1000 passed

### Phase 2 — Venues, event sources and recurring series

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: GD4 1

The nightlife and events half of the registry: every venue with its profile, every source we watch for events, and the series that repeat.

Build the slices in this order, and commit each once its own tests pass:
1. Venues and profiles
2. Event sources
3. The recurring series

#### Slice 1 — Venues and profiles
About 55 venues, most with a guide profile: the bars, the places with a standing queer night, the adult venues and the graveyard. After it loads, `/guide/venues` and `/guide/graveyard` are real. Event sources and series name these rows. A venue profile has no draft state: everything written here is public the moment it's loaded, so it has to be right in the file.

#### 2.1 The research and the file
- [ ] Every row below is in `data/registry/venues.json`, under `venues`, or in that file's `left_out` with its reason. The slugs are fixed: if a place has a new name, keep the slug here and use the new `name`.
- [ ] Follow **The research rule** and **What a row is** under Design pin-downs. Each row has `verified_on`, `sources` and `note`, or is `unverified` with a note.
- [ ] The text beside a slug is the July research, a lead and not a fact. Correct it from the source.
- [ ] **Fields:** name, street address, city, zip, url, neighborhood, status and `description`; in the profile, `crowd_vibe` (one to three factual sentences now; GD5 deepens them), `price_band` only where the source shows prices, `adult`, `closure_note`, `scene_tags`, `links`. Tags below are the starting point; use them only where the venue's own words support them.
- [ ] **Links:** for each venue, the social accounts it actually uses, as `links` (Instagram, Bluesky, Discord, Facebook group, Meetup), each opened that day. None found is said in `note`; never guess an account.

#### 2.2 Queer venues (venue and profile)
- [ ] `pony` — Pony (Capitol Hill) · dive/arty/cruisy
- [ ] `the-cuff-complex` — The Cuff Complex (Capitol Hill) · `leather`, `bear` · sold 3/2025
- [ ] `queer-bar` — Queer/Bar (Capitol Hill) · drag-forward · sold 6/2026, remodeling: **the highest-volatility entry**, tier `monthly`
- [ ] `seattle-eagle` — Seattle Eagle (Capitol Hill) · `leather` · oldest leather bar · plain `http://` only
- [ ] `diesel` — Diesel (Capitol Hill) · `bear`
- [ ] `ccs-seattle` — CC's Seattle, formerly CC Attle's (Capitol Hill) · mixed · 1st-Fri Leather Social
- [ ] `madison-pub` — Madison Pub (Capitol Hill) · low-key sports and pool
- [ ] `wildrose` — Wildrose (Capitol Hill) · `sapphic` · est. 1984, the oldest US lesbian bar
- [ ] `neighbours` — Neighbours (Capitol Hill) · dance club, est. 1983 · **building for sale; check it's open**
- [ ] `massive` — Massive (downtown) · three-floor dance club, 2023
- [ ] `union` — Union (Capitol Hill, *not* SODO as the Seattle Times has it) · cocktail lounge
- [ ] `crescent-lounge` — Crescent Lounge (Capitol Hill) · karaoke dive since the 1940s
- [ ] `unicorn` — Unicorn / Narwhal (Capitol Hill) · carnival and drag
- [ ] `julias-on-broadway` — Julia's on Broadway / Le Faux (Capitol Hill) · drag dinner theatre
- [ ] `kremwerk` — Kremwerk + Timbre Room + Cherry (downtown), one row · queer-owned electronic
- [ ] `lumber-yard-bar` — Lumber Yard Bar (White Center) · `bear` · arson 2021, reopened 11/2022
- [ ] `boombox` — Boombox (White Center)
- [ ] `changes` — Changes (Wallingford) · the only gay bar north of the Ship Canal · its site no longer resolves; check it's open

#### 2.3 Venues with a standing queer night (the profile describes the night, not the whole venue)
- [ ] `southgate-roller-rink` — Southgate Roller Rink (White Center) · Wed 21+ Pride Skate
- [ ] `chop-suey` — Chop Suey (Capitol Hill) · Flammable Sundays
- [ ] `comet-tavern` — Comet Tavern (Capitol Hill) · Caliente Thursdays, unconfirmed: with no standing queer night it's a venue row with no profile
- [ ] `rough-and-tumble` — Rough & Tumble (Ballard) · women's-sports bar; queer trivia; Out in Tech
- [ ] `stoup-brewing-capitol-hill` — Stoup Brewing Capitol Hill · Board Gayme Night
- [ ] `el-suenito` — El Sueñito · book club, run club, karaoke
- [ ] `charlies-queer-books` — Charlie's Queer Books (Fremont) · four book clubs
- [ ] `jet-city-improv` — Jet City Improv · Queerly Beloved
- [ ] `phoenix-comics-and-games` — Phoenix Comics & Games · queer board games
- [ ] `west-seattle-bowl` — West Seattle Bowl · three queer leagues
- [ ] `great-american-casino-tukwila` — Great American Casino Tukwila · Royal Flush drag: closed 11/1/2026 and its domain is hijacked. Record it in `left_out`, and add its domain to `blocked_domains`
- [ ] `gallery-erato` — Gallery Erato
- [ ] `raygun-lounge` — Raygun Lounge
- [ ] `asylum-collective` — Asylum Collective · `sapphic` goth
- [ ] `metier-brewing` — Métier Brewing · bingo
- [ ] `skylark-cafe` — Skylark Cafe · in Appendix B; enter only if a standing queer night is confirmed
- [ ] `rendezvous` — Rendezvous / Jewelbox Theater · in Appendix B; drag brunch
- [ ] `kamp` — Kamp · Lesbian Night, 3rd Fri, in Appendix C; enter only if it's confirmed
- [ ] `push-pull` — PUSH/PULL · hosts Qu-Art; venue row only

#### 2.4 Climbing gyms (venue row only, no profile)
- [ ] `vertical-world-north` — Vertical World North
- [ ] `uplift-climbing` — Uplift
- [ ] `climb-nora` — Climb NORA (Federal Way, so no neighborhood)
- [ ] `castle-climbing-club` — Castle Climbing Club (West Seattle, open since 1/1/2026)
- [ ] `seattle-bouldering-project-poplar` — Seattle Bouldering Project Poplar
- [ ] `half-moon-bouldering` — Half Moon
- [ ] `edgeworks-climbing` — Edgeworks

#### 2.5 Adult venues (profile `adult` true unless noted, tier `quarterly`)
- [ ] `steamworks` — Steamworks (1520 Summit Ave, Capitol Hill) · 24/7
- [ ] `club-z` — Club Z (1117 Pike St) · `thezclub.com` · est. 1976, its 50th year · **building listed for sale 2/2026**
- [ ] `doghouse-leathers` — Doghouse Leathers (retail and community hub) · `leather` · `adult` false: it's a shop, and its page shows nothing explicit
- [ ] `center-for-sex-positive-culture` — Center for Sex Positive Culture · *listed CLOSED in research*: entered as `closed` only once a primary source confirms it

#### 2.6 The closure graveyard (`closed`, with a `closure_note` giving the year and reason, and a successor where one exists)
- [ ] The check is a news report or the owner's announcement of the closure; `verified_on` is the day it was read.
- [ ] `the-comeback` — The Comeback (2023)
- [ ] `r-place` — R Place (2021, lease lost)
- [ ] `re-bar` — Re-bar (2020)
- [ ] `purr` — Purr (2018)
- [ ] `basic-plumbing-tribe` — Basic Plumbing / Tribe (2012)
- [ ] `double-header` — Double Header (2015)
- [ ] `supernova-sodo` — Supernova SoDo: *UNVERIFIED queer status*; entered only if a source shows it was a queer venue

#### 2.7 Tests
- [ ] `registry_data_test.cpp`: `RegistryDataTest.EveryVenueIsEnteredOrLeftOut`, over the slugs above.
- [ ] `RegistryDataTest.AdultVenuesAreGated`: `steamworks` and `club-z`, when entered, have `adult` true.
- [ ] `RegistryDataTest.TheGraveyardTellsItsStory`: every closed venue has a profile and a closure note.

#### Slice 2 — Event sources
The registry of where events come from: about 75 sources, each with its address, kind and how it may be read. A curator sees them at `/admin/edit/event-sources`; EV5 and EV6 read them. It comes after the venues because a venue's own calendar names its venue. The recurring series are a phase of their own, 7, except three support-group series that GD9's lanes need early. Loading a source fetches nothing: EV6 and EV5 have their own switches.

#### 2.8 The research and the file
- [ ] Every row below is in `data/registry/event-sources.json`, under `event_sources`, or in that file's `left_out` with its reason. The slugs are fixed.
- [ ] Follow **The research rule** under Design pin-downs. Opening the source's address that day is its check; `note` says what was there. No page whose terms forbid automated reading is read by a script: open its terms and its front page, and no more.
- [ ] **Fields:** `name` (unique, what a curator would call it); `url` (the page or feed); `kind`; `venue` when the source is one venue's own calendar (its events default to that venue, EV1 OQ10 (b)); `scan_hints`, plain-English notes for EV5 ("events page lists only this month; drag nights are on IG first"); `volatility_tier`, `weekly` for calendars and `monthly` for slow organization pages and leagues; `enabled`; `notes`.
- [ ] **Feeds:** where EV6 §Findings marks a source "Yes", set `feed_format`, the feed address, `default_category_slugs` and `default_scene_tag_slugs`, after checking the feed still answers. `kind` still says what the source is: Kremwerk stays `venue_site` with `feed_format` `squarespace`.
- [ ] **`enabled` is false** for every `social` row, every aggregator, Eventbrite, Meetup, Do206 and Evvnt (their terms forbid automated extraction), everything marked "Ask first" in EV6 §Findings, and Pan Eros. `notes` says why. They are still entered, so the registry is the complete map of where events come from and EV5 knows never to visit them.

#### 2.9 Venue calendars (`venue_site`, unless noted)
- [ ] `kremwerk` — Kremwerk + Timbre Room + Cherry, one source: `https://www.kremwerk.com/upcoming`, `feed_format` `squarespace`. About 9 weeks ahead
- [ ] `julias-le-faux` — Julia's on Broadway / Le Faux: the SimpleTix show page, `json_ld`
- [ ] `unicorn` — Unicorn / Narwhal: `unicornseattle.com/events`, `squarespace`
- [ ] `neighbours` — Neighbours. Its old domain is hijacked: a `social` row only
- [ ] `wildrose` — Wildrose: no feed
- [ ] `the-cuff-complex` — The Cuff Complex: `cuffcomplex.com/events`, `squarespace`
- [ ] `queer-bar` — Queer/Bar: `thequeerbar.com/events`, `squarespace`. Remodeling since 7/2026; check it has reopened
- [ ] `massive` — Massive: `massive.club/calendar`. Its event markup has no times, so no `feed_format`
- [ ] `diesel` — Diesel. Its site was down on 11/1
- [ ] `ccs-seattle` — CC's Seattle (formerly CC Attle's): `ccsseattle.com`, no feed. The rendered page shows times 8 hours off; say so in `scan_hints`
- [ ] `lumber-yard-bar` — Lumber Yard Bar: no feed
- [ ] `southgate-roller-rink` — Southgate Roller Rink: plain `http://` only
- [ ] `rough-and-tumble` — Rough & Tumble
- [ ] `charlies-queer-books` — Charlie's Queer Books: no public feed; ask (RT5)
- [ ] `pony` — Pony: the site. Its certificate expired again on 11/1
- [ ] `pony-instagram` — Pony's Instagram, its live channel: `social`, `enabled` false

#### 2.10 Organization calendars (`venue_site`, or `ics_feed` where the feed is the source)
- [ ] `seattle-pride` — Seattle Pride's year-round community calendar
- [ ] `gsba` — GSBA. Blocks automated reads; its member calendar can export, so ask (RT5)
- [ ] `genpride` — GenPride
- [ ] `seattles-lgbtq-center` — Gay City / Seattle's LGBTQ+ Center
- [ ] `ingersoll-gender-center` — Ingersoll Gender Center
- [ ] `lambert-house` — Lambert House
- [ ] `pflag-seattle` — PFLAG Seattle: `ics`, the best organization feed
- [ ] `seattle-choruses` — Seattle Men's / Women's Chorus (`seattlechoruses.org`)
- [ ] `rainbow-city-performing-arts` — Rainbow City Performing Arts: `ics`, the concerts feed only, not the Teamup rehearsals

#### 2.11 Leagues (`monthly` tier)
- [ ] `ecsa` — ECSA softball: `ics`, empty off season
- [ ] `seattle-quake` — Seattle Quake: a hidden Google Calendar; one email asks for its address (RT5)
- [ ] `orca-swim` — ORCA
- [ ] `seattle-frontrunners` — Seattle Frontrunners: prose only
- [ ] `outloud-sports` — OutLoud Sports: LeagueApps, needs the league's key
- [ ] `pride-sports-seattle` — Pride Sports Seattle: refuses automated reads and reserves data-mining rights, so `enabled` false until they say yes
- [ ] `rain-city-soccer-kickabouts` — Rain City Soccer, Kickabouts calendar: `ics`
- [ ] `rain-city-soccer-programs` — Rain City Soccer, Programs calendar: `ics`
- [ ] `rain-city-soccer-ripple-effect` — Rain City Soccer, Ripple Effect calendar: `ics`
- [ ] `rain-city-soccer-skills-clinics` — Rain City Soccer, Skills Clinics calendar: `ics`
- [ ] `cascade-flag-football` — Cascade Flag Football
- [ ] `seattle-pride-hockey-association` — Seattle Pride Hockey Association
- [ ] `cheer-seattle` — Cheer Seattle
- [ ] `seattle-tennis-alliance` — Seattle Tennis Alliance
- [ ] `queer-city-sports` — Queer City Sports: LeagueApps, needs the league's key

#### 2.12 Ticketing and group platforms (`ticketing_org`)
- [ ] `eventbrite-queer-mountaineers` — Eventbrite: Queer Mountaineers
- [ ] `eventbrite-pnw-black-pride` — Eventbrite: PNW Black Pride
- [ ] `eventbrite-queer-figure-drawing` — Eventbrite: Queer Figure Drawing
- [ ] `eventbrite-vertical-world` — Eventbrite: Vertical World
- [ ] `meetup-another-gay-social-club` — Meetup: Another Gay Social Club ("Group not found" on 11/1)
- [ ] `meetup-seattle-queer-and-ally-hiking` — Meetup: Seattle Queer & Ally Hiking (quiet since 1/31/2026)
- [ ] `meetup-seattle-gaymers` — Meetup: Seattle Gaymers ("Group not found" on 11/1)
- [ ] `meetup-queer-geek` — Meetup: Queer Geek!
- [ ] `meetup-west-seattle-lgbt` — Meetup: West Seattle LGBT+
- [ ] `meetup-banter-date` — Meetup: Banter Date
- [ ] `meetup-aces-and-aros` — Meetup: Aces & Aros
- [ ] `runsignup-frontrunners` — RunSignup: Frontrunners races and Pride runs

#### 2.13 Added by the 11/1 feed research (EV6 §8.1)
- [ ] `pnw-black-pride` — PNW Black Pride's own site: `squarespace`
- [ ] `three-dollar-bill-cinema` — Three Dollar Bill Cinema: `squarespace`
- [ ] `entre-hermanos` — Entre Hermanos: `ics`, often empty
- [ ] `club-z` — Club Z's Google Calendar: `ics`, empty on 11/1
- [ ] `rendezvous` — Rendezvous / Jewelbox Theater: `squarespace`, `include_text` `drag|queer|gay`
- [ ] `el-suenito` — El Sueñito Brewing: `json_ld_list` over its event sitemap, `include_text` `queer|drag`, `exclude_text` `Bellingham`
- [ ] `pan-eros-calendar` — Pan Eros / Gallery Erato: `ics`, `exclude_text` `Retail Hours`, `enabled` **false** until EV7's 18+ events exist
- [ ] `traction` — TRACTION's trans community calendar: `ics` with `{month}`, `enabled` false: ask first (RT5)

#### 2.14 Aggregators (`aggregator`, `enabled` false until permission or credit terms are settled, RT5)
- [ ] `sapphie-taffy` — Sapphie Taffy (consent and credit first; the brainstorm's rule)
- [ ] `queer-social-club` — Queer Social Club (Seattle)
- [ ] `the-gay-agenda` — The Gay Agenda (Seattle): shut down by 11/2026, so record it in `left_out`
- [ ] `seattle-pride-guide` — seattleprideguide.com
- [ ] `do206` — Do206 (its terms ban scraping)
- [ ] `evvnt` — Evvnt (publisher signup is RT5's)

#### 2.15 Editorial monitors (`editorial_monitor`: closure and ownership news for EV5, never events)
- [ ] `chs` — CHS Capitol Hill Seattle: `capitolhillseattle.com/feed/`. It holds about 2 days
- [ ] `sgn` — Seattle Gay News: `sgn.org/rss/87/News`, non-standard dates
- [ ] `seattle-gay-scene` — Seattle Gay Scene: `seattlegayscene.com/feed/`
- [ ] `the-stranger` — The Stranger: `/category/queer/feed/`. Its RSS feeds are fine for EV5's monitors
- [ ] `everout` — EverOut: read by people, `enabled` false. Its robots.txt no longer blocks crawlers, but its terms need checking

#### 2.16 Never-scrape social leads (`social`, `enabled` false, for people to check for leads)
- [ ] `instagram-seattlequeerevents` — @seattlequeerevents
- [ ] `instagram-bloom-seattle` — @bloom.seattle
- [ ] `instagram-thesocialqueer` — @thesocialqueer
- [ ] `instagram-seattledykealliance` — @seattledykealliance
- [ ] `facebook-queer-exchange-seattle` — Queer Exchange Seattle (Facebook group)

#### 2.17 Three series GD9's lanes need (`data/registry/series-support.json`, under `series`)
- [ ] Same rules and fields as slice 3's 2.19: a source shows it still runs, and the row says when.
- [ ] `pride-across-the-bridge-figure-drawing` — Pride Across the Bridge figure drawing
- [ ] `genpride-grief-and-loss` — GenPride Grief & Loss, in person and online · `elders`
- [ ] `genpride-senior-mens-group` — GenPride Senior Men's Support Group · `elders`

#### 2.18 Tests
- [ ] `registry_data_test.cpp`: `RegistryDataTest.EverySourceIsEnteredOrLeftOut`, over the slugs above, 2.17's three series included.
- [ ] `RegistryDataTest.SourcesWeMayNotReadAreOff`: every entered `social` and `aggregator` row, and every row whose address is on `eventbrite.com`, `meetup.com`, `do206.com` or `evvnt.com`, has `enabled` false.

#### Slice 3 — The recurring series
The regular nights, about 40 of them, so a visitor sees that the scene runs on recurrence before the first event is entered. After it loads, `/events/series` lists them, each with its cadence and venue. Nothing here creates events. *(Split from slice 2: sources and series together are about 119 rows.)*

#### 2.19 The research and the file
- [ ] Every row below is in `data/registry/series.json`, under `series`, or in that file's `left_out` with its reason. The slugs are fixed: if a place has a new name, keep the slug here and use the new `name`.
- [ ] Follow **The research rule** and **What a row is** under Design pin-downs. Each row has `verified_on`, `sources` and `note`, or is `unverified` with a note.
- [ ] The text beside a slug is the July research, a lead and not a fact. Correct it from the source.
- [ ] **Fields:** `title`; `cadence_text` in GD1's style ("2nd Saturdays, 9 PM"); `venue`; `description`; `url`; at least one of the twelve `categories`; `scene_tags` only where accurate; `status` `open`.
- [ ] **A series is entered only when a source shows it still runs:** its venue's calendar or the organizer's account lists a date in the last 60 days or ahead. One that can't be shown to run goes to `left_out`. A stale "every Friday" is the mistake this site exists to avoid.

#### 2.20 Weekly
- [ ] `board-gayme-night` — Board Gayme Night (Stoup, Mon) · `geek`
- [ ] `dum-top-trivia` — Dum Top Trivia (Cuff, Tue)
- [ ] `drag-queen-bingo` — Drag Queen Bingo (Unicorn, Tue)
- [ ] `pride-skate` — Pride Skate (Southgate, Wed)
- [ ] `seattle-gaymers-night` — Seattle Gaymers night (CC's, Wed) · `geek`
- [ ] `queeraoke` — Queeraoke (Lumber Yard, Wed)
- [ ] `wildrose-karaoke` — Wildrose karaoke (Thu)
- [ ] `caliente-thursdays` — Caliente (Comet, Thu): not found anywhere on 11/1
- [ ] `le-faux` — Le Faux (Julia's, Fri)
- [ ] `mx` — MX (Queer/Bar, Fri)
- [ ] `fridays-are-a-drag` — Fridays Are a Drag (Neighbours)
- [ ] `lashes` — Lashes (Unicorn, Fri)
- [ ] `bad-girls-brunch` — Bad Girls Brunch (Julia's, Sat)
- [ ] `cuff-saturdays` — The Cuff's Saturday bear/leather night, in Appendix C without a name · `bear`, `leather`
- [ ] `mimosas-cabaret` — Mimosas Cabaret (Unicorn, Sun)
- [ ] `flammable-sundays` — Flammable Sundays (Chop Suey)
- [ ] `bear-social` — Bear Social (Lumber Yard, Sun) · `bear`
- [ ] `pride-league-bowling` — Pride League bowling (Sun), in Appendix C · `jock`

#### 2.21 Monthly
- [ ] `the-gathering` — The Gathering (PNW Black Pride at CC's, 1st Fri) · `bipoc`
- [ ] `leather-social` — Leather Social (CC's, 1st Fri) · `leather`
- [ ] `safeword` — Safeword (Kremwerk, 1st Sat) · `leather`
- [ ] `centerfold` — Centerfold (Queer/Bar, 2nd Thu) · `trans`
- [ ] `queen4queen` — Queen4Queen (Pony, 2nd Fri)
- [ ] `t4t` — T4T (Kremwerk, 2nd Sat) · `trans`
- [ ] `queerly-beloved` — Queerly Beloved (Jet City Improv, 2nd Sat)
- [ ] `lesbian-night-kamp` — Lesbian Night (Kamp, 3rd Fri), in Appendix C · `sapphic`
- [ ] `judy` — Judy (Queer/Bar, 4th Sun)
- [ ] `qu-art` — Qu-Art sober artists (PUSH/PULL, last Fri) · `sober`
- [ ] `out-in-tech-happy-hour` — Out in Tech happy hour (Rough & Tumble, 2nd Wed)
- [ ] `another-gay-social-club` — Another Gay Social Club (2nd Mon + last Fri): find where it organizes now
- [ ] `rainbow-elder-play-and-connect` — Rainbow Elder Play & Connect (Crossroads, 3rd Sat) · `elders`
- [ ] `vala-queer-figure-drawing` — VALA queer figure drawing (Redmond, 3rd Sun)
- [ ] `queer-dharma` — Queer Dharma (1st/3rd Mon): GD9's research couldn't confirm it

#### 2.22 The climb-night rotation (`sports`, `jock`; Queer Mountaineers runs every gym's night, so it is the source)
- [ ] `queer-climb-vertical-world-north` — Vertical World North (1st Thu): its site lists no queer night
- [ ] `queer-climb-uplift` — Uplift (2nd Mon): its page shows only a stale date
- [ ] `queer-climb-nora` — Climb NORA (2nd Fri)
- [ ] `queer-climb-castle` — Castle (3rd Mon)
- [ ] `queer-climb-sbp-poplar` — SBP Poplar (3rd Thu)
- [ ] `queer-climb-half-moon` — Half Moon (every Tue; Queer Mountaineers on the 4th Tue)
- [ ] `queer-climb-edgeworks` — Edgeworks (2nd Wed)

#### 2.23 Tests
- [ ] `registry_data_test.cpp`: `RegistryDataTest.EverySeriesIsEnteredOrLeftOut`, over the slugs above.
- [ ] `RegistryDataTest.SeriesSayWhenAndWhat`: every entered series has a `cadence_text` and at least one category.

#### 2.24 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

**Slice 1: Venues and profiles.** On a blank seeded database, signed out. Before starting, run the test helper's `load_registry`.

**Part A: the directory**
- A1. Open `/guide/venues`.
  - Expect: The venues are listed by name, open ones only.
- A2. Set **Scene** to "Bears".
  - Expect: Only venues tagged for bears remain, Diesel among them if it was entered.
- A3. Open the Cuff Complex.
  - Expect: It shows its crowd line, address, links and "Verified" with this month.
**Part B: the graveyard**
- B1. Open `/guide/graveyard`.
  - Expect: R Place is listed with the year it closed.
**Part C: the 18+ gate**
- C1. Open `/guide/venues/steamworks`.
  - Expect: "18+ section" and **I'm 18 or older**, and none of the venue's details.
- C2. Click **I'm 18 or older**.
  - Expect: The venue's page opens.
**Part D: at phone size (390×844)**
- D1. Open `/guide/venues`.
  - Expect: The cards and filters fit with no sideways scrolling.

**Slice 2: Event sources.** In Mason's window, signed in as the first seeded administrator, on a blank seeded database. Before starting, run the test helper's `load_registry`.

**Part E: the sources a curator sees**
- E1. Open `/admin/edit/event-sources`.
  - Expect: The list shows the sources, with a kind on each.
- E2. Search for "Kremwerk" and open it.
  - Expect: **Kind** is "Venue's website", and **Venue** is the Kremwerk complex.
- E3. Go back, search for "Meetup".
  - Expect: Every Meetup row says "Not read".
- E4. Search for "Neighbours" and open it.
  - Expect: Its address is a social page, not neighboursnightclub.com.
**Part F: loading twice**
- F1. Run `load_registry` again.
  - Expect: Event sources: 0 added.
**Part G: the three series**
- G1. Open `/events/series`.
  - Expect: Each series this slice entered is listed with its cadence.
**Part H: at phone size (390×844)**
- H1. Open `/admin/edit/event-sources`.
  - Expect: The names and kinds fit with no sideways scrolling.

**Slice 3: The recurring series.** On a blank seeded database, signed out. Before starting, run the test helper's `load_registry`.

**Part I: the regular nights**
- I1. Open `/events/series`.
  - Expect: "Recurring events" lists the series by title, each with when and where.
- I2. Open one of them.
  - Expect: It shows its cadence, its venue as a link, and "Verified" with this month.
- I3. Click its venue.
  - Expect: The venue's guide page opens.
**Part J: no invented dates**
- J1. Open `/events`.
  - Expect: No events are listed: a series creates none.
**Part K: at phone size (390×844)**
- K1. Open `/events/series`.
  - Expect: Titles and times wrap, with no sideways scrolling.

#### 2.25 Decisions
- Profiles go public on load, because `venue_profiles` has no draft state (setting: none; the read is at sign-off, before the load).
- A venue and its profile are written together (setting: none, was OQ2).
- Doghouse Leathers is not behind the 18+ gate (setting: **18+** on its venue profile, default off).
- Venues named only in the appendix's queer-programming list get a profile only with a confirmed standing night (setting: none, an engineering choice).
- A source whose terms forbid automated reading is entered but switched off (setting: **The scanner reads it** on each source, default off for these rows).
- Rain City Soccer is four sources, one per calendar, as its club publishes them (setting: none, an engineering choice).
- The skeleton is seeded now (setting: none, was OQ3).
- A series that can't be shown to run is left out, not entered as `unverified` (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `communityfinder_tests --gtest_filter=*RegistryData*` passes. The tests cover the file check and 2.7's lists.
- C3 *(judge, hard)* Slice 1: On ten rows picked at random, `note` and `sources` support the address, status and crowd line entered; a venue whose source shows no activity from the last 60 days and no current hours is not entered as `open`.
- C4 *(judge)* Slice 1: Every `description`, `crowd_vibe` and `closure_note` is one to three factual sentences in GD1 §6's voice, with dates on what can change.
- C5 *(command)* Slice 2: `communityfinder_tests --gtest_filter=*RegistryData*` passes. The tests cover the file check, 2.18's list, and the rows that must be off.
- C6 *(judge, hard)* Slice 2: No row turns on automated reading of a source whose terms or owner say no, and no address points at a hijacked or parked domain.
- C7 *(judge)* Slice 2: On ten rows picked at random, `note` and `sources` support every field entered, and nothing reads as copied from this doc without a check.
- C8 *(command)* Slice 3: `communityfinder_tests --gtest_filter=*RegistryData*` passes. The tests cover the file check and 2.23's lists.
- C9 *(judge, hard)* Slice 3: For every entered series, `note` names the dated listing that shows it runs, and the cadence matches it.
- C10 *(judge)* Slice 3: The corrections callout is applied: Half Moon is Tuesday, Edgeworks is there if confirmed, and Caliente is entered only with a source.
- C11 *(command)* The latest walkthrough run's Expects all held.
- C12 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — Organizations, places, services and links

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: GD4 1

The rest of the registry: organizations and places, services and scene links, and the recovery, faith, social, Eastside and Pride organizations.

Build the slices in this order, and commit each once its own tests pass:
1. Organizations and places
2. Services and scene links
3. Recovery, faith, social, Eastside and Pride organizations

#### Slice 1 — Organizations and places
About 57 organizations people can join (leagues, arts, community and support, and the parenting, faith and 40+ groups GD9 names) and five places. After it loads, `/guide/orgs` answers "what can I join?" for sports and the arts. Recovery, professional, most social, Eastside and Pride groups are slice 3.

#### 3.1 The research and the file
- [ ] Every row below is in `data/registry/organizations.json`, under `organizations`, or in that file's `left_out` with its reason. The slugs are fixed: if a place has a new name, keep the slug here and use the new `name`.
- [ ] Follow **The research rule** and **What a row is** under Design pin-downs. Each row has `verified_on`, `sources` and `note`, or is `unverified` with a note.
- [ ] The text beside a slug is the July research, a lead and not a fact. Correct it from the source.
- [ ] Places go in `data/registry/places.json`, under `places`, by the same rules.
- [ ] **Fields:** `name`; `org_kind` (`sports-league`, `chorus-performance`, `club-hobby`, `recovery`, `faith`, `professional`, `community-support`, `social-meetup`); `description`; `url`, the page where a person joins; `meeting_cadence_text` ("Mondays 6:30 PM, Cal Anderson"), only as the group itself states it; `neighborhood`, left out for countywide or online groups; `adult`; `scene_tags`; `status`; `links`, the accounts the group really uses, each opened that day.

#### 3.2 Sports (`sports-league`, or `club-hobby` where it isn't a league; `jock` unless noted)
- [ ] `ecsa` — ECSA softball (Sundays, north SeaTac; 47th year)
- [ ] `rain-city-softball` — Rain City Softball (women, trans and NB · `sapphic`, `trans`)
- [ ] `seattle-quake` — Seattle Quake RFC
- [ ] `seattle-mudhens` — Seattle Mudhens rugby *(check who it serves)*
- [ ] `seattle-frontrunners` — Seattle Frontrunners (est. 1985; Monday Cal Anderson mini-run, the low-barrier onramp)
- [ ] `orca-swim` — ORCA Swim (est. 1984)
- [ ] `seattle-otters` — Seattle Otters water polo (1990)
- [ ] `different-spokes` — Different Spokes: no Seattle club was found on 11/1. Record it in `left_out` unless a source shows otherwise
- [ ] `outspoken-cycling` — Outspoken cycling
- [ ] `outloud-sports` — OutLoud Sports (kickball, dodgeball, volleyball, bowling, darts, pickleball)
- [ ] `pride-sports-seattle` — Pride Sports Seattle
- [ ] `queer-city-sports` — Queer City Sports
- [ ] `rain-city-soccer` — Rain City Soccer (2000)
- [ ] `cascade-flag-football` — Cascade Flag Football
- [ ] `seattle-pride-hockey-association` — Seattle Pride Hockey Association
- [ ] `seattle-basketball-club` — Seattle Basketball Club
- [ ] `seattle-tennis-alliance` — Seattle Tennis Alliance
- [ ] `cheer-seattle` — Cheer Seattle
- [ ] `west-seattle-bowl-queer-leagues` — the three West Seattle Bowl leagues, one row naming all three, unless each has its own site or contact
- [ ] `skibuddies` — SkiBuddies
- [ ] `olympic-yacht-club` — Olympic Yacht Club
- [ ] `outventures` — OutVentures (outdoors, decades old)
- [ ] `queer-mountaineers` — Queer Mountaineers
- [ ] `team-seattle` — Team Seattle (umbrella): dormant since about 2018. `closed` with a note, or `left_out`

#### 3.3 Arts and performance
- [ ] `seattle-mens-chorus` — Seattle Men's Chorus
- [ ] `seattle-womens-chorus` — Seattle Women's Chorus
- [ ] `captain-smartypants` — Captain Smartypants
- [ ] `rainbow-city-performing-arts` — Rainbow City Performing Arts
- [ ] `three-dollar-bill-cinema` — Three Dollar Bill Cinema: `seasonal`, with the dated pause of SQFF and TRANSlations for 2026 in the description
- [ ] `intiman-theatre` — Intiman Theatre
- [ ] `artswest` — ArtsWest
- [ ] `pride-across-the-bridge` — Pride Across the Bridge, as the organization (Rainbow Elder Breakfast, book club, office hours; figure drawing is one of its activities)
- [ ] `gay-history-tour` — Gay History Tour

#### 3.4 Community and support
- [ ] `seattles-lgbtq-center` — Gay City / Seattle's LGBTQ+ Center: the current name, with the former name in the description
- [ ] `lambert-house` — Lambert House (youth: a pointer only, per GD1 §6.7)
- [ ] `genpride` — GenPride / Pride Place (`elders`)
- [ ] `entre-hermanos` — Entre Hermanos (`bipoc`)
- [ ] `utopia-wa` — UTOPIA WA (`bipoc`, `qtpoc`)
- [ ] `lavender-rights-project` — Lavender Rights Project (`trans`)
- [ ] `ingersoll-gender-center` — Ingersoll Gender Center (`trans`, est. 1977)
- [ ] `pride-foundation` — Pride Foundation
- [ ] `pflag-seattle` — PFLAG Seattle
- [ ] `camp-ten-trees` — Camp Ten Trees
- [ ] `peer-seattle` — Peer Seattle
- [ ] `seattle-dyke-alliance` — Seattle Dyke Alliance (`sapphic`)
- [ ] `sbwn` — SBWN, in Appendix D by its initials only: find out what it is, or `left_out`
- [ ] `queer-the-land` — Queer the Land
- [ ] `seattle-counseling-service` — Seattle Counseling Service: **`closed`, 2022**, the market's number-one stale-data trap. Its `closure_note` names the successors, which GD6 spells out

#### 3.5 The groups GD9's lanes need (its "Rows these lanes need")
- [ ] `gay-fathers-association-of-seattle` — Gay Fathers Association of Seattle (GFAS): confirm 2026 meetings · `community-support`
- [ ] `seattle-gay-dads` — Seattle Gay Dads: confirm it's active · `community-support`
- [ ] `peps-lgbtqia-parents` — PEPS, as its LGBTQIA+ Parents group · `community-support`
- [ ] `emerald-city-mcc` — Emerald City Metropolitan Community Church · `faith`
- [ ] `congregation-tikvah-chadashah` — Congregation Tikvah Chadashah · `faith`
- [ ] `dharma-buddies` — Dharma Buddies · `faith`
- [ ] `sunday-assembly-seattle` — Sunday Assembly Seattle · `social-meetup`
- [ ] `seattle-atheists` — Seattle Atheists / Evergreen Secular Coalition, with Cedar River Secular Society noted · `social-meetup`
- [ ] `mature-friends` — Mature Friends (`elders`) · `social-meetup`

#### 3.6 Places (the row is the structured anchor; the editorial is GD10's or GD7's page)
- [ ] `denny-blaine-park` — Denny Blaine Park (Central District edge · `park-beach` · `adult` · tier **`monthly` while litigation is live**). A short neutral description; the current rules are GD10's page
- [ ] `howell-park` — Howell Park (`park-beach` · `adult`)
- [ ] `volunteer-park` — Volunteer Park (`historical` as cruising history; `adult`; Trans Pride is held here)
- [ ] `cal-anderson-park` — Cal Anderson Park (`landmark`: Pride, Frontrunners, the Hill's commons)
- [ ] `aids-memorial-pathway` — Seattle AIDS Memorial Pathway (`landmark`)

#### 3.7 Tests
- [ ] `registry_data_test.cpp`: `RegistryDataTest.EveryPhaseFiveOrganizationIsEnteredOrLeftOut` and `RegistryDataTest.EveryPlaceIsEnteredOrLeftOut`, over the slugs above.
- [ ] `RegistryDataTest.AdultPlacesAreGated`: `denny-blaine-park`, `howell-park` and `volunteer-park` have `adult` true.
- [ ] `RegistryDataTest.SeattleCounselingServiceIsClosed`: it is entered, `closed`, with a closure note.

#### Slice 2 — Services and scene links
The health and care directory, 21 listings, and the links that say where each scene talks. After it loads, `/guide/services` is real and each scene page can show **Where this scene talks**. Venues' and organizations' own links come with their rows in slices 1 and 3 and Phase 2.

#### 3.8 The research and the file
- [ ] Every row below is in `data/registry/services.json`, under `services`, or in that file's `left_out` with its reason. The slugs are fixed: if a place has a new name, keep the slug here and use the new `name`.
- [ ] Follow **The research rule** and **What a row is** under Design pin-downs. Each row has `verified_on`, `sources` and `note`, or is `unverified` with a note.
- [ ] The text beside a slug is the July research, a lead and not a fact. Correct it from the source.
- [ ] **Every one is checked again**, whatever Appendix E says: a wrong clinic hour sends someone to a locked door. Hours and walk-in rules are entered only as the provider's own page states them that day, with the month in the text ("Walk-ins until 4 PM, as of December 2026").
- [ ] **Fields:** `name`, `service_kind`, `description` (what it is, who it's for, how to start; never advice), `url`, `phone`, `address_text`, `neighborhood`, `is_health` true. The tier is left out, so health listings get `semiannual`.
- [ ] The PrEP DAP program and DoxyPEP guidance are not listings. They are facts with numbers in them, and belong in GD6's health page with dates.
- [ ] No row names an individual clinician.

#### 3.9 Service listings
- [ ] `harborview-sexual-health-clinic` — Harborview Sexual Health Clinic (908 Jefferson; walk-ins by 4 PM; walk-in mpox vaccine) · `sti-testing`
- [ ] `lgbtq-center-sti-testing` — The Center's free STI testing (six days a week, plus mailed kits) · `sti-testing`
- [ ] `kelley-ross-prep-center` — Kelley-Ross One-Step PrEP, in-Center location · `prep`
- [ ] `kelley-ross-prep-madison` — Kelley-Ross One-Step PrEP, 7th & Madison · `prep`
- [ ] `kelley-ross-teleprep` — Kelley-Ross TelePrEP (statewide, no neighborhood) · `prep`
- [ ] `planned-parenthood-u-district` — Planned Parenthood, U District *(hormone care at all three)* · `gender-affirming` or `sti-testing`, whichever its page leads with
- [ ] `planned-parenthood-central-district` — Planned Parenthood, Central District
- [ ] `planned-parenthood-northgate` — Planned Parenthood, Northgate
- [ ] `madison-clinic` — Madison Clinic at Harborview (`hiv-care`; the largest in the PNW)
- [ ] `bailey-boushay-house` — Bailey-Boushay House (`hiv-care`; now holds the former Lifelong housing clients)
- [ ] `seattle-roots-community-health` — Country Doctor → **Seattle Roots Community Health** (check which name is live) · `primary-care`
- [ ] `swedish-lgbtqia-program` — Swedish LGBTQIA+ Program · `primary-care`
- [ ] `uw-medicine-trans-health` — UW Medicine trans health program (`gender-affirming`)
- [ ] `capitol-hill-medical` — Capitol Hill Medical · `primary-care`
- [ ] `cedar-river-clinics` — Cedar River Clinics (Renton and others)
- [ ] `optimism-counseling` — Optimism Counseling (`mental-health`)
- [ ] `integrative-counseling` — Integrative Counseling (Fremont · `mental-health`)
- [ ] `lgbtq-center-counseling` — The Center's 12-session counseling program (`mental-health`)
- [ ] `nami-referral-line` — NAMI referral line (`mental-health`)
- [ ] `ingersoll-provider-directory` — Ingersoll provider directory (`gender-affirming`; a link to the incumbent, not a fight with it)
- [ ] `king-county-trans-resource-guide` — 2026 King County Trans Resource & Referral Guide (`gender-affirming`)

#### 3.10 Scene links (`data/registry/scene-links.json`, under `scene_links`)
- [ ] For each scene that we cover ourselves, look for at least one place it really talks online: a Discord, a Bluesky account, an Instagram, a Facebook group, a Meetup. Outbound only, labeled with its platform. Each is opened that day and shows activity from the last 60 days.
- [ ] `bear`
- [ ] `leather`
- [ ] `jock`
- [ ] `sober`
- [ ] `elders`
- [ ] `geek`
- [ ] `furry` (the appendix has nothing for it)
- [ ] `bipoc`
- [ ] For the link-out scenes, their own curators, credited by name in the label: `sapphic` (Sapphie Taffy, Seattle Dyke Alliance), `trans` (Gender Justice League, Ingersoll Gender Center), `qtpoc`.
- [ ] A scene with none gets no link, and the hand-over says "none found" for it. Never invent one. An invite-only or members-only space is not listed without the owner's say.

#### 3.11 Tests
- [ ] `registry_data_test.cpp`: `RegistryDataTest.EveryServiceIsEnteredOrLeftOut`, over the slugs above.
- [ ] `RegistryDataTest.HealthListingsNameTheirSource`: every service has a `url` or a `phone`, and its first source is on the listing's own domain when it has a `url`.

#### Slice 3 — Recovery, faith, social, Eastside and Pride organizations
The other 26 organizations: the wholesome layer no queer calendar carries. After it loads, `/guide/orgs` covers every kind, and the Eastside is there in its own right. *(Split from slice 1: the two together are about 88 rows.)*

#### 3.12 The research and the file
- [ ] Every row below is in `data/registry/organizations-social.json`, under `organizations`, or in that file's `left_out` with its reason. The slugs are fixed: if a place has a new name, keep the slug here and use the new `name`.
- [ ] Follow **The research rule** and **What a row is** under Design pin-downs. Each row has `verified_on`, `sources` and `note`, or is `unverified` with a note.
- [ ] The text beside a slug is the July research, a lead and not a fact. Correct it from the source.
- [ ] **Fields:** as slice 1's, in the same format.
- [ ] **Recovery meetings give no times.** They change, and the AA intergroup keeps the list, so the row says what the meeting is and links the finder.
- [ ] An organization whose only home is a Meetup page: open the page by hand-paced reading, never a script that walks the group's events.

#### 3.13 Recovery, faith and professional
- [ ] `gay-men-in-recovery-aa` — Gay Men in Recovery AA (`sober`; its url is seattleaa.org's finder, and the text names the Meeting Guide app, for times)
- [ ] `gay-and-lesbian-beginners-aa` — Gay & Lesbian Beginners AA (`sober`; the same)
- [ ] `queer-grief-club` — Queer Grief Club (virtual)
- [ ] `queer-dharma` — Queer Dharma (Shambhala, 1st/3rd Mon · `faith`): GD9's research couldn't confirm it
- [ ] `out-in-tech-seattle` — Out in Tech Seattle
- [ ] `seattle-queer-in-tech` — Seattle Queer in Tech
- [ ] `lesbians-who-tech` — Lesbians Who Tech (`sapphic`)
- [ ] `gsba` — GSBA (`professional`)

#### 3.14 Social groups (`social-meetup`)
- [ ] `another-gay-social-club` — Another Gay Social Club (~3,900 members; likely the "Gay People in Seattle gatherings"). Its Meetup group was gone on 11/1: find where it organizes now
- [ ] `seattle-queer-and-ally-hiking` — Seattle Queer & Ally Hiking: no events since 1/31/2026
- [ ] `seattle-gaymers` — Seattle Gaymers (`geek`)
- [ ] `queer-geek` — Queer Geek! (`geek`)
- [ ] `west-seattle-lgbt` — West Seattle LGBT+
- [ ] `banter-date` — Banter Date
- [ ] `aces-and-aros` — Aces & Aros

#### 3.15 The Eastside, first-class
- [ ] `eastside-lgbtq-happy-hour` — Monthly Eastside LGBTQ+ Happy Hour
- [ ] `east-king-county-all-ages-meetup` — East King County LGBTQ+ All Ages Meetup
- [ ] `rainbow-elder-play-and-connect` — Rainbow Elder Play & Connect (`elders`)
- [ ] `rainbow-on-the-eastside` — Rainbow on the Eastside (annual, August)
- [ ] `eastside-qtpoc-collective` — Eastside QTPOC Collective (Together Center, Redmond · `qtpoc`)

#### 3.16 Pride organizations
- [ ] `seattle-pride` — Seattle Pride
- [ ] `pnw-black-pride` — PNW Black Pride (`bipoc`)
- [ ] `burien-pride` — Burien Pride
- [ ] `alki-beach-pride` — Alki Beach Pride
- [ ] `white-center-pride` — White Center Pride

#### 3.17 Sex-positive (`adult` true)
- [ ] `pan-eros-foundation` — Pan Eros Foundation / Seattle Erotic Art Festival

#### 3.18 Tests
- [ ] `registry_data_test.cpp`: `RegistryDataTest.EveryPhaseEightOrganizationIsEnteredOrLeftOut`, over the slugs above.
- [ ] `RegistryDataTest.PanErosIsGated`: when entered, `adult` is true.
- [ ] `RegistryDataTest.RecoveryRowsGiveNoTimes`: every entered `recovery` organization has an empty `meeting_cadence_text`.

#### 3.19 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

**Slice 1: Organizations and places.** On a blank seeded database, signed out. Before starting, run the test helper's `load_registry`.

**Part A: finding a group**
- A1. Open `/guide/orgs`.
  - Expect: Organizations are listed by name.
- A2. Click **Sports league**.
  - Expect: Only leagues remain, and the address ends `?kind=sports-league`.
- A3. Open Seattle Frontrunners.
  - Expect: It shows when it meets, **How to join** with a link, and "Verified" with this month.
**Part B: the closed one**
- B1. Open `/guide/graveyard`.
  - Expect: Seattle Counseling Service is under **Organizations** with its closing year and where to go instead.
**Part C: the places**
- C1. Open `/guide/places/cal-anderson-park`.
  - Expect: The page opens with its description.
- C2. Open `/guide/places/denny-blaine-park`.
  - Expect: "18+ section", and none of the page's text.
**Part D: at phone size (390×844)**
- D1. Open `/guide/orgs`.
  - Expect: The kind buttons wrap and nothing scrolls sideways.

**Slice 2: Services and scene links.** On a blank seeded database, signed out. Before starting, run the test helper's `load_registry`.

**Part E: services**
- E1. Open `/guide/services`.
  - Expect: Listings are grouped under headings such as **STI testing**, **PrEP** and **Mental health**.
- E2. Find Harborview's clinic.
  - Expect: It shows its address, phone and "Verified" with this month.
- E3. Look at every card.
  - Expect: None says "Not yet verified" unless it is marked unverified.
**Part F: where a scene talks**
- F1. Open `/guide/scenes/sapphic`.
  - Expect: **Where this scene talks** lists its curators, each with its platform.
- F2. Open a scene we cover that has a link in the file.
  - Expect: The link is there under **Where this scene talks**.
**Part G: at phone size (390×844)**
- G1. Open `/guide/services`.
  - Expect: Phone numbers and addresses wrap, with no sideways scrolling.

**Slice 3: Recovery, faith, social, Eastside and Pride organizations.** On a blank seeded database, signed out. Before starting, run the test helper's `load_registry`.

**Part H: the other ways in**
- H1. Open `/guide/orgs` and click **Recovery**.
  - Expect: The recovery groups are listed.
- H2. Open one.
  - Expect: It has no meeting time, and **How to join** links the meeting finder.
- H3. Go back, click **Recovery** again to clear it, and set **Neighborhood** to "Redmond".
  - Expect: The Eastside QTPOC Collective is listed, if it was entered.
**Part I: the 18+ gate**
- I1. Open `/guide/orgs/pan-eros-foundation`.
  - Expect: "18+ section", and none of the organization's details.
**Part J: at phone size (390×844)**
- J1. Open `/guide/orgs?kind=social-meetup`.
  - Expect: The cards fit with no sideways scrolling.

#### 3.20 Decisions
- Pride Across the Bridge is the organization, and its figure drawing is a series in Phase 2 (setting: none, GD9's suggestion taken).
- Cal Anderson Park and the AIDS Memorial Pathway are entered (setting: none; close or delete them at `/admin/edit/places`).
- The West Seattle Bowl leagues are one row unless each can be joined separately (setting: none, an engineering choice).
- TelePrEP is its own row, because someone outside Seattle looks for exactly that (setting: none, an engineering choice).
- Trade services (barbers, realtors) are not here: GD6 and CM2 add them (setting: none, an engineering choice).
- Recovery groups list no times (setting: none, GD8's decision taken here too).
- A Meetup-only group is a real listing when its page shows recent activity (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `communityfinder_tests --gtest_filter=*RegistryData*` passes. The tests cover the file check and 3.7's lists.
- C3 *(judge, hard)* Slice 1: On ten rows picked at random, `note` and `sources` support the kind, cadence and join address entered. No meeting time appears that the group's own source doesn't state.
- C4 *(judge)* Slice 1: Scene tags follow the groups' own words, no person is named who isn't a public officer of the group on its own page, and Lambert House's row only points to it.
- C5 *(command)* Slice 2: `communityfinder_tests --gtest_filter=*RegistryData*` passes. The tests cover the file check and 3.11's lists.
- C6 *(judge, hard)* Slice 2: For every service row, `note` and `sources` show that the provider's own page (or the county's) was read, and no hour, price or eligibility rule appears that they don't support. Nothing reads as medical advice.
- C7 *(judge)* Slice 2: No scene link is invented, dead or private, and the scenes with none are named in the hand-over.
- C8 *(command)* Slice 3: `communityfinder_tests --gtest_filter=*RegistryData*` passes. The tests cover the file check and 3.18's lists.
- C9 *(judge, hard)* Slice 3: On ten rows picked at random, `note` and `sources` support that the group is meeting now; a group with no sign of activity in the last 60 days is not entered as `open`.
- C10 *(judge)* Slice 3: No row names or hints at a private person as a member of any group.
- C11 *(command)* The latest walkthrough run's Expects all held.
- C12 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **Load it on your own machine**, into a database with no sample data: `communityfinder_database_helper --check_registry=`, then `--load_registry=`. The report ends with the draft pages to read.
2. **Read each hand-over's "Needs a person" list.** These are the rows a web page couldn't settle: a phone call, a visit, or someone you know. Correct them at `/admin/edit/…` (**Mark verified now**), and tell the next session so the file gets the fix too.
3. **Read the venue profiles before you load them on the live site** (`data/registry/venues.json`, listed in Phase 2's hand-over). Venue profiles, like every listing, have no draft state, so a load puts them on the site at once. Say what you'd change about any bar you know at sign-off. On the live site, do this after `PL2`'s first deploy, and never load sample data there.
4. **Enter Knotty Yoga when it opens to the public**, by the same rules as everyone else (OQ7).
5. **When the last phase is loaded on the live site**, tick the outline's rows "GD4a done" (Phase 2) and "GD4b done" (Phase 2 and Phase 3).

# Open Questions

*(None is waiting on you. Each was unanswered, so its recommendation is taken as the decision, 12/22/2026. Write under any of them to overrule it.)*

1. **Type it all in by hand, or load it from files?** The outline says "via admin CRUD," which works, but this is roughly 250 rows, and the editor is one form per row. The alternative is a small loader: the rows live in JSON files in the repo, the database helper adds any whose slug isn't there yet, and nothing existing is ever overwritten. Its upsides: entries get reviewed like code, a fresh database can be refilled in seconds, and several batches can be prepared at once without stepping on each other. Its downsides: a day of code, and two places a row could be edited. The fix for that is "files for the first load, the admin editor after that." *Rec: build the loader. Hand entry stays fine for one-off additions.*
	- **Decided by default (12/22/2026):** as recommended. It's Phase 1, and it carries the content buckets' pages too.
2. **Who enters venue rows?** `venues` is Stream A's table, but every guide venue needs a venue row plus a profile, and the editor shows them together. *Rec: Stream B enters venues together with their profiles. Stream A's sources then pick from the list. Contract 2 is about who edits which code files, not who types data.*
	- **Decided by default (12/22/2026):** a venue and its profile are one row in the file (Phase 2), and sources and series come after.
3. **Seed the recurring-series skeleton now?** The outline's GD4a mentions only the ~40 sources. But scene pages and the series index are empty until series exist, and Appendix C already lists about 35 regular nights. *Rec: yes. Each series is verified like any listing, so the stale ones get dropped, not entered.*
	- **Decided by default (12/22/2026):** yes, as Phase 2.
4. **What about appendix entries we can't confirm?** Some are marked UNVERIFIED (Supernova's queer status, the Center for Sex Positive Culture's closure), and others may simply have gone quiet. *Rec: if it might not exist, leave it out and note why. If it clearly exists but we can't confirm the details, enter it as `unverified` with a note. GD1 says `unverified` should be rare and temporary.*
	- **Decided by default (12/22/2026):** as recommended, with `left_out` recording each one that's dropped.
5. **"Indefinite pause" isn't one of GD1's statuses.** Three Dollar Bill Cinema cancelled its 2026 festivals but still exists. The choices are `seasonal` (alive but dormant) or `open` with the pause in the description. *Rec: `seasonal`, with the pause dated in the description. It renders the "Seasonal" marker, which is honest without calling it closed.*
	- **Decided by default (12/22/2026):** `seasonal`, with the dated pause.
6. **Keep sample data and real data apart.** `--populate_sample_data` fills a database with made-up listings. Mixing those with real ones on a database that later goes live would be embarrassing. *Rec: the loader refuses to run on a database that has the sample source in it. The production database is never given sample data.*
	- **Decided by default (12/22/2026):** as recommended (Phase 1).
7. **Knotty Yoga's own listing.** GD1 §8.3 says it's listed under the same rules as everyone else. *Rec: enter it when it opens to the public, by those rules: real, operating and verifiable. That keeps the founded-by relationship in the footer and About page, never in the registry.*
	- **Decided by default (12/22/2026):** as recommended (Your steps).

One thing to know rather than decide: GD1 §5 says only a human act sets "Verified". Here a session's reading of the source that day sets it, because nobody could check 280 rows by hand. If you'd rather it didn't, say so before Phase 2 starts: the loader would leave the stamp empty and every page would say "Not yet verified".

# Change Log

- **12/22/2026, later** — Regrouped into fewer, larger phases, as Mason asked: 8 became 3. The requirements didn't change. Entries below use the old phase numbers.
- **12/22/2026 (v0.2.0)** — Recut into eight phases for the pipeline:
	- the dropdown slice shrank to Manage Data, because AD1's editors already show dropdowns;
	- the optional loader became Phase 2, with its full file format, checker, commands and tests. It also loads guide pages as drafts. The files moved from the repo's root to `server/communityfinder_server/data`, which the build container can see;
	- the entry runbook and its claim lines became the research rule, and a dropped row is recorded in `left_out`;
	- the series (Phase 7) and the second half of the organizations (Phase 8) are split off, because Phases 3 and 5 were too big for one session;
	- rows added: GD9's groups (Phase 5) and series (Phase 3), EV6's feed sources, Pony's Instagram as its own source, and the names in the appendix that the first list missed;
	- the seven open questions take their recommendations.
- **11/1/2026 (v0.1.2)** — Added §6.9, which points at GD9 §3's new organization rows (parenting, faith and secular, 40+) from GD9's 11/1 research.
- **11/1/2026 (v0.1.1)** — §4 picks up the 11/1 feed research from [[Bucket EV6 — Structured feed import]]: set `feed_format` where a feed exists. Plus a corrections callout covering:
	- the hijacked Neighbours and Great American Casino domains (the casino closed 11/1);
	- CC's and Club Z's real sites;
	- dead and parked sites (including the Comet's, whose Caliente night couldn't be found);
	- gone sources and missing Meetup groups;
	- the climb-night rotation (Half Moon is a Tuesday; Edgeworks' 2nd Wednesday was missing).

	Inline notes mark the affected rows.
- **11/1/2026 (v0.1)** — Initial draft from the outline's GD4 blurb and do-first item, the brainstorm's Appendix A–H, GD1 §4–§8, GD2's tables and EV1's sources and series. The registries are laid out as claimable checklists, with the dropdown slice (§1) first and an optional bulk loader (§3, OQ1). Seven open questions.
