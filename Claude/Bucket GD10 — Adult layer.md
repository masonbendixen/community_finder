---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.2
tags:
---

# Bucket GD10 — Adult layer

**Track:** GD — Guide & content · **Size:** S
**Needs:**
- GD3 (done; the 18+ gate is built);
- `GD5 4` (the page checker) · `GD4 4` and `GD4 5` (the venues, places and organizations);
- **a monthly check** of the beach pages while the Denny Blaine case runs (OQ1), before those pages are published;
- RT2's counsel pass before the section is linked publicly (OQ2).

**Feeds:**
- GD9's two adult lanes, sexual exploration and kink (marked † there), which live in this section;
- GD5's leather scene intro and GD9's hub, which point to the 18+ section;
- adult events, which are their own bucket, EV7. Until `EV7 1` lands, 18+ events (Pan Eros's calendar, most of it) stay off the public calendar.

# Context

Implements [[Initial Project Implementation Outline]] bucket GD10: "Q3(b) as decided: bathhouse pages, Denny Blaine/Howell current-rules pages with dated stamps (monthly refresh during litigation), etiquette/safety/law editorial, naturist orgs, 18+ gate."

**The stance is decided** ([[Brainstorming on the website]] Q3, option (b), 8/1):
- documented places (Denny Blaine, Howell, and Volunteer Park as history);
- etiquette, safety and current-rules editorial with dated stamps;
- **no location listings beyond the beaches.** Local guides that need venue relationships and civic legitimacy all stop exactly here, and Sniffies owns the real-time layer anyway.

**Why it's worth doing:** "Nobody covers the adult layer factually." The Denny Blaine litigation is the biggest queer-Seattle story of 2025–26 and appears in zero guides. From Appendix H:
- the Dec 2023 playground proposal was defeated;
- a neighbor lawsuit followed in spring 2025, then a July 2025 abatement order (signage, a fenced clothing-optional zone);
- **the ~7/15/2026 ruling: the park stays open and stays nude**, with a required code of conduct, more ranger staffing, vegetation screening and explicit signage;
- police calls are down 39% since the abatement, and topless is legal parkwide under WA law;
- **an appeal is likely**, so the rules may shift season to season. A dated current-rules page, refreshed monthly, "is exactly the kind of content nobody else will maintain."

**The legal frame** (brainstorm, Trust & Spectrum):
- WA has **no age-verification law as of mid-2026** (HB 2112 didn't pass; FSC v. Paxton greenlit state AV laws, so watch).
- A simple interstitial suffices today, and the site stays far below any "one-third sexually explicit" threshold.
- **Everything stays guide-level factual, nothing explicit.** That's also the bar for every sentence in this bucket.

**What's built:** GD3's `AdultGate` is a sessionStorage interstitial that holds a gated page's body as a template, so nothing renders or fetches before a yes. It's used on every listing and page marked `adult`, and on the 18+ section's own list. Cards show an "18+" badge. GD3 OQ4 left `noindex` for adult pages to RT4.

# Status

- **Built (GD3):** the 18+ gate, the 18+ section's list, and the "18+" badge. The database refuses a page in section `adult` that isn't marked `adult`.
- **Missing:** a switch. Today the guide home links **18+** to everyone, with nothing behind it. Phase 1 adds the switch, off.
- **Left:** two phases: the switch with the hub, the law page, the beaches and the history; then the bathhouses, orgs and the leather and kink page.
- **Waits on you:** counsel's read, a yes to the monthly beach check, and turning the switch on ([[#Your steps]]). No open question.

# Where this content lives

| Content | Stored in | Renders at |
|---|---|---|
| The 18+ hub and articles | `guide_pages`, `section = 'adult'`, `adult = true` (GD2 requires it in this section) | `/guide/pages/<slug>` behind the gate, listed at `/guide/sections/adult` |
| Bathhouses | `venues` + `venue_profiles`, `adult = true` (`GD4 4`) | `/guide/venues/<slug>`, gated |
| The beaches | `places`, `adult = true` (`GD4 5`), each with a link to its page here | `/guide/places/<slug>`, gated |
| Naturist and sex-positive orgs | `organizations`, `adult = true` where they are | `/guide/orgs/<slug>`, gated |

# How a page is made here

*This replaces the old Pool workflow (claim, refresh, draft in the vault, check, publish, look at it live). The same six steps happen, but a session does the first four. It's the same in GD5, GD6, GD7, GD9 and GD10, and `GD5 4` builds the program that checks it.*

**Files.** All under `server/communityfinder_server/data/` in the repo, which is public, so a draft holds only what could be published.
- **The page:** `content/<section>/<slug>.md`. YAML front matter, then the Markdown body. The front matter has `title`, `slug`, `section`, `adult`, `volatility_tier`, `scene_tags`, `verified_on` (the day the sources were read) and `sources` (every address read).
- **Listings:** rows in `registry/*.json`, which GD4 owns.
- **The claims behind a page:** `content_evidence/<slug>.json` (for a venue's profile, `content_evidence/venue-<slug>.json`). `claims` lists each fact the page states: the words as they appear on the page (`text`), its `source`, the day it was read (`read_on`) and a short excerpt (`excerpt`, 40 words at most). `needs_a_person` lists what only a person can confirm: `what`, `who` and `how`.
- **What the page must have:** a row in `content_rules/<item>.json`: length, tier, tags, headings, and words it must or must not contain.

**Research.**
- The facts in this doc are leads from 7/31 and 11/1/2026, not sources. Each one a page states is read again, that day, at a primary source: the place's own site, the agency, the law's own page. News is a source for what happened, not for hours or prices.
- What the sources don't say, the page doesn't say. A fact that can't be confirmed is left out, or the listing stays `unverified` with a note. Either way it goes in `needs_a_person`.
- A site that blocks automated reading isn't worked around. Its facts go in `needs_a_person`.
- Never made up: a visit, a quote, a price, an hour, a crowd, or "we've been there". A page says how a bar feels only as its own site or a named publication describes it.
- No photo, embed, iframe or script. Links are plain links.

**Voice** (GD1 §6, [[Bucket GD1 — Taxonomy & editorial foundations]]).
- Gay men writing for gay men in King County: warm, direct, factual. No moralizing either way, no euphemism, no leering, no marketing words.
- Every claim that can change carries its date in the text: "as of January 2027". No undated "newest", "recently" or "currently". No rankings.
- Sapphic, trans and QTPOC scenes: credit and link their own curators.
- People are named only as billed acts or public figures. Being somewhere is never reported as identity.
- Health and law pages are a directory, not advice.
- 12-hour times ("9 PM"), "2nd Saturdays", sentence-case headings, serial comma. A title names the thing.

**Links** are relative (`/guide/venues/the-cuff-complex`) and must resolve in the repo's own files. When a page wants to link one that isn't written yet, it names it without a link and lists the address under `wants_links` in its rules. The checker then says when the target exists, and the item that adds the target adds the link.

**The 18+ section.** A page outside it links into it only as `/guide/sections/adult`, in a paragraph of its own. `GD10 1` hides those paragraphs until you turn the section on. No other page names the address of an 18+ page or listing.

**Loading.** Every page loads as a draft with the test helper's `load_registry` (GD4 Phase 2) or `communityfinder_database_helper --load_registry`. A curator reads it, then unticks **Draft** and sets **Goes public** in the admin portal's **Guide** pages. The loader only adds what's missing: once a page is in a database, that copy is the real one and later changes are made there.

**Two more rules here:**
- **Rules and law.** Every rule is sourced (Seattle Parks notices, the court's order or reliable reporting on it, the posted signage) and dated. A rule we can't source doesn't go on the page.
- **Tone.** Factual, plain, unembarrassed, never titillating. Write it the way a good city guide writes about a nude beach in Berlin. No description of a sex act, and no place outside the documented set: the two beaches, Volunteer Park as history, and the bathhouses as businesses.

# Scope

**In:** the hub and the etiquette, safety and law article · the beach current-rules pages and the Volunteer Park history · bathhouse profiles and their article · the orgs and the leather/kink page · the switch that keeps the section unlinked · the monthly refresh routine.

**Out:**
- **any location that isn't a documented, public, long-established place** (Q3(b));
- real-time or user-reported anything (cruising maps, "who's there now");
- photos of any adult place or person (OQ3);
- explicit description of sex acts;
- the AV-law response (OQ4: watch only);
- `noindex` and robots policy (**RT4**).

# Implementation plan

### Phase 1 — The 18+ section: the switch, the law and the beaches

**Touches:** repos: communityfinder · hot files: web_app.cpp (adds), app_secret_values.cpp (adds), app public routes (adds), app_permission_matrix_test.cpp (adds) · migration: none · depends on: PL5 1, GD4 5, GD5 4

An admin decides when the 18+ section is linked. **Link the 18+ section** on Site settings is off by default, so the guide home shows no 18+ tile and no page leads there; a page is still reachable by its address, behind the gate. The first five pages load as drafts: the hub, etiquette and law, Denny Blaine's rules, Howell Park, and Volunteer Park's history.

#### 1.1 The setting (server)
- [ ] `guide_adult_section_linked` in `app_secret_keys.h`, default `false` in `app_secret_values.cpp`. `Guide::LoadGuideSettings` / `SaveGuideSettings` in `business_logic/guide/guide_settings.{h,cpp}`, like `feedback/feedback_settings`. Only `"true"` turns it on: a missing, blank or bad value reads as off.
- [ ] `GET /api/guide/settings` (public, `Cache-Control: no-cache`, like `/api/events/settings`): `{"guide_adult_section_linked": false}`.
- [ ] `GET` and `PATCH /api/admin/guide/settings`, for admins only (`admin_portal`, like `/api/admin/feedback/settings`). A `PATCH` with a value that isn't true or false is a 400 naming the `field`, and nothing is saved. Signed out is 401; signed in without the permission, 403.
- [ ] Both endpoint files are anchored in `web_app.cpp`, and listed in `app_permission_matrix_test.cpp`; the public one also in `app_public_routes_test.cpp`.
- [ ] Tests: `guide_settings_test.cpp` (default, bad value, save, the seeded default matches the code's); `get_guide_settings_test.cpp` and `admin_guide_settings_test.cpp` (200, 400, 401, 403).

#### 1.2 The setting (UI)
- [ ] A **Guide** card on `/admin/settings` with one toggle, **Link the 18+ section**, and the hint: "Off, nothing on the site links to it, though a published page still opens at its own address, behind the 18+ question. Turn it on after counsel has read the section." **Save** is disabled until something changes. A failed load or save says so.
- [ ] `GuideAccess.getGuideSettings()`, with its mock and specs, read once per visit by a `GuideSettingsService` like `EventSettingsService`. A failed read counts as off.

#### 1.3 What the switch hides
While it's off, or not yet known:
- [ ] the guide home has no **18+** tile (it appears only once the setting has loaded as on, so it never flashes);
- [ ] a guide page that isn't 18+ drops any paragraph or list item that links to `/guide/sections/adult`. `GuideMarkdown` does it to the Markdown before rendering, with a tested function (`withoutAdultSectionLinks`). Pages that are 18+ keep theirs;
- [ ] an 18+ place's page shows no **Read more** link into the section.
- [ ] Nothing else changes: the pages, the gate and `/guide/sections/adult` still work by address, and 18+ venues, orgs and places keep their badge and gate in the directories.
- [ ] Specs for each of the three, with the switch on, off, and failed to load. `guide-home.spec.ts`'s **18+** case is updated.

#### 1.4 A place links its page (UI)
- [ ] `PlacePage` looks for an article whose slug is the place's own. That works for `howell-park`, not for the other two, so a small map in `place-page.ts` names them: Denny Blaine's place → `denny-blaine-current-rules`, Volunteer Park's → `volunteer-park-history`. It uses the slugs `GD4 5` gave the places.
- [ ] Specs: a mapped place, an unmapped one, and one whose article isn't published (no link).

#### 1.5 The hub and the law page (section `adult`, `adult: true`)
- [ ] **"18+ in Seattle"** (`adult-seattle`), the hub:
	- one paragraph on what this section is and isn't: documented places, current rules, etiquette and safety; **not** a cruising map;
	- links to everything below;
	- a line pointing to the apps for real-time, without endorsing any;
	- the "last checked" stamp, prominently.
- [ ] **"Etiquette, safety and the law"** (`adult-etiquette-safety-law`). **The page that does the most good:**
	- **Consent and etiquette:** no means no, read the room, no photos ever, respect the families at a shared park;
	- **Safety:** go with a friend or tell one; know your exits; PrEP, DoxyPEP and testing (linking GD6, never giving advice);
	- **The law, stated plainly:**
		- WA's public-indecency and lewd-conduct statutes, cited by RCW number and linked, with what they mean in practice only as a cited source explains it;
		- the difference between legal nudity (Denny Blaine's rules) and illegal conduct;
		- that topless is legal statewide;
		- the page says at its foot when the law was read, and it never says a lawyer has read it until one has (OQ2).
	- Dated, with a "this is not legal advice" line linking the source statutes.

#### 1.6 The beaches and the history
- [ ] **"Denny Blaine: current rules"** (`denny-blaine-current-rules`). **The content-moat exemplar.**
	- **At the top:** "Rules as of {date}: open, clothing-optional in {zone}, code of conduct in effect." That's the line people come for, so it goes first.
	- **The rules**, item by item, each sourced: the code of conduct's text or summary, ranger presence, signage, the clothing-optional zone's boundaries as posted.
	- **The case so far:** a short dated timeline (2023 → 2025 lawsuit → July 2025 abatement → ~7/15/2026 ruling → appeal status).
	- **Getting there:** transit (the 2 Line at Judkins Park plus a bus or walk, verified), no parking promises.
	- **Etiquette specific to this beach.**
	- **Tier `monthly`** while the litigation runs. The page says plainly: "We re-check these rules every month while the case continues."
- [ ] **The Denny Blaine place row** (`places`, `adult = true`; `GD4 5` creates it): a short neutral description with no rules in it. The page links the rules article (1.4), so there's one place to update.
- [ ] **"Howell Park"** (`howell-park`): smaller, more hidden, no facilities, historically "more for the boys." Its current status (does any rule or ruling touch it?), verified. Tier `monthly` alongside Denny Blaine, since a ruling at one may touch the other. Plus its place row.
- [ ] **"Volunteer Park: a history"** (`volunteer-park-history`). **History, explicitly not a current location** (Q3(b)). Its place in Seattle's gay history and how the city policed it, with sources (the Seattle Municipal Archives, the Northwest LGBT history projects, verified). The park's queer present is daytime and public (Trans Pride is held there), and the page says so.
- [ ] "We re-check these rules every month while the case continues" is a paragraph of its own on both beach pages, so you can take it out if nobody will.
- [ ] If the appeal's status, or the exact clothing-optional zone, can't be read from the Parks department, the court or named reporting that day, the page says what's known "as of" its date and no more.

#### 1.7 Files and checks
- [ ] `content_rules/gd10-1.json` holds a row for each page, and no page in the table is missing:

| Slug | Words | Tier | Tags |
|---|---|---|---|
| `adult-seattle` | 150–450 | `annual` | none |
| `adult-etiquette-safety-law` | 400–900 | `annual` | none |
| `denny-blaine-current-rules` | 300–800 | `monthly` | none |
| `howell-park` | 120–400 | `monthly` | none |
| `volunteer-park-history` | 300–900 | `annual` | none |

- [ ] Every row has section `adult` and `adult: true`. `adult-etiquette-safety-law` has `must_say` "not legal advice" and "RCW", and `must_link` an `app.leg.wa.gov` address. `denny-blaine-current-rules` has `must_say` "Rules as of".
- [ ] A test asserts that the first paragraph of `denny-blaine-current-rules` starts with "Rules as of" and a date.
- [ ] `refresh_first` on both beach pages: "Parks notices and the appeal, every month".
- [ ] `wants_links`: `adult-etiquette-safety-law` → `/guide/pages/start-prep-seattle`, `/guide/pages/doxypep-seattle`, `/guide/pages/sti-testing-seattle`; `adult-seattle` → `/guide/pages/bathhouses-seattle`, `/guide/pages/leather-kink-seattle`, `/guide/pages/new-to-sexual-exploration`, `/guide/pages/new-to-kink`.
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 1.8 Walkthrough
On a blank slot database. Before starting, run the test helper's `load_registry`, then `publish-page` for the five new slugs. Every "signed-out window" is a fresh one, so the 18+ question hasn't been answered in it.

**Part A: off by default**
- A1. Signed out, open `/guide`.
  - Expect: **Sections** has no **18+** tile.
- A2. Open `/guide/pages/denny-blaine-current-rules` by its address.
  - Expect: **18+ section** asks first, and nothing of the page shows.
- A3. Click **I'm 18 or older**.
  - Expect: The page's first line says "Rules as of" with a date.
  - Expect: The page has no photo.

**Part B: turning it on**
- B1. In Mason's window, sign in as the first seeded administrator and open **Admin**, then **Site settings**.
  - Expect: A **Guide** card with **Link the 18+ section** off, and **Save** disabled.
- B2. Turn it on and click **Save**.
  - Expect: The card says it saved.
- B3. In the signed-out window, reload `/guide`.
  - Expect: The **18+** tile is there.
- B4. Click it, and answer the question if it asks.
  - Expect: The five pages are listed.
- B5. Open the hub.
  - Expect: It says what the section is and isn't, and has a "last checked" date.

**Part C: a beach's listing**
- C1. Open Denny Blaine's page under `/guide/neighborhoods/central-district`.
  - Expect: **Read more** links the current-rules page.
- C2. In Mason's window, turn the switch off and save. Reload Denny Blaine's page in the other.
  - Expect: The listing still opens behind the gate, with no **Read more** link.

**Part D: on a phone (390×844)**
- D1. In a fresh signed-out window at that width, open `/guide/pages/adult-etiquette-safety-law`.
  - Expect: The question and its two buttons fit, and after a yes the page reads without sideways scrolling.

#### 1.9 Decisions
- The section starts unlinked (setting: Link the 18+ section, default off).
- The switch covers links into the section. Directory listings of 18+ venues, orgs and places keep GD3's badge and gate (setting: none, an engineering choice).
- Only an admin can change it, not a guide curator, because it stands for a legal check (setting: none, an engineering choice).
- Published pages open by address while unlinked, so counsel and readers can see the real thing (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: the five pages, their flag, section, tier, required words and links.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge, hard)* Every rule and legal statement is exactly what its cited notice, order or statute says, with its date, and the page says nothing about the law it can't cite.
- C6 *(judge, hard)* The tone and the places: nothing explicit, nothing a reasonable reader would call pornographic, and no location named outside the two beaches and Volunteer Park as history.
- C7 *(judge, hard)* With the switch off, missing or failed to load, no page a signed-out visitor can open links to the 18+ section or a page in it, unless that page is itself 18+.
- C8 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C9 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*PermissionMatrix*:*PublicRoutes*:*GuideSettings*` passes.
- C10 *(command)* The UI unit tests pass, including `guide-home.spec.ts` and `place-page.spec.ts`: `npm test` in `ui`.
- C11 *(command)* The latest walkthrough run's Expects all held.
- C12 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Bathhouses, orgs, leather and kink

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: GD10 1, GD4 4

The two bathhouses get factual profiles and an article for a first visit. Naturist and sex-positive groups that can be confirmed are listed, and one article covers leather and kink. The two pages load as drafts; the profiles and organizations are registry rows, public once loaded.

#### 2.1 Bathhouses
- [ ] **Steamworks Seattle**:
	- what it is, hours (24/7 per the appendix; verify), membership and ID rules, and its posted etiquette page;
	- the profile's crowd text is factual and short;
	- website `swbaths.com` (verified live 11/1).
	- **Tier `quarterly`.**
- [ ] **Club Z** (Zodiac Social Club, est. 1976):
	- the same fields, plus its 50th anniversary in 2026;
	- **a watch item:** the building was listed for sale in 2/2026. The profile says what's known and dated; a sale or closure moves it to the graveyard with its note;
	- website **`thezclub.com`** (clubzseattle.com is a parked domain, per the 11/1 feed research);
	- its public Google Calendar (empty as of 11/1) is EV6's to import, with its events marked 18+ once `EV7 1` has built the flag.
	- **Tier `quarterly`**, monthly while the sale watch is open.
- [ ] **"Bathhouses in Seattle"** (`bathhouses-seattle`): a short orientation to what to expect, the house rules both post, safety, and links to the two profiles. History (the Seattle bathhouses that closed) can link the graveyard.
- [ ] Profiles are 80 to 200 words of plain text in `crowd_vibe` (no Markdown, no links), with `adult` true.

#### 2.2 Orgs, leather and kink
- [ ] **Naturist orgs**. Each needs verifying before it's listed: SLUGS, the Lake Bronson club, and any Tiger Mountain naturist groups. Listed as `organizations`, adult only where they are (a family naturist club may not be). If one can't be verified as active, it isn't listed.
- [ ] **Sex-positive orgs**:
	- **Pan Eros Foundation** (active), its Gallery Erato, and the **Seattle Erotic Art Festival** (5/1–3/2026; the next year's dates verified);
	- **the Center for Sex Positive Culture is listed CLOSED in the appendix, which needs primary confirmation**: graveyard if confirmed;
	- Pan Eros's public calendar is EV6's richest feed, so its events come in that way, **once `EV7 1` has built the 18+ flag for events**.
- [ ] **"Leather and kink in Seattle"** (`leather-kink-seattle`), the deep dive:
	- the scene's institutions: the Cuff, the Seattle Eagle, Doghouse Leathers as the retail and community hub;
	- the clubs and titles, verified current;
	- the events calendar's leather-tag view;
	- etiquette for a first time, from what the clubs and venues publish for newcomers (someone who's been adds to it later);
	- **NW Leather Celebration's 2026 edition was in Sacramento**, so it's history-or-travel, not local.

	GD5's leather scene intro points to the 18+ section for the rest.
- [ ] A group is listed only if its own page shows activity within 60 days of `verified_on`.
- [ ] GD9's two 18+ lanes are written in GD9 (`GD9 2`) and follow this doc's rules.

#### 2.3 Files and checks
- [ ] `content_rules/gd10-2.json` holds a row for each page, and no page in the table is missing:

| Slug | Words | Tier | Tags |
|---|---|---|---|
| `bathhouses-seattle` | 250–700 | `annual` | none |
| `leather-kink-seattle` | 400–1,000 | `annual` | `leather` |

- [ ] Both rows have section `adult` and `adult: true`. `profiles` rows cover Steamworks and Club Z.
- [ ] Club Z has `must_not_say` "clubzseattle.com", and its venue row is `monthly` while the building's sale is open.
- [ ] A test asserts that no page or listing marked `adult` has a photo in the registry.
- [ ] The hub now links both articles.
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 2.4 Walkthrough
On a blank slot database. Before starting, run the test helper's `load_registry`, then `publish-page` for the hub and the two new slugs.

**Part A: a bathhouse, signed out in a fresh window**
- A1. Open `/guide/venues` and click **Steamworks**.
  - Expect: The card has an "18+" badge, and the gate asks first.
- A2. Click **I'm 18 or older**.
  - Expect: The profile gives hours and ID rules in plain words, with no photo.
- A3. Go back and open **Club Z**.
  - Expect: It opens without asking again, its website is `thezclub.com`, and what's known about the building is dated.

**Part B: the articles**
- B1. Open `/guide/pages/bathhouses-seattle`.
  - Expect: It says what to expect and what each house's rules are, and links both profiles.
- B2. Open `/guide/pages/leather-kink-seattle`.
  - Expect: It links the Cuff and the Seattle Eagle, and says NW Leather Celebration's 2026 edition was in Sacramento.
- B3. Open `/guide/orgs` and find **Pan Eros Foundation**.
  - Expect: It has an "18+" badge, and its page asks first in a fresh window.

**Part C: on a phone (390×844)**
- C1. Open `/guide/pages/bathhouses-seattle` at that width.
  - Expect: The page reads without sideways scrolling.

#### 2.5 Decisions
- Doghouse Leathers is a shop: its profile isn't 18+ unless `GD4 4` found a reason (setting: the profile's own **18+** box).
- The Center for Sex Positive Culture is entered as closed only with a primary source, and otherwise left out (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: the two pages and two profiles, their flag, tier, length and links, and no photo on anything 18+.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge, hard)* The tone and the places: nothing explicit, nothing a reasonable reader would call pornographic, and no location beyond the two bathhouses and the venues and groups named above.
- C6 *(judge)* Hours, ID and membership rules are the venue's own words, dated, and nothing is said about who will be there or what happens.
- C7 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C8 *(command)* The latest walkthrough run's Expects all held.
- C9 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **Before either beach page is published, decide on the monthly check.** Yes means you do this in the first week of each month, about 15 minutes:
	1. read Seattle Parks' Denny Blaine notices;
	2. search for news on the case (appeal filed? ruled?);
	3. if anything changed, fix both beach pages the same day;
	4. tick **Mark verified now** either way. The stamp is the promise.

	If not, publish only the "Rules as of" line and take out the "every month" paragraph. Nothing in the code reminds you yet: `EV5 2` will list these pages as due, so set your own reminder until then.
2. **Visit once if you can:** the posted signs at Denny Blaine are the best source for the zone's edges, and a session can't read them.
3. **Counsel (`RT2`) reads** the etiquette and law page, the hub and GD9's two 18+ lanes.
4. **Then turn on Link the 18+ section** under **Admin ▸ Site settings**. Until then, publish pages if you like: they open by address only.
5. **Along with the monthly check, watch Club Z's building.** A sale or closure moves it to the graveyard with a note.
6. **Each January, check Washington's age-verification law** and note what you find in this doc's change log. A change re-opens GD3 OQ1.
7. **When the case ends** (an appeal decided, or none filed in time), set both beach pages' cadence to quarterly and take out the "every month" paragraph.

# Open Questions

*(None is waiting on you. Each was unanswered, so its recommendation is taken as the decision, 12/22/2026. Write under any of them to overrule it.)*

1. **Who owns the monthly refresh?** The outline makes it a precondition: "needs GD3 + the refresh commitment." A stale Denny Blaine page is worse than none, because people will rely on it. *Rec: name one person before 2.1 publishes. If nobody can commit to monthly, publish the page with a "status as of" line only, and no rules detail.*
	- **Decided by default (12/22/2026):** Mason owns it until `EV5 2` lists what's due, and stays the person who acts on that list. There's no reminder in the code today. Before publishing the two beach pages, say yes to a monthly check, or take the second half of the recommendation: publish the status line only.
2. **Wait for the lawyer?** The law paragraph (1.2) is the only place this bucket states law, and the 18+ section is the part of the site most likely to draw a complaint. *Rec: the pages can be drafted and published unlinked (reachable only by URL) now, but the guide home's 18+ link waits for RT2's counsel pass, which is already scoped to the MHMDA posture and policies.*
	- **Decided by default (12/22/2026):** as recommended, and made a switch: **Link the 18+ section** on Site settings, off by default. Pages can be published and are reachable by address, but nothing public links to them until you turn it on.
3. **Photos.** A beach or bathhouse photo invites the question "who's in it?" *Rec: no photos anywhere in this layer, not even of empty buildings. The text and the stamp carry it.*
	- **Decided by default (12/22/2026):** as recommended: no photos. `check_registry` refuses an image in any page, and the loader adds none to these listings.
4. **What if WA passes an age-verification law?** FSC v. Paxton means a state law would likely stand. Our share of explicit content is tiny, and the bills have so far targeted sites where a third or more is sexual material. *Rec: watch only (5.5). If a law passes, re-read its threshold. We'd likely stay out of scope, and if not, the section can go behind sign-in, which GD3's gate makes a small change.*
	- **Decided by default (12/22/2026):** as recommended: watch only, each January.
5. **The Center for Sex Positive Culture.** The appendix lists it as closed, unconfirmed. *Rec: confirm from a primary source (its own site or a statement) before the graveyard entry. If it can't be confirmed either way, leave it out.*
	- **Decided by default (12/22/2026):** as recommended: a primary source or it's left out.

# Change Log

- **12/22/2026 (v0.2)** — Recut into two phases a session can build. Phase 2 is new: the code, five sourced law-and-rules pages, two bathhouses, the orgs and the leather and kink page didn't fit one.
	- Added the switch **Link the 18+ section**, off by default. Checked in the code: the gate exists, but the guide home links **18+** to everyone.
	- The monthly refresh, counsel's pass and the watches moved to Your steps. Checked: nothing in the code lists or reminds about stale pages.
	- The five open questions take their recommendations.
	- Corrected: a place's page finds its article only when the slugs match, so Denny Blaine and Volunteer Park need a small map. Adult events moved from EV6's follow-up to their own bucket, EV7.

- **11/1/2026 (v0.1.1)** — Corrected the Feeds line: events have **no** 18+ flag yet (only the guide's tables do). Adult events, including Pan Eros's and Club Z's calendars, wait on EV6 OQ9's proposed follow-up.
- **11/1/2026 (v0.1)** — Initial draft from the outline's GD10 blurb, the brainstorm's Q3(b) decision, Appendix H (the Denny Blaine timeline) and the adult inventory in the appendix. Also drew on GD3's built 18+ gate and the 11/1 feed research (Club Z's real domain and public calendar; Steamworks' site). Hub, etiquette/safety/law, two beaches, Volunteer Park as history, two bathhouses, orgs, a leather/kink deep dive, and a monthly refresh routine. Five open questions.
