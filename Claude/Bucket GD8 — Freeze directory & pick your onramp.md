---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.2.0
tags:
---

# Bucket GD8 — Freeze directory & "pick your onramp"

**Track:** GD — Guide & content · **Size:** 2 pipeline phases: the chooser (client only), then the content.

**Needs:** GD2 + GD3 (done) · for the content, the loader (`GD4 1`), the page checker (`GD4 1`), and the organizations, venues and series the pages name (`GD4 2`, `GD4 3`, `GD4 2`, `GD4 3`).

**Feeds:**
- the brand's namesake promise, "past the Freeze, into community";
- the Success Metrics **Mission** row ("I joined something because of the site");
- GD7's first-90-days page;
- GD9's "start where you are" hub;
- CM4 later: a crew is an onramp's natural ending.

# Context

Implements [[Initial Project Implementation Outline]] bucket GD8: "The recurring-groups directory (leagues/choruses/climb nights/recovery/faith/professional) + the guided onramp flow (sporty/nerdy/sober/40+/BIPOC/new-in-town/Eastside → matched groups + low-barrier entry events). The wedge, and the brand's namesake." The outline's Stream B list carries "GD8-flow done — the 'pick your onramp' interactive bit (light code assist for the Pool's Freeze content)."

From [[Brainstorming on the website]] Pillar 4:
- **The Freeze is real.** UW Psychiatry publishes tips, and Axios and the Seattle Times cover it as loneliness infrastructure.
- **The known cure is recurring shared-activity groups, not one-off events.** "It's tough to make real friends through Meetup events alone." Summer is the joining season.
- **Nobody aggregates the queer version.** There are 34+ sports leagues, choruses, climb nights, book clubs, gaymers, figure drawing, faith communities, professional groups and volunteer orgs. And **recovery meetings: gay AA exists and appears on no queer calendar anywhere.**
- **"Pick your onramp":** "a guided path by personality/interest (sporty / arty / nerdy / sober / outdoorsy / 40+ / BIPOC / new-in-town / Eastside-based) → 2–3 matched recurring groups + this month's low-barrier entry events." Example: Frontrunners' Monday 3-mile mini-run at Cal Anderson. "Structured 'join something' advice beats the generic listicle every outlet writes."
- **The Knotty Yoga bridge:** a wellness, fitness and acro studio belongs in a directory of recurring queer movement spaces, **listed by the same rules as everyone else.**

**What already exists:** GD3's `/guide/orgs` is the directory's data surface, with a kind filter (leagues, choruses, recovery, faith, professional, social), scene and neighborhood filters, and org profiles. Series pages (`/events/series/<slug>`) are the "regular nights." This bucket adds the **editorial on top** and the **chooser** that routes a person to it.

# Status

- **Built:** the organization directory, the series pages and the `freeze` section these build on (GD3). Nothing of this bucket's own.
- **Left:** Phase 1, the chooser, which can start once the slot works (`PL5 1`). Phase 1, twelve pages, which waits for GD4's rows.
- **Waits on Mason:** nothing before the build. Afterwards: read and publish the twelve drafts, and find people who've been for the "Your first time" notes.

# Where this content lives

| Content | Stored in | Renders at |
|---|---|---|
| The Freeze hub and articles | `guide_pages`, `section = 'freeze'` | `/guide/pages/<slug>`, listed at `/guide/sections/freeze` |
| One page per onramp | `guide_pages`, `section = 'freeze'`, slug `onramp-<name>` | `/guide/pages/onramp-<name>`, and as the chooser's results |
| The chooser | client code only (Phase 1) | `/guide/onramp` |

Every page starts as a file, `server/communityfinder_server/data/content/freeze/<slug>.md`, and loads as a draft (GD4 Phase 1 has the format). Once it's in a database, that copy is the real one, and later changes are made in the admin portal.

# Scope

**In:** the chooser at `/guide/onramp` · the Freeze hub and two practical articles · nine onramp pages.

**Out:**
- the organization and series rows themselves (**GD4**);
- crews and looking-for-group (**CM4**);
- any tracking of who picks what (OQ3);
- server changes (none needed, OQ1).

# Design pin-downs

- **The chooser never links to a page that isn't there.** It reads which `freeze` pages are published and offers a directory link in place of a missing one. So Phase 1 can ship before Phase 1, and pages can be published one at a time.
- **What an onramp page says**, 250–500 words:
	1. **Who this is for**, in one line;
	2. **Two or three matched recurring groups**, each with what they do, when, where and how to start, linking the organization's page;
	3. **Low-barrier entry points**: the regular nights or first-timer sessions, linking series pages. The chooser also shows live upcoming events;
	4. **Related:** the scene intro, and GD9's lanes where relevant.
- **"Your first time"** (what to expect, what to bring, how not to be the person standing by the wall) comes only from someone who has shown up. That's the part a listicle can't fake, and a session can't write it. A page ships without that section, and the hand-over lists what a person should add.
- **Every group named is meeting now**, at the stated cadence, on the day the page was written. GD4's research rule applies.
- **Knotty Yoga,** if it's ever listed here, appears only under the same rules as any studio: no ranking, no special framing (GD1 §6.11).

# Implementation plan

### Phase 1 — The onramp chooser and the Freeze hub

**Touches:** repos: communityfinder · hot files: guide.routes.ts (adds) · migration: none · depends on: GD4 2, GD4 3

A chooser that suggests a first thing to try, and the pages it leads to.

Build the slices in this order, and commit each once its own tests pass:
1. The onramp chooser
2. The Freeze hub, two articles and nine onramp pages

#### Slice 1 — The onramp chooser
A visitor to `/guide/onramp` says what sounds fun and gets one to three onramps, each with the next few matching events. It is client code only and keeps nothing: the answers live in the address. It works before any onramp page is published, by pointing at the directory instead. There is no setting.

#### 1.1 The catalog (`ui/src/app/pages/guide/onramp/onramp-catalog.ts`)
- [ ] The nine onramps as data: key, title, one-line pitch, page slug `onramp-{name}`, an event filter, and a fallback link:

	| Key | Page slug | Events shown | Link when the page isn't published |
	|---|---|---|---|
	| `sporty` | `onramp-sporty` | category `sports` | "Browse sports leagues →" `/guide/orgs?kind=sports-league` |
	| `arty` | `onramp-arty` | category `arts` | "Browse choruses and performance →" `/guide/orgs?kind=chorus-performance` |
	| `nerdy` | `onramp-nerdy` | scene `geek` | "See the scene →" `/guide/scenes/geek` |
	| `outdoorsy` | `onramp-outdoorsy` | category `outdoors` | "Browse clubs and hobbies →" `/guide/orgs?kind=club-hobby` |
	| `sober` | `onramp-sober` | scene `sober` | "See the scene →" `/guide/scenes/sober` |
	| `40-plus` | `onramp-40-plus` | scene `elders` | "See the scene →" `/guide/scenes/elders` |
	| `bipoc` | `onramp-bipoc` | scene `bipoc` | "See the scene →" `/guide/scenes/bipoc` |
	| `new` | `onramp-new-in-town` | the soonest, any kind | "New to Seattle →" `/guide/sections/new-to-seattle` |
	| `eastside` | `onramp-eastside` | the soonest on the Eastside | "Browse neighborhoods →" `/guide/neighborhoods` |

- [ ] Spec: every page slug starts `onramp-`; every category and scene slug is in the mock's vocabularies; every fallback is a route in `guide.routes.ts`.

#### 1.2 The events read
- [ ] `GuideAccess.getUpcomingEvents(filters?: { category?: string; scene?: string })`, in the HTTP provider (`GET /api/events/upcoming`, which already takes both) and the mock. Today the guide's seam reads events only by venue or by scene.
- [ ] `GuideEvent` gains `neighborhood_slug`, which the server already sends; the normalizer reads a missing one as empty, and the mock fills it from the event's venue.
- [ ] Specs in `guide-access.http.spec.ts` and `guide-access.mock.spec.ts`: the query sent for each filter and for none, and the new field.

#### 1.3 The page (`OnrampPage`, `/guide/onramp`)
- [ ] A lazy child route in `guide.routes.ts`, before any `:slug` route. Page title "Pick your onramp".
- [ ] Three short steps on one page, all optional after the first:
	1. **What sounds fun?** Pick up to two: Sporty, Arty, Nerdy, Outdoorsy, Sober-friendly. With two picked, the others are disabled until one is cleared.
	2. **Where are you based?** One of Seattle, Eastside, South King County, or none.
	3. **Any of these fit?** Any of 40+, BIPOC, New in town.
- [ ] The choices are buttons with `aria-pressed`, reachable by keyboard, each group with its label.
- [ ] **The answers live only in the address:** `/guide/onramp?fun=sporty,nerdy&base=eastside&also=new`, with `base` one of `seattle`, `eastside`, `south-king` and `also` any of `40-plus`, `bipoc`, `new`. Reload, back and a shared link all work. An unknown value is ignored. Nothing is stored or sent anywhere.
- [ ] **Matching:** each interest gives its onramp, then Eastside gives `eastside`, then each "also" gives its own. At most three, in that order. A "Start over" button clears the address.
- [ ] With no answers, the page shows the steps and no results area. Results appear as soon as anything is picked, and are announced to a screen reader.
- [ ] A line under the results: "Want to see everything? Browse all organizations →", to `/guide/orgs`.

#### 1.4 A result card
- [ ] Title, pitch, and **Read the onramp →** to `/guide/pages/onramp-{name}`, only when that slug is in `getGuidePagesBySection('freeze')`, which returns only published pages.
- [ ] When it isn't published, or that read fails, the card shows its fallback link instead. The page never links to an unpublished page and shows no error.
- [ ] A **Coming up** strip of the next four matching events: date, name linking to the event, and place. The read covers the next six weeks, the server's default.
- [ ] **The base narrows the strip** by the neighborhood's region: Seattle is the three `seattle-` regions, Eastside is `eastside`, South King County is `south-king`. An event with no neighborhood shows for Seattle or for no base, and is hidden for the other two. The `eastside` card is always narrowed to the Eastside.
- [ ] With none left, or a failed read, the strip says "Nothing on the calendar yet." and the card stays.
- [ ] An event shows on the first card it matches and not again on a later one.

#### 1.5 Links in
- [ ] The guide home's Sections row gains a **Pick your onramp** tile beside "Beat the Freeze", to `/guide/onramp`.
- [ ] The section page `/guide/sections/freeze` shows the same link above its list, also when the list is empty.

#### 1.6 Tests
- [ ] `onramp-page.spec.ts`, over the offline data: each choice gives the right card; the cap of three and its order; two interests at most; the address round-trips and ignores unknown values; an Eastside base hides a Capitol Hill event; an event without a neighborhood follows 1.4's rule; a failed events read keeps the cards; an unpublished page gives the fallback link and a published one gives **Read the onramp →**; a failed page read gives fallbacks; no answers gives no results.
- [ ] `guide-home.spec.ts` and `section-index.spec.ts`: the new links.
- [ ] `ng build` passes in all three configurations. The hand-over gives the guide chunk's size before and after.

#### Slice 2 — The Freeze hub, two articles and nine onramp pages
Twelve pages in section `freeze`: why the Freeze is real and what beats it, when to sign up for things, how to volunteer, and one page for each onramp. Each is a Markdown file that loads as a draft. After they're published, the chooser's cards link to them. The session researches the web by GD4's research rule, and names only groups that are meeting now.

#### 1.7 Every page
- [ ] Files: `data/content/freeze/{slug}.md`, tier `annual`, `adult` false. The rules row for each is in `data/content_rules/gd8-2.json`, and its evidence is in `data/content_evidence/{slug}.json` (`GD4 1` has both formats).
- [ ] Each group is linked to its `/guide/orgs/…` page and each regular night to its `/events/series/…` page, when GD4 entered it. One that GD4 left out is not named unless this session confirms it, and then its row is added to the registry too.
- [ ] A group that can't be confirmed as meeting now is left off the page and listed under `needs_a_person` in the page's evidence file, which `check_registry` prints and the hand-over repeats.
- [ ] A link to a page that isn't written yet goes in `wants_links`, not the text.
- [ ] **Links that were waiting for these pages are added**, each in the other page's own text, and taken out of its `wants_links`, when that page's file exists: `jock` → `onramp-sporty`; `sober` and `new-to-sober` → `onramp-sober`; `elders`, `new-to-out-later` and `new-to-single` → `onramp-40-plus`; `eastside-honestly` → `onramp-eastside`; `new-to-seattle`, `first-90-days` and `new-to-gay-community` → `beat-the-freeze`; the `start-where-you-are` hub → `/guide/onramp`. `check_registry`'s "Links waiting for a page that now exists" list names none of these twelve pages afterwards.
- [ ] No page has a "Your first time" section. The hand-over lists, for each onramp, what someone who has been should add: what to expect, what to bring, who says hello.
- [ ] No page says "circle" for CM4's feature; the word is "crew", and no page promises it.
- [ ] No quote is made up, no price or date appears without its month and year, and no page ranks groups.

#### 1.8 The hub and the articles
- [ ] **"Beating the Seattle Freeze"** (`beat-the-freeze`), the hub:
	- it's real (cite UW Psychiatry and one or two news pieces, dated);
	- why one-off events don't fix it and recurring groups do;
	- **"pick one thing and show up three times"**;
	- summer is the joining season, though most leagues also run fall and winter seasons;
	- **"Pick your onramp →"** to `/guide/onramp`, near the top;
	- links to the nine onramp pages and to the organization directory by kind.
- [ ] **"When to sign up: the joining calendar"** (`joining-calendar`). Month by month: when each league's registration opens (softball, kickball, soccer, flag football, hockey, swim), chorus auditions, climb-night rotations, and the big volunteer moments (Pride in June, Dining Out For Life, the AIDS Walk; check both months). Every date comes from the organization's own page. Where only last year's date is published, say "last year: March 2026". `refresh_first` says to re-check it each January.
- [ ] **"Volunteering"** (`volunteer-seattle`): VolunQueers, Lambert House, GenPride, Seattle Pride's volunteer corps, Dining Out For Life, the Center. Volunteering is the most reliable Freeze-breaker for people who don't want to play a sport. Give each one's own sign-up page.

#### 1.9 The nine onramps (250–500 words each, in the shape under Design pin-downs)
- [ ] `onramp-sporty`: Frontrunners' Monday mini-run (the brainstorm's perfect example), OutLoud's kickball and dodgeball (no skill needed), ORCA swim and climb nights. Scene `jock`.
- [ ] `onramp-arty`: the choruses (Seattle Men's Chorus, Rainbow City Performing Arts; audition seasons), queer figure drawing, Jet City Improv, Charlie's book clubs.
- [ ] `onramp-nerdy`: Seattle Gaymers, Board Gayme Night at Stoup, Queer Geek!, Phoenix Comics, trivia nights. Scene `geek`. Gaymers' Meetup group was "not found" on 11/1, so find where it organizes now.
- [ ] `onramp-sober`: gay AA (Gay Men in Recovery; Gay & Lesbian Beginners), linking seattleaa.org's meeting finder and naming the Meeting Guide app for current times, with no times listed; Qu-Art's sober artists' night; sober-friendly socials. Scene `sober`. `wants_links`: GD9's `new-to-sober`.
- [ ] `onramp-outdoorsy`: OutVentures, Queer Mountaineers (the queer night at every climbing gym, the strongest entry point here), SkiBuddies, and Seattle Queer & Ally Hiking only if it's active: its Meetup had no events after 1/31/2026. **Different Spokes is out**: there's no Seattle club now.
- [ ] `onramp-40-plus`: GenPride, Rainbow Elder Play & Connect, the choruses (a famously multigenerational onramp), Banter Date's age-segmented socials, and Mature Friends (a 40+ club, \$40 a year when GD9 checked in November 2026; its calendar was full). Scene `elders`. `wants_links`: GD9's `new-to-out-later`. Leave out Seattle Prime Timers unless a source shows it's active: its site's certificate has expired.
- [ ] `onramp-bipoc`: PNW Black Pride's The Gathering, Entre Hermanos, UTOPIA WA, Eastside QTPOC Collective, Beardslee Latin Night. Organizers credited by name as they bill themselves; labels as the organizers use them. Scene `bipoc`.
- [ ] `onramp-new-in-town`: Another Gay Social Club's monthly socials (its Meetup group returned "not found" on 11/1, so find where it organizes now), the two lowest-barrier sports, one volunteer shift. `wants_links`: GD7's `first-90-days`.
- [ ] `onramp-eastside`: the monthly Eastside LGBTQ+ Happy Hour, the East King County All Ages Meetup, VALA figure drawing in Redmond, Rainbow on the Eastside, Eastside QTPOC Collective, and the 2 Line to Capitol Hill for the rest. `wants_links`: GD7's `eastside-honestly`.

#### 1.10 Tests
- [ ] The rules row for each page sets its `section`, its scene tag where one is named above, `words` (250–500 for an onramp, 400–900 for the hub and articles), its `must_link` (`/guide/onramp` and all nine onramps for the hub), and `must_not_say` ("your first time", "circle"; "Different Spokes" for `onramp-outdoorsy`).
- [ ] `ContentPagesTest.EveryShippedPagePassesItsRules` and `RegistryDataTest.TheRepoFilesAreGood` pass over all twelve.
- [ ] A test, `ContentPagesTest.EveryOnrampHasItsPage`, holds the nine slugs of `onramp-catalog.ts` and checks that each has a file in `content/freeze`.

#### 1.11 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

**Slice 1: The onramp chooser.** On a blank seeded database, with the test helper's `populate_sample_data` run first. The sample has no onramp pages, so the unpublished case comes first. A signed-out window, and Mason's window signed in as the first seeded administrator.

**Part A: picking an onramp, signed out**
- A1. Open `/guide` and click **Pick your onramp**.
  - Expect: "What sounds fun?" with five choices, and no results yet.
- A2. Click **Nerdy**, then **Eastside**.
  - Expect: Two cards: the nerdy onramp, then the Eastside one.
  - Expect: The nerdy card's **Coming up** lists "Board Game Night" at the sample's Eastside venue.
  - Expect: The address ends `?fun=nerdy&base=eastside`.
- A3. Look at the nerdy card's link.
  - Expect: "See the scene →", and no **Read the onramp →**.
- A4. Click **Sporty** as well, then try **Arty**.
  - Expect: **Arty** can't be picked while two are.
- A5. Reload the page.
  - Expect: The same choices and cards.
- A6. Click **Start over**.
  - Expect: No choices and no results, and the address has no answers.
**Part B: a page is published**
- B1. In Mason's window, open `/admin/edit/guide-pages` and add a page: title "Nerdy", slug `onramp-nerdy`, the Freeze section, a line of text. Uncheck **Draft**, set **Goes public** to yesterday at 10:00 AM, and save.
  - Expect: The list shows the page as "Published".
- B2. In the signed-out window, open `/guide/onramp?fun=nerdy`.
  - Expect: The card now has **Read the onramp →**, and it opens the page.
**Part C: at phone size (390×844)**
- C1. Open `/guide/onramp?fun=sporty,nerdy&also=new`.
  - Expect: Three cards, one under the other, with no sideways scrolling.

**Slice 2: The Freeze hub, two articles and nine onramp pages.** On a blank seeded database. Before starting, run the test helper's `load_registry`. A signed-out window, and Mason's window signed in as the first seeded administrator.

**Part D: drafts**
- D1. In Mason's window, open `/admin/edit/guide-pages` and search for "onramp".
  - Expect: Nine pages, each saying "Freeze · Draft".
- D2. Open `/guide/pages/onramp-sporty`.
  - Expect: "Curator preview: this page isn't published.", and the page's text with its groups linked.
- D3. In the signed-out window, open `/guide/onramp?fun=sporty`.
  - Expect: "Browse sports leagues →", and no **Read the onramp →**.
**Part E: published**
- E1. Run `--command=publish-page --slug=…` for `beat-the-freeze` and each of the nine onramps. In the signed-out window, reload.
  - Expect: **Read the onramp →**, and it opens the sporty page.
- E2. Open `/guide/sections/freeze`, then "Beating the Seattle Freeze".
  - Expect: The hub links the chooser and nine onramps, and "Verified" shows this month.
- E3. Click three of the hub's onramp links, and one group on each page.
  - Expect: Every link opens a page.
- E4. Open `/guide/pages/joining-calendar`.
  - Expect: "Page not found": it's still a draft.
**Part F: at phone size (390×844)**
- F1. In Mason's window, open `/guide/pages/joining-calendar`.
  - Expect: The months read top to bottom with no sideways scrolling.

#### 1.12 Decisions
- Hand-picked pages and a client-only chooser, not a matching engine (setting: none, an engineering choice; OQ1).
- Nobody's answers are counted or kept (setting: none, the site's privacy posture; OQ3).
- Three cards at most, four events a card (setting: none, an engineering choice).
- A missing page falls back to a directory link, so nothing has to be published in one go (setting: none, an engineering choice).
- All nine onramps at once (setting: none, an engineering choice; OQ2).
- Recovery meetings are named without times, and the finder is linked (setting: none; OQ4).
- The pages ship without "Your first time" until a person who has been writes it (setting: none, the brief's rule).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `npm test -- --watch=false` passes in `ui`, including `onramp-page.spec.ts`. The specs cover 1.6's list.
- C3 *(judge, hard)* Slice 1: The chooser stores and sends nothing about the visitor's answers: no storage, cookie, log or request carries them, apart from the event read's own category or scene.
- C4 *(judge, hard)* Slice 1: No path through the page links to a guide page that isn't published, including when a read fails.
- C5 *(command)* Slice 2: `communityfinder_tests --gtest_filter=*ContentPages*:*RegistryData*` passes. The tests cover 1.10's rules and the loader's checks.
- C6 *(judge, hard)* Slice 2: Every group a page names has an excerpt in its evidence file, read this week, that shows it meeting now; no first-person experience, quote, price or date is invented.
- C7 *(judge)* Slice 2: Each onramp page gives a stranger one thing to do this month: a named group, how to start, and a link that works.
- C8 *(judge)* Slice 2: The hand-over lists the groups left off, and what a person who has been should add to each onramp.
- C9 *(command)* The latest walkthrough run's Expects all held.
- C10 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **Read and publish the twelve drafts** at `/admin/edit/guide-pages`: uncheck **Draft**, set **Goes public**, **Save changes**. Publish `beat-the-freeze` and the nine onramps together, because the hub links all nine and a draft is "Page not found" to a visitor. The other two can go any time.
2. **Check `onramp-eastside` yourself.** It's your home turf.
3. **Find one person who has been for each onramp** and add a "Your first time" section from what they tell you, with their name in it if they agree. The hand-over lists what to ask.
4. **Re-check the joining calendar each January.**

# Open Questions

*(None is waiting on you. Each was unanswered, so its recommendation is taken as the decision, 12/22/2026. Write under any of them to overrule it.)*

1. **A chooser that's just client code, or a matching engine?** The chooser could score every org against your answers using tags and kinds. That needs server work and gives you whatever the data says, good or bad. The alternative is that each onramp is a hand-written page naming the two or three groups a person would actually recommend, and the chooser just routes you to the right pages, with live events added. *Rec: hand-picked pages plus a client-only chooser. It's better advice, it's a day of code instead of a week, and the directory still exists for browsing everything.*
	- **Decided by default (12/22/2026):** as recommended: hand-picked pages and a client-only chooser.
2. **Which onramps at launch?** The brainstorm names nine. *Rec: all nine. Each is one page, and the chooser needs all its destinations to exist before it's linked.*
	- **Decided by default (12/22/2026):** all nine. The chooser no longer has to wait for them, since it falls back to the directory.
3. **Counting how many people use the chooser.** It would be nice to know, but the site's posture is no tracking (MHMDA-minimal, "we can't leak what we don't collect"). *Rec: count nothing. The Mission metric comes from the newsletter's quarterly one-click poll (RT3), as the Success Metrics menu already says.*
	- **Decided by default (12/22/2026):** count nothing.
4. **Recovery meeting times.** Gay AA meetings are the unserved wholesome layer, but their times and places change, and the AA intergroup keeps the authoritative list. *Rec: name the meetings and link seattleaa.org's finder and the Meeting Guide app for current times, rather than copying times we'd have to keep fresh.*
	- **Decided by default (12/22/2026):** as recommended: name the meetings, link the finder, list no times.

# Change Log

- **12/22/2026, later** — Regrouped into fewer, larger phases, as Mason asked: 2 became 1. The requirements didn't change. Entries below use the old phase numbers.
- **12/22/2026 (v0.2.0)** — Recut into two phases for the pipeline:
	- the chooser comes first and works before its pages are published;
	- the pages are Markdown files that load as drafts, replacing the vault drafts and claim lines;
	- "Your first time" notes moved to Your steps, because only someone who has been can write them;
	- corrected: the guide has no unfiltered or by-category event read yet, so Phase 1 adds one;
	- "circle" is now "crew" (CM4);
	- the four open questions take their recommendations.
- **11/1/2026 (v0.1.2)** — From [[Bucket GD9 — New to… life-transition guides]]'s research:
	- 2.6 adds Mature Friends and names GD9's lane slug;
	- Seattle Prime Timers stays off unless someone confirms it's active.
- **11/1/2026 (v0.1.1)** — Notes from [[Bucket EV6 — Structured feed import]]'s research:
	- Different Spokes is out (no Seattle club);
	- Seattle Queer & Ally Hiking's Meetup has been quiet since 1/31/2026, and Another Gay Social Club's Meetup group is gone, so confirm where both organize now;
	- Queer Mountaineers runs every climbing gym's queer night.
- **11/1/2026 (v0.1)** — Initial draft from the outline's GD8 blurb and its Stream B "GD8-flow" line, and the brainstorm's Pillar 4 and Appendix D. Three Freeze articles, nine onramp pages, and a client-only chooser at `/guide/onramp` with live events and URL-only answers. Four open questions.
