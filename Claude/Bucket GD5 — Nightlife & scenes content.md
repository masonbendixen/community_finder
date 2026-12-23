---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.2
tags:
---

# Bucket GD5 — Nightlife & scenes content

**Track:** GD — Guide & content · **Size:** M
**Needs:** GD3 (done: the pages these publish into) · `GD4 2` (the loader) · `GD4 3`–`GD4 6` (the venues, series, organizations and links these pages point to).
**Feeds:**
- milestone **M2**: "≥1 Pool section published with freshness stamps";
- milestone **M3**: "GD3 live with GD5-minimum content";
- RT4's target query family ("gay bars seattle");
- RT3's newsletter, which links scene pages;
- every other content bucket: Phase 4's page checker.

# Context

Implements [[Initial Project Implementation Outline]] Content Pool bucket GD5: "Venue crowd profiles, scene landings (bears/leather/jocks/sober/elders/geeks/BIPOC), the closure graveyard, 'where this scene talks' links. The durable low-volatility editorial core."

From [[Brainstorming on the website]]:
- **Pillar 2.1, nightlife venue profiles:** "the 'which bar is for which crowd' layer." Crowd and vibe are LOW-volatility, durable content; ownership and status are HIGH. Include the closure graveyard: history, a trust signal, and SEO nobody else has.
- **Pillar 2.2, scenes:** landing pages per subculture we can cover honestly. "Every scene gets the same respectful, factual treatment." Sapphic, trans and QTPOC scenes get link-out cards to their own curators, with credit.
- **Pillar 5.5:** "where this scene talks" link-out cards: community value with zero UGC risk.
- **The incumbent gap:** The Ticket's "First-Timer's Guide to Queer Nightlife" was written once and never maintained, and has four confirmed factual errors. Being the maintained version of that page is the point.

**The rules this content follows:** [[Bucket GD1 — Taxonomy & editorial foundations]] §2 (scene tags and coverage posture), §5 (date every volatile claim), §6 (voice: gay men for gay men, warm, direct, factual, zero moralizing, never euphemize, never leer) and §7 (the venue-profile and scene-landing templates). The outline's OQ9 sets the authorship model: **Claude drafts from the research; humans verify the feet-on-the-ground facts before publish; every page stamps its verified date.**

# Status

- **Built:** nothing here yet. The pages these publish into are (GD3): venue profiles, scene pages, articles and the graveyard.
- **Left:** four phases. **Phase 4, the page checker, runs first:** GD6, GD7, GD9 and GD10 wait on it too.
- **Waits on you:** reading what's written and publishing it, and the facts only someone who goes out can confirm ([[#Your steps]]). No open question.

# Where this content lives

| Content | Stored in | Renders at |
|---|---|---|
| A venue's crowd profile | `venue_profiles.crowd_vibe`: **plain text**. Blank lines become paragraphs (`white-space: pre-line`), but markdown and links don't render, so a profile names things and the scene intro links them | `/guide/venues/<slug>` |
| A scene's intro | `guide_pages`, `section = 'scenes'`, **slug = the scene tag's slug** (GD2's page-slug convention) | `/guide/scenes/<slug>` |
| Nightlife articles | `guide_pages`, `section = 'scenes'`, free slugs | `/guide/pages/<slug>` and `/guide/sections/scenes` |
| Closure notes | `venues.status = 'closed'` + `venue_profiles.closure_note` | `/guide/graveyard` and the venue's own page |
| "Where this scene talks" | `guide_links` (`GD4 6`) | profile and scene pages |

Links between pages are plain relative markdown links (`/guide/venues/the-cuff-complex`), keyed by slug (GD2 OQ5).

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

**A venue's profile is different in one way:** `venue_profiles` has no draft state, so a profile is public as soon as its row is loaded. Its human read is the item's sign-off, before it merges, and nothing loads into the live site before that.

# Scope

**In:** the crowd profiles for `GD4 4`'s venues · intros for every scene tag (8 full, 3 link-out) · four nightlife articles · the graveyard's history notes · "where this scene talks" coverage per scene.

**Out:**
- the 18+ layer (bathhouses, cruising, kink deep-dives: **GD10**; the leather intro here stays at the bar-and-social level and links into GD10);
- health (**GD6**);
- neighborhood rundowns, including White Center as the second gayborhood (**GD7**, which links here);
- the recurring-groups directory and onramps (**GD8**);
- photos (CM3);
- any ranking or "best of" list (OQ4).

# Implementation plan

### Phase 1 — Venue crowd profiles

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: PL5 1, GD4 4, GD5 4

Every venue in the guide says whose crowd it is, when to go and what to know first, instead of one to three bare facts. Closed venues get their story in the graveyard. The text goes into the `crowd_vibe` and `closure_note` of the `venue_profiles` rows `GD4 4` wrote; no row is added or removed.

#### 1.1 What a profile says
- [ ] In this order, in short plain-text paragraphs (no Markdown and no links: they don't render there):
	1. **Who goes:** the crowd, as the venue or a named publication describes it, never aspirationally;
	2. **The vibe**, and the nights that matter;
	3. **When to go:** busy nights, quiet nights, and the age skew, only where a source says so;
	4. **Practical notes:** cover, dress codes (leather nights), cash-only, accessibility if known, food;
	5. **History in a line**, dated ("est. 1983"; "sold to the Cuff's owners, June 2026").
- [ ] 80 to 200 words. A venue whose sources don't support 80 honest words gets a shorter one, with `short_because` in its rules row; it's never padded.
- [ ] The tier stays `quarterly`, the profile default. Queer/Bar's venue row stays `monthly` (`GD4 4`).
- [ ] `verified_on` is the day its sources were read. A venue that turns out to be closed isn't given a crowd profile: its row becomes `closed` with a dated `closure_note`, and the hand-over says so.

#### 1.2 The venues
- **Capitol Hill core**:
	- [ ] The Cuff Complex
	- [ ] Seattle Eagle
	- [ ] Diesel
	- [ ] Pony
	- [ ] CC's Seattle (renamed from CC Attle's; `ccsseattle.com`)
	- [ ] Madison Pub
	- [ ] Crescent Lounge
	- [ ] Union
- **Dance, drag and shows**:
	- [ ] Neighbours *(its old domain now redirects to a gambling site; confirm it's open, and link only its Instagram/Facebook)*
	- [ ] Massive
	- [ ] Kremwerk / Timbre Room / Cherry
	- [ ] Queer/Bar (re-check after the remodel)
	- [ ] Unicorn / Narwhal
	- [ ] Julia's on Broadway / Le Faux
	- [ ] Wildrose (a `sapphic` anchor we list, labeled accurately)
- **Beyond the Hill**:
	- [ ] Lumber Yard Bar
	- [ ] Boombox
	- [ ] Changes *(its site no longer resolves; confirm it's open)*
- **Queer nights at mainstream venues**. Describe the night, not the whole venue:
	- [ ] Southgate (Pride Skate)
	- [ ] Chop Suey (Flammable Sundays)
	- [ ] Comet (Caliente) *(the night couldn't be found anywhere on 11/1; confirm before writing)*
	- [ ] Rough & Tumble
	- [ ] Stoup (Board Gayme Night)
	- [ ] El Sueñito
	- [ ] Charlie's Queer Books
	- [ ] Royal Flush drag: its home, Great American Casino, closed 11/1/2026. Look for a new home. If there is none, no profile, and say so in the hand-over
	- [ ] every other profile `GD4 4` entered for a venue with a standing queer night (its doc's list: Jet City Improv, Phoenix Comics & Games, West Seattle Bowl, Gallery Erato, Raygun Lounge, Asylum Collective, Métier Brewing), each one describing the night
- **Graveyard notes**. Each closed venue's `closure_note` gets one or two dated sentences: what it was, when and why it closed, and where its crowd went if that's known. Framed as history, not loss-porn (GD1 §6):
	- [ ] The Comeback
	- [ ] R Place
	- [ ] Re-bar
	- [ ] Purr
	- [ ] Basic Plumbing / Tribe
	- [ ] Double Header

#### 1.3 Files and checks
- [ ] `content_rules/gd5-1.json` holds a `profiles` row for each venue above, with its word range. Neighbours' and Great American Casino's old domains are in `must_not_say` (both were taken over by gambling sites).
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 1.4 Walkthrough
On a blank slot database. Before starting, run the test helper's `check_registry`, then `load_registry`.

**Part A: a profile, signed out**
- A1. Open `/guide/venues` and click **The Cuff Complex**.
  - Expect: Under **The crowd** there are at least two paragraphs, and the first says who goes.
  - Expect: The foot of the page says "Verified" with a month and year.
- A2. Go back and open **Lumber Yard Bar**, then **Southgate Roller Rink**.
  - Expect: Lumber Yard's profile describes the bar.
  - Expect: Southgate's describes Pride Skate, not the whole rink.
- A3. Open any profile whose rules row has `short_because`, if there is one; otherwise open **Union**.
  - Expect: The text is short and complete, with no placeholder and no Markdown symbols showing.

**Part B: the graveyard**
- B1. Open `/guide/graveyard`.
  - Expect: R Place, Re-bar, Purr and the Double Header each show a closure note with a year.
- B2. Click **R Place**.
  - Expect: A **Closed** banner carries the same note.

**Part C: on a phone (390×844)**
- C1. Open `/guide/venues/the-cuff-complex` at that width. (If `GD4 4` used another slug, open it from the list.)
  - Expect: The profile reads without sideways scrolling.

#### 1.5 Decisions
- Profiles say only what sources say about a crowd; a regular's corrections come at sign-off (setting: none, an engineering choice).
- No new column for a profile draft; sign-off is the read before publishing (setting: none, an engineering choice).
- The live database is never overwritten: if it already holds a venue's profile, the new text is pasted by a curator (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: every open venue listed in 1.2 has a profile that meets its rules, or a recorded reason it doesn't; every closed one has a dated closure note.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge, hard)* No profile describes a crowd, age or mood as the site's own observation: each such statement is one the venue or a named publication makes.
- C6 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C7 *(command)* The latest walkthrough run's Expects all held.
- C8 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Scene intros

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: PL5 1, GD4 3, GD4 4, GD4 5, GD4 7, GD4 8, GD5 4

Each of the eleven scenes opens with a real introduction above its lists: what the scene is here, where it gathers, and how to walk in for the first time. The three scenes with their own curators get a short page that says so and credits them. All eleven load as drafts in section `scenes`, each with its scene tag's slug.

#### 2.1 What an intro says
- [ ] The eight full intros, 250 to 600 words each:
	- what the scene is here, in King County, now;
	- where it gathers, linking venue profiles and series;
	- the regular nights, linking series pages;
	- the orgs, linking org profiles;
	- how to walk in for the first time;
	- where it talks online (the link cards render from `guide_links`; the prose can name them too).
- [ ] The scene page already lists venues, orgs, places and events beneath the intro (GD3 §3.3), so the intro never repeats that as a list. **It's the human part.**
- [ ] "How to walk in for the first time" is built from what the groups say to newcomers, and it says who says it. A tip from someone who has been there is added by that person ([[#Your steps]]).

#### 2.2 The pages
- **Full-coverage scenes**:
	- [ ] `bear`: Diesel, the Cuff, Lumber Yard and Bear Social; White Center's bear-neighborhood character
	- [ ] `leather`: the Eagle, the Cuff, CC's Leather Social, Doghouse Leathers, Safeword. **Bar-and-social level only;** one paragraph of its own links the 18+ section (`/guide/sections/adult`) for the rest
	- [ ] `jock`: the 34+ leagues and how seasons work, climb nights, Frontrunners' Monday mini-run. Links GD8's sporty onramp
	- [ ] `sober`: recovery meetings (gay AA appears on no queer calendar anywhere), Qu-Art, sober-friendly socials and venues with real NA drinks. Links GD8's sober onramp and GD9's sober lane
	- [ ] `elders`: GenPride and Pride Place, Rainbow Elder Play & Connect, the 40+ onramp
	- [ ] `geek`: Seattle Gaymers, Board Gayme Night, Queer Geek!, Phoenix Comics
	- [ ] `furry`: *research pass needed*. The appendix has no furry venues or orgs. If nothing local and verifiable turns up, the intro says so honestly and points to regional cons and groups, and the tag stays on (OQ3)
	- [ ] `bipoc`: PNW Black Pride (The Gathering; August weekend), Latinx Pride, Entre Hermanos, UTOPIA WA, Eastside QTPOC Collective, Beardslee Latin Night. Organizers credited by name
- **Link-out scenes** (`sapphic`, `trans`, `qtpoc`). Short, about 150 words: what we list (the shared anchors: Wildrose, Trans Pride, T4T and so on), why we point elsewhere for depth (the coverage rule, said plainly and warmly), and credited link-out cards (Sapphie Taffy, Seattle Dyke Alliance, Gender Justice League, Ingersoll, Lavender Rights Project, UTOPIA WA):
	- [ ] `sapphic`
	- [ ] `trans`
	- [ ] `qtpoc`

#### 2.3 Files and checks
- [ ] `content_rules/gd5-2.json` holds a row for each page, and no page in the table is missing:

| Slug | Words | Tier | Tags |
|---|---|---|---|
| `bear` | 250–600 | `annual` | `bear` |
| `leather` | 250–600 | `annual` | `leather` |
| `jock` | 250–600 | `annual` | `jock` |
| `sober` | 250–600 | `annual` | `sober` |
| `elders` | 250–600 | `annual` | `elders` |
| `geek` | 250–600 | `annual` | `geek` |
| `furry` | 250–600 | `annual` | `furry` |
| `bipoc` | 250–600 | `annual` | `bipoc` |
| `sapphic` | 100–200 | `annual` | `sapphic` |
| `trans` | 100–200 | `annual` | `trans` |
| `qtpoc` | 100–200 | `annual` | `qtpoc` |

- [ ] `leather` has the 18+ paragraph and no other 18+ link. The three link-out pages name every curator listed for them above, each as a link.
- [ ] `wants_links`: `jock` → `/guide/pages/onramp-sporty`; `sober` → `/guide/pages/onramp-sober` and `/guide/pages/new-to-sober`; `elders` → `/guide/pages/onramp-40-plus`. Each is a link already if its page exists.
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 2.4 Walkthrough
On a blank slot database. Before starting, run the test helper's `load_registry`.

**Part A: a draft is private**
- A1. Signed out, open `/guide/scenes/bear`.
  - Expect: The page lists the bear venues and has no introduction beyond the one-line description.
- A2. Open `/guide/pages/bear`.
  - Expect: "Page not found".

**Part B: read it and publish it**
- B1. In a second window ("Mason's window"), sign in as the first seeded administrator. Open **Admin**, then **Guide**, and search the **Pages** tab for "Bears".
  - Expect: The page is listed as a draft in Scenes.
- B2. Open it and click **View its page**.
  - Expect: "Curator preview: this page isn't published." above the introduction.
- B3. Go back, untick **Draft**, set **Goes public** to yesterday, and click **Save changes**.
  - Expect: The list shows it as "Published".
- B4. In the signed-out window, reload `/guide/scenes/bear`.
  - Expect: The introduction shows above the venues, and the page ends with "Verified" and a month.
- B5. Click a venue named in the introduction.
  - Expect: That venue's profile opens without the whole site reloading.

**Part C: a scene we point elsewhere for**
- C1. Run the test helper's `publish-page --slug=sapphic`, then open `/guide/scenes/sapphic` signed out.
  - Expect: The introduction credits Sapphie Taffy and Seattle Dyke Alliance by name, as links.

**Part D: on a phone (390×844)**
- D1. Open `/guide/scenes/bear` at that width.
  - Expect: The introduction and the venue cards fit without sideways scrolling.

#### 2.5 Decisions
- The `furry` tag stays on even if the intro is thin (setting: the scene's own **Enabled** box, default on).
- The link-out pages are written like the others and load as drafts (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: all eleven pages exist with their tag, tier, length and links.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge, hard)* Sapphic, trans and QTPOC pages credit and link their own curators and claim no coverage of our own, and labels are the ones the groups use for themselves.
- C6 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C7 *(command)* The latest walkthrough run's Expects all held.
- C8 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — Nightlife articles and "where this scene talks"

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: GD5 1, GD5 2, GD4 6

Four articles: which bar is for which crowd, drag, a first night out on Capitol Hill, and the closed bars. The closed-venues page gains a link to its article. Every full scene either has a real online gathering place on its page or says plainly that it mostly meets in person.

#### 3.1 The articles (section `scenes`)
- [ ] **"Seattle's gay bars: which bar is for which crowd"** (`gay-bars-seattle`). The money page: RT4's top target query, and the page The Ticket got wrong.
	- It covers every open queer venue in one or two lines each, grouped by crowd (leather and bears · dance · drag and shows · low-key · beyond the Hill), each linking its profile.
	- It ends with "Gone but not forgotten," which links the graveyard.
	- **Tier `monthly`**, because it names many venues whose status moves.
- [ ] **"Drag in Seattle"** (`drag-in-seattle`): the regular shows (Le Faux, Mimosas Cabaret, Fridays Are a Drag, T4T, Centerfold, Judy; Royal Flush only if it has found a new home, since Great American Casino closed on 11/1/2026), brunches, etiquette (tip the queens: bring small bills), and where the big names play. Performers are named as billed acts (OQ2).
- [ ] **"Your first night out on Capitol Hill"** (`first-night-out-capitol-hill`): a walkable route by mood, practical notes (Link's Capitol Hill station, last trains, the rideshare crush at 2 AM), and the safety basics (buddy up, watch your drink, Seattle Police's non-emergency line versus 911). Links GD7's neighborhood page.
- [ ] **"Gone but not forgotten: Seattle's closed gay bars"** (`closed-gay-bars-seattle`): the history article over the graveyard. R Place, Re-bar, the Comeback, Purr, Basic Plumbing, Double Header, with dates and sources. **Tier `annual`.** The graveyard page itself has no intro slot, so this article is linked from `gay-bars-seattle` and from the graveyard page (3.2 below).

#### 3.2 The graveyard's link (UI)
- [ ] `/guide/graveyard` shows one line under its lead, **The stories behind these closures →**, linking `/guide/pages/closed-gay-bars-seattle`.
- [ ] The line shows only when that page is published: `GraveyardPage` asks for it with `getGuidePage`, as `PlacePage` does for its article, and shows nothing on a 404 or any other error.
- [ ] Specs (`graveyard-page.spec.ts`): published shows the line; missing hides it; a failed request hides it and the list still loads.

#### 3.3 "Where this scene talks"
- [ ] For each of the eight full scenes, confirm `GD4 6`'s `guide_links` rows name a live online gathering place: a Discord, a Bluesky account, an Instagram, a Meetup or a Facebook group. Fill gaps with rows in `registry/`.
- [ ] **Never invent one.** Each link was opened that day. One that needs a sign-in to see goes in `needs_a_person`.
- [ ] A scene with none says so in its intro: "This scene mostly meets in person; here's where."

#### 3.4 Files and checks
- [ ] `content_rules/gd5-3.json` holds a row for each page, and no page in the table is missing:

| Slug | Words | Tier | Tags |
|---|---|---|---|
| `gay-bars-seattle` | 500–1,000 | `monthly` | none |
| `drag-in-seattle` | 350–800 | `annual` | none |
| `first-night-out-capitol-hill` | 350–800 | `annual` | none |
| `closed-gay-bars-seattle` | 500–1,200 | `annual` | none |

- [ ] `gay-bars-seattle` links the profile of **every** venue that is a queer bar or club and isn't closed. A test reads the registry's open `venue_profiles` and fails for one that's missing, apart from the slugs in the rules row's `not_a_bar` list, each with its reason.
- [ ] `first-night-out-capitol-hill` states the last train as a dated fact from Sound Transit's own page, or leaves the time out.
- [ ] `wants_links`: `first-night-out-capitol-hill` → `/guide/neighborhoods/capitol-hill`.
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 3.5 Walkthrough
On a blank slot database. Before starting, run the test helper's `load_registry`, then `publish-page` for `gay-bars-seattle`, `drag-in-seattle` and `first-night-out-capitol-hill`.

**Part A: the bars page, signed out**
- A1. Open `/guide/pages/gay-bars-seattle`.
  - Expect: The bars are grouped by crowd, one or two lines each, with no numbers or rankings.
  - Expect: The page ends with **Gone but not forgotten**.
- A2. Click the first bar, then go back and click the last.
  - Expect: Each opens that venue's profile.
- A3. Open `/guide/sections/scenes`.
  - Expect: All three published articles are listed with a "Verified" month.

**Part B: the closed bars**
- B1. Open `/guide/graveyard`.
  - Expect: The closed venues show, with no "stories behind these closures" line.
- B2. Run `publish-page --slug=closed-gay-bars-seattle` and reload.
  - Expect: **The stories behind these closures →** shows under the lead.
- B3. Click it.
  - Expect: The article opens, with a year beside each bar.

**Part C: where a scene talks**
- C1. Open `/guide/scenes/geek`.
  - Expect: **Where this scene talks** shows at least one card naming its platform, or the introduction (published with `publish-page --slug=geek`) says the scene mostly meets in person.

**Part D: on a phone (390×844)**
- D1. Open `/guide/pages/gay-bars-seattle` at that width.
  - Expect: The page reads without sideways scrolling.

#### 3.6 Decisions
- The articles carry no scene tags, so "Related listings" doesn't repeat every bar under them (setting: none, an engineering choice).
- `gay-bars-seattle` is on the `monthly` tier because it names many venues whose status moves (setting: the page's own **cadence** field).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: the four articles and their rules, and that every open queer bar in the registry is on `gay-bars-seattle`.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge)* Every closing date and reason in `closed-gay-bars-seattle` comes from a named report or the business itself, and the article is history, not mourning.
- C6 *(command)* The UI unit tests pass, including `graveyard-page.spec.ts`: `npm test` in `ui`.
- C7 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C8 *(command)* The latest walkthrough run's Expects all held.
- C9 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 4 — The page checker

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: GD4 2

`check_registry` (from `GD4 2`) already refuses a page with bad front matter, a missing source or a dead link. This phase makes it also check what a page must contain and that its facts are backed by an excerpt, so a content phase can be tested by a program. **It runs before Phases 1 to 3**, and before any phase of GD6, GD7, GD9 or GD10. Pages with no rules row still load and pass; the checker lists them.

#### 4.1 The two files
- [ ] `content_rules/<item>.json`, one file per phase so two items never edit the same one. `pages` rows: `slug`, `section`, `adult`, `volatility_tier`, `scene_tags`, `words` (`min`, `max`), `headings`, `must_say`, `must_not_say`, `must_link`, `must_not_link`, `wants_links`, `allow_words`, `not_a_bar` (used by Phase 3), `refresh_first` (what to re-check first). `profiles` rows: `slug`, `words`, `short_because`, `must_say`, `must_not_say`. Only `slug` and `words` are required.
- [ ] `content_evidence/<slug>.json`, and `venue-<slug>.json` for a profile: `claims` (`text`, `source`, `read_on`, `excerpt`) and `needs_a_person` (`what`, `who`, `how`).
- [ ] An unknown field, a wrong type or invalid JSON is an error naming the file and the field.
- [ ] `load_registry` ignores both folders: nothing in them reaches a database.

#### 4.2 The rules (`content_rules.{h,cpp}`, beside `GD4 2`'s checker)
Each failure names the page, the rule and the line. All failures are reported, not only the first.
- [ ] A rules row whose page or profile doesn't exist fails.
- [ ] Section, `adult`, tier and scene tags equal the row's.
- [ ] Word count is within range. Headings, link addresses and front matter aren't counted.
- [ ] Every heading in `headings` is there, in that order. Every `must_say` is in the body; no `must_not_say` is (both ignore case and match whole words).
- [ ] Every `must_link` is linked; no `must_not_link` is.
- [ ] No image, no raw HTML, and every outside link starts with `https://` or `http://`.
- [ ] These words fail unless `allow_words` lists them: newest, recently, currently, best, notorious, vibrant, "hidden gem", "must-visit", iconic.
- [ ] A paragraph, list item or table row with a dollar amount, a percentage or a clock time has a date (`Month YYYY`, `M/YYYY` or `M/D/YYYY`) in it, in the line that introduces its list, or in its table's heading.
- [ ] An 18+ page or listing is never linked from a page that isn't 18+. `/guide/sections/adult` may be, only as a paragraph with no other link.
#### 4.3 The evidence
- [ ] A page or profile with a rules row and no evidence file fails.
- [ ] Every claim's `text` is in the body word for word (for a profile, in `crowd_vibe` or `closure_note`), its `source` is in the front matter's or row's `sources`, and its `excerpt` is 1 to 40 words.
- [ ] Every paragraph, list item or table row with a dollar amount, a percentage, a clock time, a phone number or a year holds at least one claim.
- [ ] `verified_on` is the latest `read_on`, and no `read_on` is more than 14 days before it.
- [ ] `needs_a_person` entries have all three fields filled.

#### 4.4 The command's report
- [ ] After its errors, `check_registry` prints four lists: **Needs a person** (page, what, who, how), **Re-check first** (page and its `refresh_first`), **Links waiting for a page that now exists** (from `wants_links`), and **Pages with no rules**. None of the four changes its exit code; an error does.

#### 4.5 Tests
- [ ] `content_rules_test.cpp` (`ContentRulesTest`): a passing page, and one failing case for each rule in 4.1 to 4.3, on small pages written in the test.
- [ ] `content_pages_test.cpp` (`ContentPagesTest.EveryShippedPagePassesItsRules`): runs the checker over the real `data/` folder and prints every failure. With no rules files yet it passes and says it checked 0 pages.
- [ ] `ContentPagesTest.EveryRulesRowHasAPage` and `ContentPagesTest.NoContentLoadsFromTheRulesFolders`.

#### 4.6 Walkthrough
Nothing to see: the checker is a command-line report and a test, and no page of the site changes.

#### 4.7 Decisions
- The checker works from excerpts in the repo and never reads the web, so the gate needs no internet (setting: none, an engineering choice).
- Excerpts stay at 40 words or under, because the repo is public and the text is other people's (setting: none, an engineering choice).
- Pages with no rules row pass, so other buckets can adopt this when they want (setting: none, an engineering choice).
- Rules live in data files, not C++, so a content phase adds no code (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: each rule in 4.1 to 4.3 failing alone, all failures reported at once, and a clean pass over the shipped folder.
- C3 *(judge, hard)* No rule can be passed by accident: a missing file, an empty `claims` list, a misspelled field or a page that doesn't exist is an error, never a silent pass.
- C4 *(judge)* Each failure message names the page, the rule and the line, so a writer can fix it without reading the checker.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **At each sign-off, spend ten minutes on the "Needs a person" list** in the hand-over, and send back what's wrong. Say what you'd change about any bar you know: Phase 1's profiles have no draft state, so this is their only read before they're public.
2. **Find one person who goes out for each group:** the Hill's bars, leather and bears, drag, White Center. They read those profiles and scene intros and add what only a regular knows. Their name goes in the hand-over, or "a reader who asked not to be named".
3. **Load and publish.** On the live database, `communityfinder_database_helper --load_registry`, then read each page under **Admin ▸ Guide ▸ Pages**, untick **Draft** and set **Goes public**.
	- **For M2:** one scene intro plus its venues' profiles.
	- **For M3:** all eight full intros, `gay-bars-seattle`, and the profiles for Capitol Hill and for dance, drag and shows.
4. **Publish `leather` after `GD10 1` has merged,** or take out its 18+ paragraph. Before then nothing hides that link.
5. **Re-check when it's due.** `EV5 2` will list what's due. Until it ships, `gay-bars-seattle` is yours to re-check monthly, and the profiles every three months.

# Open Questions

*(None is waiting on you. Each was unanswered, so its recommendation is taken as the decision, 12/22/2026. Write under any of them to overrule it.)*

1. **Where do drafts live before they're published?** The database is where a page finally lives, but drafting there means editing long text in a form field, and reviewing it means opening each page's preview. Drafting in this vault (`CommunityFinder\Content\GD5\<slug>.md`) lets you read and comment the same way you answer these questions, and Claude can revise in place. Once approved, the text is pasted into the admin editor and the vault file is marked "published {date}." *Rec: vault drafts. If the other Pool contributors can't reach the vault, use a shared doc folder instead, same shape.*
	- **Decided by default (12/22/2026):** neither. Drafts are Markdown files in the repo, reviewed with the item like code, and load as drafts you read in the admin portal. The reason for the vault (long text in a form field) is gone.
2. **Naming people.** GD1 §6.9 allows people "only with consent or public-figure context." Drag performers and DJs are billed publicly under their stage names. *Rec: name performers as billed acts, in their stage names. Never name patrons, bartenders or anyone's real name behind a persona.*
	- **Decided by default (12/22/2026):** as recommended: billed acts by stage name; never patrons, bartenders or a real name behind a persona.
3. **The `furry` scene with nothing local to list.** The tag was seeded from the brainstorm's list, but the research found no King County furry venues or orgs. *Rec: do the research pass. If it's thin, publish an honest short intro pointing to regional groups, or turn the tag off (it's admin data) until there's something real.*
	- **Decided by default (12/22/2026):** as recommended: a research pass, then an honest short intro pointing to regional groups. The tag stays on. You can turn it off under **Lists ▸ Scenes** (**Enabled**).
4. **No rankings.** "Best gay bars" listicles are what every SEO shell publishes. Ours says which bar is for which crowd. That's more useful, ages better, and never puts us in the business of ranking venues that might sponsor us later (GD1 §8.2). *Rec: "good for" framing, never numbered rankings.*
	- **Decided by default (12/22/2026):** as recommended: "good for", never numbered rankings.
5. **An intro for the graveyard page.** GD3's graveyard page lists closed venues with their notes but has no editorial slot. *Rec: the history lives in article 3.4, and the graveyard page gets a one-line link to it ("The stories behind these closures →"). That's a one-line GD3 edit, made when 3.4 publishes.*
	- **Decided by default (12/22/2026):** as recommended, in Phase 3.
6. **A link checker.** Every Pool bucket links pages by slug, and a renamed or missing slug is a silent broken link. *Rec: a small test_helper command, `check-guide-links`, that reads every published page's markdown, finds the `/guide/...` and `/events/...` links, and reports any that don't resolve. About a day of code in Stream B. Whichever Pool bucket publishes first asks for it.*
	- **Decided by default (12/22/2026):** built into `check_registry` instead of a separate command: `GD4 2` checks that links resolve, and Phase 4 here adds the content rules.

# Change Log

- **12/22/2026 (v0.2)** — Recut into four phases a session can build:
	- pages are Markdown files in the repo that load as drafts, replacing the vault drafts and the claim lines;
	- Phase 4 is new and runs first: a checker for lengths, required content and an excerpt behind every fact;
	- the six open questions take their recommendations, except that OQ1's vault is replaced by the repo and OQ6's link checker is part of `check_registry`;
	- the feet-on-the-ground read, which a session can't do, moved to Your steps. Corrected: venue profiles have no draft state, so they're read before they load.

- **11/1/2026 (v0.1.1)** — Notes from [[Bucket EV6 — Structured feed import]]'s research:
	- CC Attle's is now CC's Seattle;
	- Neighbours' old domain is hijacked, and Changes' site is dead (confirm both are open);
	- the Comet's Caliente night couldn't be found;
	- Great American Casino closed 11/1, taking Royal Flush's home with it.
- **11/1/2026 (v0.1)** — Initial draft from the outline's GD5 blurb, the brainstorm's Pillars 2.1, 2.2 and 5.5 and Appendices B and C, GD1's posture and voice, and GD2/GD3's storage and routes. Defines the Pool workflow the other content buckets repeat. Six open questions.
