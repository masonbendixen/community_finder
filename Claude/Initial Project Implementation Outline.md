---
fileClass: Project
Category: Claude
Status: Active
Authors: Mason Bendixen
Last Updated: 12/22/2026
Version: 0.7
tags:
---
# Overview

Go into plan mode and use this document for your planning. Don't ask for permission to modify it or work in .claude/plans. This is your plan file. Please leave this Overview alone and build the plan in the following sections.

Using the following documents for context:
- [[Brainstorming on the website]]
- [[Setting up the project]]
I'd like to start building an implementation meta document. Basically, I want to distill the work that is going to need to be done into sets of work items / use cases, prioritize and group them, and build a list of implementation buckets with rough overview descriptions of work items groups (like new to seattle guide, coming out resources, event gathering, freshness checking, etc.). The goal is to have buckets that I can then have you take and turn into fully fleshed out separate implementation buckets. Please take an initial stab at this. I feel like we will need to iterate several times. Feel free to ask me about priorities or anything you want feedback and clarity on.

Please create a plan with phases of implementation. Within each phase, please respect the layering of the system and start with the work in lower layers first. Please create checkboxes by work items and then check them off as you implement them. Within the subsections of each phase, please number each such subsection. Please stick to your internal tools to inspect the filesystem and avoid external tools like grep, sed, and awk that you need to prompt me to run. I will build the C++ server and run tests myself. I will also commit and push to GIT myself so please don't use GIT commands unless you really need to understand the history of the files. Please don't prompt me if you can and run prompt requests to completion. Please always add tests for anything you chance for which testing is possible. When building this plan, please create an open questions section for things you need to ask me instead of asking me questions at the prompt.

# Status and queue (12/22/2026)

**Read this first.** It says what's built, what's left and in what order. Where anything below it disagrees, this section wins.

## What's built

| Bucket | State |
|---|---|
| GD1 vocabularies and rules | Done; EV1, GD2 and GD3 are built from it |
| EV1, EV2, EV3, EV4: events, submissions, jobs | Built and tested |
| GD2, GD3: the guide | Built and tested |
| CM1: reports, claims, tips | Built and tested |
| CM3: photos and video | Built and tested |
| AD1: curator editors | Built and tested; one small photo fix is left |

"Built and tested" means the code is on `master` and its tests pass (2,940 server and 846 UI tests in the 12/14 nightly run). Each still has a hand check open in its doc. PL5 Phase 3 does those checks as one recorded walkthrough, so you don't have to.

## What's left

73 pipeline phases, each with its requirements, a walkthrough and a **Done when** block. No CommunityFinder item has run in the pipeline yet, so **PL5 Phase 1 goes first**: without it, no slot can make a database or open the site.

**What can finish by Jan 3:** probably not all 73. The VAMP plan finished 25 full items in the six days to 12/22, on four slots and up. CommunityFinder has two, and by default it waits behind Knotty Yoga. The waves are in the order I'd spend the credits: Waves 1 to 3 get the site ready to launch, Wave 4 fills it, and Waves 5 and 6 can wait.

**Your sign-offs set the pace.** A phase can't start until the ones it waits for have merged, and each merge needs your tick. The longest chain is seven deep.

## How to queue them

There's a note for each phase in `Claude\Ready to file` (70; PL4 is parked and has none). They do nothing there.

1. Copy the notes you want from `Claude\Ready to file` to `Agent Work\Filed`.
2. Write any change under **Mason's notes**, then tick `ready`.

The kernel queues a ticked note within a minute or so. If a note it waits for isn't queued yet, it shows a `problem` and tries again by itself. So you can tick a whole wave at once, in any order.

## Needs you

**Before or while queuing**
1. **Raise CommunityFinder's priority** if you want this done by Jan 3. It's `3 Normal` and Knotty Yoga is `2 High`, so Knotty Yoga's queue goes first. At the least, set PL5 1 to High.
2. **EV6 is Levi's.** Its three phases are ready for the pipeline. Agree with Levi who builds it, so it isn't built twice.
3. **Levi's open pull request** (re-pin to `4646999`): PL5 Phase 2 goes further. Merge it now or close it later; either works.
4. **RT1 Phase 1 needs a release from you:** after it merges, push the tag `v0.9.0` in `honuware-web-components`. RT1 Phase 2 waits for it.
5. **The repo is public, and guide drafts live in it.** Anyone can read an unpublished draft there, 18+ pages included. If you'd rather not, say so before GD4 Phase 2 is built.
6. **"Verified" dates:** GD1 says a person sets them. The registry and guide phases let a session set one when it read the place's own site that day, with the source listed. Say so before GD4 Phase 3 if you don't want that.

**Before launch**

7. **Buy the domain.** `beyondthefreeze.com` isn't recorded as bought.
8. **A lawyer:** one list of 18 questions, in RT2's *Your steps*. The first eight are for launch; the rest are for the 18+ section, recommendations and Crews.
9. **AWS, email and DNS:** step by step in PL2's *Your steps*. About $40 a month, mostly from April prices.
10. **Read before publishing:** the trust pages, the guide drafts, and each content item's "Needs a person" list. Venue profiles have no draft state: they're public once loaded, so read them at sign-off.
11. **People who've been there,** for the bars, the neighborhoods, the life-transition guides and "your first time" notes. Pages ship without those parts rather than with made-up ones.

**Before turning a feature on** (each ships switched off)

12. **Newsletter:** a postal address, which commercial email law requires.
13. **AI scanner:** a Claude API key. The monthly cap is $5 by default.
14. **Recommendations:** your design review, and three of the lawyer's questions.
15. **Crews:** your go/no-go, and one open question, CM4 OQ15 (crews where only approved people post). The build takes its recommendation.
16. **18+ events and the 18+ section:** the lawyer's answer on the gate, and someone to re-check the beach pages each month.

**Waiting since 12/6:** the two review notes in [[Queue]]. Your own database also needs `--migrate` once.

## The queue

### Wave 1 — Start now

No dependencies. PL5 1 comes first of all; the library items run beside it in their own repos.

| Phase | What it does | Waits for |
|---|---|---|
| [[Bucket PL5 — Pipeline readiness\|PL5 1]] | A slot can walk CommunityFinder | nothing |
| [[Bucket PL1 — CI + branch protection\|PL1 1]] | GitHub runs the tests | nothing |
| [[Bucket RT4 — SEO & AI surface\|RT4 4]] | The honuware half: canonical links, noindex, structured data, crawler rules *(honuware)* | nothing |
| [[Bucket RT1 — Brand & design system\|RT1 1]] | Theming in the UI library *(UI library)* | nothing |
| [[Bucket RT3 — Newsletter\|RT3 4]] | Email headers and safe retries in honuware *(honuware)* | nothing |
| [[Bucket PL2 — Deployment\|PL2 3]] | Uploads and videos under the production policy *(honuware)* | nothing |
| [[Bucket PL3 — Ops hardening\|PL3 4]] | A limit on new accounts *(honuware)* | nothing |
| [[Bucket AD1 — Curator tools, Manage Data for developers\|AD1 1]] | Your own photo in the header *(honuware)* | nothing |

### Wave 2 — Foundations

Unblocked by PL5 1.

| Phase | What it does | Waits for |
|---|---|---|
| [[Bucket PL5 — Pipeline readiness\|PL5 2]] | Up to date with honuware and the UI library | PL5 1 |
| [[Bucket GD4 — Seed registries load\|GD4 1]] | Dropdowns for the fixed lists | PL5 1 |
| [[Bucket EV7 — 18+ events\|EV7 1]] | The 18+ flag and gate | PL5 1 |
| [[Bucket PL5 — Pipeline readiness\|PL5 3]] | The built site, walked end to end | PL5 1 |
| [[Bucket GD8 — Freeze directory & pick your onramp\|GD8 1]] | The onramp chooser | PL5 1 |
| [[Bucket PL2 — Deployment\|PL2 1]] | Release packaging | PL5 1 |
| [[Bucket PL3 — Ops hardening\|PL3 1]] | Rate limits as settings | PL5 1 |
| [[Bucket PL5 — Pipeline readiness\|PL5 4]] | CommunityFinder in the cloud slots *(workstation_tools)* | PL5 1 |

### Wave 3 — What a launch needs, in code

| Phase | What it does | Waits for |
|---|---|---|
| [[Bucket GD4 — Seed registries load\|GD4 2]] | The registry and content loader | PL5 1, GD4 1 |
| [[Bucket EV6 — Structured feed import\|EV6 1]] | The feed engine and Import now | PL5 1, PL5 2 |
| [[Bucket RT2 — Trust & legal pages\|RT2 1]] | The trust pages, and agreeing to the terms | PL5 1, PL5 2 |
| [[Bucket RT1 — Brand & design system\|RT1 2]] | CommunityFinder takes the theme | RT1 1, PL5 1, PL5 2 |
| [[Bucket RT4 — SEO & AI surface\|RT4 1]] | Page heads, sitemap, robots and structured data | RT4 4, PL5 1, PL5 2 |
| [[Bucket RT4 — SEO & AI surface\|RT4 2]] | A smaller first download | PL5 1, PL5 2 |
| [[Bucket PL2 — Deployment\|PL2 2]] | Production configuration | PL5 1, PL2 1 |
| [[Bucket GD5 — Nightlife & scenes content\|GD5 4]] | The page checker | GD4 2 |
| [[Bucket RT1 — Brand & design system\|RT1 3]] | The Beyond the Freeze look and home page | RT1 2 |
| [[Bucket PL2 — Deployment\|PL2 4]] | Deploy, roll back, and prove it locally | PL2 1, PL2 2, PL2 3, PL5 2 |
| [[Bucket RT2 — Trust & legal pages\|RT2 2]] | Your data: download and delete | RT2 1 |
| [[Bucket EV6 — Structured feed import\|EV6 2]] | The nightly job, settings and run history | EV6 1 |
| [[Bucket RT3 — Newsletter\|RT3 1]] | Sign up, confirm, unsubscribe | PL5 1, PL5 2 |
| [[Bucket PL3 — Ops hardening\|PL3 3]] | Backups, a restore drill and alerts | PL5 1, PL2 1 |
| [[Bucket EV7 — 18+ events\|EV7 2]] | "I'm 18 or older" on the account | EV7 1 |

### Wave 4 — What a launch needs, in content

Research and drafting. Each loads as drafts or registry rows that you read before they go live.

| Phase | What it does | Waits for |
|---|---|---|
| [[Bucket GD4 — Seed registries load\|GD4 4]] | Venues and profiles | PL5 1, GD4 2 |
| [[Bucket GD4 — Seed registries load\|GD4 5]] | Organizations and places | PL5 1, GD4 2 |
| [[Bucket GD4 — Seed registries load\|GD4 6]] | Services and scene links | PL5 1, GD4 2 |
| [[Bucket GD4 — Seed registries load\|GD4 8]] | Recovery, faith, social, Eastside and Pride organizations | PL5 1, GD4 2 |
| [[Bucket GD4 — Seed registries load\|GD4 3]] | Event sources | PL5 1, GD4 2, GD4 4 |
| [[Bucket GD4 — Seed registries load\|GD4 7]] | The recurring series | PL5 1, GD4 2, GD4 4 |
| [[Bucket GD7 — New to Seattle\|GD7 1]] | The hub and the launch neighborhoods | PL5 1, GD4 4, GD4 5, GD5 4 |
| [[Bucket GD6 — Health & everyday services content\|GD6 1]] | Health articles | PL5 1, GD4 6, GD5 4 |
| [[Bucket GD5 — Nightlife & scenes content\|GD5 1]] | Venue crowd profiles | PL5 1, GD4 4, GD5 4 |
| [[Bucket GD5 — Nightlife & scenes content\|GD5 2]] | Scene intros | PL5 1, GD4 3, GD4 4, GD4 5, GD4 7, GD4 8, GD5 4 |
| [[Bucket GD8 — Freeze directory & pick your onramp\|GD8 2]] | The Freeze hub, two articles and nine onramp pages | PL5 1, GD4 4, GD4 5, GD4 7, GD4 8, GD5 4, GD8 1 |
| [[Bucket GD10 — Adult layer\|GD10 1]] | The 18+ section: the switch, the law and the beaches | PL5 1, GD4 5, GD5 4 |
| [[Bucket GD5 — Nightlife & scenes content\|GD5 3]] | Nightlife articles and "where this scene talks" | GD5 1, GD5 2, GD4 6 |
| [[Bucket GD6 — Health & everyday services content\|GD6 2]] | Everyday services and the refresh calendar | GD6 1 |
| [[Bucket GD9 — New to… life-transition guides\|GD9 1]] | "Start where you are" and the first five lanes | PL5 1, GD4 3, GD4 5, GD4 7, GD4 8, GD5 4 |
| [[Bucket GD7 — New to Seattle\|GD7 2]] | Relocation articles | GD7 1 |
| [[Bucket GD10 — Adult layer\|GD10 2]] | Bathhouses, orgs, leather and kink | GD10 1, GD4 4 |
| [[Bucket GD9 — New to… life-transition guides\|GD9 2]] | The other five lanes | GD9 1, GD10 2 |
| [[Bucket GD7 — New to Seattle\|GD7 3]] | The other ten neighborhoods | GD7 1 |

### Wave 5 — Growth

Ships switched off, or adds to what is there.

| Phase | What it does | Waits for |
|---|---|---|
| [[Bucket CM2 — Crowd recommendations\|CM2 1]] | Service trades | PL5 1 |
| [[Bucket CM2 — Crowd recommendations\|CM2 2]] | Recommending | CM2 1, PL5 1 |
| [[Bucket EV6 — Structured feed import\|EV6 3]] | Feeds read from event pages | EV6 1 |
| [[Bucket EV5 — AI scanner & freshness verifier\|EV5 1]] | The scanner, its account and its review queue | PL5 1, EV6 2, EV7 1 |
| [[Bucket EV5 — AI scanner & freshness verifier\|EV5 2]] | Checking listings | EV5 1, EV6 3 |
| [[Bucket RT3 — Newsletter\|RT3 2]] | This Week in Gay Seattle, drafted and edited | RT3 1, EV7 1 |
| [[Bucket RT3 — Newsletter\|RT3 6]] | Approving an issue and sending it | RT3 2, RT3 4 |
| [[Bucket RT1 — Brand & design system\|RT1 4]] | The restyle, page by page | RT1 3 |
| [[Bucket RT4 — SEO & AI surface\|RT4 3]] | Share images | RT4 1, RT1 3 |
| [[Bucket RT3 — Newsletter\|RT3 5]] | Past issues on the site | RT3 6 |
| [[Bucket RT5 — Launch & outreach\|RT5 1]] | The listing kit | PL5 1 |
| [[Bucket PL3 — Ops hardening\|PL3 2]] | Private visitor counts | PL5 1 |
| [[Bucket CM2 — Crowd recommendations\|CM2 3]] | Tips and suggesting a business | CM2 2, PL5 1 |
| [[Bucket EV5 — AI scanner & freshness verifier\|EV5 3]] | Finding new events by search | EV5 1 |
| [[Bucket EV5 — AI scanner & freshness verifier\|EV5 4]] | A local model and evals | EV5 1 |
| [[Bucket RT3 — Newsletter\|RT3 3]] | The one-click poll | RT3 6 |

### Wave 6 — Crews

Four large phases behind one switch, which stays off until your go/no-go.

| Phase | What it does | Waits for |
|---|---|---|
| [[Bucket CM4 — Crews & looking-for-group\|CM4 1]] | Crews and membership | PL5 1 |
| [[Bucket CM4 — Crews & looking-for-group\|CM4 2]] | The room | CM4 1, PL5 1 |
| [[Bucket CM4 — Crews & looking-for-group\|CM4 3]] | Moderation and safety | CM4 2, PL5 1 |
| [[Bucket CM4 — Crews & looking-for-group\|CM4 4]] | Notifications and the digest | CM4 3, PL5 1 |

### Parked — A second community

Not worth a slot until a second community has someone to run it.

| Phase | What it does | Waits for |
|---|---|---|
| [[Bucket PL4 — Multi-community\|PL4 1]] | Many sites on one server | PL5 1, PL5 2 |
| [[Bucket PL4 — Multi-community\|PL4 2]] | Making a new site | PL4 1, PL2 2 |
| [[Bucket PL4 — Multi-community\|PL4 3]] | Jobs for every site | PL4 1, PL4 2 |

# What This Document Is

The bridge between the product plan and the build. [[Brainstorming on the website]] (v0.4) says **what and why** — pillars, decisions, research. [[Setting up the project]] (SUTP) says **how, for the platform** — and its Phases 0–9.2 are done (repo, docker, server + client skeletons, auth, admin CRUD, roles). This document distills everything remaining into **implementation buckets**: named, scoped, prioritized chunks of work, each small enough to become its own fully-fleshed implementation doc (`Claude\Bucket <ID> — <Name>.md`) when we activate it. **The organizing principle is parallel ownership** (v0.2, per Mason): three to four people build simultaneously, so buckets are cut to be self-contained and farmable — grouped into four independent work streams plus a content pool, with the few genuine couplings pinned as explicit **Interface Contracts** instead of a global sequence.

**Supersession rule:** when a bucket doc exists, it absorbs and supersedes the corresponding SUTP phase sketch (EV1 ≈ SUTP Phase 10, EV2 ≈ 11, EV4 ≈ 12, EV5 ≈ 13, PL4 ≈ 14, PL1+PL2 ≈ 15). SUTP stays authoritative for platform conventions, environment facts, and the co-dev/gate workflow. This outline only tracks bucket lifecycle — the real work items, layers, and tests live in each bucket doc.

**Decisions this outline assumes (locked in the brainstorm):** brand **Beyond the Freeze**, front-runner domain `beyondthefreeze.com` @ `gay.seattle.beyondthefreeze.com` (endorsed 8/5, OQ10 — final when purchased) · audience = gay men, King County incl. Eastside · adult layer = Q3(b) · KY transparency = fully open · labor = rotating editor + paid-curator trigger · newsletter = Thursday weekly · ads = sponsorships/contextual, never trackers, placement-never-inclusion · no FB/IG scraping · Circles-not-forums (gated). Still open over there: Circles sub-questions, Q9 "agreed," Q10 metric picks, hrs/week budget — tracked in the brainstorm doc, not re-asked here.

# The Buckets

Five tracks. Sizes: **S** ≈ 1–2 working sessions · **M** ≈ a focused week of sessions · **L** ≈ multi-week. Every code bucket follows house rules: lower layers first (db_schema → table_helpers → business logic → endpoints → client), tests at every testable layer, Linux docker gate green per slice, Mason does git.

## Track EV — Events engine (the heartbeat)

- **EV1 — Events domain, server.** The D4 schema as designed in SUTP 10 (venues, event_sources, events, categories + assignments) **plus** what the brainstorm added: `series` grouping for recurring events, scene tags shared with the guide, `manage_events` permission, ingestion idempotency, approve/reject flow. *M · needs GD1 (shared tag vocabulary) · ≈ SUTP 10.*
- **EV2 — Events public UI.** SUTP 11 plus the real-usage views: Tonight / This Weekend / By Scene / By Neighborhood, month calendar, event detail, series pages ("T4T, 2nd Saturdays" as a page), per-event add-to-calendar — **plus the events distribution surface: per-category ICS export feeds and Event JSON-LD** (kept in this bucket so the events stream is fully self-contained; site-wide SEO stays in RT4). The manual loop (admin-entered → approved → visible) is the gate. *M · needs EV1.*
- **EV3 — Submission pipeline.** Public submit form (the single-intake rule stated loudly), pending queue, admin review UI polish, submitter feedback. Light UGC — moderated before publish. *S · needs EV1 + accounts (done).*
- **EV4 — Scheduled jobs.** SUTP 12: `communityfinder_helper` on `honuware_scheduler` — archive past events, token cleanup/hygiene mirror, admin-alerts digest, scheduler service account. *S · needs EV1; platform work (H9) already done.*
- **EV7 — 18+ events.** *(Added 12/22 from EV6 OQ9.)* An 18+ flag on events and series, the guide's gate in front of them, and a choice saved on the account to see them. Off until you turn it on. *S · needs EV2.*
- **EV6 — Structured feed import.** *(Added 11/1 per Mason's question whether the bars publish feeds. Numbered after EV5 but runs before it.)* A deterministic importer for the sources that publish machine-readable events: Squarespace event collections, calendar (ICS) feeds with real recurrence expansion, and schema.org event markup. It's polite (robots.txt honored, permission recorded per source, a URL guard against server-side request forgery) and goes through EV1's ingest door. It creates the `scan_runs` audit table EV5 reuses. The 11/1 research checked about 80 sources. It found about fifteen usable ones (four bars, PFLAG, Rain City Soccer, Rendezvous, El Sueñito …), and that RSS rarely carries event dates. *M · needs EV1; EV4 for the schedule; one small honuware change (H14).*
- **EV5 — AI scanner & freshness verifier.** SUTP 13 plus the brainstorm's verifier role: per-source volatility cadence, scan_runs audit, verify-mode checks (URL alive, dates sane, closure signals) diffing into a review queue — for events *and* guide listings. The month-18 labor answer. **EV6 takes every source with a feed, so EV5 scans only the rest, and reuses EV6's `scan_runs`, fetcher and RSS reader.** *L · needs EV1, EV4, EV6; verification of listings also needs GD2.*

## Track GD — Guide & content (the moat)

- **GD1 — Taxonomy & editorial foundations.** The lowest layer of everything: category + scene-tag vocabularies (shared by events and listings), listing types and their fields (`status`, `last_verified_at`, neighborhood, scene tags, "where this scene talks" links), volatility-tier enum + refresh cadences, voice & style one-pager, page templates, listing-policy draft. Pure data/editorial design — no code. *S · needs nothing. First bucket.*
- **GD2 — Directory data layer, server.** Organizations, places, and guide entries with scene-tag assignments, freshness columns surfaced in payloads, closure-graveyard status handling, `manage_guide` permission, public read endpoints by scene/neighborhood/type, admin CRUD metadata. **Venue guide data lands in a satellite `venue_profiles` table keyed to EV1's `venues`** — Stream B never edits Stream A's files (see Interface Contracts). *M · needs GD1 + the venues contract.*
- **GD3 — Guide public UI.** Scene landing pages, venue/org profile pages, neighborhood pages, "Verified {date}" + closed-marker rendering, 18+ interstitial, link-out cards, guide-article rendering for editorial pages. *M · needs GD2.*
- **GD4 — Seed registries load.** The Appendix inventories entered as real data via admin CRUD: ~40 event sources (Wave 1 slice), then venues + orgs + health registries (Wave 2 slice). Content-ops, not code; every entry gets a fresh verification pass on entry. *M, split by stream: event sources ride Stream A, directory registries ride Stream B · needs EV1 / GD2.*
  - **Do first (GD2 OQ9 (f), 10/29): dropdowns for the fixed lists.** Before entry starts, switch the admin editor's fixed-value fields, EV1's and GD2's, from typed text to dropdowns. These are the kinds, sections, statuses, and cadences. The database already rejects a typo, but a dropdown saves the round trip. It's a small seed-only slice using honuware's admin enums (knottyyoga's pattern), with no schema change.
- **GD5 — Nightlife & scenes content.** Venue crowd profiles, scene landings (bears/leather/jocks/sober/elders/geeks/BIPOC), the closure graveyard, "where this scene talks" links. The durable low-volatility editorial core. *M · needs GD3 + GD4.*
- **GD6 — Health & everyday services content.** The corrected 2026 facts (Lifelong→Bailey-Boushay, SCS closed, Kelley-Ross One-Step, PrEP DAP numbers) + affirming-services editorial. Semi-annual refresh tier. *S · needs GD3.*
- **GD7 — New to Seattle.** Neighborhood rundowns (incl. the Eastside as first-class), transit/traffic honesty, first-90-days checklist, moving-because-of-your-state lane with trans-rail link-outs. *M · needs GD3.*
- **GD8 — Freeze directory & "pick your onramp".** The recurring-groups directory (leagues/choruses/climb nights/recovery/faith/professional) + the guided onramp flow (sporty/nerdy/sober/40+/BIPOC/new-in-town/Eastside → matched groups + low-barrier entry events). The wedge, and the brand's namesake. *M · needs GD2/GD3.*
- **GD9 — "New to…" life-transition guides.** *(Expanded 8/5 per Mason's OQ6 answer — this grew from "coming-out resources" into possibly the strongest original content concept on the site: meet gay men at every fresh start, the way "New to Seattle" meets relocators.)* Ten lanes, each a standalone Pool-farmable page: newly out **older** (what changes vs. a straight-scripted life) · new to a larger gay community · newly single after a long-term relationship · new to non-monogamy · new to being a sober gay · newly non-religious · new to sexual exploration† · new to kink† · new to gay parenting · newly out **young‡**. Placement rules: † lives in/links from the 18+ section per Q3(b); ‡ = **curated pointers only** (Lambert House, Trevor Project, PFLAG) — an adult site with an 18+ layer should route minors to youth-specialist orgs, not own that content. All gay-men-voiced, link-out-heavy over therapy-adjacent advice; shares a "start where you are" surface with Pillar 4's onramps. Research pass needed at bucket-draft time for the parenting / post-religious / newly-single lanes (the appendices already cover sober/kink/community). *M (was S) · needs GD3 · lanes confirmed OQ6.*
- **GD10 — Adult layer.** Q3(b) as decided: bathhouse pages, Denny Blaine/Howell current-rules pages with dated stamps (monthly refresh during litigation), etiquette/safety/law editorial, naturist orgs, 18+ gate. *S · needs GD3 + the refresh commitment.*

## Track RT — Reach & trust

- **RT1 — Brand & design system.** *(Rescoped 8/5 per Mason's OQ8 answer: centralize design from the start, designer friend (Ryan) involved later.)* A Claude-crafted design built **on the honuware tenant-theming machinery**, not beside it — [[Tenant Theming and Branding]] (KY vault, execution-ready 8/4) defines the token catalog (`--theme-primary/accent/…`, status-tone pairs, `--font-display/heading/body` with fonts-as-per-tenant-data, radii), content slots in `config_secrets` via extended `/api/site_info`, and framework-first placement (D11) with the `@honuware/ui` frontend lift scheduled **on CommunityFinder's clock** (its Phase 8). RT1 therefore = (a) the Beyond the Freeze **token value set** + wordmark/logo/favicon + content-slot values + OG-card design, authored in the same two-layer shape as Ryan's Figma Variables so his later involvement is a value-swap, not a rework — we are literally the theming doc's "prove it with a second studio" made real; (b) the CF-side adoption path: consume the theming machinery when its phases land (KY-first per OQ-T7), with the documented fallback of app-side static branding (exactly how KY runs today) if CF launches first. *S–M · needs the domain/name locked + coordination with the theming doc's phases · decided OQ8.* **Inherited contract (EV2 OQ4, 8/14):** the home-page `<app-upcoming-events-strip>` ships as soon as EV2 completes, whichever of EV2/RT1 lands first — EV2 mounts it directly on the current home page if first (a sanctioned exception to the shared-shell etiquette), or into the slot RT1 provides if the restyle lands first; RT1's home-page design must carry the strip. The RT1 bucket doc inherits this at draft time.
- **RT2 — Trust & legal pages.** About ("founded and funded by"), listing policy / editorial independence (from GD1's draft), privacy policy, ToS, the counsel review (scoped: MHMDA posture + policies + trademark sanity check; it also carries CM1 OQ11's health-listing question and CM2 §0.2's three referral-framing questions). *S + counsel turnaround · needs GD1, RT1-ish.*
- **RT3 — Newsletter.** Signup from first deploy, and a Thursday "This Week in Gay Seattle" email: drafted from the calendar, approved by a person, sent from our own server (12/22: no outside provider by default), with an archive page. The retention spine. *M · needs EV2 live data.*
- **RT4 — SEO & AI surface (site-wide).** Sitemap, robots.txt allowing OAI-SearchBot/PerplexityBot, Bing Webmaster + Google Search Console registration, OG-image infrastructure via the photo pipeline, structured-data conventions. (Event JSON-LD + ICS feeds moved into EV2 so Stream A is self-contained.) *S · needs a deployable site.* **Inherited contract (EV2 OQ5, 8/14):** EV2 lands **full** per-page metadata for event pages (title/description/canonical/OG tags via a shared `page-meta` helper) if it finishes first — RT4 adopts/extends that helper site-wide rather than redoing it; if RT4 lands first, EV2's pages adopt RT4's convention. Order-independent by design. RT4 keeps sitemap/robots, branded OG-image design, and the prerender/static-rendering call (client-injected OG tags are invisible to non-JS link-preview scrapers). The RT4 bucket doc inherits this at draft time. **Inherited follow-up (EV2 OQ10, 10/29): a pre-launch bundle-size pass.** Page weight affects search ranking, so it belongs with RT4. At EV2's exit the production initial bundle is 870 kB against a 500 kB budget. The pass covers two things:
	- **The biggest file.** It is 685 kB: Angular itself, plus Angular Material and its toolkit at 303 kB. The honuware UI library is only 28 kB of it.
	- **Offline demo data in every build.** The app chooses demo or real server while it runs (`environment.useMock`), so every build carries the demo, about 15 kB. The fix is to make that choice at build time: only the `local` build includes the demo, through `fileReplacements`. It touches `app.config.ts`, the three `provide…Access` helpers, and the specs that call them.
- **RT5 — Launch & outreach.** Soft launch to friends → venue/org cross-promo kits ("you're listed — here's your badge/link"), competition outreach (Sapphie Taffy credit/collab, QSC, SGN/SGS, Evvnt publisher signup), Reddit presence policy. Human work, ongoing. *Ongoing · needs a live site.*

## Track CM — Community (each gated on traction + capacity)

- **CM1 — Feedback loops.** "Report stale / closed / new info" flags on every listing → admin queue; org/venue self-service claim + edit-suggestion flow (admin-approved); reader-tips lane. Community-powered freshness — the cheapest real community feature. *S–M · needs GD3.*
- **CM2 — Crowd recommendations.** *(New — your 8/5 comment on the services layer.)* Crowdsourced "who's actually good": logged-in users suggest a business and **recommend** existing ones; listings show recommendation counts ("14 people recommend this barber"); optional short moderated tips. Structurally positive (votes, not rants) so the defamation/moderation surface stays tiny; **free-text reviews deferred** to a later go/no-go with counsel; **health services take no recommendation at all** (CM2 OQ2, decided 12/4). This is the scalable answer to the GSBA gap. Mason's caution ("we need to be very careful how we do this," OQ7) is codified as bucket-doc requirements: a design-review gate with Mason before build, a counsel touch on the referral framing, and anti-gaming basics (one recommendation per account per listing, account-age threshold, no self-recommendation by claimed businesses). *M · needs GD2/GD3 + accounts · shape confirmed-with-care, OQ7.*
- **CM3 — Event photos.** Platform photo pipeline is built; this adds galleries on events/venues + the consent/no-outing policy. Metro Weekly's proven engagement moat. *S · needs EV2.* **(11/3, Mason: plus an embedded video. Drafted as [[Bucket CM3 — Event photos & video]], now M: galleries on events and series, YouTube/Vimeo click-to-play, a main photo with a series-then-venue fallback. 11/4: it runs in Stream A, and submitters may add a video link and one flyer, behind H15.)**
- **CM4 — Crews (+ looking-for-group).** *(Named Circles in the brainstorm; renamed by CM4 OQ1.)* The Q7 model as drafted: bounded member-visible rooms, stewards, no global feed, admin-approved creation, never-empty rule, LFG posts inside crews. Counsel gate + traction gate first. *L · needs CM1 maturity + counsel · last.*

## Track PL — Platform & ops

- **PL1 — CI + branch protection.** *(Pulled forward for team-parallel work — 3–4 committers need the merge arbiter before the streams fan out.)* GitHub Actions server job (gcc container + postgres service + Conan cache + test-count floor, cloned from `server_components/.github/workflows/ci.yml`) and ui job (`npm ci`, vitest, both builds); branch protection requiring both checks. Roughly a day from the existing template. *S · needs nothing · Phase 0.*
- **PL2 — Deployment.** The rest of SUTP 15: release packaging (Docker image, `build_linux_release.sh` pattern), AWS (EC2/ECS + RDS + S3/CloudFront), DNS + SES/SPF/DKIM on the purchased domain, `server.env` posture, fixed tenant mode. *M · needs RT1 minimal; gates milestone M3.*
- **PL3 — Ops hardening.** Admin-alerts digest wired, per-IP rate limits on public endpoints + ingest, RDS backup/restore runbook, privacy-friendly aggregate analytics, demo/mock seed dataset (doubles as screenshots). *S–M · rides PL2.*
- **PL4 — Multi-community enablement.** SUTP 14, parked until community #2 is real (Tacoma, or the partner-run sister site): control mode, `--create_tenant`, site_meta + admin site-settings page, scheduler fan-out. *M · parked.*
- **PL5 — Pipeline readiness.** *(Added 12/22.)* What a slot needs to build and walk CommunityFinder, the honuware and `@honuware/ui` re-pin, one walk through everything already built, and cloud slots. *S–M · first of all.*

## Track AD — Admin portal

- **AD1 — Curator tools.** *(Added 12/6.)* Manage Data is for developers only; curators edit in the admin portal. Built. *M.*

# Interface Contracts (what makes parallel work safe)

The streams stay independent because the genuine couplings are pinned here, agreed once in Phase 0, and not renegotiated mid-flight:

1. **Shared vocabulary (GD1).** One `categories` + `scene_tags` table set, seeded in Phase 0, consumed by events and guide alike. Additions are additive and admin-editable; renames need a cross-stream ping.
2. **The venues entity.** Stream A (EV1) owns the `venues` table exactly as designed in SUTP D4. Stream B adds guide data in a **satellite `venue_profiles` table** (crowd/vibe, scene tags, guide fields) FK'd to `venues.id` — no shared file edits, no schema fights; guide pages join the two.
3. **Freshness convention.** Every listable table carries `status` + `last_verified_at` (definition owned by GD1); each stream applies it to its own tables; EV5's verifier consumes it generically across streams.
4. **Shared-file etiquette.** The genuinely shared files are few and small: `web_app.cpp` (endpoint anchors), the CMakeLists source lists, `app.routes.ts`, the app permission seed. Convention: one-line additions, alphabetized, each PR touches only its own stream's lines — merge conflicts become near-impossible.
5. **URL + permission namespaces.** Stream A owns `/events/*` + `manage_events`; Stream B owns `/guide/*` + `manage_guide`; Stream D owns its community routes + permissions; Streams C/PL own the site chrome. No overlaps.
6. *(12/22: the pipeline now merges its own signed-off items and pushes `master`; pull requests are for people. See PL1.)* **CI is the arbiter (PL1).** Every stream lands through the same Actions gates + branch protection. The old single-person division of labor generalizes: each stream owner runs their own local docker gates (with their own Claude sessions if they like); git flows through normal PRs once protection is on; destructive DB ops (`--recreate_database`) stay human-run.

# Dependency spine (streams view)

```mermaid
graph TB
  P0[Phase 0 — GD1 vocab + contracts + PL1 CI] --> SA & SB & SC & POOL
  subgraph SA[Stream A — Events]
    EV1 --> EV2 --> EV3
    EV1 --> EV4 --> EV6 --> EV5
  end
  subgraph SB[Stream B — Guide structure]
    GD2 --> GD3 --> GD4b[GD4b seed load]
  end
  subgraph SC[Stream C — Launch infra]
    RT1 --> RT2
    RT1 --> PL2 --> PL3
    RT4 --> RT3
  end
  subgraph SD[Stream D — Community]
    CM1 --> CM2
    CM3 --> CM4
  end
  SB --> SD
  POOL[Content Pool — GD5..GD10 drafting] --> M3
  SA --> M3((M3 — soft launch))
  SB --> M3
  SC --> M3
```

**The only hard cross-stream edges:** Phase 0 feeds everything · Stream D waits on Stream B's GD2/GD3 · milestone M3 pulls one deliverable from each of A/B/C + the Pool. Everything else is internal to a stream.

# Phase 0 — Shared Foundations (the only globally-sequenced work; days, not weeks)

Everything after this fans out to independent owners.

### 0.1 This outline
- [x] Initial bucket distillation from both source docs (8/5/2026)
- [x] Restructured waves → parallel streams per Mason's feedback (8/5/2026)
- [x] Feedback round 2 folded in — bucket cut locked (OQ1), venues + CI decided, GD9 expanded, RT1 rescoped onto the theming machinery, domain front-runner → beyondthefreeze.com (8/5/2026)
- [x] Stream claims (OQ2) + the go-signal for first bucket docs (OQ5) *(8/8 meeting)*

### 0.2 GD1 — Taxonomy & editorial foundations *(the shared vocabulary every stream consumes)*
- [x] Bucket doc drafted — [[Bucket GD1 — Taxonomy & editorial foundations]] (8/12/2026; Mason review pending — the vocab lists + conventions are in the doc itself, lock by checking its work items)
- [x] Done *(12/22: its lists are in the code)*

### 0.3 Interface contracts locked
- [x] Venues satellite model confirmed (OQ3, 8/5/2026)
- [ ] Namespaces + shared-file etiquette acknowledged by all owners

### 0.4 PL1 — CI + branch protection *(the merge arbiter, pulled forward)*
- [x] Bucket doc drafted — [[Bucket PL1 — CI + branch protection]] (8/12/2026; includes the drop-in workflow YAML adapted from the server_components template)
- [ ] Done

### 0.5 Stream claims
- [x] Owners named for Streams A–D (OQ2)
- [ ] Content Pool claim board started

# The Work Streams (parallel, one owner each)

Checkboxes track bucket lifecycle only (**doc** = bucket doc written; *12/22: queuing a phase is your approval of it*; **done** = implemented/published, gates green). Buckets inside a stream run top-to-bottom — that's where the lower-layers-first rule lives; the streams themselves run concurrently.

## Stream A — Events engine *(owner: Levi)*

The heartbeat end-to-end: schema → endpoints → UI → intake → automation. Self-contained after Phase 0.

- [x] EV1 doc *(drafted 8/12 → [[Bucket EV1 — Events domain, server]])* · [x] EV1 done — events domain, server
- [x] EV2 doc *(drafted 8/12 → [[Bucket EV2 — Events public UI]])* · [x] EV2 done — events public UI + ICS/JSON-LD
- [ ] GD4a done — seed ~40 event sources (rides EV1's admin CRUD; *now covered by [[Bucket GD4 — Seed registries load]] §1–§4, drafted 11/1*)
- [x] EV3 doc *(drafted 11/1 → [[Bucket EV3 — Submission pipeline]])* · [x] EV3 done — submission pipeline
- [x] EV4 doc *(drafted 11/1 → [[Bucket EV4 — Scheduled jobs]])* · [x] EV4 done — scheduled jobs
- [x] CM3 doc *(drafted 11/3 → [[Bucket CM3 — Event photos & video]]; OQs answered 11/4; moved here from Stream D by its OQ9; owner Levi or Mason)* · [x] CM3 done — event photos & video *(server side built 11/4)*
- [x] EV7 doc *([[Bucket EV7 — 18+ events]])* · [ ] EV7 done — 18+ events
- [x] EV6 doc *(drafted 11/1 → [[Bucket EV6 — Structured feed import]])* · [ ] EV6 done — structured feed import *(before EV5)*
- [x] EV5 doc *(drafted 12/4 → [[Bucket EV5 — AI scanner & freshness verifier]]; needs EV6)* · [ ] EV5 done — scanner & verifier *(fine to start after M3; it's the post-launch labor relief)*

## Stream B — Guide & directory structure *(owner: Mason)*

The moat's skeleton: directory schema → guide UI → data load. The editorial content itself lives in the Pool.

- [x] GD2 doc *(drafted 8/12 → [[Bucket GD2 — Directory data layer, server]])* · [x] GD2 done — directory data layer (+ `venue_profiles` satellite)
- [x] GD3 doc *(drafted 8/12 → [[Bucket GD3 — Guide public UI]])* · [x] GD3 done — guide public UI (scenes, profiles, neighborhoods, 18+ gate, link-out cards)
- [ ] GD4b done — seed venues/orgs/health registries *(drafted 11/1 → [[Bucket GD4 — Seed registries load]] §5–§9)*
- [ ] GD8-flow done — the "pick your onramp" interactive bit (light code assist for the Pool's Freeze content) *(drafted 11/1 → [[Bucket GD8 — Freeze directory & pick your onramp]] §3: a client-only chooser at `/guide/onramp`)*

## Stream C — Launch & trust infra *(owner: John-Michael)*

Everything between "works locally" and "live, legal, findable."

- [x] RT1 doc *([[Bucket RT1 — Brand & design system]])* · [ ] RT1 done — brand & design system
- [x] RT2 doc *([[Bucket RT2 — Trust & legal pages]])* · [ ] RT2 done — trust/legal pages + counsel review
- [x] PL2 doc *([[Bucket PL2 — Deployment]])* · [ ] PL2 done — deployment (AWS/DNS/SES)
- [x] RT4 doc *([[Bucket RT4 — SEO & AI surface]])* · [ ] RT4 done — site-wide SEO/AI surface
- [x] RT3 doc *([[Bucket RT3 — Newsletter]])* · [ ] RT3 done — newsletter *(first issue within 2 weeks of M3)*
- [x] PL3 doc *([[Bucket PL3 — Ops hardening]])* · [ ] PL3 done — ops hardening
- [x] RT5 doc *([[Bucket RT5 — Launch & outreach]])* · [ ] RT5 ongoing — outreach rounds (post-M3)

## Stream D — Community features *(owner: Mason / John-Michael w/ delegation — starts once Stream B lands GD2/GD3; its owner opens in the Content Pool or pairs on Stream B)*

- [x] CM1 doc *(drafted 12/4 → [[Bucket CM1 — Feedback loops]])* · [x] CM1 done — feedback loops (flags / claims / tips)
- [x] CM2 doc *(drafted 12/4 → [[Bucket CM2 — Crowd recommendations]]; its gates now come before turning it on)* · [ ] CM2 done — crowd recommendations (votes + suggestions; free-text reviews stay a separate go/no-go)
- CM3 — event photos & video: **moved to Stream A** (11/4, [[Bucket CM3 — Event photos & video]] OQ9), since nearly all its files are Stream A's.
- [ ] CM4 go/no-go · [x] CM4 doc *(drafted 12/4 → [[Bucket CM4 — Crews & looking-for-group]]; the go/no-go is in its Your steps)* · [ ] CM4 done — Crews (+LFG), counsel + traction gates

## The Content Pool *(farmable to anyone, page-by-page- This will be a group effort)*

Each item is a standalone mini-doc with no code dependencies on the others; **drafting can start day one** from the research appendices — only *publishing* waits on GD3. Claim by adding a name.

*(All six drafted 11/1. Each doc lays its pages out as claimable checklist items, so claim per page there, not only here.)*

- [ ] GD5 — nightlife & scenes *(claimed: ________)* → [[Bucket GD5 — Nightlife & scenes content]]
- [ ] GD6 — health & services *(claimed: ________)* → [[Bucket GD6 — Health & everyday services content]]
- [ ] GD7 — new to Seattle *(claimed: ________)* → [[Bucket GD7 — New to Seattle]]
- [ ] GD8 — Freeze directory & onramp content *(claimed: ________)* → [[Bucket GD8 — Freeze directory & pick your onramp]]
- [ ] GD9 — "New to…" life-transition guides *(claimed: ________)* → [[Bucket GD9 — New to… life-transition guides]]
- [ ] GD10 — adult layer *(claimed: ________)* → [[Bucket GD10 — Adult layer]]

# Integration Milestones (sync points, not sequences)

- [ ] **M1 — Events loop live locally.** Stream A: EV1 + EV2 green, GD4a seeded; enter → approve → see it on the list and calendar.
- [ ] **M2 — Guide browsable locally.** Stream B: GD2 + GD3 green, GD4b seeded; ≥1 Pool section published with freshness stamps.
- [ ] **M3 — Public soft launch** *(a checklist pulling one deliverable from each stream, not a phase)*: domain purchased · RT1 · RT2 incl. counsel · PL2 deployed · EV2 with 2+ weeks of real events · GD3 live with GD5-minimum content · RT4 basics. Then: soft launch to friends; RT3 issue #1 within 2 weeks; RT5 outreach begins.
- [ ] **M4 — Maintenance engine on.** EV5 verifying on cadence; CM1 flags live; a week where the humans only review diffs.
- [ ] **M5 — Gated-growth reviews.** CM4 Crews go/no-go (counsel + traction) · CM2b free-text-reviews go/no-go · PL4 when community #2 is real.

# 8/8 Meeting next steps
- We have assigned work items. 
- Mason will use Claude to create implementation documents for Phase 0 and streams A/B by EOD Monday 8/10
- Goals for 8/18
	- Levi completes EV1/EV2
	- Mason completes GD1-3
	- John-Michael completes PL1 (start thinking about design document for infra + CI stuff)
# How a Bucket Becomes a Doc

Naming: `Claude\Bucket <ID> — <Name>.md`. *(12/22: work items are now pipeline phases: `### Phase N — Title`, a **Touches** line, numbered subsections, a walkthrough, Decisions and a **Done when** block. PL5 is a short example. The rest of this paragraph is the August version.)* Standard structure (so you can review them uniformly): **Context** (links here + to the brainstorm sections it implements) → **Scope: in / out** (explicit non-goals) → **Layered work items** (db_schema → table_helpers → business logic → endpoints → client → content, checkboxes, tests named per item) → **Gates** (docker suite + count floor, `ng build` both configs, vitest, manual browser loop where relevant) → **Open Questions** (numbered, in-doc). Build conventions inherit from SUTP (layering, tests, docker gates, anchors). Bucket docs are written to be **farmed out**: each is executable standalone by one owner (plus their own Claude session) without reading the other bucket docs — anything cross-cutting an owner needs is in this outline's Interface Contracts. With multiple owners, SUTP's single-person division of labor generalizes: each owner runs their stream's local gates, git flows through PRs under PL1's branch protection, and destructive DB ops (`--recreate_database`) stay human-run.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

1. **The bucket cut, round 2.** Now optimized for self-containment (EV2 absorbed ICS/JSON-LD; PL split into CI/deploy/ops/multi; venues handled via satellite table; content split into a farmable pool). Anything to merge, split, add, or kill? (Candidates either way: EV3 could fold into EV2; GD5/GD6 could merge; GD4 could stay checklist-only forever.)
	- Mason- This looks pretty good to me so far.
	- Claude- Locked — the cut stands as-is (8/5); merges/splits can still happen at bucket-doc draft time without disturbing the registry.
2. **Stream claims.** Who owns Stream A (events), B (guide structure), C (launch infra), D (community)? Is there a confirmed 4th person, or do three people cover A/B/C with D + the Pool distributed? Note Stream D starts blocked on B, so its owner should plan to open in the Content Pool or pair on B. Fill the owner blanks in the stream sections.
3. **The venues contract.** Stream A owns `venues` as-designed; Stream B adds a satellite `venue_profiles` table FK'd to it (no shared file edits). *Rec: yes — it's the cleanest parallel-safe cut; the alternative (one merged directory_entries table) couples the two schemas and both owners.*
	- Mason- I'll go with your recommendation.
	- Claude- Decided — satellite `venue_profiles` it is; checked off in Phase 0.3 and pinned in the Interface Contracts.
4. **CI first.** Pull GitHub Actions + branch protection into Phase 0 (PL1) before the streams fan out — with 3–4 committers this is the merge arbiter, and it's ~a day from the `server_components` CI template. *Rec: yes, non-negotiable-grade.*
	- Mason- I'll go with your recommendation.
	- Claude- Decided — PL1 (Actions + branch protection) stays in Phase 0, the first code work after GD1.
5. **First bucket docs to spin out.** *Rec: GD1 (joint, Phase 0) + PL1 (Phase 0) + each claimed stream's opener (EV1 for A, GD2 for B, RT1 for C).* Say the word and I'll draft GD1 + PL1 + EV1 immediately; the rest as streams get claimed.
6. **GD9 coming-out scope.** Proposed: later-in-life lane, workplace, family/faith navigation, org rails (PFLAG, affirming congregations, the Center), youth = pointer to Lambert House only; all gay-men-voiced per Q2; link-out-heavy rather than us writing therapy-adjacent advice. *Confirm or reshape.*
	- Mason - I think that there are many aspects to this:
		- Newly out young (kid, teen, early 20s)
		- Newly out older (differences to expect versus a straight life)
		- New to a larger gay community
		- Newly single after a very long term relationship
		- New to non-monogamy
		- New to being a sober gay
		- Newly non-religious
		- New to sexual exploration
		- New to kink
		- New to gay parenting
	- Claude- This reframe is bigger than the question — it turns "coming-out resources" into a **"New to…" life-transitions family**, the same move that makes "New to Seattle" work: meet people at their fresh start. GD9 is rewritten around your ten lanes (renamed **"New to…" life-transition guides**, size S→M, still Pool-farmable lane-by-lane). Three placement calls baked in — flag if you disagree: **newly-out-young = curated pointers only** (Lambert House / Trevor Project / PFLAG — an adult site with an 18+ section shouldn't own content for minors; routing them to youth specialists is safer and serves them better); **new-to-kink and new-to-sexual-exploration live in/link from the 18+ section** per Q3(b); the other seven lanes are mainstream guide content (non-monogamy handled matter-of-factly — no moralizing in either direction, per the voice rule). Parenting / post-religious / newly-single need a research pass at bucket-draft time; the appendices already cover the sober/kink/community lanes.
7. **CM2 crowd recommendations (your idea).** Proposed shape: suggest-a-business + one-click "recommend" with public counts, optional short moderated tips; **no free-text reviews at first** (defamation/moderation surface + §230 uncertainty — separate go/no-go with counsel at M5); health-category recommendations displayed as unattributed aggregates only (MHMDA). Slot: early Stream D. *Confirm shape — or promote it if you consider it core to the guide's credibility at launch.*
	- Mason- I definitely want to have a referral area but we need to be very careful to how we do this.
	- Claude- Confirmed with your caution built in — CM2's description now carries the care requirements as bucket-doc gates: a design review with you before anything gets built, a counsel touch on the referral framing, and anti-gaming basics (one recommendation per account per listing, an account-age threshold, claimed businesses can't recommend themselves). Votes-not-reviews stays the launch shape; free-text reviews remain a separate counsel-gated go/no-go.
8. **RT1 branding path.** Logo/theme via: (a) a designer friend, (b) commissioned, (c) Claude-drafted (SVG wordmark + Material theme + favicon) and iterated, upgraded later if it ever matters. *Rec: (c) to unblock launch; it's replaceable.*
	- Mason- We should try to centralize design from the start but plan on my designer friend getting involved. With that in mind please craft a Claude based, consistent design keeping these in mind:
		- C:\Users\mason\Documents\Obsidian\Knotty Yoga\Claude\Component Inventory for Designer.md
		- C:\Users\mason\Documents\Obsidian\Knotty Yoga\Claude\Tenant Theming and Branding.md
		- C:\Users\mason\Documents\Obsidian\Knotty Yoga\Claude\Website Makeover.md
	- Claude- Decided — and reading those three docs, this is much better than "draw a logo." KY's makeover runs on a **two-layer token system** (Ryan's Figma Variables ↔ CSS custom properties), and [[Tenant Theming and Branding]] (execution-ready as of 8/4) makes branding **per-tenant data on honuware**: token values (`--theme-*`, `--font-*` with fonts-as-data, radii), content slots in `config_secrets`, imagery — all served through the extended `/api/site_info`, framework-first (its D11), with the `@honuware/ui` frontend lift explicitly scheduled **on CommunityFinder's clock** (its Phase 8). RT1 is rescoped accordingly (see the bucket): I author the Beyond the Freeze **token value set + wordmark + favicon + content-slot values** in exactly Ryan's variable shape — we're literally the theming doc's "prove it with a second studio" made real — so Ryan's later involvement is a value-swap, not a redesign. Fallback if CF launches before the theming phases land: app-side static branding exactly as KY runs today, tokens adopted when the machinery ships.
9. **Content authorship model.** *Rec:* Claude drafts all Pool editorial from the research appendices; humans claim sections for the feet-on-the-ground verification pass (venue vibes, gym anecdotes) before publish; every page carries its verified-date stamp.
	- Mason- This sounds great to me.
	- Claude- Decided — Claude drafts from the research, humans verify the feet-on-the-ground facts before publish, every page stamps its verified date.
10. **Status checks that gate M3:** (a) is `antifreezeseattle.com` (± `warmupseattle.com`, `theantifreeze.com`) purchased yet? (b) has the friend review of the brainstorm happened / is it scheduled? (c) the brainstorm's still-open items (Circles sub-questions, Q9 "agreed," Q10 metric picks, hrs/week) — answer there when ready; hrs/week-per-person now matters mostly for how many streams run truly concurrently.
	- Mason- We are leaning towards beyondthefreeze.com. What do you think?
	- Claude- **Endorsed — go with `beyondthefreeze.com`** (unregistered as of the 8/1 sweep; the land-rush warning stands, so buy it this week). Three things tipped me off my earlier antifreezeseattle lean: (1) **it restores your original two-axis dream on a single apex** — `gay.seattle.beyondthefreeze.com`, then `gay.portland.…`, `trans.seattle.…` with partners — no per-city domain purchases, ever; (2) **your team is already planning around it** — the KY [[Tenant Theming and Branding]] doc records CommunityFinder as `gay.seattle.beyondthefreeze.com` (8/4) and resolved its tenant-granularity question around exactly this shape (tenant per subdomain, own database each, zero new honuware work) — this outline was the document out of step; (3) as a brand, "Beyond the Freeze" trades Antifreeze's punchy-noun energy for a warmer, mission-forward read that names the arc — past the Freeze, into community — which fits a site whose wedge is belonging ("antifreeze" survives as tagline vocabulary). Optional $12 defensive: also register `antifreezeseattle.com`, since it's been discussed in writing. Brand references in both docs now read Beyond the Freeze, marked final-when-purchased — say when it's bought and I'll close Q1/OQ10 everywhere.

# Change Log

- **12/22/2026 (v0.7)** — **Everything left is now a pipeline phase,** 73 of them, in the order above.
	- New docs: [[Bucket EV7 — 18+ events]], [[Bucket RT1 — Brand & design system]], [[Bucket RT2 — Trust & legal pages]], [[Bucket RT3 — Newsletter]], [[Bucket RT4 — SEO & AI surface]], [[Bucket RT5 — Launch & outreach]], [[Bucket PL2 — Deployment]], [[Bucket PL3 — Ops hardening]], [[Bucket PL4 — Multi-community]] and [[Bucket PL5 — Pipeline readiness]].
	- Recut into phases: EV5, EV6, CM2, CM4, GD4 to GD10, PL1 and AD1.
	- Unanswered questions took their recommendation or became a setting, and each doc says which. CM4 OQ15 is the only one still open.
	- Built buckets are ticked, and the setup doc's Phases 10 to 15 point at the buckets that replaced them.

- **12/4/2026 (v0.6.3)** — **CM4 is now "Crews"** (its OQ1). The doc is renamed to [[Bucket CM4 — Crews & looking-for-group]], and the CM4 entries here follow. Mason answered its twelve open questions: eleven decided, OQ5 (the traction thresholds) explained and still open, and two new ones (OQ13 reactions, OQ14 what emails say).
	- **H17 is withdrawn:** CM4 OQ10 keeps community bans in the app, so no honuware change is proposed for CM4.
	- **CM4 adds a member digest:** one daily or weekly email per person, sent from our own server, that later scheduled member emails can join.
	- CM2's OQ12 is decided too (v0.3), so CM1 and CM2 have no open questions.
- **12/4/2026 (v0.6.2)** — Every CM1 open question is decided (v0.3). Mason answered [[Bucket CM2 — Crowd recommendations]]'s eleven, and its v0.2 has one new question, OQ12 (which groups take recommendations).
	- CM2 drops health recommendations entirely, so RT2's entry now carries CM2 §0.2's referral-framing questions instead of a health one.
	- **A Stream B ping from CM2 OQ3:** a `service_trades` vocabulary and a `service_listing_trades` join table, with `/api/guide/trades`. `service_kind` is unchanged. GD4's services load can file listings under trades.
- **12/4/2026 (v0.6.1)** — Mason answered [[Bucket CM1 — Feedback loops]]'s open questions: nine decided, OQ1 and OQ3 still open with replies, and a new OQ12. The RT2 entry now lists CM1 OQ11's and CM2 OQ2's health-listing questions for its counsel review, since RT2 has no doc yet.
- **12/4/2026 (v0.6)** — **Four bucket docs drafted** (all awaiting review), so every bucket in Tracks EV and CM now has one:
	- [[Bucket EV5 — AI scanner & freshness verifier]]: 10 open questions. **It can't start until EV6 is built**, since it reuses EV6's `scan_runs`, fetcher and RSS reader. It departs from earlier docs in five places, listed in its "Where this departs from earlier docs" section. The two biggest:
		- a narrower `run_event_scan` permission for the scanner, instead of `manage_events`, which can approve events;
		- AI-found changes to approved events wait for review, where EV1 publishes minor changes straight away.
		- Its estimated cost is about $16 a month, capped at $50.
	- [[Bucket CM1 — Feedback loops]]: 11 open questions. Report flags, claims and reader tips feed one admin queue at `/admin/feedback`. OQ2 asks whether CM3's photo-removal request becomes one kind of report. GD1 §8.5's promised report link on every page was never built, so CM1 builds it.
	- [[Bucket CM2 — Crowd recommendations]]: 11 open questions. §0 holds the gates from OQ7 (Mason's design review, counsel, anti-gaming) before any code. It shares its table and permission names with CM1. OQ3 would change Stream B's service trade list, since every non-health trade is `everyday-service` today.
	- [[Bucket CM4 — Crews & looking-for-group]] *(drafted as "Circles"; renamed 12/4)*: 12 open questions, four of them the brainstorm's open Circles sub-questions. §1 is the go/no-go (traction, counsel, moderation staffing, design review), and every build section waits on it.

	**Two optional honuware changes are proposed:**
	- **H16** (EV5 §1, its OQ7): honuware can create any service account, not only the scheduler's;
	- **H17** (CM4 OQ10): account suspension.

	The bucket docs follow the code's `last_verified_at_us`, where GD1 says `last_verified_at`.
- **11/4/2026 (v0.5.2)** — **CM3 moves to Stream A** (its OQ9, agreed), with Levi or Mason as owner. The Stream D row now points there.
	- Mason answered its open questions. Submitters may add a video link and one flyer, so **H15** is in scope.
	- Its server side is built (honuware H15 in the local tree, then CF's schema, helpers, endpoints and test_helper commands). The client is next.
- **11/3/2026 (v0.5.1)** — **[[Bucket CM3 — Event photos & video]] drafted** (awaiting review), from Mason's ask for a main photo, a gallery and an embedded video on events.
	- It grows from S to M.
	- Its OQ9 proposes moving it to Stream A, since nearly all its files are Stream A's.
	- It proposes one honuware change, **H15** (per-row photo visibility), needed only if submitters may upload a photo.
	- It hands PL2 a content-security-policy requirement: the page must allow the YouTube and Vimeo players.
- **11/1/2026 (v0.5)** — **Ten bucket docs drafted** (all awaiting review):
	- **Events:** [[Bucket EV3 — Submission pipeline]], [[Bucket EV4 — Scheduled jobs]] and the new [[Bucket EV6 — Structured feed import]];
	- **Guide:** [[Bucket GD4 — Seed registries load]], [[Bucket GD5 — Nightlife & scenes content]], [[Bucket GD6 — Health & everyday services content]], [[Bucket GD7 — New to Seattle]], [[Bucket GD8 — Freeze directory & pick your onramp]], [[Bucket GD9 — New to… life-transition guides]] and [[Bucket GD10 — Adult layer]].

	**EV6 is new**, from Mason's question whether the bars publish RSS or other feeds. Three research passes on 11/1 checked about 80 sources. RSS rarely carries event dates, but about fifteen sources publish real event data (Squarespace collections, calendar feeds, event markup), so a deterministic importer runs before EV5's AI scanner. **One gap surfaced: events have no 18+ flag** (the guide's tables do), so adult events can't be gated on the calendar. EV6 OQ9 proposes a small Stream A follow-up. It's added to Track EV, Stream A and the dependency spine (EV4 → EV6 → EV5), and EV5's blurb now says it scans only what EV6 can't read.

	**Two honuware changes are proposed, both small and additive, so knottyyoga needn't move:**
	- **H13** (EV4 §1): the scheduler service account's permissions become a parameter;
	- **H14** (EV6 §1): safe-fetch options on `HttpRequest`.

	Bundling them saves a bump cycle. Stream rows and Pool rows are annotated with their docs, and GD9's row is renamed to match its 8/5 reframe.
- **10/29/2026 (v0.4.3)** — GD2 OQ9 (f) logged a **do-first item in GD4's blurb:** before registry entry begins, switch the admin editor's fixed-value fields (EV1's and GD2's) to dropdowns.
- **10/29/2026 (v0.4.2)** — EV2 OQ10 logged a **pre-launch bundle-size pass** in RT4's blurb: the 870 kB production initial bundle (500 kB budget) and the offline demo data every build carries. The future RT4 bucket doc inherits it.

- **8/14/2026 (v0.4.1)** — Two cross-stream contracts recorded out of EV2's answered OQ round (both order-independent per Mason): the **home-page events strip** ships with EV2 whichever of EV2/RT1 lands first (RT1 blurb annotated — direct mount vs slot mount), and **event pages land full SEO/OG metadata** with EV2 whichever of EV2/RT4 lands first (RT4 blurb annotated — shared `page-meta` helper adopted site-wide, prerender caveat noted). The future RT1/RT4 bucket docs inherit both. EV1's and EV2's open questions are now all closed (EV1 v0.3, EV2 v0.3).
- **8/12/2026 (v0.4)** — **Six bucket docs drafted** (the 8/8-meeting deliverable; all awaiting Mason's review): [[Bucket GD1 — Taxonomy & editorial foundations]] · [[Bucket PL1 — CI + branch protection]] · [[Bucket EV1 — Events domain, server]] · [[Bucket EV2 — Events public UI]] · [[Bucket GD2 — Directory data layer, server]] · [[Bucket GD3 — Guide public UI]]. Phase 0.2/0.4 "drafted" boxes checked; stream rows annotated. **Draft-time resolutions to review** (made under OQ1's merges-at-draft-time license, flagged in each doc's Open Questions): (1) *Contract 1 mechanics* — GD1 stays no-code and pins the vocabulary **values**; the shared `categories`/`scene_tags`/`neighborhoods` tables (neighborhoods is a draft-time addition) are created + seeded by **EV1 Slice 1** from GD1's lists, and GD2 FKs into them — so Stream B's first schema PR waits on that one small Stream A merge; (2) *time convention* — the D4 sketch's `timestamptz` is superseded by the house `_us` BIGINT microseconds convention throughout; (3) *venue guide identity* — guide URLs ride a new `venue_profiles.slug` (the `venues` table stays slug-free per Contract 2); (4) *events review* — approve/reject adopts knottyyoga's reviewer quartet (`status`/`reviewed_by`/`reviewed_us`/`review_notes`), and rejected events stay rejected on re-ingest; (5) *EV2 carries a thin server slice* (the ICS endpoints) so Stream A's distribution surface stays self-contained. — Mason's OQ round folded in: OQ1 cut locked · OQ3 venues satellite ✓ (Phase 0.3 checked) · OQ4 CI-first ✓ · OQ6 **GD9 reframed into the "New to…" life-transition guides family** (ten lanes; young lane = pointers-only, kink/exploration lanes = 18+ placement; S→M) · OQ7 CM2 confirmed-with-care (design-review gate, counsel touch, anti-gaming basics added) · OQ8 **RT1 rescoped onto the honuware tenant-theming machinery** (token values + content slots in Ryan's Figma-variable shape; CF = the theming doc's real "second studio"; `@honuware/ui` lift rides CF's clock per its Phase 8; static-branding fallback documented) · OQ9 authorship model ✓ · OQ10 **domain front-runner flipped to `beyondthefreeze.com` (endorsed)** — single apex restores the `{audience}.{city}` two-axis scheme and matches the KY theming doc's as-planned architecture; final when purchased. Still open: OQ2 stream claims, OQ5 go-signal.
- **8/5/2026 (v0.2)** — **Waves dropped for parallel ownership**, per Mason (3–4 people working concurrently): buckets re-cut for self-containment (EV2 absorbs event ICS/JSON-LD; RT4 shrinks to site-wide; PL split into PL1 CI [pulled into Phase 0 as the merge arbiter] / PL2 deploy / PL3 ops / PL4 multi-community; GD2 takes the `venue_profiles` satellite so Streams A/B never touch each other's files); new **Interface Contracts** section (shared vocabulary, venues contract, freshness convention, shared-file etiquette, namespaces, CI-as-arbiter); roadmap restructured into **Phase 0 shared foundations → four owned Streams (A events / B guide structure / C launch infra / D community) + a farmable Content Pool → Integration Milestones M1–M5** with owner/claim blanks; bucket-doc template gains the farm-out rule (standalone-executable, contracts referenced); Open Questions rebuilt (10) around stream claims, the venues contract, and CI-first.
- **8/5/2026 (v0.1)** — Initial distillation of [[Brainstorming on the website]] (v0.4) + [[Setting up the project]] (Phases 10–15 + suggested additions) into 26 buckets across 5 tracks (EV events / GD guide / RT reach-trust / CM community / PL platform) with sizes, dependencies, and a 5-wave priority plan; bucket-doc template + supersession rule defined; two new product ideas folded in as buckets (GD9 coming-out resources from the Overview; CM2 crowd recommendations from Mason's 8/5 comment in the brainstorm, with the votes-not-reviews risk shaping); 8 open questions posed for iteration round 1.