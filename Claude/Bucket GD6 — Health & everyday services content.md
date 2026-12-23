---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.2
tags:
---

# Bucket GD6 — Health & everyday services content

**Track:** GD — Guide & content · **Size:** S
**Needs:** GD3 (done) · `GD5 4` (the page checker) · `GD4 6` (the service listings these pages point to).
**Feeds:** GD7's first-90-days checklist ("get on PrEP and testing rails") · CM2, whose health-category recommendations render as unattributed aggregates, keyed off `is_health` · RT2's privacy page, which cites this section's no-tracking posture.

# Context

Implements [[Initial Project Implementation Outline]] Content Pool bucket GD6: "The corrected 2026 facts (Lifelong→Bailey-Boushay, SCS closed, Kelley-Ross One-Step, PrEP DAP numbers) + affirming-services editorial. Semi-annual refresh tier."

From [[Brainstorming on the website]] Pillar 2.3–2.4 and Appendix E:
- **Sexual health:**
	- STI testing: Harborview's Sexual Health Clinic, and the Center's free testing six days a week;
	- one-stop PrEP (Kelley-Ross One-Step, at two locations), DoxyPEP, mpox, and HIV care (Madison Clinic);
	- **the two corrections every competitor gets wrong**: Lifelong's housing programs moved to Bailey-Boushay (2024–25), and Seattle Counseling Service closed in 2022.
- **Everyday services:** LGBTQ-affirming primary care, mental health, gender-affirming entry points (Ingersoll's provider directory is the incumbent to link, not fight), dentists, and "the GSBA-gap layer: *editorial* 'who's actually good'." GSBA answers "who paid dues"; we answer "who to hire." CM2's crowd recommendations are the scalable answer here later.

**Rules that matter more here than anywhere:**
- [[Bucket GD1 — Taxonomy & editorial foundations]] §6.8: **health content is directory, not advice.** It says what a service is, who it's for, how to start, and when that was checked. It never offers therapy-adjacent counsel, and it states corrections of record plainly with dates.
- The **MHMDA posture**: no third-party embeds (no map widgets, no booking iframes, no analytics) on these pages, and no user ever attached to a health listing.
- **Gender-affirming care is a link-out lane** (Q2): we point to Ingersoll, Lavender Rights Project and the 2026 King County Trans Resource & Referral Guide, with credit.

# Status

- **Built:** nothing here yet. The article pages, the Health section and the services directory they appear in are built (GD3).
- **Left:** two phases, nine health pages and three services pages.
- **Waits on you:** phone calls the web can't answer, and reading and publishing the drafts ([[#Your steps]]). No open question.

# Where this content lives

| Content | Stored in | Renders at |
|---|---|---|
| Health articles | `guide_pages`, `section = 'health'`, tier `semiannual` (GD2 OQ9 (a)) | `/guide/pages/<slug>`, listed at `/guide/sections/health` |
| Everyday-services articles | `guide_pages`, `section = 'services'` | `/guide/pages/<slug>`, listed at `/guide/sections/services` |
| The directory itself | `service_listings` (`GD4 6`) | `/guide/services`, kind-grouped link-out cards (GD3 §3.6; no detail pages at MVP) |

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

**Stricter here:** every fact comes from the provider's or agency's own current page, never from another directory or a news story (a closure may cite news). No sentence tells a reader what they should do medically; guidance is always attributed and linked ("King County recommends…").

# Scope

**In:** the health hub and eight health articles · the services hub and two services articles · a refresh calendar.

**Out:**
- the listing rows themselves (`GD4 6`);
- crowd recommendations (**CM2**);
- trans-specific care guides (link-out per Q2);
- anything that reads as medical advice;
- insurance navigation beyond "call and ask" pointers;
- youth health (pointer-only, GD9's young lane).

# Implementation plan

### Phase 1 — Health articles

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: PL5 1, GD4 6, GD5 4

Someone who needs a test, PrEP, a therapist or a doctor finds one page that says where to go, how to start and when that was last checked. Nine pages load as drafts in section `health`: a hub and eight articles.

#### 1.1 Every health page
- [ ] It ends with this line, with the real month: "Facts checked {Month Year}. Hours and eligibility change, so call ahead." The month matches `verified_on`.
- [ ] It says what each service is, who it's for and how to start. It never says what the reader should do.
- [ ] Guidance (how often to test, who DoxyPEP is for) names the agency, links its page and carries that page's date.
- [ ] A dollar limit or price says "as of {Month Year}" and links its source.
- [ ] A program that can't be confirmed on its own site that day isn't described: the page says "call to ask" with the number from the site, or leaves it out, and the gap goes in `needs_a_person`. `gaycity.org` blocked automated reading on 11/1, so expect the Center's hours there.

#### 1.2 The pages
- [ ] **"Sexual health in Seattle: where to start"** (`sexual-health-seattle`), the hub. One screen: get tested, get on PrEP, DoxyPEP, mpox, HIV care, and the corrections. Each points to its article and the directory.
- [ ] **"Getting tested"** (`sti-testing-seattle`):
	- Harborview Sexual Health Clinic (908 Jefferson; walk-in cutoff; the walk-in mpox vaccine);
	- the Center's free testing (days and hours), and its mailed kits;
	- Planned Parenthood's three Seattle centers;
	- what's free and what isn't;
	- how often people test (stated as the King County or CDC guidance, linked and dated, never our own recommendation).
- [ ] **"Starting PrEP"** (`start-prep-seattle`):
	- Kelley-Ross One-Step (single-visit start; both locations; TelePrEP statewide);
	- **the WA PrEP Drug Assistance Program** (the 2026 income limit was $6,650/month in July; re-check the current figure and date it);
	- what insurance usually covers, as a pointer to call;
	- injectable options, if local providers offer them (verify).
- [ ] **"DoxyPEP"** (`doxypep-seattle`): what it is in one sentence, King County's 2025 guidelines (linked and dated), and who offers it locally. Directory, not advice.
- [ ] **"Mpox vaccine"** (`mpox-vaccine-seattle`): where to get it (walk-in sites), and the current King County notice, linked and dated. **Tier `monthly` during any outbreak notice.**
- [ ] **"HIV care"** (`hiv-care-seattle`):
	- Madison Clinic at Harborview (the largest in the PNW);
	- **Bailey-Boushay House, which now holds the former Lifelong housing clients** (the 2024–25 handoff), stated as a correction of record with dates;
	- support organizations.
- [ ] **"Finding an affirming therapist"** (`affirming-therapy-seattle`):
	- **"Seattle Counseling Service closed in 2022"** in the first paragraph (the market's number-one stale-data trap);
	- the successors: Optimism Counseling, Integrative Counseling (Fremont), and the Center's 12-session program;
	- NAMI's referral line;
	- the therapist directories people actually use (Psychology Today's LGBTQ filter, and others, verified).
- [ ] **"Finding an LGBTQ-affirming doctor"** (`affirming-primary-care-seattle`):
	- the Swedish LGBTQIA+ Program;
	- Capitol Hill Medical;
	- Country Doctor, **now Seattle Roots Community Health** (check which name is live and date it);
	- UW Medicine;
	- the link-out paragraph for gender-affirming care: Ingersoll's directory, Lavender Rights Project, and the 2026 King County Trans Resource & Referral Guide, credited.
- [ ] **"Corrections we keep making"** (`health-corrections`): a short, dated list of the stale facts still circulating elsewhere (SCS closed 2022; Lifelong's housing to Bailey-Boushay; Country Doctor's rename) and what's true now. It doubles as the trust signal and the page other sites can cite.

#### 1.3 Files and checks
- [ ] `content_rules/gd6-1.json` holds a row for each page, and no page in the table is missing:

| Slug | Words | Tier | Tags |
|---|---|---|---|
| `sexual-health-seattle` | 200–450 | `semiannual` | none |
| `sti-testing-seattle` | 300–700 | `semiannual` | none |
| `start-prep-seattle` | 300–700 | `semiannual` | none |
| `doxypep-seattle` | 150–400 | `semiannual` | none |
| `mpox-vaccine-seattle` | 150–400 | `semiannual` | none |
| `hiv-care-seattle` | 200–500 | `semiannual` | none |
| `affirming-therapy-seattle` | 300–700 | `semiannual` | none |
| `affirming-primary-care-seattle` | 300–700 | `semiannual` | none |
| `health-corrections` | 150–450 | `semiannual` | none |

- [ ] `mpox-vaccine-seattle` is `monthly` instead if King County has an outbreak notice up that day.
- [ ] Every row has `must_say` "call ahead". `affirming-therapy-seattle` and `health-corrections` must say "Seattle Counseling Service" and "2022"; `hiv-care-seattle` and `health-corrections` must say "Bailey-Boushay"; `affirming-primary-care-seattle` must link Ingersoll's directory.
- [ ] Every row has `must_not_say`: "you should", "we recommend", "you need to".
- [ ] Facts in these pages agree with `GD4 6`'s listings (address, phone, hours). Where they differ, the provider's page read that day wins, the registry row is corrected, and the hand-over says so.
- [ ] `must_link`: the hub links all eight articles and `/guide/services`; each article links the hub.
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 1.4 Walkthrough
On a blank slot database. Before starting, run the test helper's `load_registry`.

**Part A: read a draft and publish it**
- A1. In Mason's window, sign in as the first seeded administrator. Open **Admin**, then **Guide**, and search the **Pages** tab for "PrEP".
  - Expect: **Starting PrEP** is listed as a draft in Health.
- A2. Open it and click **View its page**.
  - Expect: "Curator preview: this page isn't published."
  - Expect: The income limit has a month and year beside it.
- A3. Go back, untick **Draft**, set **Goes public** to yesterday, and click **Save changes**.
  - Expect: The list shows it as "Published".

**Part B: a reader, signed out**
- B1. Run the test helper's `publish-page` for the other eight slugs. In a signed-out window, open `/guide/sections/health`.
  - Expect: Nine pages are listed, each with a "Verified" month.
- B2. Open **Sexual health in Seattle: where to start**.
  - Expect: It names testing, PrEP, DoxyPEP, mpox and HIV care, and each links its page.
- B3. Click the testing link.
  - Expect: The testing page opens and ends with "Facts checked" and a month.
- B4. Open **Finding an affirming therapist** from the Health section.
  - Expect: The first paragraph says Seattle Counseling Service closed in 2022.

**Part C: nothing tracks a reader**
- C1. On `/guide/pages/start-prep-seattle`, reload with the browser's network panel open.
  - Expect: Every request goes to this site.

**Part D: on a phone (390×844)**
- D1. Open `/guide/pages/sti-testing-seattle` at that width.
  - Expect: The page reads without sideways scrolling, and phone numbers can be read whole.

#### 1.5 Decisions
- No scene tags on health pages, so no bar shows up under "Related listings" (setting: none, an engineering choice).
- The pages re-check every six months (setting: the page's own **cadence** field, default `semiannual`).
- No clinician's read is claimed or required (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: all nine pages, their tier, length, closing line, required corrections and links.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge, hard)* Directory, not advice: no sentence tells a reader what they should do medically, and every piece of guidance names and links the agency that gives it.
- C6 *(judge)* The health facts and `GD4 6`'s listings don't contradict each other.
- C7 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C8 *(command)* The walkthrough's network log for a health page shows no request to another host.
- C9 *(command)* The latest walkthrough run's Expects all held.
- C10 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Everyday services and the refresh calendar

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: GD6 1

A page that says plainly how to find a gay-friendly barber, realtor or contractor today, plus dentists and bodywork. It launches thin and says so. The Services page links to these articles; today it links only to Health, so nothing on the site leads to them.

#### 2.1 The pages (section `services`)
- [ ] **"Finding gay-friendly services in King County"** (`gay-friendly-services`), the hub. Says plainly how to find barbers, realtors, contractors, massage therapists, tattoo artists, photographers and dentists today:
	- GSBA's directory, linked honestly: "a chamber of commerce, so these are members, not reviews";
	- the services we list, and how we choose them;
	- that crowd recommendations are coming (CM2).

	No paid placement, ever (GD1 §8).
- [ ] **"Dentists"** (`affirming-dentists`). *A research pass is needed:* Appendix E has no dentists. List only providers we can verify as affirming (an explicit statement on their site, or GSBA membership plus a human's experience). An honest short list beats a padded one.
- [ ] **"Massage, bodywork and fitness"** (`massage-bodywork`). Listed by the same rules as everyone else. **Knotty Yoga appears here only under those rules** (GD1 §6.11 and §8.3): no ranking, no "our pick," and the founded-by relationship stays in the footer and About page.
- [ ] `affirming-dentists` and `massage-bodywork` list a provider only if it says it's affirming on its own site (excerpt in the evidence), or is a GSBA member **and** a named person has vouched for it. The second kind waits in `needs_a_person`.
- [ ] If fewer than three dentists qualify, the page says how many we found and when we looked, then how to ask an office yourself.
- [ ] Knotty Yoga isn't listed until it's open to the public, and then by the same rules (GD4 OQ7).

#### 2.2 The Services page's link (UI)
- [ ] Under the lead on `/guide/services`, the sentence about Health is followed by: "How to find everyday services is under **Services guides**." The link goes to `/guide/sections/services`.
- [ ] Spec in `services-page.spec.ts`: both links are there with an empty directory and with a full one.

#### 2.3 The refresh calendar
- [ ] The two services articles about providers and the hub are on the `semiannual` tier, so they come due with the health pages.
- [ ] A comment at the top of `content_rules/gd6-1.json`'s page rows isn't possible in JSON, so the order to re-check in is a `refresh_first` field on `start-prep-seattle`, naming the income limit; the checker prints it with **Needs a person**.
- [ ] No reminder job is built. `EV5 2` lists what's due from each page's tier; [[#Your steps]] covers the time before it.

#### 2.4 Files and checks
- [ ] `content_rules/gd6-2.json` holds a row for each page, and no page in the table is missing:

| Slug | Words | Tier | Tags |
|---|---|---|---|
| `gay-friendly-services` | 250–600 | `semiannual` | none |
| `affirming-dentists` | 120–400 | `semiannual` | none |
| `massage-bodywork` | 120–400 | `semiannual` | none |

- [ ] `gay-friendly-services` must say "members, not reviews" and link GSBA's directory and `/guide/services`. All three have `must_not_say`: "our pick", "top", "highest rated".
- [ ] Each page has its evidence file, and the front matter's `sources` lists every address the evidence uses.
- [ ] Every link resolves. Each page this phase adds is linked from the pages that list it under `wants_links`, and what this phase's own pages still wait for is listed there.
- [ ] The hand-over lists every `needs_a_person` entry, grouped by who can answer, one line each.

#### 2.5 Walkthrough
On a blank slot database. Before starting, run the test helper's `load_registry`, then `publish-page` for the three services slugs.

**Part A: from Services to the articles, signed out**
- A1. Open `/guide` and click **Services**.
  - Expect: The lead has two links, **Health** and **Services guides**.
- A2. Click **Services guides**.
  - Expect: The three articles are listed, each with a "Verified" month.
- A3. Open **Finding gay-friendly services in King County**.
  - Expect: It says GSBA's directory is of members, not reviews, and that recommendations are coming.
- A4. Go back and open the dentists page.
  - Expect: It says how many we list and when we looked. No dentist is ranked.

**Part B: on a phone (390×844)**
- B1. Open `/guide/services` at that width.
  - Expect: Both links fit, and the cards don't scroll sideways.

#### 2.6 Decisions
- The articles get a link from the Services page, not a tile of their own on the guide home (setting: none, an engineering choice).
- An honest short list beats a padded one, with no minimum (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ContentPages*:*ContentRules*` passes. The tests cover: the three pages, their tier, length, required and forbidden words.
- C3 *(judge, hard)* Nothing is claimed that its source doesn't say. A reader who didn't write the pages compares every factual sentence with its excerpt in `content_evidence`: each has a claim, the excerpt supports the whole claim, and the excerpt comes from the source named.
- C4 *(judge, hard)* Nothing is faked. No page reports a visit, a feeling, a phone call or a reader's approval that didn't happen, and everything the phase couldn't confirm is in `needs_a_person` rather than on a page.
- C5 *(judge, hard)* Every provider named is backed by its own affirming statement in the evidence. No one is listed on GSBA membership alone, and no one is ranked or called a favorite.
- C6 *(judge)* Every requirement listed under a page above is on it, or is in `needs_a_person` with the reason. The text follows the voice rules in "How a page is made here".
- C7 *(command)* The UI unit tests pass, including `services-page.spec.ts`: `npm test` in `ui`.
- C8 *(command)* The latest walkthrough run's Expects all held.
- C9 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **Make the calls on the "Needs a person" list** in each hand-over: hours, free or not, still taking patients. Most take two minutes. Fix the page in the admin portal and tick **Mark verified now**.
2. **Read and publish.** After loading, read each page under **Admin ▸ Guide ▸ Pages**, untick **Draft** and set **Goes public**. Publish the hub last, so its links work.
3. **Vouch for services you'd send a friend to,** by name. A GSBA member is listed only once a person has.
4. **The refresh calendar,** until `EV5 2` lists what's due:
	- **every January and July,** re-check each health and services page and re-stamp what's still true. In January start with the PrEP Drug Assistance Program's income limit: it moves with the federal poverty guidelines;
	- **in between,** a provider that closes, moves or changes its program is fixed the day we hear. CHS and Seattle Gay News (`GD4 3`'s monitors) are where closures show first.
5. **Optional:** a clinician friend's read.

# Open Questions

*(None is waiting on you. Each was unanswered, so its recommendation is taken as the decision, 12/22/2026. Write under any of them to overrule it.)*

1. **Should a medical professional read these pages before they go up?** The pages are directories, not advice, so the risk is a wrong fact (hours, eligibility), not a wrong diagnosis. A fact check against each provider's own page catches that. *Rec: welcome a clinician friend's read if one's available, but don't make it a gate. The fact check and the dated "call ahead" line are the gate.*
	- **Decided by default (12/22/2026):** as recommended. A clinician friend's read is welcome and isn't a gate. The gate is the fact check, with an excerpt behind every fact.
2. **How specific about cost and eligibility?** Exact dollar figures (PrEP DAP's income limit) are the most useful thing on the page and the most likely to go stale. *Rec: state them, always with "as of {Month Year}" and a link to the source, and check them first in each refresh.*
	- **Decided by default (12/22/2026):** as recommended: exact figures, each with "as of {Month Year}" and its source linked, checked first in each refresh.
3. **A services section that starts thin.** Without CM2's recommendations, "who's actually good" can only come from what we personally know. *Rec: launch the services hub honestly thin (the GSBA pointer, our few verified listings, "recommendations are coming"), rather than padding it with names we can't vouch for.*
	- **Decided by default (12/22/2026):** as recommended: launch thin and say so.
4. **Gender-affirming care as link-out only.** Per Q2, we point to the trans community's own rails rather than curating them. *Rec: as stated. The paragraph in 1.8 names and credits them; no separate gender-affirming guide.*
	- **Decided by default (12/22/2026):** as recommended: link-out only, inside the primary-care page.

# Change Log

- **12/22/2026 (v0.2)** — Recut into two phases a session can build: nine health pages, then three services pages with a link to them from the Services page.
	- The old gates (facts from the provider's own page, no advice, no embeds, links that work) are now tests and judge criteria.
	- Phone checks and the twice-yearly refresh moved to Your steps.
	- The four open questions take their recommendations.
	- Corrected: nothing on the site linked to `/guide/sections/services`, so the services articles would have been unreachable. Phase 2 adds the link. The bucket has two services articles and a hub, not three articles and a hub.

- **11/1/2026 (v0.1)** — Initial draft from the outline's GD6 blurb, the brainstorm's Pillars 2.3–2.4 and Appendix E, GD1 §6.8's directory-not-advice rule, and the MHMDA posture. Eight health articles, a hub, three services articles and a twice-yearly refresh calendar. Four open questions.
