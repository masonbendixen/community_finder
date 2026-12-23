---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Levi Kuhn (owner) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.5
tags:
---

# Bucket EV6 — Structured feed import

**Track:** EV — Events engine · **Size:** M · **Stream:** A · **Owner:** Levi
**Needs:**
- EV1 (done): the ingest door, `event_sources`, and the (source, external key) upsert.
- **EV4 (done, 11/4):** the helper process, the `run_scheduled_jobs` permission (now honuware's), the reserved `import_event_feeds` slot, honuware's shared job handler and the admin-alerts digest. "What's already built" below lists what EV6 uses.
- **H14** (built, merged 12/17): safe fetching, a job handler with no open transaction, and a small work queue, all in honuware (OQ2, OQ10). `PL5 2` moves CommunityFinder's pin to get it.
- **`PL5 1`:** a slot that can walk the site.

**Runs before EV5.** EV6 handles every source that publishes machine-readable events; EV5's AI scanner then only has to handle the rest. **EV5 lists EV6 as a hard dependency.** It reuses most of this bucket. Its two asks are in Phase 1: a fetch library with no database, and the robots file's `Content-Signal` lines.

**Feeds:**
- **EV5:** it reuses the `scan_runs` audit table, the fetcher, the robots check, the RSS reader (for its editorial monitors), the feed columns on `event_sources`, the ingest rules, `cleanup_scan_runs`, and the "skip sources that have a feed" rule.
- **GD4a:** the source registry gets a feed column per source, filled from this doc's §Findings.
- **M1/M3:** "EV2 with 2+ weeks of real events" arrives here without hand entry.
- **RT5:** the permission asks in §Findings join the venue outreach kit.

# Context

The outline's EV5 is an AI scanner for event content. Mason's hunch (11/1): **some of the bars publish RSS or other feeds with event information, which a plain importer could read without AI.** On 11/1 three research passes checked about 80 sources by hand with curl:
- the gay bars, clubs and adult venues;
- the mainstream venues, arts spaces and climbing gyms;
- the organizations, leagues, platforms (Meetup, Eventbrite, Evvnt), aggregators and news RSS.

The raw captures are in the session scratchpad. Their findings are below.

**The short answer: the hunch is right, but RSS mostly isn't the feed.**
- **RSS is everywhere and nearly useless for events.** Every Squarespace and WordPress site has an RSS feed, but its dates are *publish* dates, not event dates. RSS earns its keep in two other ways:
	- finding event pages on a site that offers no better list (`json_ld_list`). *Squarespace sites no longer need it: EV6 reads their events list's JSON (OQ1, 12/7).*
	- **EV5's closure monitors**, the news feeds.
- **The real event data comes in three shapes:**
	- **Squarespace's events collection:** four bars plus several orgs;
	- **calendar (ICS) feeds:** Google Calendar, the WordPress "The Events Calendar" plugin, Teamup;
	- **schema.org `Event` markup on event pages:** ticketing pages and Squarespace event pages.
- **A small importer that reads those three shapes covers about fifteen sources today**, including the richest one found (Pan Eros: 2,401 calendar entries) and the best sports feed (Rain City Soccer's five Google calendars).
- **The catch is permission.**
	- Squarespace's default robots.txt blocks its own JSON and ICS endpoints for every crawler.
	- Meetup, Eventbrite and Do206 forbid automated extraction in their terms.
	- `calendar.google.com`'s robots.txt is `Disallow: /`, even for the public calendar links Google offers for subscribing from any calendar app.

	EV6 honors robots.txt for every page it reads. It fetches a subscription calendar the way a calendar app does, and reads a Squarespace venue's events list from its JSON unless the site's robots.txt names our crawler (pin-down 11, OQ1). It also lists who to ask.

**Why a deterministic importer before the AI scanner:** a feed parse is exact, cheap, testable with fixed fixtures, and needs no model, no prompt and no per-run cost. Every source it covers is one EV5 never has to scan, and the scanner's guesses are reserved for the sources that need judgment.

# Status

- **Built:** the honuware half (H14), merged as `72a16c9`. See "Already built" below.
- **Not built:** everything in this repo. `event_sources` has no feed columns and there's no `scan_runs` table (checked 12/22 at `2df4f5f`).
- **The pin hasn't moved.** v0.4.2 said it went to `4646999` with a floor of 2979. That commit never landed: the repo still pins `6a252e5` with a floor of 2845. `PL5 2` does it.
- **The work is now three phases:** the engine and Import now; the daily job; sources read from event pages.
- **Decided:** all eleven open questions. Nothing here waits on Mason to build.
- **Waits on Mason or Levi:** choosing which sources to turn on, and the asks to venues ("Your steps").

# What's already built (checked 12/6/2026, corrected 12/22)

EV6 was drafted on 11/1, before EV4 was built. These are the pieces EV4 left in place (plus one from EV5's reading of the code), and what each means here. Re-check them at the pinned honuware SHA when starting. **The §Findings research is from 11/1 and wasn't re-checked for v0.2.**

- **The scheduler.** `communityfinder_helper` logs in as `scheduler@communityfinder.local` and sends a `POST` with an empty body to `/api/admin/<job>` on each job's interval. Job endpoints must be idempotent and self-gating. For EV6, the "due" check (pin-down 13) is the self-gating, and the upsert key (pin-down 5) is the idempotency.
- **The reserved slot.** `communityfinder_job_catalog` has `importEventFeedsSeconds` and the `--import_event_feeds_interval` flag, both 0 ("reserved, leave at 0"). Phase 2 turns it on.
- **The permission lives in honuware.** `DbSchema::kPermissionRunScheduledJobs` (`db_schema/permissions.h`) is seeded by the framework and held by Administrator. CF provisions the scheduler account with `EnsureSchedulerServiceAccount(…, {})`, so its role holds only that permission. EV6 needs no new permission.
- **The shared job handler** is honuware's `endpoints/scheduled_job_handler.h`. `PostScheduledJob(…, name, runner)` applies the 401/403 gate, **runs the runner inside one transaction**, and logs `[scheduled_job] event=job_ran path=… result={…}` to the server log (the engine itself logs only the status code). The one-transaction part conflicts with pin-down 3, so the import job uses H14's `PostScheduledJobWithDatabase` instead (OQ10). `cleanup_scan_runs` can use the plain one.
- **One entry point for jobs.** CF's `Jobs::RunScheduledJob(tx, db, secrets, mail, name)` runs every job by name. The endpoints, the test_helper's `run-job` and `scheduled_job_routes_test.cpp` all go through it. It also takes a transaction (the same conflict). New jobs go there as well as in the catalog.
- **Admin alerts.** `TableHelpers::AdminAlerts::AddAdminAlert` writes a row, and honuware's `notify_admin_alerts` job (moved there by EV4 §9) mails new rows hourly. EV6's failure alert (Phase 2) needs nothing more.
- **Archived events.** Approved events become `archived` 6 hours after they end, and an ingest never reopens an archived row (`archived_kept`). Past events stay public for `archived_events_visible_days` (default 365), then are hidden, not deleted. So a feed that still lists an old event can't bring it back (EV4 OQ8).
- **Lessons from EV4's build that apply here:**
	- a new endpoint needs its volatile anchor in `web_app.cpp`, or it 404s in Release only;
	- the test_helper's one-shot mode needs each new flag declared in its `main.cpp` (EV4 §8.4 found three missing);
	- code in an executable's anonymous namespace is untestable, so logic goes in a library function;
	- *(Corrected 12/22)* an existing database gets new columns and tables from an app migration (`business_logic/migration/app_migrations.cpp`, run with `--migrate`). v0.2 said no migrations were written yet; the first one, `app/0001_guide_curator_role`, has landed since.
- **The review queue doesn't show `review_notes`** (checked 12/22: `manage-events.html`'s Details has the place, cost, link, description and the submitter's note). All-day and cancelled events depend on that note, so Phase 1 adds it.

# Findings

*Research date 11/1/2026. "Today" counts are what each feed held that day.*

### Gay bars, clubs and adult venues (22 checked)

| Source                                                                                               | What it publishes                                                                                                                                                            | EV6 format    | Usable today?                                                                                                                                                                                                 |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Kremwerk + Timbre Room + Cherry** (one site, `kremwerk.com/upcoming`)                              | Squarespace events collection: 25 upcoming, about 9 weeks ahead. Each event names its room. Per-event ICS works; collection ICS doesn't                                      | `squarespace` | **Yes**, from the collection's JSON (OQ1)                                                                                                                                              |
| **The Cuff Complex** (`cuffcomplex.com/events`)                                                      | Squarespace collection: 10 upcoming, to 12/19                                                                                                                                | `squarespace` | **Yes**, same path                                                                                                                                                                                            |
| **Queer/Bar** (`thequeerbar.com/events`)                                                             | Squarespace collection: 15 upcoming. Its Ticket Tailor pages carry event markup                                                                                              | `squarespace` | **Yes**, same path. Same owners as the Cuff                                                                                                                                                                   |
| **Unicorn** (`unicornseattle.com/events`)                                                            | Squarespace collection: exactly 30 upcoming, which is Squarespace's page size, so there may be more                                                                          | `squarespace` | **Yes**, same path                                                                                                                                                                                            |
| **Pan Eros Foundation / SEAF / Gallery Erato**                                                       | Public Google Calendar: 5.4 MB, 2,401 entries going back years, 471 recurrence rules, 568 per-date overrides, mixed time formats. Includes non-public items ("Retail Hours") | `ics`         | **Technically yes.** The richest feed found, and the reason the recurrence expander must be real. Needs a filter, and **most of it is adult and kink education**, so it waits on the 18+ events bucket (OQ9) |
| **Club Z** (`thezclub.com`; clubzseattle.com is parked)                                              | Public Google Calendar embedded on its events page: valid, 0 events ("coming soon")                                                                                          | `ics`         | **Subscribe now.** It costs nothing until they post                                                                                                                                                           |
| **Le Faux at Julia's** (SimpleTix)                                                                   | Event markup on each SimpleTix show page, one entry per date. All dates share one URL                                                                                        | `json_ld`     | **Yes**, one source per show page                                                                                                                                                                             |
| **Massive** (`massive.club/calendar`)                                                                | Event markup with **dates but no times** (`"Nov 02, 2026"`). Tixr blocks automated reads                                                                                     | `json_ld`     | **No**: its dates aren't ISO (`Nov 02, 2026`), so the extractor skips them (4.2). Hand entry or EV5                                                                                                                                         |
| **CC's Seattle** (renamed from CC Attle's; `ccsseattle.com`)                                         | Wix CMS records embedded in the calendar page as JSON: 29 events, about 4 weeks                                                                                              | none (OQ6)    | Not by EV6. Undocumented and brittle. **The rendered page shows times 8 hours off; only the embedded data is right**                                                                                          |
| Pony, Seattle Eagle, Wildrose, Union, Crescent Lounge, Boombox, Lumber Yard, Steamworks, Madison Pub | No machine-readable events. Instagram, posters, or prose ("1st Fridays BEEFCAKE")                                                                                            | none          | No. Prose recurring nights become hand-entered series (GD4 §4.8)                                                                                                                                              |

**Dead, broken or hijacked domains (fix in GD4 before anything links them):**
- **`neighboursnightclub.com` now redirects to a Vietnamese football-betting site. Never link it.**
- `dieselseattle.com` shows a hosting error page.
- `changesinwallingford.com` no longer resolves.
- `ponyseattle.com`'s certificate expired on 11/1, so normal browsers refuse it. It may be renewed.
- `ccattles.net` is superseded by `ccsseattle.com`.
- `clubzseattle.com` is parked; the real site is `thezclub.com`.
- `seattleeagle.com` works over plain HTTP only.

Doghouse Leathers' RSS is new products, not events.

### Organizations, leagues and platforms

| Source | What it publishes | EV6 format | Usable today? |
|---|---|---|---|
| **PFLAG Seattle** | The Events Calendar (WordPress): ICS and REST, 11 upcoming, one entry per date | `ics` | **Yes.** The best org feed |
| **Rainbow City Performing Arts** (`rainbowcity.org`) | Same plugin: 2 concerts. Its Teamup calendar is mostly rehearsals | `ics` | **Yes** for the concerts feed; skip Teamup |
| **Rain City Soccer** | Five public Google Calendars linked from its own calendar page. The Kickabouts calendar repeats weekly through 12/29 by recurrence rule; others are monthly clinics | `ics` | **Yes.** The best sports feed. The club links the feeds itself, so subscribing is intended |
| **Entre Hermanos, ECSA (softball)** | The Events Calendar, 0 upcoming (off-season). **An empty feed comes back as a 0-byte HTML page, not an empty calendar** | `ics` | **Yes**, seasonal. The importer must read "empty" as no events, not an error |
| **TRACTION** (`tractionpnw.org`, trans community calendar) | The Events Calendar: 280 upcoming, but the list feed returns only 30; the month view returns the rest one month at a time | `ics` with a `{month}` URL | **Ask first.** It's a curated community calendar, effectively an aggregator |
| **PNW Black Pride, Three Dollar Bill Cinema, Queer Social Club** | Squarespace collections. Three Dollar Bill's event markup has a wrong UTC offset but the right instant. Queer Social Club holds 111 events | `squarespace` | **Yes** for PNW Black Pride and Three Dollar Bill. **Ask first** for Queer Social Club (its list is its curation) |
| **Frontrunners** | Weekly runs in prose only. The annual race is on RunSignup's keyless API, but the 2027 date isn't set | none | Hand-entered series. One race a year isn't worth an adapter |
| **Meetup** | Per-group iCal now needs a signed token (403 for everyone else). The API needs Meetup Pro. **The terms forbid automated extraction** | none | **No** (OQ5). Two of our three test groups no longer exist |
| **Eventbrite** | Event markup on pages, but **§13 of the terms bans automated extraction**. The API needs our own OAuth token | none | **No** for pages; the API is a later option (OQ5) |
| **Evvnt** (publisher program) | A keyed JSON API with stable ids and incremental sync, but no city or radius filter, and terms forbid modifying content | none | Later: RT5's publisher signup decides (OQ5) |
| **LeagueApps** (OutLoud, Queer City Sports, ECSA registration) | A per-league API key, issued by each league's admin | none | **Ask each league** for its key. It's read-only and meant for this |
| **Do206** | An upcoming-events sitemap plus event markup, but **the terms ban scraping** | none | **No**, without a partnership |
| **Seattle Quake** | A Google Calendar hidden inside a Wix widget | `ics` once known | **One email** asking for its public calendar address |
| **Pride Sports Seattle** | 403 to everything, with a header reserving text-and-data-mining rights | none | **Ask first** |
| Seattle Pride, the choruses, Gay City, GenPride, Lambert House, Ingersoll, GSBA, ORCA | No feed. Pictures of calendars, prose, a Cloudflare challenge (GSBA) or a never-configured calendar (ORCA) | none | Hand entry, EV5, or ask (GSBA's member calendar can export) |

**Gone (remove from GD4's lists):**
- **The Gay Agenda** has shut down; every URL redirects to a "has been sunset" page.
- **Different Spokes** has no Seattle presence.
- **Team Seattle**'s site was last updated around 2018.

### Aggregators and news (for EV5, not imported here)

- **News RSS for closure monitoring works:**
	- **CHS** (`capitolhillseattle.com/feed/`) holds only about 2 days, so poll every few hours, or use its food-and-drink category feed;
	- **SGN** (`sgn.org/rss/87/News`): non-standard dates, so the RSS reader must be lenient;
	- **Seattle Gay Scene** (`seattlegayscene.com/feed/`): its weekly "where to go" posts are a discovery signal too;
	- **The Stranger**: per-category feeds (`/category/queer/feed/`).
- **EverOut's robots.txt no longer blocks crawlers**, so the brainstorm's note is out of date as far as robots goes. Its terms weren't checked, and it's The Stranger's calendar: ask.
- **Out x Out** (`outxout.com`) has event markup for the recurring nights of the Instagram-only bars. It's an aggregator, so ask before using it.
- **Sapphie Taffy** posts monthly prose roundups. RSS spots a new post; the events inside need EV5, and permission.

### Mainstream venues with queer nights, arts spaces and climbing gyms (25 checked)

| Source | What it publishes | EV6 format | Usable today? |
|---|---|---|---|
| **Gallery Erato** | The same Pan Eros Google Calendar as above (10 future entries located at the gallery) | `ics` | One source with Pan Eros, not two. **Mostly adult and kink education**, so it waits on the 18+ events bucket (OQ9) |
| **Rendezvous / Jewelbox Theater** (`rendezvous.squarespace.com/events`) | Squarespace collection: 19 upcoming. General venue; the drag brunch and a queer holiday show are in it | `squarespace` with an include filter | **Yes** |
| **El Sueñito Brewing** (Wix) | An event-pages sitemap (720 URLs, past included, each with a last-modified date). Every event page has event markup and a per-event ICS. Some events are at its Bellingham taproom | `json_ld_list` over the sitemap, excluding `Bellingham` | **Yes**: Queer Book Club, drag brunch and bingo |
| **Stoup Brewing (Capitol Hill)** | An undocumented JSON endpoint behind its events page: 650 entries about three years ahead, **list entries without a year** | none (OQ6) | No adapter. Board Gayme Night is a stable weekly: a hand-entered series |
| **Phoenix Comics & Games** (Shopify "Calee" app) | Undocumented app JSON: 47 events, recurrence as vendor fields. **Its `start_date_time` is local time with a misleading `Z`**; only `start_date_time_utc` is right | none (OQ6) | No adapter. Queer Geek and XL Bears meetups: hand entry or EV5 |
| **Chop Suey** | Event RSS and a sitemap without show dates. Each event page lists every date as plain HTML, with no event markup | none | No. Flammable Sundays is a stable weekly: a hand-entered series |
| **ArtsWest** | Event markup on show pages with **floating local times** (no offset) | `json_ld` per show page | Possible. No recurring queer night found |
| **Seattle Bouldering Project** (via SweatPals) | Event markup on each SweatPals event page; the host page lists only 6 upcoming links | `json_ld` per page | Partly. See Queer Mountaineers below |
| **The other climbing gyms** (Edgeworks, Half Moon, Castle, Climb NORA, Uplift, Vertical World North) | Booking systems (RedPoint HQ, Approach, RockGymPro). The queer nights appear only as prose or programs. VW North's iCal link answers "Invalid guid" | none | No. **Every gym's queer night is run by Queer Mountaineers**, so the organizer is the source (§8.2) |
| Skylark Cafe, Southgate Roller Rink, Rough & Tumble, Raygun Lounge, Jet City Improv, Intiman, Métier, West Seattle Bowl | HTML only, an empty or stale feed, or ticketing systems with no feed (Salesforce PatronTicket, TicketWeb) | none | No. Southgate's Pride Skate (Wed 21+) is a stable weekly: a hand-entered series |
| **Charlie's Queer Books** | A session-based private API behind its React storefront | none | Ask them |

**Dead or changed:**
- **Great American Casino Tukwila closed on 11/1/2026** (Maverick Gaming), and **its domain now redirects to an unrelated online-casino affiliate site**. Drop the Royal Flush drag show unless it has moved, and never link the old domain.
- **`comettavern.com` is parked for sale.** The Comet appears to be Instagram-only, and **"Caliente Thursdays" wasn't found in any source**.
- Southgate's site works over plain HTTP only. Intiman serves an empty page to non-browsers.

**Climbing-night facts that differ from GD4's rotation:**
- Half Moon's queer climb club is **every Tuesday**, with Queer Mountaineers on the **4th Tuesday**; GD4 says 4th Monday.
- **Edgeworks' Queer Climb Night (2nd Wednesday) is missing** from GD4's list.
- Climb NORA is in Federal Way.
- Vertical World North's site lists no queer night, and Uplift's page shows only a stale date.
- "Castle" is Castle Climbing Club in West Seattle, open since 1/1/2026.

### What the findings mean for the design

1. **Three readers cover everything usable:**
	- **`ics`** reads whole calendars: Google Calendar, The Events Calendar, Teamup.
	- **`squarespace`** reads a Squarespace events collection's own JSON (`?format=json`), the whole list in one request: four bars, Rendezvous and the Squarespace orgs (OQ1, 12/7).
	- **Event markup (JSON-LD) on event pages.** The page list comes from:
		- one page itself (`json_ld`: SimpleTix, Ticket Tailor, ArtsWest);
		- an RSS feed or sitemap whose links are event pages (`json_ld_list`: El Sueñito's Wix sitemap).

	The undocumented one-venue backends (CC's Wix data, Stoup, Phoenix's Calee app) don't justify adapters (OQ6).
2. **Recurrence is unavoidable:**
	- the Google feeds (Pan Eros, Rain City, Club Z) state recurrence as rules, with per-date overrides and exclusions;
	- everything else lists each date separately.
3. **Times arrive in every form:**
	- UTC;
	- a named zone;
	- floating local time;
	- all-day;
	- offsets with and without a colon;
	- one wrong offset on a right instant.

	The rule: **parse every value to an instant, store UTC, and display in Pacific.**
4. **Stable ids are platform-specific:**
	- Google UIDs are stable, but a recurring series shares one;
	- The Events Calendar's ICS UIDs embed the start time, so they change when an event is rescheduled;
	- Squarespace's 24-character item id is the same in its JSON, its per-event ICS and its RSS guid;
	- ticketing pages share one URL across dates.

	Each needs its own key rule (pin-down 5).
5. **Robots and terms decide more than technology does** (OQ1, OQ5). Cloudflare-managed robots files are spreading (Edgeworks, ma.to). They block AI crawlers by name (ClaudeBot, GPTBot) and signal `ai-train=no`. EV6's honest, non-AI user agent is matched on `*`, but **EV5 inherits the question of how an AI scanner identifies itself**. **OQ1 (12/7) draws the line:** EV6 reads what a publisher offers for subscribing or listing (calendar links, Squarespace's events JSON) the way a calendar app would. EV5's scanner reads whole sites, so it follows robots.txt to the letter.
6. **The organizer often beats the venue.** Queer Mountaineers runs the queer night at every climbing gym, so one organizer source replaces seven booking systems. **Many of the best-known nights are stable rituals** (Board Gayme Night, Pride Skate, Flammable Sundays, the climb nights). A hand-entered series (GD4 §4.8) is cheaper than any importer for those.

# Design pin-downs

1. **Deterministic only.** EV6 parses formats; it never guesses. Anything that needs judgment (prose, posters, a page without markup) is EV5's. A source is EV6's when its new **`feed_format`** column is set, whatever its `kind`. `kind` says what the source *is*; `feed_format` says how to *read* it. EV5 skips any source with a `feed_format`.
2. **One door in.** Every imported item goes through EV1's `EventHelper::IngestEvents`, so EV6 gets the same upsert key, the same minor/major change rules and the same outcomes as EV5. New events land **pending** unless the source is trusted (pin-down 10).
3. **Never hold a transaction across the network. Each source's run is an item in a small work queue** (OQ10, honuware's `Work::WorkQueue`):
	1. **Start:** a short transaction adds the item, holding the source id, a copy of what the run needs (URL, format, validators, filters), a sequence id and a deadline (5 minutes, well past a tick's 60-second budget). If the source already has a live item, it's already running, and this run skips it.
	2. **Fetch and parse** from the copy, outside any transaction.
	3. **Finish:** a new short transaction checks that the item is still there with the same sequence id, isn't cancelled, isn't past its deadline, and that the source still exists and is enabled. Only then does it ingest, touch `last_scanned_at_us`, write the `scan_runs` row and remove the item, all in that one transaction. Otherwise it writes only a `scan_runs` row (`cancelled` or `timed_out`) and leaves the events alone.

	One bad source never rolls back another. A crashed or hung run leaves an item behind: the next run takes it over once it's past its deadline (a new sequence id, so the old run's finish fails), and the hourly `cleanup_work_items` job removes any left over (Phase 2).
4. **The import window is now − 1 day to now + 90 days.** Recurrence is expanded only inside it. Entries outside are ignored, so Pan Eros's years of history cost parse time but write nothing.
5. **External keys, by format:**
	- **ICS, one-off:** the UID. For The Events Calendar (its `PRODID` names the plugin), use only the UID's leading id, the part before the first `-`, because the rest is the start and end time and changes on a reschedule.
	- **ICS, one date of a recurring series:** `UID|<that date's original start>`. The original start comes from the override's `RECURRENCE-ID` when there is one, so a moved date keeps its key.
	- **Squarespace:** the 24-character item `id` from the JSON (the same id its RSS guid and per-event ICS carry).
	- **JSON-LD (`json_ld`, `json_ld_list`):** the markup's `@id` when present; otherwise `url|startDate`, because ticketing pages share one URL across dates.
6. **Time rules:**
	- **Every value becomes a UTC instant.** `Z` is UTC. A numeric offset (`-08:00`, `-0800`, `+00:00`) is applied as given.
	- **Floating local time, any `TZID`, and an ICS file's `X-WR-TIMEZONE` all read as Pacific**, through `Events::kEventsTimeZone`. A feed in another zone isn't a King County feed. An unrecognized `TZID` is logged in the run's details, not guessed.
	- **Recurrence expands in local wall-clock time** (honuware's `CalendarDateWallClockToUs` / `LocalDateTokenUs`), so a weekly 7 pm stays 7 pm across a DST change. *11/1/2026 is itself the fall-back day, which the tests use.*
7. **All-day and date-only entries go to the review queue as midnight to midnight** (OQ7, 12/7). The feed has the day but not the hours, and these events often have a presale or a wristband pickup worth listing too. So:
	- the event runs from midnight on its first day to midnight after its last, Pacific. An ICS `DTEND;VALUE=DATE` is already that midnight; a date-only JSON-LD `endDate` is the last day itself; a missing end means one day;
	- it always lands **pending**, even from an `auto_approve` source, with the review note "All day in the feed. Look up the actual hours, and any presale or wristband pickup (add those to the description), before approving.";
	- **a re-import compares only its first day.** While the feed's first day matches the event's start date, the start and end are left alone, so the hours a curator set survive every daily import. A new first day is a major change: the event moves to the new days, midnight to midnight, and goes back to pending with the same note. A changed last day alone isn't caught;
	- each run counts them in its details as `all_day`.

	**Everything else EV6 can't read is skipped, never guessed, and counted per reason in the run's details:**
	- **recurrence rules using parts the expander doesn't support**;
	- entries without a title or start;
	- entries outside the window;
	- entries the source's text filter excludes.
8. **Cancellations.** An entry the feed marks cancelled (ICS `STATUS:CANCELLED`, JSON-LD `EventCancelled`, or a cancelled override of one date) is sent with a new **`cancelled`** flag on `IngestItem`:
	- an approved or pending event goes to **pending** with the review note "Cancelled at the source", which takes it off the public site;
	- a cancelled entry that's new is not created;
	- rejected and archived events stay untouched, as always.
9. **Events that vanish from a feed are reported, not acted on.** After a complete fetch, any future event of the source whose key wasn't seen is listed in the run's details as "missing from the feed." Feeds are often partial (Squarespace's 30-item page, The Events Calendar's 30-item list), so a curator decides (OQ4).
10. **Create-time defaults live on the source, and apply to every ingest door** (EV5 too), only when the item doesn't state them:
	- **Venue:** the item's location name is matched to a venue by exact, case-insensitive name. Without a match, the source's own `venue_id` is used, else no venue, with the text kept as `location_text`. This is how Kremwerk's one feed puts each event in the right one of its three rooms.
	- **Categories and scene tags:** a new event with none stated takes the source's `default_category_slugs` / `default_scene_tag_slugs`. Unknown slugs are dropped and reported, as EV1 already does.
	- **Series:** a new event with no stated series joins the series *at its venue* whose normalized title matches. Normalizing lowercases, drops punctuation and emoji, and collapses spaces, so "Karaoke Every Monday!!! " finds "Karaoke every Monday."
	- **Trusted sources:** a new event from a source with `auto_approve` lands **approved**, with the review note "Auto-approved: trusted feed" and no reviewer. A major change keeps it approved. Default off (OQ3).

	Because these apply only at creation, a curator's later edit to an event's categories or series survives every re-import.
11. **Polite fetching:**
	- **robots.txt is honored for every page EV6 reads**: RSS feeds, sitemaps and event pages, in the `json_ld` and `json_ld_list` formats (OQ1). It's read once per host per run and matched on our product token and `*`, with `Allow`/`Disallow` longest-match and the `*` and `$` wildcards. A `Crawl-delay` is honored.
	- **A subscription calendar (`ics`) is fetched the way a calendar app fetches it, with no robots check.** These are links publishers offer precisely so calendar apps can subscribe: Google's "public address in iCal format", The Events Calendar's export, a club's own "subscribe" link. `calendar.google.com`'s robots.txt is `Disallow: /`, which is aimed at crawlers of its web pages. Honoring it would refuse every Google calendar, including the ones Rain City links on its own page for subscribing. **The admin rule that goes with it:** an `ics` source is a whole-calendar subscription link the publisher offers. Never use one-event export links, such as Squarespace's per-event `?format=ical`. They cost one request per event, and the collection's JSON already holds the whole list.
	- **A Squarespace events list (`squarespace`) is read from the collection's JSON, in one request, unless the site's robots.txt names our crawler** (OQ1, 12/7). Only a group whose `User-agent` is our product token counts. If it disallows the collection's `?format=json`, the run is `robots_disallowed`. The rest of the file doesn't apply to this one request:
		- the `*` lines Squarespace writes on every site it hosts, which disallow `?format=json` and `?format=ical`;
		- the named AI-crawler groups (`GPTBot`, `ClaudeBot` and the like), which aren't us.

		Squarespace owners can't edit robots.txt; they get two checkboxes, "hide from search engines" and "block AI crawlers." So a venue's real way to opt out is telling us. A curator then disables the source, and RT5's outreach says so. EV5 never reads a `squarespace` source (it skips any source with a `feed_format`), so this can't reach the AI scanner.
	- **A source with a recorded `feed_permission_note`** (who said yes, and when) skips the robots check. That's the only other override.
	- **Limits:**
		- one request per second per host;
		- at most 50 requests per source per run;
		- a 20-second timeout per request;
		- a 10 MB response cap;
		- compressed transfer accepted.
	- **Conditional GET:** the feed's `ETag` / `Last-Modified` are stored on the source and sent back as `If-None-Match` / `If-Modified-Since`. A 304 is a cheap "not modified" run.
	- **The User-Agent** names us (`CommunityFinderFeeds/1.0`, renamed when the brand is final) with a contact URL from the app's secret defaults.
12. **The URL guard (server-side request forgery).** Feed URLs are admin-entered, but the server fetches them, so a bad URL must not reach the server's own network:
	- `http`/`https` only;
	- no private, loopback, link-local or cloud-metadata addresses (`10/8`, `172.16/12`, `192.168/16`, `127/8`, `169.254/16`, `100.64/10`, `::1`, `fc00::/7`, `fe80::/10` and their IPv4-mapped forms), **checked against the address actually connected to**, which closes DNS rebinding. That's honuware's `webOnly`, already built;
	- redirects are followed by EV6 itself, at most 3 hops, each re-checked.
13. **Budgeted runs.** One import run (one job tick) handles due sources until **60 seconds** have passed, then returns; the rest are due on the next tick.
	- **A feed source is due** once its `last_scanned_at_us` is older than the admin setting **`feed_import_interval_hours`** (default **24**, daily; OQ11) less one hour, the job's tick, so a daily read doesn't slip an hour later each day. Feeds import on that interval whatever their volatility tier. A feed is one cheap request, and the tier is EV5's cost control.
	- **The list path (`json_ld_list`) costs one request per event page.** So it reads new links on the interval, re-reads known future events on the source's tier, and skips links that are clearly past. A sitemap's old `lastmod` is enough to tell, with no fetch. A sitemap is walked newest-`lastmod` first, so El Sueñito's 720 URLs don't eat the request cap.
	- **The job's shape.** This is the first scheduled job that can't run inside one transaction: it fetches over the network, with each source a work-queue item between two short transactions (pin-down 3). The scheduler waits for each `POST` to return, so the 60-second budget also bounds how long the helper waits. The endpoint returns counts (sources run, totals per outcome) like EV4's jobs, logged server-side the same way (OQ10).
14. **How a test or a walkthrough gets a feed, with the guard left on** *(12/22)*. `webOnly` refuses `127.0.0.1` and every other private address, so a feed served beside the slot can't be read, and it shouldn't be. Instead:
	- the fetcher answers addresses ending `.stand-in.test` from pages compiled into the program, before any connection is made. `.test` is a reserved ending that no real site can have;
	- this works only when the site isn't in production mode. A live site refuses such an address;
	- every other address still goes through the real client with `webOnly` on. There's no switch that loosens the guard;
	- a changed feed is a second address with the same UIDs, which the walkthrough types into the source;
	- it needs no environment variable and no file, because a slot's server runs in a container that sees only the build.

	This is honuware's own pattern for sign-in providers (`HONUWARE_STAND_IN_SIGN_IN`), except that its key is the address.

# Scope

**In:**
- the `event_sources` feed columns and the shared `scan_runs` table;
- the readers (calendar files, Squarespace, event markup, RSS/Atom/sitemap lists), the robots check and the fetcher, as a library with no database that EV5 shares;
- the importer, the create-time ingest rules, and cancelled and all-day entries;
- **Import now** and each source's recent runs, for curators;
- the daily job, its settings, the run history and the failure alert;
- stand-in feeds and test helper commands, so all of it can be walked with no internet.

**Out:**
- **the AI scanner and the verifier (EV5)**, including the closure-news monitors. The RSS reader is built here and reused there;
- **18+ events** (OQ9): [[Bucket EV7 — 18+ events]]. Pan Eros waits for it;
- **entering the real sources:** `GD4 3` loads them, and turning them on is in "Your steps";
- **Meetup, Eventbrite, Evvnt, LeagueApps and Do206** (OQ5; see "Saved for later");
- adapters for one venue's undocumented data (CC's, Stoup, Phoenix; OQ6). Their nights are hand-entered;
- a public "all day" display (pin-down 7);
- acting on vanished events (pin-down 9);
- outbound feeds (EV2 has them).

**Saved for later** (OQ5, 12/7: "make a note and save for later"). None of these is in EV6. Each says what would bring it back:
- **Eventbrite:** an API adapter with our own OAuth token, as its own small bucket, once EV3 submissions show organizers there want it. Its pages are off limits (§13 of its terms).
- **Meetup:** only through Meetup Pro's API, which is paid. Its terms forbid reading the pages, and per-group iCal now needs a signed token.
- **Evvnt:** RT5 signs up as a publisher and measures what it would add. It has no city filter.
- **LeagueApps:** each league's read-only key (OutLoud, Queer City Sports, ECSA), asked for in "Your steps". With the keys, an adapter is small.
- **Do206:** only through a partnership; its terms ban scraping.
- **Until then,** organizers on these platforms submit through EV3.

# Already built

The honuware half, ledger item **H14**, merged on 12/17 as `72a16c9` (PR #1). CommunityFinder's pin is still `6a252e5`, which doesn't have it. `PL5 2` moves the pin.

- [x] **Safe fetch options on `Http::HttpRequest`** (`foundation/util/http/http_client.h`): `timeoutMilliseconds`, `connectTimeoutMilliseconds`, `maxResponseBytes` (counted after decompression), `acceptCompressed` and `webOnly`. Redirects are never followed.
	- `webOnly` allows `http` and `https` only. After DNS and before sending anything, it checks the address actually connected to, and refuses with "Refused to fetch …: `<address>` is not a public internet address". The rule is `Http::IsPublicInternetAddress`.
- [x] **A job handler with no open transaction:** `Endpoints::PostScheduledJobWithDatabase` (`platform/endpoints/scheduled_job_handler.h`). Its runner gets a `TransactionProvider&`. The 401/403 gate and the `[scheduled_job] event=job_ran` log line are the same as `PostScheduledJob`'s.
- [x] **The work queue:** `Work::WorkQueue` (`Start`, `Finish`, `Cancel`, `DeleteExpired`, `List`) over the framework table `work_items` (migration `0007_work_items`).
	- `Start` returns nothing while the key's item is live. It takes over an item that's past its deadline, or cancelled, with a new sequence id.
	- `Finish` is true only for the same sequence id, still running, inside its deadline. It deletes the item in the caller's transaction.
- [x] **Tests:** 25 new ones in honuware. Its suite passed on both platforms on 12/14: Windows 2210, Linux 2210.
- [x] **The ledger entry** in [[Setting up the project]].

# Implementation plan

Three phases. Phases 2 and 3 each need only Phase 1, so they can run side by side.

*Older notes in this doc and in EV5 cite the numbered sections this plan replaced: §1 is "Already built"; §2, §3, §4.1, §4.5–4.9, §5.2 and §7 are Phase 1; §4.10, §5.1, §5.4 and §6 are Phase 2; §4.2–4.4 are Phase 3, except the Squarespace reader (Phase 1); §8 and the live parts of §9 are "Your steps" and `GD4 3`.*

### Phase 1 — The feed engine and Import now

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), main.cpp (adds) · migration: app · depends on: PL5 1, PL5 2

A curator opens an event source, says it's a calendar feed or a Squarespace events list, and presses **Import now**. Its events for the next 90 days land in the review queue with the right venue, series and tags. The page shows what each run did. Nothing imports on its own until Phase 2. Only a source with **How to read its feed** set can be imported.

#### 1.1 Schema
- [ ] `event_sources` gains these columns (constants in `db_schema/event_sources.h`):

	| Column | Type | Default | Meaning |
	|---|---|---|---|
	| `feed_format` | TEXT NULL, CHECK in (`ics`, `squarespace`, `json_ld`, `json_ld_list`) | NULL | How to read it. NULL means it isn't a feed |
	| `feed_permission_note` | TEXT NOT NULL | `''` | Who allowed reading past robots.txt, and when |
	| `include_text` | TEXT NOT NULL | `''` | Case-insensitive pieces separated by a vertical bar, matched against title and location. Empty keeps all |
	| `exclude_text` | TEXT NOT NULL | `''` | The same, applied after include |
	| `default_category_slugs` | TEXT NOT NULL | `''` | Comma-separated, for new events that state none |
	| `default_scene_tag_slugs` | TEXT NOT NULL | `''` | The same |
	| `auto_approve` | BOOLEAN NOT NULL | false | A trusted source (pin-down 10) |
	| `feed_etag`, `feed_last_modified` | TEXT NOT NULL | `''` | Validators for a conditional GET, written by the importer |

- [ ] New table `scan_runs` (`db_schema/scan_runs.{h,cpp}`), created after `event_sources` and shared with EV5:
	- `id`; `source_id`, FK to `event_sources`, ON DELETE CASCADE;
	- `kind`, CHECK in (`feed_import`, `ai_scan`, `verify`). EV5's two are allowed now, so EV5 needn't change the CHECK;
	- `started_us`, `finished_us`;
	- `outcome`, CHECK in (`ok`, `not_modified`, `fetch_failed`, `robots_disallowed`, `parse_failed`, `partial`, `cancelled`, `timed_out`);
	- `http_status` (nullable);
	- `items_seen`, `created_count`, `updated_count`, `unchanged_count`, `pending_again_count`, `skipped_count`, all default 0;
	- `error_text`, and `details`: JSON text with the skip reasons and counts, the `all_day` count, ignored slugs, unrecognized time zones and keys missing from the feed;
	- an index on (`source_id`, `started_us`).
- [ ] An idempotent app migration adds the columns and the table to an existing database. A second run changes nothing.
- [ ] `create_app_tables.cpp`: creation order and admin labels. `scan_runs` is read-only in Manage Data.
- [ ] `record_references.cpp`: a source's delete check doesn't count its runs as a reason to refuse. They go with it.
- [ ] Tests: each CHECK refuses an unknown value; deleting a source deletes its runs; the migration run twice on a database made without it.

#### 1.2 Table helpers
- [ ] `EventSources::UpdateFeedValidators(id, etag, lastModified)`.
- [ ] `ScanRuns` (`table_helpers/scan_runs.{h,cpp}`): `Insert`, and `ListForSource(sourceId, limit)` newest first.
- [ ] Tests for each.

#### 1.3 Business logic: the fetch library
A library with no database dependency, `business_logic/feeds/fetch/`, because EV5's worker links it. It may link honuware's foundation and nothing above it. The parsers are pure functions: text in, items and skip reasons out.

- [ ] Register `communityfinder_feed_fetch` in `cmake/honuware_layering.cmake`, allowed to link only `honuware_foundation`. `communityfinder_core` may link it. The Pacific zone name is passed in, or moves down to it, since `Events::kEventsTimeZone` lives in core.
- [ ] **`ics_parser`** → `ParsedFeed { items, skips, warnings }`:
	- lines: unfolding (CRLF or a bare LF, then a space or tab), property parameters, and unescaping of `\,` `\;` `\n` `\\`;
	- `VEVENT` only; a nested `VALARM` is ignored;
	- `DTSTART` with `DTEND` or `DURATION`. `VALUE=DATE` marks the item all-day (pin-down 7). Times follow pin-down 6;
	- `SUMMARY` with HTML entities decoded; `DESCRIPTION` as plain text, tags stripped, cut at 4,000 characters; `URL`; `LOCATION`; `STATUS:CANCELLED`;
	- an empty body, or an empty HTML page, is an empty calendar and not an error;
	- `RRULE` with `FREQ` of DAILY, WEEKLY, MONTHLY or YEARLY, plus `INTERVAL`, `COUNT`, `UNTIL`, `BYDAY` (with ordinals like `1SA` and `-1FR` in a monthly rule), `BYMONTHDAY` and `BYMONTH`. Any other part skips that series, and the skip reason names the part;
	- `EXDATE` (comma lists and `TZID` too), single-date `RDATE`, and `RECURRENCE-ID` overrides. A cancelled override marks that one date cancelled;
	- expansion is in Pacific wall-clock time, inside the window only (pin-down 4);
	- keys follow pin-down 5.
- [ ] **`squarespace_reader`**: one read of `<collection>?format=json`. It maps `upcoming[]`'s `id` (the key), epoch-millisecond times, `title` (trimmed, spaces collapsed), `fullUrl`, `excerpt` and `location.addressTitle`. A list of exactly 30 items records the warning "The list may be cut off at 30".
- [ ] **`robots_policy`**: parse, pick the group (our token, else `*`; or our token only, for `squarespace`), longest-match `Allow`/`Disallow` with `*` and `$`, and `Crawl-delay`. A 404 allows everything. A 5xx refuses for this run. It also returns the file's `Content-Signal` lines, for EV5.
- [ ] **`feed_fetcher`**, over `Http::HttpClient`, with pin-down 11's limits:
	- every request sets `webOnly`, `acceptCompressed`, a 20-second timeout and a 10 MB cap;
	- robots per format: page formats use our group or `*`; `squarespace` only a group that names us; `ics` has no check; a non-empty `feed_permission_note` skips the check;
	- one request per second per host (the clock and the sleep are injectable), and 50 requests per source per run;
	- `If-None-Match` and `If-Modified-Since` from the stored validators. A 304 ends the run as `not_modified`;
	- a 3xx is followed up to 3 hops, each a fresh guarded request;
	- an `ics` address containing `{month}` is fetched once per month of the window, as `YYYY-MM`;
	- the user agent is `CommunityFinderFeeds/1.0` with the site's own address (`Secrets::kWebsiteAddress`) as the contact link.
- [ ] **`stand_in_sites`** (pin-down 14): an `Http::HttpClient` that wraps the real one. It answers hosts ending `.stand-in.test` from pages compiled into the program, and never opens a connection for them. It's active only when `Secrets::kServerProductionMode` is off. In production, such an address fails with "Stand-in addresses don't work on a live site". Every other host goes to the real client, with `webOnly` still on.
	- Dates are worked out from `Util::NowUs()`, anchored on next week's Monday, so they're always upcoming and don't move between two runs on one day.
	- `https://feeds.stand-in.test/weekly.ics`: "Stand-In Trivia", Tuesdays 7–9 pm, `COUNT=4`, location `The Lantern Room`;
	- `/weekly-changed.ics`: the same UIDs, with the first date an hour later and the second cancelled;
	- `/festival.ics`: "Stand-In Street Festival", three all-day days;
	- `/venue-events`: a Squarespace list of three, in `Driftwood Hall`, `The Lantern Room` and `The Basement` (no such venue);
	- `/broken.ics`: HTTP 500;
	- `https://closed.stand-in.test/venue-events`: the same list, on a host whose robots.txt has a group naming `CommunityFinderFeeds` with `Disallow: /`.
- [ ] Tests, `ics_parser`: folding and unescaping; `Z`, `TZID` and floating times; all-day for one day, for three days and with no `DTEND`; a weekly 7 pm series across the 11/1/2026 fall-back; first Saturday; last Friday; `COUNT` and `UNTIL`; an `EXDATE`; a moved date that keeps its original key; a cancelled override; `BYSETPOS` skipped by name; the window's edges; The Events Calendar's UID rule; an empty HTML body; 5,000 entries under a time bound.
- [ ] Tests, the rest: a Squarespace title with extra spaces and the 30-item warning; Squarespace's default robots file refuses `?format=json` under `*` but allows it in token-only mode; an empty `Disallow:`; the `*` and `$` wildcards; every refusal (a scheme, a private address, a redirect to a private address, robots); 304; the hop limit; the request cap; pacing; stand-in hosts answered with production off and refused with it on.
- [ ] No test touches the network. Requests go through honuware's `Http::Test::TestHttpClient` or the stand-in sites. Fixtures use made-up names.

#### 1.4 Business logic: importing
- [ ] **`feed_importer`** (`business_logic/feeds/`), `ImportSource(transactionProvider, sourceId, nowUs, optional documentText)`:
	- it follows pin-down 3: `WorkQueue::Start` (kind `feed_import`, key the source id, 5-minute deadline) in one short transaction; fetch and parse with none open; then one finishing transaction with `WorkQueue::Finish`, `IngestEvents`, `TouchLastScanned`, `UpdateFeedValidators` and the `scan_runs` row;
	- when `Finish` says no, only a `cancelled` or `timed_out` run is written. A source deleted meanwhile writes nothing;
	- the text filters run before ingest;
	- after a complete fetch, future events of this source whose keys weren't seen are listed in `details` as missing. Nothing happens to them (pin-down 9);
	- `documentText` parses given text instead of fetching.
- [ ] **`EventHelper` ingest rules** (pin-downs 7, 8 and 10). `IngestItem` gains `cancelled`, `allDay` and `locationName`:
	- a cancelled entry sends an approved or pending event to `pending` with the note "Cancelled at the source" (outcome `cancelled_to_pending`). A new cancelled entry isn't created (`skipped_cancelled`). Rejected and archived events are untouched;
	- an all-day entry is always pending, with pin-down 7's note. A re-import compares only its first day, so a curator's hours survive;
	- only when the event is new: an exact, case-insensitive venue name match, else the source's venue; the source's default categories and scene tags when the item has none; a series at that venue whose normalized title matches; and `auto_approve`, with the note "Auto-approved: trusted feed" and no reviewer. A trusted source's later changes stay approved.
- [ ] Tests, importer: a full run; a failed run writes its row and no events; a source with a live work item is skipped; a cancelled item, and one taken over after its deadline, write only their run rows; a source disabled mid-run writes no events; no transaction is open during the fetch; filters; `documentText`.
- [ ] Tests, ingest: each create-time rule fires only on creation, and a curator's edit survives a re-import; the right room, then the fallback; cancelled approved, cancelled new, cancelled rejected; auto-approve on a new and on a moved event; all-day stays pending even with auto-approve; hours kept on the same first day; a new first day moves it and sends it back to pending; unknown default slugs reported.

#### 1.5 Endpoints
- [ ] `POST /api/admin/event_sources/<int>/import` (`manage_events`). It imports that source now, due or not, within 60 seconds, and returns the run. A source already running answers 200 with `"already_running": true`.
	- 401 signed out; 403 without the permission, checked before the 404 for an unknown source.
	- 400 with "This source has no feed to read" when `feed_format` is empty, "This source is turned off" when it's disabled, and "This format isn't read yet" for `json_ld` and `json_ld_list` until Phase 3.
- [ ] `GET /api/admin/event_sources/<int>/scan_runs?limit=` (`manage_events`), newest first, default 10, at most 50.
- [ ] `POST /api/admin/ingest_events` accepts optional `cancelled` and `all_day`, and its `counts` include the two new outcomes.
- [ ] Both routes are anchored in `web_app.cpp` and listed in `app_permission_matrix_test.cpp`. Tests call `ThreadPool::Shutdown()` before reading the database.

#### 1.6 UI and test helper
- [ ] The **Event sources** editor (`/admin/edit/event-sources`, `curation-kinds.ts`) gains, in this order:
	- **How to read its feed**: "It has no feed", "Calendar subscription (ICS)", "Squarespace events page". The hint under it: "Use the calendar's own subscribe link, or the address of the Squarespace events page.";
	- **Only events that mention**, and **Leave out events that mention** (hint: "Separate several with |");
	- **Categories for new events** and **Scenes for new events** (comma-separated slugs, with the hint naming where the lists are);
	- **Trust this source** (hint: "New events are listed without review. All-day events still wait for you.");
	- **Permission to read it** (hint: "Who said yes, and when. Leave it empty unless they did.").
- [ ] An unknown slug in the two lists is refused on save with "There's no category called …" or "There's no scene called …".
- [ ] Below the form, on a saved source with a feed, a **Feed** panel (`feed-import-panel`): an **Import now** button, disabled while it runs or while the form has unsaved changes; the result in words, like "Read 4 events: 4 new"; and **Recent runs**, the last 10, each with its time, result and counts, opening to show the skip reasons. With none: "Not read yet."
	- Failures read as sentences: "The site didn't answer (500)", "The site asks us not to read this page", "That address isn't on the public internet", "Already being read. Try again in a moment."
- [ ] The review queue's **Details** shows a **Review note** line when an event has one. Today it doesn't, and all-day and cancelled events depend on it.
- [ ] The offline mock answers the import and the run list. Specs: the panel's states, the refused slug, the review note.
- [ ] Test helper commands, with every new flag declared in `test_helper/main.cpp`: `create-feed-source --name --format --url [--venue_id]`, `import-feed --source_id [--file]`, `list-scan-runs [--source_id]`, `list-work-items` and `cancel-work-item --id`. Tests: `--file` over a small fixture makes pending events; a second run is all unchanged; an unknown id says so.

#### 1.7 Walkthrough
On a blank slot database. Run the test helper's `populate_sample_data` first: `slot-server.mts helper <slot folder> --command=populate_sample_data`. The feeds are the stand-in sites inside the server, so nothing leaves the slot. Mason's window is signed in as the first seeded administrator.

**Part A: a calendar feed**
- A1. In Mason's window, open `/admin/edit/event-sources` and add a source: **Name** `Stand-in calendar`, **Address** `https://feeds.stand-in.test/weekly.ics`, **Kind** "Calendar feed (ICS)", **How to read its feed** "Calendar subscription (ICS)". Save it.
  - Expect: The source's page shows a **Feed** panel that says "Not read yet."
- A2. Click **Import now**.
  - Expect: The panel says it read 4 events and all 4 are new.
  - Expect: **Recent runs** has one run.
- A3. Open `/admin/events`.
  - Expect: "Stand-In Trivia" is waiting for review, with The Lantern Room as its venue.
- A4. Approve its first two dates, then open `/events` and look at next week.
  - Expect: "Stand-In Trivia" is listed on Tuesday at 7:00 PM.
- A5. Go back to the source and click **Import now** again.
  - Expect: The panel says nothing changed. No event was added twice.
**Part B: the feed changes**
- B1. Change **Address** to `https://feeds.stand-in.test/weekly-changed.ics`, save, and click **Import now**.
  - Expect: The panel says two events went back to review.
- B2. Open `/admin/events` and open **Details** on each "Stand-In Trivia" that came back.
  - Expect: One starts at 8:00 PM, with a review note that its date changed.
  - Expect: The other's review note says "Cancelled at the source".
**Part C: all-day events and Squarespace**
- C1. Add a source for `https://feeds.stand-in.test/festival.ics` with **Trust this source** ticked, and import it.
  - Expect: "Stand-In Street Festival" is in the review queue, not on `/events`.
  - Expect: Its review note asks for the actual hours.
- C2. Add a source for `https://feeds.stand-in.test/venue-events`, **Kind** "Venue's website", **How to read its feed** "Squarespace events page", and import it.
  - Expect: Three events are waiting. Two have the venues Driftwood Hall and The Lantern Room. The third has no venue and shows "The Basement" as its location.
**Part D: refusals**
- D1. Point a source at `https://closed.stand-in.test/venue-events` as a Squarespace page and import it.
  - Expect: The panel says the site asks us not to read this page.
- D2. Point it at `http://127.0.0.1/weekly.ics` as a calendar and import it.
  - Expect: The panel says that address isn't on the public internet.
- D3. Point it at `https://feeds.stand-in.test/broken.ics` and import it.
  - Expect: The panel says the site didn't answer, and the page still works.
**Part E: at phone size (390×844)**
- E1. Open the stand-in calendar's source page.
  - Expect: The form, **Import now** and **Recent runs** fit with no sideways scrolling.

#### 1.8 Decisions
- Stand-in feeds are answered inside the program for `.stand-in.test` addresses, and only off production. The private-address guard is never loosened, even for a test (setting: production_mode_on, an existing setting).
- "Trust this source" is off for every source (setting: `event_sources.auto_approve`, default off; EV6 OQ3).
- One page per source shows its runs. There's no separate runs table to browse until Phase 2 (setting: none, an engineering choice).
- Formats read from event pages wait for Phase 3, so this phase fits one session (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*IcsParser*:*SquarespaceReader*:*RobotsPolicy*:*FeedFetcher*:*StandInSites*:*FeedImporter*:*ScanRuns*:*EventHelper*` passes. The tests cover the lists in 1.3 and 1.4.
- C3 *(judge, hard)* No feed address, redirect or stand-in path can make the server request a private address. Every real request has `webOnly` on, every redirect hop is a new guarded request, and the stand-in sites can't answer in production.
- C4 *(judge, hard)* No database transaction is open while a feed is fetched, and a run that lost its work item writes no events.
- C5 *(judge)* A curator's edits to an imported event's venue, tags, series and all-day hours survive the next import.
- C6 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*PermissionMatrix*:*PublicRoutes*` passes
- C7 *(command)* The latest walkthrough run's Expects all held.
- C8 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — The nightly job, settings and run history

**Touches:** repos: communityfinder · hot files: communityfinder_job_catalog.cpp (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), main.cpp (adds) · migration: none · depends on: EV6 1

Every feed is read once a day without anyone clicking. A curator turns this on with **Read feeds automatically** on Event settings, which is off by default, and chooses how often. One page shows every run, and a feed that keeps failing emails the admins once.

#### 2.1 Schema
- [ ] No new table or column.

#### 2.2 Table helpers
- [ ] `EventSources::ListDueFeedSources(nowUs, staleBeforeUs, limit)`: enabled, `feed_format` set, `url` not empty, and never read or read before `staleBeforeUs`. Never-read first, then oldest.
- [ ] `ScanRuns::ListRecent(filter, limit, offset)`, `CountTrailingFailures(sourceId)` (runs in a row that aren't `ok`, `not_modified` or `partial`; `cancelled` and `timed_out` are ignored) and `DeleteOlderThan(cutoffUs)`.
- [ ] Tests: due, not due, disabled, no address, never read, the order; a streak broken by `not_modified`.

#### 2.3 Business logic
- [ ] `feed_settings` (`LoadFeedSettings`, `SaveFeedSettings`), in the shape of `past_event_settings`. A missing or bad value reads as the default:
	- `feed_import_enabled`, default **false**;
	- `feed_import_interval_hours`, default **24**, 1 to 168;
	- `scan_runs_keep_days`, default **180**, 30 to 730.
- [ ] `ImportDueFeeds(transactionProvider, nowUs, budget)`: sources due at the interval less one hour (pin-down 13), one at a time, until 60 seconds have passed. The rest wait for the next tick. One source's failure doesn't stop the others. With the setting off it does nothing and says so in its counts.
- [ ] The third failure in a row for a source raises one admin alert, "The feed for `<source>` has failed 3 times in a row". The fourth raises none. After a success, a new streak can alert again.
- [ ] `Jobs::RunScheduledJob` gains a sibling for jobs that open their own transactions, and `import_event_feeds` runs through it from both the endpoint and the test helper's `run-job`.
- [ ] Two ordinary jobs: `cleanup_scan_runs` (deletes runs older than `scan_runs_keep_days`) and `cleanup_work_items` (`WorkQueue::DeleteExpired`).
- [ ] The job catalog: `importEventFeedsSeconds` defaults to **3600**, and its flag's help drops "Reserved". `--cleanup_scan_runs_interval` is 86400 and `--cleanup_work_items_interval` is 3600. `run_event_scan` is left alone; EV5 removes it.
- [ ] Tests: the settings' defaults, ranges and bad stored values; read 23½ hours ago is due at the default and 22 hours ago isn't; the budget stops early and the next run goes on; one bad source among two; exactly one alert; the switch off; the catalog's defaults, and each job dropped at 0; each job's count keys on an empty database.

#### 2.4 Endpoints
- [ ] `POST /api/admin/import_event_feeds` (`run_scheduled_jobs`) through `PostScheduledJobWithDatabase`. It returns counts like `{"sources_run": 3, "ok": 2, "fetch_failed": 1, "created": 14}`. With nothing due, `sources_run` is 0.
- [ ] `POST /api/admin/cleanup_scan_runs` and `POST /api/admin/cleanup_work_items` (`run_scheduled_jobs`).
- [ ] `GET` and `PUT /api/admin/feed_settings`, with the same access as `/api/admin/past_event_settings`. Out of range is 400 with the field's name.
- [ ] `GET /api/admin/scan_runs?source_id=&outcome=&limit=&offset=` (`manage_events`), newest first, 50 a page.
- [ ] All are anchored and in the permission matrix. `scheduled_job_routes_test.cpp` covers the three jobs.

#### 2.5 UI and test helper
- [ ] A **Feed imports** card on Event settings (`/admin/events/settings`): the **Read feeds automatically** checkbox, "Read each feed every [24] hours", "Keep the run history for [180] days", and a link to the run history. It has a mock store and shows range errors by the field.
- [ ] **Feed runs**, `/admin/events/feed-runs`, for people who manage events: every run with its source, time, result and counts, filtered by source and by "Problems only". A row opens to its details. Empty: "No feeds have been read yet." The source's **Recent runs** panel links here.
- [ ] A line at the top of the page says "Feeds aren't being read automatically" with a link to the settings while the switch is off.
- [ ] Test helper: `age-source --source_id --hours_ago` moves `last_scanned_at_us` back. `run-job` runs all three jobs.
- [ ] Specs for the card and the page.

#### 2.6 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`. Make two sources with the test helper: `--command=create-feed-source --name="Stand-in calendar" --format=ics --url=https://feeds.stand-in.test/weekly.ics`, and the same with `--name="Broken calendar"` and `/broken.ics`. Set `admin_alerts_recipient` to any test address with `set_secret`. Mason's window is signed in as the first seeded administrator.

**Part A: off until someone turns it on**
- A1. Run `--command=run-job --name=import_event_feeds`. In Mason's window, open `/admin/events/feed-runs`.
  - Expect: The page says no feeds have been read yet.
  - Expect: It also says feeds aren't being read automatically.
- A2. Follow the link to Event settings. In **Feed imports**, type `200` for the hours and save.
  - Expect: The card says the number must be from 1 to 168.
- A3. Put `24` back, tick **Read feeds automatically**, and save.
  - Expect: The card says it's saved, and it's still ticked after a reload.
**Part B: the job**
- B1. Run the job again and reload `/admin/events/feed-runs`.
  - Expect: Two runs: "Stand-in calendar" read 4 events, and "Broken calendar" didn't answer.
- B2. Run the job once more and reload.
  - Expect: Still two runs. Neither source is due yet.
- B3. Run `age-source` with 25 hours for the stand-in calendar's id, run the job, and reload.
  - Expect: A third run for "Stand-in calendar", with nothing new.
**Part C: a feed that keeps failing**
- C1. Open the "Broken calendar" source and click **Import now** twice. Then run `--command=run-job --name=notify_admin_alerts` and look in the mail sink.
  - Expect: One email says the feed for "Broken calendar" has failed 3 times in a row.
- C2. On **Feed runs**, choose **Problems only**.
  - Expect: Only "Broken calendar" runs are listed.
**Part D: at phone size (390×844)**
- D1. Open `/admin/events/feed-runs`.
  - Expect: The runs read as stacked rows with no sideways scrolling.

#### 2.7 Decisions
- Automatic reading is off until someone turns it on, so loading a list of sources never starts fetching other people's sites by itself (setting: `feed_import_enabled`, default off).
- Each feed is read daily (setting: `feed_import_interval_hours`, default 24; EV6 OQ11).
- Run history is kept half a year (setting: `scan_runs_keep_days`, default 180).
- A failing feed alerts at three failures in a row (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*FeedSettings*:*FeedImporter*:*ScanRuns*:*EventSources*:*ScheduledJob*:*JobCatalog*` passes. The tests cover the list in 2.3.
- C3 *(judge, hard)* With `feed_import_enabled` off, no scheduled path makes a request to any source. With it on, one slow or broken source can't stop the others or hold a transaction open.
- C4 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*PermissionMatrix*:*PublicRoutes*` passes
- C5 *(command)* The latest walkthrough run's Expects all held.
- C6 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — Feeds read from event pages

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: EV6 1

Two more kinds of source can be imported: a page whose code describes its events (schema.org event markup, as ticketing pages have), and a sitemap or RSS list whose links are such pages. That covers Le Faux's show page and El Sueñito's sitemap. It also builds the RSS reader that EV5's news monitors use.

#### 3.1 Schema
- [ ] No change. Phase 1's `feed_format` already allows `json_ld` and `json_ld_list`.

#### 3.2 Business logic
All in Phase 1's fetch library, with no database.
- [ ] **`json_ld_extractor`**: finds every `<script type="application/ld+json">` block, parses it with `Json::Value`, and walks objects, arrays and `@graph`. It keeps any `@type` ending in `Event`, and maps `name`, `startDate`, `endDate`, `url`, `description`, `location.name`, `eventStatus` (`EventCancelled`) and `@id`.
	- Dates: ISO with `Z`, `±HH:MM` or `±HHMM`, or no offset (Pacific). A date-only value is all-day. Anything that isn't ISO is skipped and counted.
	- Keys: `@id`, else `url|startDate` (pin-down 5).
- [ ] **`link_list_reader`**: RSS 2.0, Atom and sitemaps, as a small tag scanner that handles entities and CDATA (there's no XML library). It returns the id, link, title, summary and date. RSS dates may be RFC 822, ISO or JavaScript's `Date.toString()` form. A missing guid falls back to the link.
- [ ] **`page_list_adapter`** (`json_ld_list`): read the list, drop links whose sitemap `lastmod` is older than the window, walk a sitemap newest first, then fetch each remaining page and extract it.
	- New links are read every run. Pages of known future events are read again on the source's **Re-check cadence**.
	- The run stops at the 50-request cap or the time budget, as `partial`. A partial run never reports missing events.
- [ ] Both formats honor robots.txt fully, unless the source has a permission note.
- [ ] The stand-in sites gain `https://pages.stand-in.test/show` (event markup with two dates sharing one address, and one unreadable date), `/sitemap.xml` (three event pages, one of them long past) and a robots.txt that allows both and disallows `/private/`.
- [ ] Tests, extractor: several events in a page; `@graph`; two dates sharing an address get different keys; `-0800`; a wrong offset on a right instant; `Nov 02, 2026` skipped; a date-only start with and without a date-only end; one broken block among good ones.
- [ ] Tests, lists: RSS, Atom, a sitemap, the JavaScript date form, a CDATA title, a missing guid; the past link skipped; the cap on a long sitemap; robots refusing one page while the others are read.

#### 3.3 Endpoints
- [ ] No new route. `POST /api/admin/event_sources/<int>/import` now accepts the two formats, and "This format isn't read yet" is gone.

#### 3.4 UI
- [ ] **How to read its feed** gains "Event details in the page" and "A list of event pages (sitemap or RSS)", with the hint "Use the page's own address, or the address of the list."
- [ ] The Feed panel shows how many pages a run read, and "Stopped early; the rest come next time" for a partial run.
- [ ] Specs for both.

#### 3.5 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`. The pages are stand-ins inside the server. Mason's window is signed in as the first seeded administrator.

**Part A: one page**
- A1. Add an event source: **Name** `Stand-in show`, **Address** `https://pages.stand-in.test/show`, **Kind** "Ticketing page", **How to read its feed** "Event details in the page". Save, and click **Import now**.
  - Expect: The panel says 2 new events, and 1 skipped because its date couldn't be read.
- A2. Open `/admin/events`.
  - Expect: Both dates of the show are waiting as separate events.
**Part B: a list of pages**
- B1. Add a source for `https://pages.stand-in.test/sitemap.xml`, **How to read its feed** "A list of event pages (sitemap or RSS)", and import it.
  - Expect: The panel says it read 2 pages and found 2 new events. The old page wasn't read.
- B2. Click **Import now** again.
  - Expect: Nothing new, and nothing is listed twice.
**Part C: a page that's off limits**
- C1. Add a source for `https://pages.stand-in.test/private/show`, "Event details in the page", and import it.
  - Expect: The panel says the site asks us not to read this page.
**Part D: at phone size (390×844)**
- D1. Open the stand-in show's source page.
  - Expect: The panel and its skip reasons fit with no sideways scrolling.

#### 3.6 Decisions
- A date that isn't ISO is skipped, never guessed. Massive's dates are like that, so it stays hand entry or EV5's (setting: none, an engineering choice).
- At most 50 pages are read per source per run (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*JsonLdExtractor*:*LinkListReader*:*PageListAdapter*:*FeedImporter*` passes. The tests cover the two lists in 3.2.
- C3 *(judge, hard)* robots.txt is honored for every page and list read in these two formats, and a partial run never reports an event as missing.
- C4 *(command)* The latest walkthrough run's Expects all held.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **Pick the sources to turn on.** `GD4 3`'s registry rows carry `feed_format`, so most of this is loading them. From the Findings:
	- `squarespace`: Kremwerk, the Cuff, Queer/Bar, Unicorn, Rendezvous (only `drag|queer|gay`), PNW Black Pride, Three Dollar Bill;
	- `ics`: Club Z (disabled, with Pan Eros, until EV7), PFLAG, Rainbow City (concerts only), Rain City Soccer (Kickabouts, Programs, Ripple Effect and Skills Clinics, as four sources), Entre Hermanos, ECSA;
	- after Phase 3, `json_ld`: the Le Faux show page; `json_ld_list`: El Sueñito's event sitemap (only `queer|drag`, leaving out `Bellingham`).
	- **Pan Eros / Gallery Erato stays disabled** until [[Bucket EV7 — 18+ events]] is on.
2. **A live check on your dev database** (you or Levi), since the Findings are from 11/1. Import PFLAG, Kremwerk and Rain City's Kickabouts. Approve a few and look at `/events`. Compare the Kickabouts dates with the club's own calendar page, and again across the 3/14/2027 clock change once it's inside 90 days.
3. **Turn on Read feeds automatically** once the first imports look right.
4. **The asks, with RT5's outreach.** Record each yes in **Permission to read it**.
	- Tell the Squarespace venues we read their events list, and that a word to us stops it. This is a courtesy; the import doesn't wait on it.
	- Ask Queer Mountaineers whether one calendar covers all their gym nights. It would replace seven booking systems.
	- Ask TRACTION, Queer Social Club, Charlie's Queer Books and Pride Sports Seattle for permission; Seattle Quake for its calendar's address; GSBA for a calendar export; and EverOut and Out x Out about their terms.
	- Ask OutLoud, Queer City Sports and ECSA for their LeagueApps keys (saved for later).
5. **The GD4 corrections** from the Findings: the hijacked and dead domains (Neighbours, Great American Casino), CC's new name, Club Z's real address, the sources that are gone, the parked Comet site and unconfirmed Caliente night, and the climb nights (Half Moon on Tuesdays, Edgeworks' 2nd Wednesday). `GD4 3` carries them; read its rows for these.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

**All eleven decided, 12/7/2026** (Mason and Levi). Each ends with a "Claude- Decided" line naming where the doc changed.

1. **Honor robots.txt, even where it's just Squarespace's default?** Squarespace blocks its own JSON and ICS links for every crawler on every site. The venues almost certainly never chose that and probably don't know. Ignoring it would be technically easy, and it's one request per venue instead of one per event. But a site that asks venues for trust shouldn't start by ignoring their sites' stated rules. *Rec (v0.2; Mason chose otherwise, below): honor it for every page EV6 reads. Use the RSS-plus-event-pages path, which robots.txt allows, and ask each venue for JSON permission in RT5's "you're listed" outreach. A yes goes in `feed_permission_note`, and that source switches to the faster path with the same keys.*
	- **The one exception, subscription calendars.** Google's robots.txt says `Disallow: /` for all of `calendar.google.com`, including the public `.ics` links Google itself offers for "subscribe from any calendar app." Every phone's calendar app fetches those links without asking robots.txt, because robots.txt is for crawlers of web pages. *Rec: fetch an `ics` source the way a calendar app does, with no robots check, and only ever enter a whole-calendar subscription link the publisher offers (pin-down 11). If you'd rather be stricter, the cost is losing Rain City, Club Z and Pan Eros until each one says yes.*
	- **Mason (12/7):** I don't see an issue with downloading ICS files or subscribing to their public subscription channel. We should download the JSON unless the site explicitly blocks our user agent. This isn't an AI scanner. It's a deterministic subscription service that will only run once a week and is just trying to get their event published. I don't see this being a big issue. The AI scanner is a different animal to me, since it will be scraping the whole site and should follow robots.txt to the letter. That's casting a net and finding random one-offs, versus fetching information with minimal overhead from a method designed to publish it.
	- **Background (12/7), from Mason's question "what is Squarespace?":**
		- **Squarespace is a website builder that also hosts the sites**, much like Wix. A venue picks a template, adds an Events page, and Squarespace runs the site. Kremwerk, the Cuff, Queer/Bar, Unicorn, Rendezvous, PNW Black Pride, Three Dollar Bill and Queer Social Club all have their sites there.
		- **Squarespace writes each site's robots.txt itself.** An owner gets two checkboxes, "hide from search engines" and "block AI crawlers," not the file. So the lines blocking the JSON and the per-event `.ics` are Squarespace's defaults, on every site. The venues didn't write them.
		- **Squarespace has no calendar to subscribe to.** An Events page offers four things:
			- the whole list as JSON (`?format=json`): one request per venue, **blocked** by the default robots.txt;
			- "Add to calendar" on each event, a one-event `.ics` (`?format=ical`): one request per event, **blocked**;
			- an RSS feed (`?format=rss`), which lists the events but with publish dates, not event dates: one request, allowed;
			- each event's own page, which carries the event details: one request per event, allowed.

			So every automated read of a Squarespace venue is a crawl of some kind. Per-event `.ics` files cost the same requests as the event pages and add nothing. The JSON is the only one-request path. v0.2's robots-honoring path (RSS plus every event page) put more load on a venue's site, not less: about 25 requests a run for Kremwerk instead of one.
		- **robots.txt is a convention, not a contract.** At one request per venue per run, with a user agent that names us and gives a contact link, the load is nothing. The cost was how it reads: "we follow robots.txt, except Squarespace's built-in blocks." Mason's line between a subscription reader and a whole-site scanner answers that.
	- **What changed (v0.3):**
		- `squarespace` now reads the JSON, unless a robots group naming our crawler disallows it (pin-down 11). "Explicitly blocks our user agent" is taken to mean a `User-agent` line naming our product token; a site-wide `*` block doesn't stop this one request.
		- The RSS-plus-pages Squarespace mode and the `squarespace_json` format are gone (2.1, 4.4).
		- The robots check gains a token-only mode (4.5, 4.6).
		- RT5 tells the Squarespace venues instead of asking them (8.2).
		- EV5 already follows robots.txt to the letter (its pin-downs 17–18), so EV5 doesn't change.
		- The answer says "once a week"; pin-down 13 reads daily. That's OQ11.
		- Mason- Sorry, once daily is good and not that much cost to them.
	- Claude- Decided (12/7) — subscription calendars with no robots check; Squarespace's events JSON unless a robots group names our crawler; robots.txt honored for every page read; EV5's scanner follows robots.txt to the letter. Pin-down 11, §2.1, §4.4–4.6, §8.2. Read daily (OQ11).
2. **Change honuware, or keep the fetch options in this app?** Safe fetching needs a timeout, a size cap and the private-address check inside curl, and today's honuware HTTP client has none of them. The change is small and additive, and the timeout would also protect the scheduler from a hung server. But it costs a cross-repo bump. *Rec: honuware (§1), bundled with EV4's H13 change into one bump. Fallback: an app-side `FeedHttpClient` implementing the same interface on libcurl, if the bump is inconvenient. It can move to honuware later.*
	- **Update (12/6):** H13 went out alone on 11/4, so bundling with it no longer applies. H14 is its own push, or rides with EV5's H16. The timeout part may already exist (§1.1), which makes H14 smaller. The rec stands, and H14 now also carries §1.4 (OQ10).
	- Mason- Let's do it in webcomponents / honuware.
	- Claude- Decided (12/7) — honuware, as H14 (§1), with no app-side `FeedHttpClient` fallback. It's server-side C++, so it's `server_components`; `@honuware/ui` doesn't change. H14 also carries the job handler (§1.4) and the work queue (§1.5, OQ10).
3. **Should trusted feeds skip review?** A venue's own calendar is first-party: Kremwerk's 25 events would otherwise be 25 clicks a week. The risk is a feed posting something we wouldn't list. *Rec: build `auto_approve` but leave it off everywhere at launch. Turn it on per source after a month of imports a curator never had to reject.*
	- Levi: agree with rec
	- Claude- Decided (12/7) — as recommended: `auto_approve` is built and off everywhere at launch (pin-down 10, §2.1). No change. All-day entries stay pending even when it's on (pin-down 7).
4. **What happens when an event vanishes from a feed?** It might be cancelled, or the feed might just be partial: Squarespace and The Events Calendar both page at 30. Pulling it automatically would pull real events. *Rec: list vanished events in the run's details for a curator, and act only on explicit cancellations (pin-down 8). Revisit after a few weeks of real runs.*
	- Levi: Agree with rec
	- Claude- Decided (12/7) — as recommended: vanished events are listed in the run's details, and only explicit cancellations act (pin-downs 8 and 9). No change.
5. **Meetup, Eventbrite, Evvnt, LeagueApps, Do206.** Meetup and Eventbrite forbid automated extraction from their pages, and their APIs need a paid plan (Meetup Pro) or our own token (Eventbrite). Evvnt needs a publisher account and has no city filter. Do206 needs a partnership. LeagueApps needs each league's key. *Rec: none in EV6.*
	- Organizers on these platforms can submit through EV3.
	- RT5 signs up as an Evvnt publisher, to measure what it would actually add.
	- The LeagueApps keys are asked for in 8.2.
	- An Eventbrite API adapter can be a later small bucket if EV3 submissions show demand.
	- Levi: Agree with rec. Make a note and save for later.
	- Claude- Decided (12/7) — none in EV6. The note is the new "Saved for later" list under Scope, with what would bring each one back.
6. **One-venue undocumented data.** Four venues expose event data that only their own site's code uses:
	- CC's Seattle's hidden Wix data (the visible page is 8 hours off);
	- Stoup's events endpoint (no year in its list);
	- Phoenix's Shopify calendar app (one time field claims UTC but isn't);
	- West Seattle Bowl's widget (stale, and its host's robots.txt says `Disallow: /`).

	Each adapter would be bespoke, for one venue, on a structure that can change without notice. *Rec: no adapters. Their queer nights are mostly stable rituals (Board Gayme Night, CC's weekly nights), so hand-enter them as series (GD4 §4.8). EV5 reads the pages if a schedule churns.*
	- Mason- Writing an adapter seems brittle and hard to maintain. Let's just manually enter for now.
	- Claude- Decided (12/7) — no adapters; these venues' nights are hand-entered as series (GD4 §4.8). Scope's Out list says so.
7. **All-day events.** Some calendar entries have a date but no time: 22 of Pan Eros's, for example, and multi-day festivals often come this way. The events pages have no all-day display, so they'd show as midnight. *Rec: skip them at first (counted in the run), and hand-enter the few that matter. An "all day" display is a small EV2 follow-up if they pile up.*
	- Levi: This seems like a minor change. Is it larger than I am expecting? 
	- Mason- Even all day events still have hours. It would be nice to create an entry for the review queue that basically has an event set from midnight to midnight with a note for the reviewer to manually look up the actual hours. Many of these type of events have a presale and wrist band pickup that is also important information.
	- Claude- To Levi's question: a public "all day" display would touch every place an event shows (cards, the event page, the ICS feeds, the home strip), so it's bigger than it looks. Mason's approach avoids that: nothing public changes, because a curator puts in the real hours before approving. What it does need is one rule on re-import, so the next daily import doesn't overwrite those hours (below).
	- Claude- Decided (12/7) — all-day and date-only entries come in **pending, midnight to midnight**, with a review note asking for the actual hours and any presale or wristband pickup. They stay pending even from a trusted source. A re-import compares only the first day, so a curator's hours survive. Pin-down 7, §4.1, §4.2, §4.8. Massive still can't come in: its dates aren't ISO (`Nov 02, 2026`).
8. **Cancelled events: disappear or show "Cancelled"?** Pin-down 8 takes a cancelled event off the site by returning it to pending. Someone who planned to go might prefer seeing "Cancelled" on it. *Rec: take it off for now. A public "Cancelled" badge needs a status EV1 doesn't have, and can come with EV2 polish if people ask.*
	- Levi: Agree with rec
	- Claude- Decided (12/7) — as recommended: a cancelled event goes back to pending and off the site (pin-down 8). No change.
9. **Adult events have nowhere to go yet.** The guide's venues, organizations, places and pages each have an 18+ flag and sit behind GD3's 18+ gate. **Events don't**: an approved event shows on `/events`, the home-page strip and the ICS feeds for everyone. Pan Eros's calendar, the richest feed found, is mostly kink and sex-positive education ("Men Tying Men", play parties, Consent Academy). Approving them today would put 18+ listings on the main calendar with no gate. *Rec:*
	- **leave Pan Eros disabled for now** (8.1). Any other event a curator judges 18+ stays unapproved until the flag exists;
	- **add an events 18+ flag as a small Stream A follow-up:**
		- `events.adult` and `series.adult`, with an event inheriting its series' flag;
		- `event_sources.default_adult` for create-time, like the other defaults;
		- an "18+" badge on cards, GD3's gate on the event page, and 18+ events left out of the home-page strip and the public ICS feeds.

		It's EV2-sized polish, and GD10 needs it too.
	- Then turn Pan Eros on, with its events defaulting to 18+.
	- Mason- This is important functionality. We should have in the user profile if the user is 18+ and if they want to see 18+ events as a setting in their profile and then we can put the events in the main calendar and hide them otherwise. This is important enough that we might want to have it be an option on account registration
	- Claude- Decided (12/7) — 18+ events become their own bucket, built to Mason's design, and Pan Eros stays disabled until it ships (8.1). EV6 itself doesn't change. What that bucket carries:
		- `events.adult` and `series.adult` (an event inherits its series' flag), and `event_sources.default_adult` for imports;
		- **a profile setting, "I'm 18 or older and want to see 18+ events,"** also offered on the registration form;
		- with it on, 18+ events show in the main calendar with an "18+" badge. With it off, and for everyone signed out, they're hidden. The public ICS feeds have no signed-in person, so they leave 18+ events out.
		- **The bucket has to settle one conflict first:** GD3 OQ1 decided the 18+ answer is never stored anywhere lasting or sent to the server (`sessionStorage` only, the MHMDA-minded posture). A profile setting stores it on the server, tied to an account. That bucket's first open question is whether to reverse GD3 OQ1 for events, and what the profile page says about it.
	- Claude- (12/22) That bucket is [[Bucket EV7 — 18+ events]]. Its pin-down 1 settles the conflict: a member may save the choice on their account, and signed-out visitors and the guide keep the unstored gate.
10. *(New, 12/6)* **How does a job run outside one transaction?** EV4's jobs are quick database sweeps, so honuware's `PostScheduledJob` and CF's `Jobs::RunScheduledJob` both hand the job an open transaction. The import fetches over the network for up to 60 seconds, and pin-down 3 forbids holding a transaction across that. *Rec: (a), a honuware handler variant whose runner gets the database and opens its own transactions (§1.4), in H14. EV5's server-side endpoints and any later network job can use it too.*
	- *(b)* CF writes its own endpoint that copies the 401/403 check and the log line. No honuware change, but a second copy of the gate that can drift, which is what EV4 §9 removed.
	- *(c)* The job only queues work, and another process fetches. More moving parts than a 60-second budget needs.
	- Mason- We can't hold the transaction open. We should put an item in a table with a timeout. Then run the job with a copy of the information and a sequence ID. When it completes, it should start a new transaction and verify that the item is valid and hasn't been operated on and then complete the work and remove the item from the work queue. We should also have timeout and cancel support and a helper thread that cleans these things up after a certain time. This is basically a poor man's message queue.
	- Claude- Decided (12/7) — Mason's work queue, closest to (c) but run inside the same job tick. Each source's run is an item with a copy of its inputs, a sequence id and a 5-minute deadline. Start and finish are short transactions, and the finish checks the item is still valid before any write. There's cancel support, and a stuck item is taken over after its deadline. Pin-down 3, §1.5 (honuware's `work_items` and `WorkQueue`), §2.2 (`cancelled` and `timed_out` outcomes), §4.7, §5.2, §6.4, §7.4a. Choices I made, easy to change:
		- **it lives in honuware**, beside §1.4's handler, so EV5 and any later network job share it;
		- **the cleanup is a scheduled job, `cleanup_work_items`, run hourly by the helper process**, like every other periodic task here, rather than a thread inside the server;
		- **cancel is a test_helper command for now** (`cancel-work-item`), with a curator's button to come alongside "Import now".
11. *(New, 12/7)* **How often should a feed be read: daily or weekly?** Mason's OQ1 answer says the import runs once a week. Pin-down 13 has it daily: a source is due once its last read is 20 hours old, and the job ticks hourly to look for due sources.
	- **Background:** a run is one request per calendar or Squarespace venue (more for `json_ld_list`). Kremwerk's list runs about 9 weeks ahead, so a weekly read catches most events. But an event posted on a Monday for that Friday could wait until after it's over.
	- *Rec: an admin setting, `feed_import_interval_hours`, default **24**.* Daily keeps short-notice events, and it's still one request a day per venue. It becomes the "due" age in pin-down 13 and `ListDueFeedSources` (3.1). Per-source intervals can wait.
	- *Alternative:* the same setting, default **168** (weekly), as the OQ1 answer says.
	- **What I need from you:** the default, 24 or 168.
	- Mason- Let's do daily.
	- Claude- Decided (12/7) — the admin setting `feed_import_interval_hours`, default 24, allowed 1–168, on the events settings page. Pin-down 13, §3.1, §4.10, §5.4.

# Change Log

- **12/22/2026 (v0.5)** — The work items are now three phases for the pipeline. No decision changed.
	- **Phase 3 is new.** The registry had two phases. The ones that read event pages (`json_ld`, `json_ld_list`) and the RSS reader moved to a third so Phase 1 fits one session.
	- **Stand-in feeds** (pin-down 14): walkthroughs read feeds the server answers itself, so the private-address guard is never loosened.
	- **Corrected:** the pin is still `6a252e5` and the floor 2845; v0.4.2's re-pin never landed, so `PL5 2` does it. App migrations exist now. The review queue doesn't show review notes, so Phase 1 adds them.
	- **Added:** an off-by-default switch for automatic reading, the kept-days setting for run history, a Feed panel on each source with **Import now**, and a Feed runs page. v0.4 had the button as a later follow-up and no page for runs.
	- H14 moved to "Already built". Turning sources on, the asks and the live checks moved to "Your steps".

- **12/17/2026 (v0.4.2)** — §1.6: H14 merged into honuware (PR #1, `72a16c9`) and CF re-pinned to `4646999`. Strict pinned gates: Windows and Linux each pass 2989. The floor rose to 2979. §9.3 ticked. 1.6 closes when the CF commit lands. No design change.
- **12/14/2026 (v0.4.1)** — §1: H14's gates rerun on top of honuware `6a252e5` (the pull brought four new commits). Windows and Linux each pass 2210, including all 25 H14 tests. No design change.
- **12/7/2026 (v0.4)** — All eleven open questions decided by Mason and Levi, each marked with a "Claude- Decided" line. What changed:
	- **OQ7, all-day entries:** they now come in pending, midnight to midnight, with a review note, instead of being skipped. A re-import compares only the first day (pin-down 7, §4.1, §4.2, §4.8). Scope's Out list drops all-day events. Levi's question is answered under OQ7.
	- **OQ10, the work queue:** each source's run is a work item between two short transactions (pin-down 3). New §1.5 is honuware's `work_items` table and `WorkQueue`, so the bump and ledger items are now 1.6 and 1.7. §2.2 gains the `cancelled` and `timed_out` outcomes. New §6.4 is `cleanup_work_items`, with the tests and `run_event_scan` items now 6.5 and 6.6. New §7.4a adds `list-work-items` and `cancel-work-item`. "Import now" answers `already_running` (§5.2).
	- **OQ11, daily:** the admin setting `feed_import_interval_hours`, default 24 (pin-down 13, §3.1, new §4.10, new §5.4 with a card on the events settings page).
	- **OQ9, 18+:** its own bucket, with Mason's profile setting and the GD3 OQ1 conflict to settle first. Pan Eros stays disabled until it ships.
	- **OQ5:** a new "Saved for later" list under Scope.
	- **OQ2:** honuware, with no app-side fallback (Needs).
	- **OQ1, OQ3, OQ4, OQ6, OQ8:** as already written; no other change.
- **12/7/2026 (v0.3)** — OQ1 answered by Mason: EV6 reads a Squarespace venue's events JSON unless the site's robots.txt names our crawler. Subscription calendars are read as before. The AI scanner (EV5) follows robots.txt to the letter.
	- **OQ1:** Mason's answer, plus what Squarespace is and what its Events pages offer.
	- **Pin-down 11:** the Squarespace rule (a token-only robots check; a venue's opt-out is telling us). Pin-downs 5 and 13, the Context summary and Findings items 1 and 5 follow.
	- **§2.1:** `feed_format` loses `squarespace_json`; `squarespace` now means the JSON. **§4.4:** the Squarespace RSS-plus-pages mode is gone. **§4.5–4.6:** the token-only robots mode. **§8.2:** RT5 tells the Squarespace venues rather than asking. **§9.4:** Kremwerk's smoke run uses the JSON.
	- **OQ11** is new: daily or weekly.

- **12/6/2026 (v0.2)** — Brought up to date with EV4 as built (v0.5, 11/4) and EV5's draft (v0.1.2, 12/4). Nothing in EV6 is built yet.
	- **New section, "What's already built":** the scheduler, the reserved slot, `run_scheduled_jobs` in honuware, the shared job handler, `Jobs::RunScheduledJob`, the digest, the archive window, and EV4's build lessons.
	- **Needs:** EV4 is done, so "if EV6 lands before EV4" is gone (§6). EV5 now depends on EV6.
	- **§1 (H14):** its own push, since H13 shipped alone. The timeout may already exist. It adds a job handler that doesn't wrap the job in a transaction (§1.4, OQ10), and a ledger item.
	- **§5:** split into the scheduled job (`run_scheduled_jobs`, empty body) and a curator's `POST /api/admin/event_sources/{id}/import` (`manage_events`).
	- **§6:** the real names (`importEventFeedsSeconds`, `--import_event_feeds_interval`). Both new jobs go into `Jobs::RunScheduledJob`; `cleanup_scan_runs` uses the existing handler; `run_event_scan` is EV5's to remove.
	- **§7:** flags written ABSL-style (`--source_id=N`) and declared for one-shot mode; `run-job` covers both jobs.
	- **§9:** a strict pinned gate after H14, and a live helper run.
	- **EV5's two asks taken:** the fetch half as its own database-free library (§4.9), and `robots_policy` returning `Content-Signal` lines (§4.5).
	- **OQ2** updated; **OQ10** is new.
- **11/1/2026 (v0.1)** — Initial draft, written after Mason asked whether the bars publish RSS or other feeds the AI scanner wouldn't need to read.
	- **Research:** three hand research passes over about 80 sources (bars and adult venues; mainstream venues, arts and climbing gyms; orgs, leagues, platforms, aggregators and news).
	- **The answer:** RSS rarely carries event dates. About fifteen sources publish real event data as Squarespace collections, calendar (ICS) feeds or event markup, and permission matters more than technology.
	- **The design:**
		- deterministic readers (ICS with real recurrence expansion; event markup from one page, an RSS feed or sitemap, or Squarespace's RSS) behind one polite fetcher with a URL guard. It honors robots.txt for pages and fetches subscription calendars as a calendar app does;
		- EV1's ingest door, plus four create-time rules (venue name match, default tags, series title match, trusted-source auto-approve) and a cancellation flag;
		- a shared `scan_runs` audit table for EV5;
		- an hourly EV4 job with a 60-second budget;
		- a proposed honuware fetch-options change (H14).
	- **Gaps found:** events have no 18+ flag, so Pan Eros waits (OQ9). Nine open questions.
