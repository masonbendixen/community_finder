---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.2
tags:
---

# Bucket GD7 — New to Seattle

**Track:** GD — Guide & content · **Size:** M
**Needs:** GD3 (done: the neighborhood pages and the `new-to-seattle` section) · `GD5 4` (the page checker) · `GD4 4` and `GD4 5` (the venues and groups the rundowns link). It names GD5's scenes, GD6's health pages and GD8's onramps, but doesn't wait for them.
**Feeds:**
- the GD8 "new in town" and "Eastside-based" onramps;
- GD9's "new to a larger gay community" lane;
- RT3's newsletter, which features a neighborhood each month;
- RT5's relocation-wave outreach.

# Context

Implements [[Initial Project Implementation Outline]] Content Pool bucket GD7: "Neighborhood rundowns (incl. the Eastside as first-class), transit/traffic honesty, first-90-days checklist, moving-because-of-your-state lane with trans-rail link-outs."

From [[Brainstorming on the website]] Pillar 3 ("a relocation guide, not a tourist guide") and Appendix F:
- **Why now:** in May 2026 the Seattle LGBTQ Commission petitioned the mayor over people relocating from red states "by the thousands." Every existing guide is a tourist guide; nobody serves people *moving here*.
- **Neighborhoods:** "with queer character, 2026 1BR rent ranges (always ranged + dated; cross-source spread is ±$300), and light-rail access."
	- Capitol Hill is the infrastructure gayborhood.
	- White Center is "the clearest second gayborhood."
	- **The Eastside is where a large share of gay King County actually lives.** It has no venues but plenty of meetups, every incumbent ignores it, and since 3/28/2026 the 2 Line puts Bellevue and Redmond one direct train from Capitol Hill.
- **Transit and traffic honesty:**
	- the 1 Line runs Lynnwood↔Federal Way;
	- the 2 Line fully connected across the lake on 3/28/2026 (Judkins Park station matters to queer renters);
	- Revive I-5 cuts capacity through 2027;
	- 520 is tolled;
	- West Seattle is bridge-dependent.
- **First 90 days:**
	- get on PrEP and testing rails;
	- pick your scenes;
	- join one recurring thing;
	- the paperwork;
	- where queer housing leads surface (the ~13k-member Seattle Queer Housing Facebook group, as a link-out).
- **The "moving here because of your state" lane:** build the gay men's version deeply, and link out with credit to the trans-specific rails (Ingersoll, Lavender Rights Project, the 2026 King County Trans Resource & Referral Guide).

**Rules:** [[Bucket GD1 — Taxonomy & editorial foundations]] §3 (the 25 neighborhoods in five regions, the Eastside first-class and never "other"), §5 (rents are `quarterly`, always ranged and dated; neighborhood profiles are `annual`) and §6 (date every claim; no undated "newest").

# Status

- **Built:** nothing here yet. The neighborhood pages exist (GD3) and say "The rundown for this neighborhood is being written."
- **Left:** three phases: the hub with the 15 launch neighborhoods, four relocation articles, and the other ten neighborhoods.
- **Waits on you:** someone who lives (or lived) in each launch neighborhood to read its page, counsel's read of one article, and publishing ([[#Your steps]]). No open question.

# Where this content lives

| Content | Stored in | Renders at |
|---|---|---|
| A neighborhood's rundown | `guide_pages`, `section = 'new-to-seattle'`, **slug = the neighborhood's slug** (GD2's page-slug convention) | `/guide/neighborhoods/<slug>`, above the venues, orgs and places there (GD3 §3.7) |
| Relocation articles | `guide_pages`, `section = 'new-to-seattle'`, free slugs | `/guide/pages/<slug>`, listed at `/guide/sections/new-to-seattle` |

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

# Scope

**In:** the relocation hub · neighborhood rundowns for all 25 neighborhoods, in two waves · four relocation articles · a quarterly rent refresh.

**Out:**
- the Freeze content and onramps (**GD8**; the hub links them);
- health detail (**GD6**);
- nightlife detail (**GD5**);
- Tacoma and Everett, which are out of v1 scope (brainstorm Q5) and get at most a one-line "worth the trip" mention;
- trans-specific relocation guidance (link-out per Q2);
- housing listings of our own (we link to where leads surface).

# Implementation plan

### Phase 1 — The hub and the launch neighborhoods

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: PL5 1, GD4 4, GD4 5, GD5 4

Someone who just moved here opens one page that answers "now what?", and 15 neighborhoods say who lives there, what rent runs, how to get to Capitol Hill and what the drawback is. The Eastside's six cities get the same care as Seattle's nine. Sixteen drafts load in section `new-to-seattle`.

#### 1.1 The hub
- [ ] **"New to Seattle (and gay)"** (`new-to-seattle`). One page that answers "I just moved here, now what?":
	- where people live, linking the neighborhood index;
	- getting around (`getting-around-seattle`);
	- your first 90 days (`first-90-days`);
	- making friends despite the Freeze (GD8);
	- if you moved because of your state (`moving-because-of-your-state`).

	Warm, short and practical.
- [ ] One line on Tacoma: it has its own scene, worth the trip on the Sounder. No Tacoma page.

#### 1.2 What a rundown says
- [ ] 200 to 400 words, in this order, with these headings: **Who lives here**, **Rent**, **Getting around**, **The trade-offs**, **Nearby**.
	1. **Who lives here:** the queer character and what's within reach, honestly and dated. Character ("quiet", "loud and young") is said only as a named source says it, or left for a resident to add;
	2. **Rent:** the one-bedroom range, *always a range, always dated*, with the sources named ("rent.com and Zumper listings, 1/2027"). Two or three aggregators, the same ones for every page. Where they disagree, the range covers them all: the brainstorm found ±$300 between them;
	3. **Getting around:** the nearest Link station or the honest "no rail", and a typical time to Capitol Hill from the transit agency's own schedule or trip planner, dated;
	4. **The trade-offs**, said plainly ("the drawback is no rail");
	5. **Nearby:** links to the scene and venue pages.
- [ ] The neighborhood page already lists the venues, orgs and places beneath (GD3 §3.7), so the rundown never repeats them as a list. **It's the human part.**
- [ ] A neighborhood whose rent sources don't agree within reason, or have too few listings, says "too few listings to give a range" with the date.
- [ ] The tier is `annual`; `refresh_first` says "the rent line, every quarter".

#### 1.3 The launch neighborhoods
The notes are 7/31 research to check, not text to copy. July and August rent figures are out of date by now.
- **Launch set: Seattle**:
	- [ ] `capitol-hill`: the gayborhood: 14+ venues, the Center, clinics; loud, young, spendy
	- [ ] `first-hill`: quiet, medical-adjacent, Hill access by streetcar
	- [ ] `central-district`: gentrified and historic; Denny Blaine and Howell at its edge (they're 18+ places: name the parks at most, and never link them); **Judkins Park station (2 Line, 3/2026)**
	- [ ] `beacon-hill`: diverse, cheaper, a growing queer presence, 1 Line
	- [ ] `columbia-city`: walkable, diverse, South End Pride energy, 1 Line
	- [ ] `white-center`: **the second gayborhood**: Lumber Yard, Boombox, Southgate, a queer-owned cluster and its own Pride; no rail
	- [ ] `ballard`: quiet queer density: Rough & Tumble, climb nights
	- [ ] `fremont`: quiet queer density: Charlie's Queer Books
	- [ ] `u-district`: student, cheap-ish, Planned Parenthood clinic, 1 Line
- **Launch set: the Eastside, first-class**. The angle every incumbent misses: no venues, a real recurring layer, and the 2 Line:
	- [ ] `bellevue`: the hub; downtown high-rises; the Crossroads events; 2 Line ×4 stations
	- [ ] `redmond`: Microsoft-land and Marymoor; Eastside QTPOC Collective (Together Center); VALA's queer figure drawing; 2 Line ×3 stations
	- [ ] `kirkland`: waterfront and restaurants; quiet, meetup-based; no rail (I-405 Stride BRT planned)
	- [ ] `bothell`: UW Bothell and breweries (Beardslee Latin Night); the cheapest on the Eastside; no rail
	- [ ] `issaquah`: a trailhead town, outdoorsy, car-first
	- [ ] `sammamish`: plateau families, thin rental stock, car-only
- [ ] The Eastside is never framed as "outside Seattle", "the suburbs" or "other" (GD1 §3's rule).

#### 1.4 Files and checks
- [ ] `content_rules/gd7-1.json` holds a row for each page, and no page in the table is missing:

| Slug | Words | Tier | Tags |
|---|---|---|---|
| `new-to-seattle` | 300–700 | `annual` | none |
| `capitol-hill` | 200–400 | `annual` | none |
| `first-hill` | 200–400 | `annual` | none |
| `central-district` | 200–400 | `annual` | none |
| `beacon-hill` | 200–400 | `annual` | none |
| `columbia-city` | 200–400 | `annual` | none |
| `white-center` | 200–400 | `annual` | none |
| `ballard` | 200–400 | `annual` | none |
| `fremont` | 200–400 | `annual` | none |
| `u-district` | 200–400 | `annual` | none |
| `bellevue` | 200–400 | `annual` | none |
| `redmond` | 200–400 | `annual` | none |
| `kirkland` | 200–400 | `annual` | none |
| `bothell` | 200–400 | `annual` | none |
| `issaquah` | 200–400 | `annual` | none |
| `sammamish` | 200–400 | `annual` | none |

- [ ] Every rundown's row lists the five headings. The six Eastside rows have `must_not_say`: "outside Seattle", "suburban", "suburbs".
- [ ] The hub links `/guide/neighborhoods` and every launch rundown at `/guide/neighborhoods/<slug>`.
- [ ] The hub's `wants_links`: `/guide/pages/first-90-days`, `/guide/pages/getting-around-seattle`, `/guide/pages/moving-because-of-your-state`, `/guide/pages/eastside-honestly`, `/guide/pages/beat-the-freeze`.
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 1.5 Walkthrough
On a blank slot database. Before starting, run the test helper's `load_registry`.

**Part A: read a draft and publish it**
- A1. Signed out, open `/guide/neighborhoods/bellevue`.
  - Expect: "The rundown for this neighborhood is being written."
- A2. In Mason's window, sign in as the first seeded administrator. Open **Admin**, then **Guide**, search the **Pages** tab for "Bellevue" and open it. Untick **Draft**, set **Goes public** to yesterday, and click **Save changes**.
  - Expect: The list shows it as "Published".
- A3. Signed out, reload `/guide/neighborhoods/bellevue`.
  - Expect: The rundown shows **Rent** with a range, a month and its sources, and **Getting around** names the 2 Line.
  - Expect: The page ends with "Verified" and a month.

**Part B: the hub**
- B1. Run the test helper's `publish-page --slug=new-to-seattle`. Signed out, open `/guide/pages/new-to-seattle`.
  - Expect: It covers where people live, getting around, the first 90 days, making friends, and moving because of your state.
- B2. Click a neighborhood link.
  - Expect: That neighborhood's page opens without the whole site reloading.

**Part C: no rail, said plainly**
- C1. Run `publish-page --slug=white-center` and open `/guide/neighborhoods/white-center`.
  - Expect: It says there's no rail, and Lumber Yard Bar, Boombox and Southgate are listed beneath.

**Part D: on a phone (390×844)**
- D1. Open `/guide/neighborhoods/bellevue` at that width.
  - Expect: The page reads without sideways scrolling.

#### 1.6 Decisions
- Ballard and Fremont are two pages, since each has its own address (setting: none, an engineering choice).
- Rundowns carry no scene tags; the neighborhood page does its own listing (setting: none, an engineering choice).
- A neighborhood's character is left thin rather than guessed, for a resident to fill in (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: all 16 pages, their headings, length, tier and links.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge, hard)* Every rent is a dated range with its sources named, and every station and travel time is dated and from the transit agency.
- C6 *(judge)* The Eastside pages read as first-class: none frames the Eastside as lesser, outside or other.
- C7 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C8 *(command)* The latest walkthrough run's Expects all held.
- C9 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Relocation articles

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: GD7 1

Four articles: your first 90 days, getting around, moving here because of your state, and the Eastside. They load as drafts, and the hub links them.

#### 2.1 The articles (section `new-to-seattle`)
- [ ] **"Your first 90 days"** (`first-90-days`). A checklist page, written as a plain bulleted list. Nothing is saved per reader. Don't count on markdown checkboxes: Angular's sanitizer may strip the `<input>` they render to, so check the preview.
	- **Health rails:** get tested, start or transfer PrEP, find a doctor (GD6's pages);
	- **People:** pick two scenes (GD5), join **one** recurring thing in your first month (GD8). Summer is the joining season, so say so;
	- **Paperwork:** the WA driver's license deadline after moving (verify the current rule and date it), voter registration, vehicle registration, the ORCA transit card;
	- **Housing leads:** the Seattle Queer Housing Facebook group (link-out), and what to know about application fees and screening (WA's tenant law basics, linked to the state's page and dated).
- [ ] **"Getting around: Link, buses, and the traffic truth"** (`getting-around-seattle`). **Tier `monthly` near any station opening, otherwise `annual`.**
	- **Link:** the 1 Line's span; the 2 Line's full connection on 3/28/2026; the newer north stations (check Pinehurst/NE 130th's status and date it).
	- **Last trains for club nights:** look up the current late-night service and say plainly when the last train leaves Capitol Hill for Bellevue and Redmond. This is the most useful line on the page for the Eastside.
	- **Traffic honesty:** Revive I-5 through 2027 (Lynnwood→Mercer ~50–65 minutes at peak); 520 tolls; West Seattle's single bridge. "If you're moving here in 2026–27, don't plan a car commute across the Ship Canal."
	- **Bikes, scooters and the hills,** in one honest paragraph.
- [ ] **"Moving here because of your state"** (`moving-because-of-your-state`). The gay men's version, deeply:
	- what Washington's laws protect, each claim with a dated, linked source (the state's anti-discrimination law; the 2023 shield law for gender-affirming and reproductive care; marriage and parental recognition);
	- the practical first steps (`first-90-days`);
	- where people land (the rundowns);
	- and **the trans-rail link-out**: Ingersoll, Lavender Rights Project, and the 2026 King County Trans Resource & Referral Guide, named and credited.

	*Facts, not legal advice:* every legal claim links its source.
- [ ] **"The Eastside, honestly"** (`eastside-honestly`). The page no incumbent has written: who lives there, what the recurring layer is (the monthly Eastside LGBTQ+ Happy Hour, the East King County LGBTQ+ All Ages Meetup, Rainbow Elder Play & Connect, Rainbow on the Eastside in August, Eastside QTPOC Collective), how the 2 Line changed nights out, and what's still missing. Links GD8's Eastside onramp.

#### 2.2 Claims that need extra care
- [ ] Each legal claim in `moving-because-of-your-state`, and each rule in `first-90-days` (license deadline, tenant law), links the statute, agency or court page it comes from and carries the date it was read. News isn't a source for what a law says.
- [ ] The article ends with "These are facts, not legal advice," and where free legal help is, from that service's own page.
- [ ] A last-train time comes from Sound Transit's own schedule, with the date and which days it applies to. If the schedule can't be read that day, the page says to check the last train and links the schedule.
- [ ] Pinehurst/NE 130th, Revive I-5's dates and lane closures, and 520's tolls are re-read at Sound Transit and WSDOT. "Lynnwood→Mercer ~50–65 minutes" stays only if a current source gives it.
- [ ] A group in `eastside-honestly` is named only if its row is in the registry and `open`; a group that isn't is left out.

#### 2.3 Files and checks
- [ ] `content_rules/gd7-2.json` holds a row for each page, and no page in the table is missing:

| Slug | Words | Tier | Tags |
|---|---|---|---|
| `first-90-days` | 300–800 | `annual` | none |
| `getting-around-seattle` | 350–800 | `annual` | none |
| `moving-because-of-your-state` | 400–900 | `monthly` | none |
| `eastside-honestly` | 350–800 | `annual` | none |

- [ ] `getting-around-seattle` is `monthly` instead if a station opening is announced within the next 90 days.
- [ ] `moving-because-of-your-state` has `must_say` "not legal advice", and `must_link` Ingersoll, Lavender Rights Project and the King County Trans Resource & Referral Guide.
- [ ] The hub now links all four. `wants_links`: `first-90-days` → `/guide/pages/sexual-health-seattle`, `/guide/pages/sti-testing-seattle`, `/guide/pages/start-prep-seattle`, `/guide/pages/affirming-primary-care-seattle`, `/guide/pages/beat-the-freeze`; `eastside-honestly` → `/guide/pages/onramp-eastside`.
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 2.4 Walkthrough
On a blank slot database. Before starting, run the test helper's `load_registry`, then `publish-page` for the hub and the four articles.

**Part A: from the hub, signed out**
- A1. Open `/guide` and click **New to Seattle**.
  - Expect: The hub and the four articles are listed, each with a "Verified" month.
- A2. Open the hub and click the first-90-days link.
  - Expect: A plain bulleted list opens, with no empty checkboxes.
- A3. Open **Getting around: Link, buses, and the traffic truth**.
  - Expect: It names the 1 Line and the 2 Line, and gives a dated last train or links the schedule.

**Part B: the law page**
- B1. Open **Moving here because of your state**.
  - Expect: Each protection has a link beside it, and the page says it's not legal advice.
- B2. Hover over the first protection's link.
  - Expect: It goes to a government or court address.

**Part C: on a phone (390×844)**
- C1. Open **The Eastside, honestly** at that width.
  - Expect: The page reads without sideways scrolling.

#### 2.5 Decisions
- The checklist is a plain list; nothing a reader ticks is saved (setting: none, an engineering choice).
- `moving-because-of-your-state` starts on the `monthly` tier while the laws it describes are in flux (setting: the page's own **cadence** field).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: the four articles, their length, tier, required words and links, and the hub's links to them.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge, hard)* Each legal claim is what its linked statute, agency or court page says, no broader, with its date.
- C6 *(judge)* `moving-because-of-your-state` credits and links the trans community's own services instead of giving its own trans-specific guidance.
- C7 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C8 *(command)* The latest walkthrough run's Expects all held.
- C9 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — The other ten neighborhoods

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: GD7 1

The second wave of rundowns, in the same shape. Until one is written, its page still lists what's there and says the rundown is being written.

#### 3.1 What a rundown says
- [ ] 200 to 400 words, in this order, with these headings: **Who lives here**, **Rent**, **Getting around**, **The trade-offs**, **Nearby**.
	1. **Who lives here:** the queer character and what's within reach, honestly and dated. Character ("quiet", "loud and young") is said only as a named source says it, or left for a resident to add;
	2. **Rent:** the one-bedroom range, *always a range, always dated*, with the sources named ("rent.com and Zumper listings, 1/2027"). Two or three aggregators, the same ones for every page. Where they disagree, the range covers them all: the brainstorm found ±$300 between them;
	3. **Getting around:** the nearest Link station or the honest "no rail", and a typical time to Capitol Hill from the transit agency's own schedule or trip planner, dated;
	4. **The trade-offs**, said plainly ("the drawback is no rail");
	5. **Nearby:** links to the scene and venue pages.
- [ ] The neighborhood page already lists the venues, orgs and places beneath (GD3 §3.7), so the rundown never repeats them as a list. **It's the human part.**
- [ ] A neighborhood whose rent sources don't agree within reason, or have too few listings, says "too few listings to give a range" with the date.
- [ ] The tier is `annual`; `refresh_first` says "the rent line, every quarter".

#### 3.2 The neighborhoods
The notes are 7/31 research to check.
- [ ] `georgetown`: industrial and arty, the cheapest in the city, bus only
- [ ] `west-seattle`: beachy and residential, dependent on the bridge, no Link yet; Alki Beach Pride
- [ ] `wallingford`: quiet, near U District Station; Changes, if it's still open
- [ ] `shoreline`: newly rail-rich, two 1 Line stations
- [ ] `burien`: 10th Pride in 2026, its first parade; bus
- [ ] `renton`: affordable; Cedar River Clinics; bus
- [ ] `downtown`: includes the Denny Triangle; Kremwerk and Massive
- [ ] `queen-anne`
- [ ] `sodo`
- [ ] `tukwila`: Great American Casino's drag show ended when the casino closed on 11/1/2026
- [ ] One where the sources support less than 200 honest words isn't written. It's listed in the hand-over with what was found, and its rules row is left out.

#### 3.3 Files and checks
- [ ] `content_rules/gd7-3.json` holds a row for each page, and no page in the table is missing:

| Slug | Words | Tier | Tags |
|---|---|---|---|
| `georgetown` | 200–400 | `annual` | none |
| `west-seattle` | 200–400 | `annual` | none |
| `wallingford` | 200–400 | `annual` | none |
| `shoreline` | 200–400 | `annual` | none |
| `burien` | 200–400 | `annual` | none |
| `renton` | 200–400 | `annual` | none |
| `downtown` | 200–400 | `annual` | none |
| `queen-anne` | 200–400 | `annual` | none |
| `sodo` | 200–400 | `annual` | none |
| `tukwila` | 200–400 | `annual` | none |

- [ ] Every row lists the five headings.
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 3.4 Walkthrough
On a blank slot database. Before starting, run the test helper's `load_registry`, then `publish-page` for each new slug.

**Part A: signed out**
- A1. Open `/guide/neighborhoods` and click **Burien**.
  - Expect: The rundown has a dated rent range and says how to get to Capitol Hill.
- A2. Go back and open **Shoreline**.
  - Expect: **Getting around** names the 1 Line.
- A3. Open a neighborhood the hand-over says wasn't written, if there is one; otherwise open **Georgetown**.
  - Expect: It says the rundown is being written, or shows a complete rundown. No placeholder text shows.

**Part B: on a phone (390×844)**
- B1. Open `/guide/neighborhoods/burien` at that width.
  - Expect: The page reads without sideways scrolling.

#### 3.5 Decisions
- A thin rundown is left unwritten rather than padded (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: every page in the rules file, its headings, length and links.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge, hard)* Every rent is a dated range with its sources named, and every station and travel time is dated and from the transit agency.
- C6 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C7 *(command)* The latest walkthrough run's Expects all held.
- C8 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **Find a reader for each launch neighborhood:** someone who lives there or did. They answer two questions: is the character right, and what's missing? You know the Eastside, so start with those six.
2. **Give `moving-because-of-your-state` to counsel** with RT2's pages, before you publish it. The rest don't wait for counsel.
3. **Read and publish** each page under **Admin ▸ Guide ▸ Pages**: untick **Draft** and set **Goes public**. Publish the hub last.
4. **Every quarter, refresh the rents** on the launch pages from the same aggregators: new range, new month, and tick **Mark verified now**. `EV5 2` lists what's due once it ships, but the rundowns are on the yearly tier, so the rent line stays a reminder you set.

# Open Questions

*(None is waiting on you. Each was unanswered, so its recommendation is taken as the decision, 12/22/2026. Write under any of them to overrule it.)*

1. **How many neighborhoods at launch?** There are 25 neighborhood slugs. Writing all of them well before launch is a lot, and a thin rundown is worse than none. *Rec: launch with the 14 in §2.1–2.2: Seattle's queer-relevant core plus all six Eastside cities, since the Eastside is the differentiator. The second wave follows. The empty pages still list what's there.*
	- **Decided by default (12/22/2026):** as recommended: the launch set first, which is 15 pages (nine in Seattle and all six Eastside cities; the count of 14 took Ballard and Fremont as one). The other ten are Phase 3.
2. **Where rent numbers come from.** Listing aggregators disagree by about ±$300, and rents move. *Rec: two or three named aggregators, shown as a range, dated, refreshed quarterly. Never a single "average rent" number.*
	- **Decided by default (12/22/2026):** as recommended: two or three named aggregators, a dated range, never a single number.
3. **Tacoma.** It's a real second scene but out of v1 scope (brainstorm Q5). *Rec: one line in the hub ("Tacoma has its own scene, worth the trip on the Sounder"), and no pages until Tacoma is its own community.*
	- **Decided by default (12/22/2026):** as recommended: one line in the hub, no pages.
4. **The legal facts in "moving because of your state."** These are the claims most likely to change with court cases and new laws, and the most costly to get wrong. *Rec: every one links a government or court source and carries a date. The page is in the `monthly` tier while any relevant law is in flux, and RT2's counsel pass reads this page too.*
	- **Decided by default (12/22/2026):** as recommended. Every legal claim links a government or court source with a date, the page is on the `monthly` tier, and RT2's counsel pass reads it before you publish it.

# Change Log

- **12/22/2026 (v0.2)** — Recut into three phases a session can build: the hub with the launch neighborhoods, the four articles, and (new, Phase 3) the second wave of ten.
	- The old gates are now tests and judge criteria. The resident's read and the quarterly rent refresh moved to Your steps.
	- The four open questions take their recommendations.
	- Corrected: the launch set is 15 pages, not 14.

- **11/1/2026 (v0.1)** — Initial draft from the outline's GD7 blurb, the brainstorm's Pillar 3 and Appendix F (including the 8/2026 Eastside rows), and GD1 §3/§5. A 14-neighborhood launch set (the Eastside first-class), four relocation articles and a quarterly rent refresh. Four open questions.
