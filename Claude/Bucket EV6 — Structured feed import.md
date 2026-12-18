---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Levi Kuhn (owner) · Mason Bendixen
Last Updated: 12/17/2026
Version: 0.4.2
tags:
---

# Bucket EV6 — Structured feed import

**Track:** EV — Events engine · **Size:** M · **Stream:** A · **Owner:** Levi
**Needs:**
- EV1 (done): the ingest door, `event_sources`, and the (source, external key) upsert.
- **EV4 (done, 11/4):** the helper process, the `run_scheduled_jobs` permission (now honuware's), the reserved `import_event_feeds` slot, honuware's shared job handler and the admin-alerts digest. "What's already built" below lists what EV6 uses.
- **One honuware change, H14** (§1): safe fetching, a way to run a job outside one transaction, and a small work queue. It's its own push, because H13 shipped alone as `4007233`. Decided 12/7: all of it goes in honuware, with no app-side fallback (OQ2, OQ10).

**Runs before EV5.** EV6 handles every source that publishes machine-readable events; EV5's AI scanner then only has to handle the rest. **EV5 (v0.1.2, drafted 12/4) lists EV6 as a hard dependency.** It reuses most of this bucket and asks two small things of it (§4.5, §4.9).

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

# What's already built (checked 12/6/2026)

EV6 was drafted on 11/1, before EV4 was built. These are the pieces EV4 left in place (plus one from EV5's reading of the code), and what each means here. Re-check them at the pinned honuware SHA when starting. **The §Findings research is from 11/1 and wasn't re-checked for v0.2.**

- **The scheduler.** `communityfinder_helper` logs in as `scheduler@communityfinder.local` and sends a `POST` with an empty body to `/api/admin/<job>` on each job's interval. Job endpoints must be idempotent and self-gating. For EV6, the "due" check (pin-down 13) is the self-gating, and the upsert key (pin-down 5) is the idempotency.
- **The reserved slot.** `communityfinder_job_catalog` has `importEventFeedsSeconds` and the `--import_event_feeds_interval` flag, both 0 ("reserved, leave at 0"). §6 turns it on.
- **The permission lives in honuware.** `DbSchema::kPermissionRunScheduledJobs` (`db_schema/permissions.h`) is seeded by the framework and held by Administrator. CF provisions the scheduler account with `EnsureSchedulerServiceAccount(…, {})`, so its role holds only that permission. EV6 needs no new permission.
- **The shared job handler** is honuware's `endpoints/scheduled_job_handler.h`. `PostScheduledJob(…, name, runner)` applies the 401/403 gate, **runs the runner inside one transaction**, and logs `[scheduled_job] event=job_ran path=… result={…}` to the server log (the engine itself logs only the status code). The one-transaction part conflicts with pin-down 3, so the import job can't use the handler as it stands (§1.4, OQ10). `cleanup_scan_runs` can.
- **One entry point for jobs.** CF's `Jobs::RunScheduledJob(tx, db, secrets, mail, name)` runs every job by name. The endpoints, the test_helper's `run-job` and `scheduled_job_routes_test.cpp` all go through it. It also takes a transaction (the same conflict). New jobs go there as well as in the catalog.
- **Admin alerts.** `TableHelpers::AdminAlerts::AddAdminAlert` writes a row, and honuware's `notify_admin_alerts` job (moved there by EV4 §9) mails new rows hourly. EV6's failure alert (§4.7) needs nothing more.
- **Archived events.** Approved events become `archived` 6 hours after they end, and an ingest never reopens an archived row (`archived_kept`). Past events stay public for `archived_events_visible_days` (default 365), then are hidden, not deleted. So a feed that still lists an old event can't bring it back (EV4 OQ8).
- **`HttpRequest` already has `timeoutMilliseconds`**, per EV5's read of the code (12/4). That shrinks H14 (§1.1).
- **Lessons from EV4's build that apply here:**
	- a new endpoint needs its volatile anchor in `web_app.cpp`, or it 404s in Release only;
	- the test_helper's one-shot mode needs each new flag declared in its `main.cpp` (EV4 §8.4 found three missing);
	- code in an executable's anonymous namespace is untestable, so logic goes in a library function;
	- Mason's dev database gets new columns and tables only on its next `--recreate_database`. No migrations are written while nothing is deployed.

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
3. **Never hold a transaction across the network. Each source's run is an item in a small work queue** (OQ10, §1.5):
	1. **Start:** a short transaction adds the item, holding the source id, a copy of what the run needs (URL, format, validators, filters), a sequence id and a deadline (5 minutes, well past a tick's 60-second budget). If the source already has a live item, it's already running, and this run skips it.
	2. **Fetch and parse** from the copy, outside any transaction.
	3. **Finish:** a new short transaction checks that the item is still there with the same sequence id, isn't cancelled, isn't past its deadline, and that the source still exists and is enabled. Only then does it ingest, touch `last_scanned_at_us`, write the `scan_runs` row and remove the item, all in that one transaction. Otherwise it writes only a `scan_runs` row (`cancelled` or `timed_out`) and leaves the events alone.

	One bad source never rolls back another. A crashed or hung run leaves an item behind: the next run takes it over once it's past its deadline (a new sequence id, so the old run's finish fails), and the hourly `cleanup_work_items` job removes any left over (§6.4).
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

		Squarespace owners can't edit robots.txt; they get two checkboxes, "hide from search engines" and "block AI crawlers." So a venue's real way to opt out is telling us. A curator then disables the source, and RT5's outreach says so (8.2). EV5 never reads a `squarespace` source (it skips any source with a `feed_format`), so this can't reach the AI scanner.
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
	- no private, loopback, link-local or cloud-metadata addresses (`10/8`, `172.16/12`, `192.168/16`, `127/8`, `169.254/16`, `100.64/10`, `::1`, `fc00::/7`, `fe80::/10` and their IPv4-mapped forms), **checked against the address actually connected to**, which closes DNS rebinding. That's the honuware part (§1);
	- redirects are followed by EV6 itself, at most 3 hops, each re-checked.
13. **Budgeted runs.** One import run (one job tick) handles due sources until **60 seconds** have passed, then returns; the rest are due on the next tick.
	- **A feed source is due** once its `last_scanned_at_us` is older than the admin setting **`feed_import_interval_hours`** (default **24**, daily; OQ11) less one hour, the job's tick, so a daily read doesn't slip an hour later each day. Feeds import on that interval whatever their volatility tier. A feed is one cheap request, and the tier is EV5's cost control.
	- **The list path (`json_ld_list`) costs one request per event page.** So it reads new links on the interval, re-reads known future events on the source's tier, and skips links that are clearly past. A sitemap's old `lastmod` is enough to tell, with no fetch. A sitemap is walked newest-`lastmod` first, so El Sueñito's 720 URLs don't eat the request cap.
	- **The job's shape.** This is the first scheduled job that can't run inside one transaction: it fetches over the network, with each source a work-queue item between two short transactions (pin-down 3). The scheduler waits for each `POST` to return, so the 60-second budget also bounds how long the helper waits. The endpoint returns counts (sources run, totals per outcome) like EV4's jobs, logged server-side the same way (§5.1, OQ10).

# Scope

**In:**
- the honuware change (§1): fetch options, a job handler that doesn't wrap the job in a transaction, and a small work queue;
- the `event_sources` feed columns and the shared `scan_runs` table (§2);
- their helpers (§3);
- the readers (ICS, event markup, RSS/Atom/sitemap lists, Squarespace), the robots check, the fetcher, the importer and the four create-time ingest rules (§4), with the fetch half as its own database-free library for EV5 (§4.9);
- two endpoints: the scheduled job and a curator's "Import now" (§5);
- the EV4 wiring: the job turned on, `cleanup_scan_runs`, and both added to `Jobs::RunScheduledJob` (§6);
- test_helper commands (§7);
- turning on the feeds the Findings found (§8).

**Out:**
- **the AI scanner and the verifier (EV5)**, including the closure-news monitors. The RSS reader is built here and reused there.
- **18+ events** (OQ9): their own bucket, with a profile setting. Pan Eros waits for it;
- **Meetup, Eventbrite, Evvnt, LeagueApps and Do206** (OQ5; see "Saved for later");
- adapters for one venue's undocumented data (CC's, Stoup, Phoenix; OQ6). Their nights are hand-entered;
- a public "all day" display. All-day entries come in as midnight to midnight for a curator to fix (pin-down 7);
- acting on vanished events (pin-down 9);
- outbound feeds (EV2 has them);
- a client page for runs. Admin CRUD shows `scan_runs` read-only, and the review queue already shows each event's source.

**Saved for later** (OQ5, 12/7: "make a note and save for later"). None of these is in EV6. Each says what would bring it back:
- **Eventbrite:** an API adapter with our own OAuth token, as its own small bucket, once EV3 submissions show organizers there want it. Its pages are off limits (§13 of its terms).
- **Meetup:** only through Meetup Pro's API, which is paid. Its terms forbid reading the pages, and per-group iCal now needs a signed token.
- **Evvnt:** RT5 signs up as a publisher and measures what it would add. It has no city filter.
- **LeagueApps:** each league's read-only key (OutLoud, Queer City Sports, ECSA), asked for in 8.2. With the keys, an adapter is small.
- **Do206:** only through a partnership; its terms ban scraping.
- **Until then,** organizers on these platforms submit through EV3.

# Work items

### 1. honuware: safe fetching, a transaction-free job handler and a work queue (proposed ledger item **H14**)

*H13 shipped alone (honuware `4007233`, 11/4), so H14 is its own push. If EV5's optional H16 is decided by then, bundle the two.*

**Touches:** repos: server_components, communityfinder · hot files: honuware migrations, CMakeLists.txt · migration: honuware · depends on: nothing

- [x] 1.1 Add optional fields to `Http::HttpRequest` (`foundation/util/http/http_client.h`). **The defaults keep today's behavior**, so the scheduler, knottyyoga and every current caller are unaffected.
	- **Timeout:** `timeoutMilliseconds` already exists (per EV5's read, 12/4). Check that it sets `CURLOPT_TIMEOUT_MS`, and add a connect timeout if there isn't one;
	- `maxResponseBytes` (0 = unlimited): the write callback aborts past it;
	- `acceptCompressed` → `CURLOPT_ACCEPT_ENCODING ""`;
	- `webOnly` → `CURLOPT_PROTOCOLS_STR "http,https"` plus a `CURLOPT_PREREQFUNCTION` check that refuses a connection to a private, loopback, link-local or metadata address (curl ≥ 7.80; the pin has 8.21).
- [x] 1.2 Redirects stay unfollowed (curl's default), so the caller can re-check each hop.
- [x] 1.3 **Tests** in honuware: each option's curl mapping. A live `127.0.0.1` request with `webOnly` is refused (the existing local-Crow test pattern in `http_client_test.cpp`). An over-size body fails with a clear error. A timeout fires.
- [x] 1.4 **A job handler without the transaction** (OQ10). `endpoints/scheduled_job_handler.h` gains a variant, e.g. `PostScheduledJobWithDatabase(…, name, runner)`, whose runner receives the database instead of an open transaction and opens its own short ones. It keeps the same 401/403 gate and the same server-side count log. **Tests:** the gate, the log line, and that no transaction is open while the runner runs.
- [x] 1.5 **A small work queue** (OQ10: Mason's "poor man's message queue"). In honuware, so EV5 and any later network job share it:
	- **a framework table, `work_items`:** `id`; `kind` (such as `feed_import`); `item_key` (such as the source id); `payload` (JSON: the copy the run works from); `sequence_id`; `status` (`running`, `cancelled`); `created_us`; `deadline_us`. Unique on (`kind`, `item_key`), so one key runs once at a time;
	- **`WorkQueue::Start(tx, kind, key, payload, timeoutUs)`:** adds the item and returns it with a new sequence id. When the key already has an item, it returns nothing, unless that item is past its deadline: then it takes it over with a new sequence id;
	- **`WorkQueue::Finish(tx, id, sequenceId)`:** true only while the item is still there with that sequence id, `running` and inside its deadline. It deletes the item in the caller's transaction, so the caller's writes and the removal commit together;
	- **`WorkQueue::Cancel(tx, id)`:** marks it `cancelled`, so that run's `Finish` fails and it writes nothing;
	- **`WorkQueue::DeleteExpired(tx, nowUs)`:** removes items past their deadline, for the cleanup job (§6.4);
	- **`WorkQueue::List(tx, kind)`**, for the test_helper (§7).

	**Tests:** start, then finish removes the item; a second start on a live key returns nothing; a start past the deadline takes over, and the old sequence id's finish fails; a cancelled item's finish fails; a finish past the deadline fails; `DeleteExpired` keeps live items.
- *As built (12/7, in Levi's local `server_components` at `b4da168`; nothing pushed):*
	- **1.1 `Http::HttpRequest`** (`foundation/util/http/http_client.{h,cpp}`):
		- `timeoutMilliseconds` already set `CURLOPT_TIMEOUT_MS`, as EV5 read.
		- New fields: `connectTimeoutMilliseconds` (`CURLOPT_CONNECTTIMEOUT_MS`), `maxResponseBytes`, `acceptCompressed` and `webOnly`. `CURLOPT_NOSIGNAL` is now set whenever either timeout is.
		- `maxResponseBytes` sets `CURLOPT_MAXFILESIZE_LARGE`, which stops a body whose `Content-Length` is already too big. The write callback also counts bytes *after* decompression, so a small compressed body can't inflate past the cap. Execute throws "Response from … exceeds the N-byte limit".
		- `webOnly` restricts `CURLOPT_PROTOCOLS_STR` and `CURLOPT_REDIR_PROTOCOLS_STR` to `http,https`. Its `CURLOPT_PREREQFUNCTION` runs after the connection and before anything is sent. It refuses with "Refused to fetch …: <address> is not a public internet address".
		- **The address rules are a public function, `Http::IsPublicInternetAddress`**, so they're tested without a network. They cover pin-down 12's list plus a few more: `0/8`, which reaches localhost on Linux; `192.0.0/24`; `198.18/15`; multicast and reserved space; IPv6 `::`, `fec0::/10` and multicast; and IPv4 embedded in IPv6, both `::ffff:a.b.c.d` and `::a.b.c.d`. Anything that doesn't parse is refused.
	- **1.2** `CURLOPT_FOLLOWLOCATION` is now set to 0 explicitly, so a later default can't change it.
	- **1.3 Tests** (`http_client_test.cpp`):
		- `IsPublicInternetAddressAcceptsPublicAddresses` / `…RefusesInsideAddresses` (boundaries on both sides of every range);
		- `WebOnlyRefusesAFileUrl`;
		- one new live-server test, `RealClientAppliesTheSafeFetchOptions`. Its comment gives its own reason, as the file asks: these options only act on a real transfer. It covers Accept-Encoding off and on, a body under and over the cap, a 302 returned rather than followed, and `webOnly` refusing `127.0.0.1` with the route never reached. The same request without the guard does reach the route.
		- A *connect* timeout isn't triggered live: that needs an address that never answers, which is flaky in CI. It's set on a passing request instead. The existing test still proves the total timeout fires.
	- **1.4** `Endpoints::PostScheduledJobWithDatabase` (`platform/endpoints/scheduled_job_handler.{h,cpp}`) takes a `ScheduledJobDatabaseRunner`, which gets a `TransactionProvider&`.
		- The 401/403 gate runs in its own transaction, which has closed before the runner starts.
		- The 200, the JSON and the `[scheduled_job] event=job_ran` log line come from the existing `HandleScheduledJobPost`, unchanged.
		- A second overload takes the provider explicitly, so a test can watch transactions open and close.
		- **Tests** (`scheduled_job_handler_test.cpp`, 5 new):
			- no transaction is open when the runner starts, and the runner's own transaction is the only one open;
			- 401 signed out and 403 without the permission, with the runner never called;
			- an unknown name is 500;
			- through `HandleScheduledJobPost`: the JSON body and the log line;
			- a runner that throws gets 500 and no count log.
	- **1.5 The work queue:** `db_schema/work_items.{h,cpp}`, `sql_util/table_helpers/work_items.{h,cpp}` (`TableHelpers::WorkItems`), and `business_logic/work_queue/work_queue.{h,cpp}` (**`Work::WorkQueue`** and `Work::WorkItem`; the namespace is `Work`, so the class isn't `WorkQueue::WorkQueue`).
		- **The table** has `status` CHECK `IN ('running','cancelled')` and `UNIQUE (kind, item_key)`. It's registered in `MakeFrameworkTables` and `FrameworkTableCreationOrder`, and in none of the admin lists or `allowed_tables`, since a payload can hold an admin-entered URL.
		- **`Start` is one statement**, `INSERT … ON CONFLICT (kind, item_key) DO UPDATE … WHERE <past deadline or cancelled> RETURNING *`. So two runs starting one key at once can't both win.
		- **Sequence ids:** a new item starts at 1, and each takeover adds one. A deleted-then-restarted key gets a new row id, so `(id, sequence_id)` never repeats.
		- **`Finish`** is a `DELETE … WHERE id, sequence_id, running, deadline_us >= now_us()`.
		- **`Start` refuses** an empty kind or key, and a timeout that isn't positive. Tests expire an item by moving its `deadline_us` back with SQL.
		- **One choice beyond the list above: a *cancelled* item is taken over at once**, without waiting for its deadline. Otherwise "Import now" after a cancel would answer `already_running` for up to 5 minutes. The cancelled run still can't finish, since its sequence id is stale.
		- **Migration `0007_work_items`** (`framework_migrations.cpp`) creates the table on a live database, and skips when it's already there, as 0001 and 0002 do.
		- **Tests:** `work_items_test.cpp` (7: each statement's result, plus the status CHECK as a final statement). `work_queue_test.cpp` (7: every case in the list above, plus a takeover of a cancelled item and the input checks). `framework_migrations_test.cpp` gains `WorkItemsMigrationCreatesTheTable`, and its "run the chain twice" test now drops `work_items` too. `create_framework_tables_test.cpp` gains `WorkItemsIsBuiltAndKeptOutOfTheAdminLists`.
- *Gates (12/10, honuware's own suite on the uncommitted tree over `b4da168`): **Windows: 2147 passed. Linux: 2147 passed** (docker `build_and_test.sh`, floor 1700). All 25 new H14 tests pass on both. 1.1–1.5 are checked off on that basis. The communityfinder-side gates come with §9.*
- *Gates rerun (12/14, after Levi pulled honuware to `6a252e5`, four commits past `b4da168`; same uncommitted H14 tree with no conflicting files): **Windows: 2210 passed. Linux: 2210 passed** (docker `build_and_test.sh`, floor 1700, run on 4 cores because all 12 ran out of memory). All 25 H14 tests pass on both. H14 is still uncommitted and unpushed, so 1.6 stays open.*
- [ ] 1.6 **The cross-repo bump**, per CLAUDE.md: Mason pushes honuware → Claude re-pins and verifies a strict pinned build (fresh clone, no override) on both platforms → Mason commits. Everything here is additive, so knottyyoga doesn't need to re-pin. The new `work_items` table comes with a honuware migration, since knottyyoga's database is live; knottyyoga picks it up at its next re-pin.
	- *Pushed and merged (12/17): H14 went up as honuware PR #1 (branch `ev6-h14`, commit `87bf92a`), approved by Mason, merged as `72a16c9`. honuware master is now `4646999`, which also has Mason's CSV export commits.*
	- *Re-pinned (12/17): CF's `GIT_TAG` moved from `6a252e5` to `4646999`. Strict pinned gates (fresh clone verified at `4646999cbce6…`, `FETCHCONTENT_SOURCE_DIR_HONUWARE` empty): **Windows: 2989 passed. Linux: 2989 passed** (Linux on 4 cores). The floor in `build_and_test.sh` was raised from 2845 to 2979. The 49 new tests over the old pin's 2940 are H14's 25 plus the CSV work's. **Open until the CF commit lands**, which carries the `CMakeLists.txt` pin and the floor. After pulling it, each dev database needs `communityfinder_database_helper --migrate` once, for `work_items` (migration 0007).*
- [x] 1.7 **Ledger:** add H14 to [[Setting up the project]]'s cross-repo ledger. *Added 12/7 (status "BUILT in the local tree"). Updated 12/17: merged as `72a16c9` and pinned at `4646999`.*

### 2. db_schema

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds) · migration: none · depends on: GD4 1

- [ ] 2.1 **`event_sources` gains** (constants in `db_schema/event_sources.h`):

	| Column | Type | Default | Meaning |
	|---|---|---|---|
	| `feed_format` | TEXT NULL, CHECK in (`ics`, `squarespace`, `json_ld`, `json_ld_list`) | NULL | How EV6 reads the source; NULL = not EV6's. `squarespace` reads the collection's JSON (OQ1) |
	| `feed_permission_note` | TEXT | `''` | Who granted permission to read past robots.txt, and when. Non-empty is the robots override for page formats |
	| `include_text` | TEXT | `''` | `\|`-separated, case-insensitive substrings matched against the title **and** location; empty keeps all (Rendezvous: `drag\|queer\|gay`) |
	| `exclude_text` | TEXT | `''` | The same, applied after include (Pan Eros: `Retail Hours`; El Sueñito: `Bellingham`) |
	| `default_category_slugs` | TEXT | `''` | Comma-separated, for new events that state none |
	| `default_scene_tag_slugs` | TEXT | `''` | The same |
	| `auto_approve` | BOOLEAN | false | Trusted source (pin-down 10, OQ3) |
	| `feed_etag`, `feed_last_modified` | TEXT | `''` | Conditional-GET validators, written by the importer |

	**The URL conventions** (in the column comment and the admin label):
	- `ics`: the `.ics` URL, which may contain `{month}`. The importer fetches one URL per month of the window, as `YYYY-MM`.
	- `squarespace`: the collection URL, without `?format=`.
	- `json_ld`: the page URL.
	- `json_ld_list`: an RSS/Atom feed or sitemap whose links are event pages.
- [ ] 2.2 **New table `scan_runs`** (`db_schema/scan_runs.{h,cpp}`), shared with EV5, in `kEventsDomainTables` after `event_sources`:
	- `id`;
	- `source_id`, FK → `event_sources`, ON DELETE CASCADE per the house rule;
	- `kind`, CHECK in (`feed_import`, `ai_scan`, `verify`). EV5's two kinds are defined now so EV5 needs no CHECK change on a live database;
	- `started_us`, `finished_us`;
	- `outcome`, CHECK in (`ok`, `not_modified`, `fetch_failed`, `robots_disallowed`, `parse_failed`, `partial`, `cancelled`, `timed_out`). The last two are a work item that failed its finish check (pin-down 3);
	- `http_status` (nullable);
	- `items_seen`, `created_count`, `updated_count`, `unchanged_count`, `pending_again_count`, `skipped_count`;
	- `error_text`;
	- `details`: a JSON text of skip reasons with counts, the `all_day` count, ignored slugs, unrecognized TZIDs and missing keys;
	- an index on (`source_id`, `started_us`).
- [ ] 2.3 **`create_app_tables.cpp`:** the three places (`MakeAppTables`, `AppTableCreationOrder`, `PopulateAppTables`), plus admin column labels and admin enums for `feed_format`, `kind` and `outcome` (GD4 §1's pattern). `scan_runs` gets read-only admin table permissions for Administrator.
- [ ] 2.4 **Tests:** the CHECKs reject an unknown format, kind and outcome; deleting a source cascades its runs; GD4 §1's every-CHECK-has-an-enum test covers the new columns. Then the live `--recreate_database` check (Mason runs it, per the destructive-op rule).

### 3. table_helpers

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: EV6 2

- [ ] 3.1 `EventSources` gains:
	- `ListDueFeedSources(nowUs, staleBeforeUs, limit)`: enabled, `feed_format` set, URL non-empty, and never scanned or scanned before `staleBeforeUs`, oldest first. **It skips URL-less sources**, such as the sample source from EV2 OQ11 (d);
	- `UpdateFeedValidators(id, etag, lastModified)`.

	The importer passes `staleBeforeUs` = now − (`feed_import_interval_hours` − 1 hour) (pin-down 13, §4.10).

	**Tests:** due/not-due/disabled/URL-less/never-scanned ordering.
- [ ] 3.2 `ScanRuns` (`table_helpers/scan_runs.{h,cpp}`):
	- `Insert`;
	- `ListForSource(sourceId, limit)`, newest first;
	- `CountTrailingFailures(sourceId)`: consecutive non-`ok`/`not_modified` runs, newest first;
	- `DeleteOlderThan(cutoffUs)`.

	**Tests** for each, including a failure streak broken by a `not_modified` run.

### 4. business_logic (`business_logic/feeds/`)

**The parsers are pure functions** (text in, items and skip reasons out) with no database and no network. They're tested with small inline fixtures shaped like the 11/1 captures but with **generic placeholder names and titles**, per the house rule on test data.

- [ ] 4.1 **`ics_parser`** → `ParsedFeed { items, skips, warnings }`:
	- **Lines:** unfolding (CRLF plus a space or tab; bare LF tolerated); property parameters (`TZID`, `VALUE=DATE`); text unescaping (`\,` `\;` `\n` `\\`).
	- **Components:** `VEVENT` only; nested `VALARM` ignored.
	- **Times:** `DTSTART`, plus `DTEND` or `DURATION`. A `VALUE=DATE` start marks the item all-day, midnight to midnight (pin-down 7).
	- **Text fields:**
		- `SUMMARY` → title, with HTML entities decoded (some ICS exports keep `&amp;`);
		- `DESCRIPTION` → plain text: tags stripped, entities decoded, capped at 4,000 characters;
		- `URL`;
		- `LOCATION` → location name;
		- `STATUS:CANCELLED`.
	- **An empty body, or a 0-byte HTML page, is an empty calendar** (The Events Calendar's off-season answer), not an error.
	- **Recurrence:**
		- **`RRULE`** with `FREQ` of DAILY, WEEKLY, MONTHLY or YEARLY, plus `INTERVAL`, `COUNT`, `UNTIL`, `BYDAY` (with ordinals in a monthly rule: `1SA`, `-1FR`), `BYMONTHDAY` and `BYMONTH`. Any other rule part skips that series, with the part named;
		- **`EXDATE`**, including comma lists and `TZID`;
		- **`RECURRENCE-ID` overrides**, which replace their date's occurrence, and a cancelled override removes it;
		- **`RDATE`** single dates.

		Expansion is in local wall-clock time and limited to the window.
	- **Tests:**
		- folding and unescaping;
		- each time form (`Z`, `TZID`, floating);
		- `VALUE=DATE` as all-day: one day, a three-day festival (`DTEND` is the midnight after its last day), and no `DTEND`;
		- a weekly series crossing **11/1/2026's fall-back**, which keeps 7 pm local on both sides;
		- "first Saturday" monthly;
		- "last Friday";
		- `COUNT` vs `UNTIL`;
		- an `EXDATE` removed;
		- a moved override keeping its original-date key;
		- a cancelled override;
		- an unsupported `BYSETPOS` skipped with its reason;
		- the window bounds;
		- The Events Calendar's UID rule;
		- an empty-HTML body;
		- a 5,000-entry synthetic calendar parsed under a time bound.
- [ ] 4.2 **`json_ld_extractor`**:
	- finds every `<script type="application/ld+json">` block and parses it with `Json::Value`;
	- walks objects, arrays and `@graph`;
	- **keeps any `@type` ending in `Event`** (`MusicEvent`, `SocialEvent`, `ComedyEvent`, …);
	- maps `name`, `startDate`, `endDate`, `url`, `description`, `location.name`, `eventStatus` (`EventCancelled`) and `@id`;
	- **dates:** ISO with `Z`, `±HH:MM` or `±HHMM`, or no offset (→ Pacific). An ISO date-only value (`2026-11-02`) is all-day (pin-down 7). Non-ISO values are skipped.

	**Tests:**
	- several Events in one page;
	- `@graph`;
	- an array of occurrences sharing a URL (keys differ by start);
	- `-0800` without a colon;
	- a wrong offset on a right instant, which keeps the instant;
	- `+00:00`;
	- `"Nov 02, 2026"` skipped;
	- `2026-11-02` as all-day, alone and with a date-only `endDate`;
	- a malformed block skipped while the others still parse.
- [ ] 4.3 **`link_list_reader`**: RSS 2.0, Atom and sitemaps (`<urlset>`), minimal. There's no XML library in the dependencies, so it's a small tag scanner that handles entities and CDATA.
	- **RSS and Atom:** `guid` / `id`, `link`, `title`, and a **lenient** `pubDate` that accepts RFC 822, ISO and the JavaScript `Date.toString()` form SGN emits.
	- **Sitemaps:** `loc` and `lastmod`.
	- Built here for the list paths and **reused by EV5's monitors**.

	**Tests:** RSS, Atom, a sitemap, SGN's date, a CDATA title, a missing guid falling back to the link.
- [ ] 4.4 **`page_list_adapter`** (`json_ld_list`) and **`squarespace_reader`** (`squarespace`):
	- **The list path:**
		1. read the list (4.3);
		2. drop links that are clearly past: a sitemap `lastmod` older than the window. Walk a sitemap newest first;
		3. fetch each remaining page and run 4.2 on it.

		Keys per pin-down 5.
	- **`squarespace`:** one read of `<collection>?format=json`, mapping `upcoming[]`'s `id` (the key), epoch-millisecond times, `title`, `fullUrl`, `excerpt` and `location.addressTitle` (the room). Titles are trimmed and collapsed (Unicorn's trailing spaces). A list of exactly 30 items records a warning (a possibly capped list).

	*Changed 12/7 (OQ1):* v0.2 read Squarespace through its RSS plus every event page, with the JSON for permission holders only. That mode and `squarespace_json` are gone.

	**Tests:**
	- each path from fixtures;
	- the past-link skip;
	- the request cap on a long sitemap;
	- the 30-item warning;
	- a Squarespace title with trailing and doubled spaces.
- [ ] 4.5 **`robots_policy`**: parse, group selection (our token, else `*`; or our token only, for `squarespace`), longest-match `Allow`/`Disallow` with `*` and `$`, and `Crawl-delay`. A missing robots.txt (404) allows all; a 5xx disallows for this run.
	- **It also returns the file's `Content-Signal` lines** (EV5's second ask: EV5 pin-down 18 honors `ai-input=no`). EV6 itself ignores them.

	**Tests:** Squarespace's default file blocks `?format=json` for `*`, and the token-only selection finds no group in it, so it allows; TRACTION's `/wp-json/` disallow; an empty `Disallow:`; the wildcard and `$` cases. **Plus the fetcher's rules (4.6):**
	- an `ics` source is fetched even when its host's robots.txt is `Disallow: /`, as Google's is, and a page format on that same host is refused;
	- a `squarespace` source is read under Squarespace's default file, and refused when a group naming our token disallows its JSON.
- [ ] 4.6 **`feed_fetcher`** (wraps `Http::HttpClientPtr`, so tests use honuware's `Http::Test::TestHttpClient` from `honuware_testing`):
	- the URL guard;
	- robots, cached per host per run, applied per format (pin-down 11): page formats use our group, else `*`; `squarespace` uses only a group naming us; `ics` has no check;
	- the per-host one-per-second pacing (with an injectable clock and sleeper for tests);
	- conditional-GET headers;
	- following a 3xx up to 3 hops, each guarded;
	- the per-source request cap;
	- the honuware options from §1.

	**Tests:** every refusal (scheme, a private IP literal, a redirect to a private IP, robots); 304 handling; the hop limit; the request cap; the `If-None-Match` round trip; pacing.
- [ ] 4.7 **`feed_importer`** (`ImportDueFeeds(nowUs, budget)`, `ImportSource(sourceId, nowUs, optional documentText)`):
	- per source, through the work queue (pin-down 3): start the item → fetch → parse → text filters → `IngestItem`s → one finishing transaction (`WorkQueue::Finish`, `IngestEvents`, `TouchLastScanned`, `UpdateFeedValidators`, a `scan_runs` row, and the "missing from the feed" list). When the finish check fails, only the `cancelled` or `timed_out` run row is written;
	- **after 3 trailing failures it raises one admin alert** (`TableHelpers::AdminAlerts::AddAdminAlert`), which honuware's `notify_admin_alerts` job emails;
	- **`documentText`** parses supplied text instead of fetching. That's for single-document formats only, and it's what the test_helper uses.

	**Tests:** a full run over two fake sources (one ok, one failing) that leaves the good one's events and both runs; the time budget stops early and the next run resumes; the third failure raises exactly one alert; filters; `documentText`; a source with a live work item is skipped; a cancelled item, and one taken over after its deadline, write only their run rows; a source disabled mid-run writes no events.
- [ ] 4.8 **The ingest rules, in EV1's `EventHelper`** (same stream; pin-downs 7, 8 and 10):
	- `IngestItem.cancelled`;
	- **`IngestItem.allDay`** (pin-down 7): always pending, even with `auto_approve`; the all-day review note; and on re-import, only the first day is compared, so a curator's hours survive;
	- the create-time venue name match, default categories and scene tags, and series title match;
	- `auto_approve`;
	- new outcome constants (`cancelled_to_pending`, `skipped_cancelled`) and the review notes.

	The `/api/admin/ingest_events` JSON gains optional `cancelled` and `allDay`.

	**Tests:**
	- each rule fires only at creation, and a curator's edit survives a re-ingest;
	- the venue match picks the right room and falls back to the source's venue;
	- a cancelled approved event becomes pending with its note, and a cancelled new one is not created;
	- auto-approve creates approved, and a major change stays approved;
	- an all-day item lands pending with its note, even from an auto-approve source;
	- a curator's hours on an all-day event survive a re-import with the same first day;
	- a new first day moves it to the new days, midnight to midnight, and back to pending;
	- unknown default slugs are reported.
- [ ] 4.9 **Two libraries, for EV5** (EV5's first ask). The worker EV5 plans never opens a database connection, so:
	- **a fetch library with no database dependency:** `robots_policy`, `feed_fetcher`, `link_list_reader`, the parsers and the page-list adapters. It may link foundation's http, and nothing from table_helpers or endpoints;
	- **`business_logic/feeds`:** `feed_importer`, linking the fetch library plus table_helpers.

	Register both in `honuware_layering.cmake`. **Test:** the layering check itself.
- [ ] 4.10 **The read interval setting** (OQ11): `feed_import_interval_hours`, default **24**, allowed 1–168, in `config_secrets` with `LoadFeedSettings` / `SaveFeedSettings`, the same pattern as EV4's past-event settings (`business_logic/events/past_event_settings.h`). A missing, blank or out-of-range value reads as the default. `ImportDueFeeds` uses it for the due age (pin-down 13).

	**Tests:** the default; the range; a bad stored value reads as 24; a source read 23½ hours ago is due at the default, and one read 22 hours ago isn't.

Split for two streams (D7):

#### 4a Fetch library: parsers, robots and fetcher (4.1–4.6, the fetch half of 4.9)

**Touches:** repos: communityfinder · hot files: honuware_layering.cmake (adds) · migration: none · depends on: EV6 1

#### 4b Ingest rules and the read interval (4.8, 4.10)

**Touches:** repos: communityfinder · hot files: app_secret_keys.h (adds) · migration: none · depends on: EV6 2

#### 4c The importer (4.7, the `business_logic/feeds` half of 4.9)

**Touches:** repos: communityfinder · hot files: honuware_layering.cmake (adds) · migration: none · depends on: EV6 3, EV6 4a, EV6 4b

### 5. endpoints

**Touches:** repos: communityfinder · hot files: web_app.cpp (adds), submission-settings.ts (adds) · migration: none · depends on: EV6 4c

- [ ] 5.1 **`POST /api/admin/import_event_feeds`** (`admin_import_event_feeds.cpp`), the scheduled job:
	- **who:** `run_scheduled_jobs` (the scheduler account and Administrator), through §1.4's handler;
	- **body:** empty. It runs the due sources within the 60-second budget;
	- **returns** a count summary, such as `{"sources_run": 3, "ok": 2, "fetch_failed": 1, "created": 14, …}`, logged server-side like EV4's jobs;
	- **idempotent and self-gating**, as scheduler endpoints must be;
	- anchored in `web_app.cpp` per the volatile-anchor rule.
- [ ] 5.2 **`POST /api/admin/event_sources/{id}/import`**, a curator's "Import now":
	- **who:** `manage_events`;
	- imports that one source now, due or not, and returns its run summary;
	- the same work-queue rule (pin-down 3). A source that's already running answers with `already_running` in its summary instead of a second run.

	*Why two endpoints (changed 12/6):* v0.1 had one endpoint that took either an empty body or `{"sourceId": N}`, gated on either permission. The shared job handler checks only `run_scheduled_jobs` and expects an empty body, and the scheduler account shouldn't get `manage_events`. Two routes keep each gate simple. EV5's "Scan now" has the same shape. A button in the admin source editor is a small later follow-up.
- [ ] 5.3 **Tests:**
	- 401 and 403 for both, with `scheduled_job_routes_test.cpp` extended to the new job route;
	- an empty body with nothing due;
	- "Import now" on a source that isn't due;
	- an unknown source gives 404;
	- "Import now" on a source with a live work item answers `already_running`;
	- **`ThreadPool::Shutdown()` before the database assertions**, per the testing conventions.
- [ ] 5.4 **The read interval on the admin events settings page** (OQ11, §4.10):
	- `GET` / `PUT /api/admin/feed_settings`, gated like `/api/admin/past_event_settings`; an out-of-range value answers 400 with the field's name;
	- a "Feed imports" card on the events settings page (`submission-settings`), beside the past-events card: "Read each feed every [24] hours", with its offline-demo mock store.

	**Tests:** 401/403, the round trip, the range error; the card's spec (shows the value, saves, shows the range error).

### 6. EV4 wiring

**Touches:** repos: communityfinder · hot files: communityfinder_job_catalog.cpp (adds), scheduled_jobs.cpp, web_app.cpp (adds) · migration: none · depends on: EV6 5

EV4 is built, so this section is done with the rest of EV6, not deferred.

- [ ] 6.1 **Turn on the import job.** In `communityfinder_job_catalog`, `importEventFeedsSeconds` defaults to **3600**, and the `--import_event_feeds_interval` flag's help drops "reserved, leave at 0." Each tick imports what's due within the 60-second budget.
- [ ] 6.2 **Add it to `Jobs::RunScheduledJob`**, so the test_helper's `run-job --name=import_event_feeds` and the endpoint share one path. It needs §1.4's runner shape, so the entry point gains a branch (or a sibling function) for jobs that open their own transactions.
- [ ] 6.3 **Add `cleanup_scan_runs`**, daily (86400): it deletes runs older than 180 days through `ScanRuns::DeleteOlderThan`. It's an ordinary one-transaction job, so it uses honuware's existing `PostScheduledJob`. It needs an endpoint and its anchor, a catalog field and `--cleanup_scan_runs_interval` flag, and a `Jobs::RunScheduledJob` entry. *EV5 §7.2 later widens it to `listing_checks` and resolved findings.*
- [ ] 6.4 **Add `cleanup_work_items`**, hourly (3600): the cleanup pass for the work queue (OQ10). It removes items past their deadline through `WorkQueue::DeleteExpired` and counts them. A crashed run's item is already taken over by the next run (pin-down 3), so this only clears what's left. An ordinary one-transaction job, with the same endpoint, anchor, catalog field, `--cleanup_work_items_interval` flag and `Jobs::RunScheduledJob` entry as 6.3.
- [ ] 6.5 **Tests:** the catalog test (all three jobs present at their defaults, and dropped at 0); `RunScheduledJob` on an empty database reports exactly each job's count keys; the routes test.
- [ ] 6.6 **Leave the `run_event_scan` slot alone.** EV5 §7.1 removes it.

### 7. test_helper commands

**Touches:** repos: communityfinder · hot files: command_runner.cpp (adds), main.cpp (adds) · migration: none · depends on: EV6 6

- [ ] 7.1 **`import-feed --source_id=N [--file=path]`:** imports one source now. With `--file`, it parses the file instead of fetching, so offline development and the 11/1 captures work with no network.
- [ ] 7.2 **`list-scan-runs [--source_id=N]`:** the latest runs with outcome, counts and details.
- [ ] 7.3 **`create-feed-source --format=ics --url=… [--venue_id=N]`:** a source row for local testing.
- [ ] 7.4 **`run-job --name=import_event_feeds`**, **`--name=cleanup_scan_runs`** and **`--name=cleanup_work_items`** work through §6.2, with no new command.
- [ ] 7.4a **`list-work-items`** and **`cancel-work-item --id=N`:** the queue's live items (kind, key, sequence id, age, deadline), and the cancel that OQ10 asks for. A button for curators can come with the "Import now" button (§5.2).
- [ ] 7.5 **One-shot mode:** declare `--source_id`, `--file`, `--format`, `--url`, `--venue_id` and `--id` in the test_helper's `main.cpp`, reusing any flag that already exists. EV4 §8.4 found that commands tested through the registry never notice a missing flag.
- [ ] 7.6 **Tests** in `events_commands_test.cpp`'s style: `--file` over a small fixture creates pending events; a second run is all `unchanged`; `cancel-work-item` marks a live item cancelled, and an unknown id says so.

### 8. Turning the feeds on (content-ops, rides GD4a)

- [ ] 8.1 **Set `feed_format` on the sources the Findings marked "Yes":**
	- **`squarespace`:** Kremwerk complex, Cuff, Queer/Bar, Unicorn, Rendezvous (with `include_text`), PNW Black Pride, Three Dollar Bill;
	- **`ics`:** Club Z, PFLAG, Rainbow City (the concerts feed only), Rain City Soccer (Kickabouts, Programs, Ripple Effect and Skills Clinics as four sources), Entre Hermanos, ECSA. **Pan Eros / Gallery Erato is entered but left disabled** until the 18+ events bucket ships (OQ9);
	- **`json_ld`:** the Le Faux show page;
	- **`json_ld_list`:** El Sueñito's event sitemap (excluding `Bellingham`; include `queer|drag`).

	Set each source's default categories and scene tags while entering it.
- [ ] 8.2 **The asks**, for RT5's outreach (each yes recorded in `feed_permission_note`):
	- **Tell the Squarespace venues** that we read their events list, and that a word to us stops it. They can't edit their robots.txt, so that word is their opt-out (OQ1). It's a courtesy, not an ask: the import doesn't wait on it;
	- **Queer Mountaineers:** does it keep one calendar (Google, Eventbrite organizer, SweatPals host) for all its gym nights? One organizer source would replace seven gym booking systems;
	- TRACTION; Queer Social Club; Charlie's Queer Books;
	- **Seattle Quake's calendar address**;
	- **LeagueApps keys** from OutLoud, Queer City Sports and ECSA;
	- Pride Sports Seattle; GSBA's calendar export; EverOut and Out x Out terms.
- [ ] 8.3 **The GD4 corrections** from §Findings:
	- the dead and hijacked domains (Neighbours, Great American Casino);
	- the renamed CC's and Club Z's real domain;
	- the gone sources;
	- the parked Comet site and the unconfirmed Caliente night;
	- the climb-night rotation (Half Moon's Tuesday, Edgeworks' missing 2nd Wednesday).

	GD4 v0.1.1 carries the first batch.

### 9. Gates

**Touches:** repos: communityfinder · hot files: build_and_test.sh · migration: none · depends on: EV6 7

- [ ] 9.1 The docker gate green with the new test count, and the floor in `build_and_test.sh` raised. The Windows build and tests run too ("Windows: N passed. Linux: M passed.").
- [ ] 9.2 **No test touches the network.** Every fetch goes through the test HTTP client.
- [x] 9.3 **The strict pinned gate** after H14's push (§1.6): a fresh clone with no honuware override, on both platforms. *Done 12/17 at honuware `4646999`: Windows: 2989 passed. Linux: 2989 passed. Details in §1.6. 9.1 still runs at the bucket's end with its own count.*
- [ ] 9.4 **A live smoke run, by hand** (Levi or Mason, on a dev database). Re-check each feed first, since the Findings are from 11/1.
	1. `import-feed` against PFLAG's ICS, Kremwerk's JSON, and Rain City's Kickabouts;
	2. the events appear pending in `/admin/events`;
	3. approve a few and see them on `/events`;
	4. **compare the Kickabouts dates with the club's Google Calendar page.** The fall-back DST case is covered by tests; check across the next change (3/14/2027) once it's inside the 90-day window;
	5. `list-scan-runs` shows the runs, and a second run shows `unchanged` or `not_modified`.
- [ ] 9.5 **The scheduled run:** `communityfinder_helper --import_event_feeds_interval=60`, with the other jobs at 0, against the local server. The server log shows `job_ran path=/api/admin/import_event_feeds` with counts. The first tick imports the due sources, and later ticks find nothing due. Then set a source's `last_scanned_at_us` back a day and see the next tick pick it up.
- [ ] 9.6 The live seed check (`--recreate_database`, run by Mason, announced and destructive) with the new columns and table. Mason's own dev database needs the same rebuild to get them.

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
