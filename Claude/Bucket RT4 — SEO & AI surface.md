---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.1
tags:
---

# Bucket RT4 — SEO & AI surface

**Track:** RT — Reach & trust · **Size:** M · **Stream:** C · **Needs:** [[Bucket PL5 — Pipeline readiness]] Phases 1 and 2. **Feeds:** launch (outline M3), RT3 (its archive joins the sitemap), PL2 (which turns the page route on in production).

# Context

Search engines, link previews and AI assistants read a page before any script runs. Today they'd read an empty page titled "CommunityFinder". `/robots.txt` allows everything and `/sitemap.xml` is an empty list.

honuware already has most of the server's half: it can fill in each page's title, description and preview tags, and serve both files. CommunityFinder registers none of it. This bucket connects it, adds the few things honuware lacks, makes the first download smaller, and gives every shared link a picture.

# Status

- **Built already, at the honuware pin `6a252e5`:** `GET /api/page_head`, the page route that serves `index.html` with its head filled in, `/robots.txt`, `/sitemap.xml`, and the places an app registers its answers.
- **Built already here:** events and series set their own title, preview tags and event data in the browser. Guide pages set only a title.
- **Missing in honuware:** a canonical link, `noindex`, structured data, site-verification tags, a "not found" answer, and rules for one crawler at a time.
- **Already done, though the outline lists it:** the offline demo data left the production build in CM3 on 11/18.
- **Left:** four phases. **Build Phase 4 first:** it's the honuware half of Phase 1, and it's numbered last so other docs' references stay right.
- **Waits on Mason:** the search consoles, after launch. See [[#Your steps]].

# Scope

**In:** page heads for every public page; sitemap and robots rules; structured data; verification codes; which AI crawlers may read the site; the size of the first download; share images.

**Out:**
- Writing content for search. The guide buckets do that.
- Rendering whole pages on the server. The outline left that call here, and the answer is no: honuware's page route fills in the head, which is what previews and most crawlers need. Page text still comes from the app.
- Setting `HONUWARE_SHELL_URL` in production, and CloudFront ([[Bucket PL2 — Deployment]]).
- Visitor counts (PL3).

# Design pin-downs

1. **The server decides what a page's head says.** The browser asks the same server code as you move around (`GET /api/page_head`, Knotty Yoga's pattern). So a shared link, the tab and a crawler always agree.
2. **18+ pages say nothing about themselves.** This covers section `adult` pages, any guide page, venue, organization or place marked `adult`, and 18+ events and series once EV7 Phase 1 adds that flag. Their head is the site's name with a plain title ("18+ page", "18+ event", "18+ series"), `noindex`, and no description, picture or structured data. They're never in the sitemap. GD10's setting **Link the 18+ section** changes none of this, and nothing here waits for GD10 or EV7.
3. **A `noindex` page isn't blocked in robots.txt.** A crawler that can't open a page never sees its `noindex`. So 18+ pages carry `noindex`, and robots.txt blocks only private areas and the crawlers that were turned off.
4. **Search and answers: yes. Training: no, until Mason says so.** Assistants that look things up and link back are allowed. Crawlers that collect text to train models are blocked. Both are settings, because a site can start allowing training later but can't take back what was collected. Robots rules are requests, and the settings page says so.
5. **The title is "Page | Site name"** everywhere, honuware's form. The browser code's "Page · Site name" goes.

# Implementation plan

### Phase 1 — Page heads, sitemap, robots and structured data

**Touches:** repos: communityfinder · hot files: CMakeLists.txt (pin), build_and_test.sh, main.cpp, web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), app.config.ts · migration: none · depends on: RT4 4, PL5 1, PL5 2

Every public page tells search engines, link previews and assistants what it is. `/sitemap.xml` lists the pages, and `/robots.txt` keeps crawlers out of private areas. An administrator sets the Google and Bing verification codes and chooses which AI crawlers may read the site, on a **Search and AI** card in Site settings.

#### 1.1 The pin
- [ ] Pin the honuware commit that has Phase 4 (no older than what PL5 Phase 2 pinned), and fix what the move breaks. Raise the test floor in `build_and_test.sh` to the new count less 10.

#### 1.2 Each page's head
- [ ] `business_logic/page_content/app_page_tags.{h,cpp}`, registered from `RegisterAppServices` with `RegisterPageTagsLookup`, following Knotty Yoga's `app_page_tags.cpp`. It covers:

| Address | Title | Description | Structured data |
|---|---|---|---|
| `/` | the site's title | the hero subline | `WebSite` and `Organization` |
| `/events`, `/events/calendar`, `/events/series` | Events · Calendar · Recurring events | a fixed sentence each | none |
| `/events/<id>` | the event's name | day, time and venue, then the start of its description | `Event` |
| `/events/series/<slug>` | the series' name | its schedule, then the start of its description | none |
| `/guide`, its directories, services, neighborhoods, graveyard | the page's own heading | a fixed sentence each | none |
| `/guide/venues/<slug>`, `/guide/orgs/<slug>`, `/guide/places/<slug>` | its name | the start of its description | `LocalBusiness`, `Organization`, `Place` |
| `/guide/scenes/<slug>`, `/guide/neighborhoods/<slug>`, `/guide/sections/<section>` | its name | the start of its intro | none |
| `/guide/pages/<slug>` | its title | its first paragraph | `Article` |
| `/tips`, `/events/submit` | Tell us what we're missing · Submit an event | a fixed sentence each | none |
| `/about` and `/about/<slug>` | the page's title | its first paragraph | none |

- [ ] The last row applies only if RT2 Phase 1 has merged. If it hasn't, leave it out and say so in the hand-over.
- [ ] Descriptions are plain text of at most 160 characters, cut at a word, with Markdown taken out.
- [ ] Pin-down 2 holds for every 18+ row. The test for events and series reads the `adult` column only if it exists. If EV7 Phase 1 has merged, use its visibility rule (`Events::EventMayAppear` and `Events::SeriesMayAppear`), so an event at 18+ through its series counts too.
- [ ] A draft, an event that isn't approved, a hidden page and an id or slug that doesn't exist get the "not found" answer from Phase 4: status 404, `noindex`, the site's title. A curator's preview address is treated the same way.
- [ ] Signed-in and account pages (`/login`, `/register`, `/verify`, `/account`, `/admin`, `/agree`) are `noindex`.
- [ ] Past events keep their page and lose nothing. A closed venue keeps its page, and its description says it's closed.

#### 1.3 Structured data
- [ ] It's built in C++ from the same rows the public endpoints return. `Event` has what `event-json-ld.ts` gives today: name, start and end with the Pacific offset, place, description, address of the page, picture and status. The existing spec's cases move over, including a cancelled event if the code has one.
- [ ] `Article` has headline, dates and publisher. It has a reviewed date only from `last_verified_at_us`.
- [ ] No rating, price or opening hours that the row doesn't hold.
- [ ] Test `AppStructuredDataTest`: each type parses as JSON, has its required fields, and leaves out what's missing instead of sending blanks. A name holding `</script>` can't end the block.

#### 1.4 Sitemap and robots
- [ ] `business_logic/page_content/app_site_index.{h,cpp}`, registered with `RegisterSiteIndex`. It lists the fixed public pages, approved events that haven't ended, active series, published guide pages, the directory entries, and RT2's published pages if that table exists. Never anything 18+, a draft, or a closed place's page.
- [ ] `lastmod` comes from each row's `updated_us`. At most 50,000 addresses. When there would be more, the soonest events and all guide pages stay.
- [ ] It's one list that a later bucket adds to. `CLAUDE.md` gets a line saying a new public page adds its head and its sitemap entry. RT3 Phase 5's newsletter archive does this.
- [ ] Private paths: `/admin`, `/account`, `/login`, `/register`, `/verify`, `/agree`. Never `/api/`, because crawlers and previews fetch from it.
- [ ] The settings in 1.5 become crawler rules.
- [ ] Tests `AppSiteIndexTest` and `AppPageTagsTest`: every row of 1.2's table; each kind of 18+ content absent from the sitemap and blank in its head; drafts, rejected events and unknown slugs; a section `adult` page whose own flag was somehow false.

#### 1.5 Settings
- [ ] `Seo::LoadSearchSettings`, where a missing or bad value gives the default:
  - `search_google_verification` and `search_bing_verification`: blank by default, letters, digits, `-`, `_` and `=` only, up to 100 characters. A pasted whole tag is accepted and its code taken out. They're served as `google-site-verification` and `msvalidate.01`.
  - `search_indexing_allowed` (default `true`): off puts `noindex` on every page. The sitemap is then empty.
  - `ai_search_allowed` (default `true`) and `ai_search_crawlers`, one name per line, default `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Perplexity-User`, `Claude-SearchBot`, `Claude-User`.
  - `ai_training_allowed` (default `false`) and `ai_training_crawlers`, default `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `Bytespider`, `meta-externalagent`.
- [ ] A crawler that's off gets its own group with `Disallow: /`. One that's allowed gets no group, so it follows the rules for everyone. A name is 1–64 letters, digits, `-`, `_` or `.`, at most 50 to a list. A bad line is refused by name.
- [ ] `GET` and `PUT /api/admin/search_settings`, administrators only, with permission matrix rows. A member gets 403, a signed-out visitor 401.
- [ ] A **Search and AI** card on `/admin/settings`, with **Let search engines list this site**, **Let AI assistants look things up here**, **Let AI companies train on this site**, the two lists, the two codes, and links to `/robots.txt` and `/sitemap.xml`. Its hint: "These are requests. Well-behaved crawlers follow them." It has loading, error, saved and refused states.

#### 1.6 Serving the pages
- [ ] `ui/src/index.html` holds one site-head block, with the defaults inside it. A test in `npm run test:tools` checks there's exactly one, in the source and in the built file.
- [ ] `main.cpp` sets the page shell from `HONUWARE_SHELL_URL`, as Knotty Yoga's does (its `main.cpp`, lines 202–207), unless PL2 Phase 2 already has. Unset, the page route answers 404 and nothing else changes.
- [ ] A `PageHeadService` from Knotty Yoga's asks `/api/page_head` on each navigation and sets the title, description, preview tags, canonical link, robots tag and structured data. `PageMeta` and `event-json-ld.ts` go, with their callers. If the call fails, the title is the site's name and the old page's tags are gone.
- [ ] After the first load the browser reuses the server's tags instead of adding second copies: one canonical link and one structured-data block at any time.
- [ ] The offline demo answers `page_head` from its mock.

#### 1.7 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`. Start signed out. "The page's source" means the browser's inspector, not a new download.

**Part A: titles and tags**
- A1. Open `/events`, then the first event.
  - Expect: The tab says the event's name, a bar, then the site's name.
  - Expect: The head has one `application/ld+json` block with the event's name in it.
- A2. Go back and open `/guide/venues`, then the first venue.
  - Expect: The tab names the venue, and the head's structured data is the venue's, not the event's.
**Part B: the two files**
- B1. Open `/sitemap.xml`.
  - Expect: It lists `/events`, the sample events and the venues.
- B2. Open `/robots.txt`.
  - Expect: It has `Disallow: /admin` and a `Sitemap:` line.
  - Expect: `GPTBot` is disallowed, and `OAI-SearchBot` isn't mentioned.
**Part C: 18+ says nothing**
- C1. In Mason's window, signed in as the first seeded administrator, open a sample venue in the editor, mark it 18+ and save. In a signed-out window, open `/api/page_head?path=` followed by the venue's address.
  - Expect: The title is "18+ page" with the site's name, and there's no description or picture.
- C2. Open `/sitemap.xml` again (after an hour's cache, or in a fresh window).
  - Expect: That venue isn't in it.
**Part D: the settings**
- D1. In Mason's window, open `/admin/settings` and find **Search and AI**. Turn **Let AI assistants look things up here** off and save. In a fresh window, open `/robots.txt`.
  - Expect: `OAI-SearchBot` and `PerplexityBot` are disallowed.
- D2. Type `not a name!` on its own line in a crawler list and save.
  - Expect: A message names that line, and nothing is saved.
**Part E: phone width (390×844)**
- E1. In Mason's window, look at the **Search and AI** card.
  - Expect: The lists and switches fit with no sideways scrolling.

#### 1.8 Decisions
- Assistants that look things up are allowed (setting: Let AI assistants look things up here, default on).
- Crawlers that collect training text are blocked (setting: Let AI companies train on this site, default off).
- Search engines may list the site (setting: Let search engines list this site, default on).
- 18+ pages are never listed or previewed, whatever GD10's switch says (setting: none, a safety rule from GD3 OQ4 and EV7).
- No server rendering of page text (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*AppPageTags*:*AppSiteIndex*:*AppStructuredData*:*SearchSettings*` passes. The tests cover every row of 1.2's table, 18+ content, drafts and unknown addresses, and the settings' limits.
- C3 *(judge, hard)* No name, description, picture or address of anything 18+, unapproved or in draft can appear in a page head, the sitemap or structured data.
- C4 *(judge, hard)* Text from a listing can't become markup or script in the served head.
- C5 *(judge)* No crawler that's allowed is blocked by another group, and no 18+ address is named in robots.txt.
- C6 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*` passes
- C7 *(command)* The latest walkthrough run's Expects all held.
- C8 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — A smaller first download

**Touches:** repos: communityfinder · hot files: app.routes.ts, app.config.ts · migration: none · depends on: PL5 1, PL5 2

The site opens faster, most of all on a phone. The first download was 922,947 bytes before compression in the production build of 12/7, against a 500 kB warning that has been ignored since October. This phase gets it to 800 kB or less and makes going over that a failed build. Nothing a person can do changes.

#### 2.1 Measure
- [ ] `ui/tools/bundle/report.mjs` reads the build's stats file and prints the initial total, each initial file, and the ten largest packages inside them. The hand-over has its output before and after.

#### 2.2 Cut
- [ ] Every page except the home page loads only when opened: login, register, verify, my account, change password and my submissions too. The header, the footer and signing in keep working on every page.
- [ ] The first download has no `@honuware/ui/photos`, `crud`, `square` or `theming-editor`, no date picker, no Markdown renderer and no Material form field.
- [ ] If a header menu or a boot service pulls one of those in, load that part when it's first used.
- [ ] Drop `provideAnimations` for the asynchronous version, or for none if no page needs it. `zone.js` stays, because `@honuware/ui` needs it.
- [ ] Pages people often open next (events, and an event's page) are fetched ahead once the first page is idle. Nothing is fetched ahead when the browser asks to save data.
- [ ] If the total is still over 800 kB, the report names what's left and why it can't move. The phase isn't done until the total is under.

#### 2.3 Keep it
- [ ] `angular.json`'s production budget for the initial download: error at 800 kB, warning at 25 kB above what this phase reached (or 800 kB if that's lower). A production build has no budget warning.
- [ ] `ui/tools/bundle/check-production.mjs` fails if a production build holds demo code. It looks for the demo sign-in's and the mocks' own strings, and `npm run test:tools` runs its tests against a small good and a small bad folder.
- [ ] `ui/tools/bundle/check-production.mjs` also fails if one of 2.2's banned packages is in an initial file.

#### 2.4 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`. Start signed out.

**Part A: every moved page opens**
- A1. Open `/`, then click **Login**.
  - Expect: The login page opens with its email and password boxes.
- A2. Go back and open **Register**.
  - Expect: The register form shows.
- A3. Sign in as the first seeded administrator, and open **My account** from the name menu.
  - Expect: The photo, name and email show.
- A4. Reload the page at `/account/submissions`.
  - Expect: My submissions opens, still signed in.
**Part B: signing out and links back**
- B1. Log out, then open `/account/password`.
  - Expect: The login page opens, and signing in lands on the change password page.
**Part C: phone width (390×844)**
- C1. Open `/` and use the menu.
  - Expect: The menu opens, and every link in it works.

#### 2.5 Decisions
- The limit is 800 kB, not 500: Angular and Material alone are most of 500 (setting: none, an engineering choice).
- The home page stays in the first download, since most visits start there (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `npx ng build` in `ui` succeeds with no budget warning, and with the error limit at 800 kB or lower.
- C3 *(command)* `node ui/tools/bundle/check-production.mjs` exits 0 on that build.
- C4 *(judge, hard)* Every route that existed on the base commit still opens directly, after a reload, and through its guard.
- C5 *(judge)* No file was moved to a later download only to be fetched at once on every page.
- C6 *(command)* The latest walkthrough run's Expects all held.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 3 — Share images

**Touches:** repos: communityfinder · hot files: app_secret_values.cpp (adds) · migration: none · depends on: RT4 1, RT1 3

A link to the site shows a picture wherever it's shared. A page with its own photo uses that. Any other page uses a card in the site's look for its kind: events, guide, health, new to Seattle, the Freeze, or the site itself. An 18+ page has no picture.

#### 3.1 The cards
- [ ] `ui/tools/brand/draw-share-cards.mjs` draws 1200×630 PNGs from one HTML template with the Playwright browser, using RT1's colors, fonts and mark: `site`, `events`, `guide`, `health`, `new-to-seattle`, `freeze`. Each has the mark, the site's name and one short line. The files are committed under `ui/public/share/`, each under 300 kB.
- [ ] The words on them: "Gay events and a guide to Seattle", "What's on in gay Seattle", "The guide to gay Seattle", "Health services, listed plainly", "New to Seattle", "Beyond the Freeze: finding your people".
- [ ] All text sits in the middle 1000×500, so a square crop still reads.

#### 3.2 Choosing one
- [ ] `PageContent::ShareImageFor`, used by the page tags: the page's own public photo at 1200×630 through `/api/get_scaled_photo/<table>/<id>/1200/630`, then the event's series' photo, then its venue's, then the card for its kind.
- [ ] Check what that address gives for a tall photo and for one smaller than 1200×630. If it distorts either, use the card instead, and test the rule.
- [ ] A photo is used only if a signed-out visitor could already see it. A photo that was taken down stops being used at once. An 18+ page gets none, and an 18+ venue's photo is never borrowed for an event.
- [ ] The head gains `og:image:width`, `og:image:height` and `og:image:alt`. The alt text is the photo's own when it has one, otherwise the card's words. If Phase 4 didn't include those three tags, leave them out and say so.
- [ ] Setting `share_image_url` (default blank): an administrator's own picture in place of the `site` card. It's on the **Search and AI** card, and must start with `https://` or `/api/site_asset/`.
- [ ] Tests `ShareImageTest`: each step of the order; a removed photo; an 18+ page, venue and series; the setting; a bad setting value.

#### 3.3 Walkthrough
On a blank slot database with the test helper's `populate_sample_data`. Start signed out.

**Part A: the cards**
- A1. Open `/share/site.png`, then `/share/events.png`.
  - Expect: Each shows the mark, the site's name and its line, in the site's colors and fonts.
- A2. Open `/api/page_head?path=/events`.
  - Expect: Its picture address ends in `/share/events.png`.
**Part B: a page's own photo**
- B1. In Mason's window, signed in as the first seeded administrator, add a photo to a sample event. Signed out, open `/api/page_head?path=` followed by the event's address.
  - Expect: The picture address is the event's own photo.
- B2. Open that picture address.
  - Expect: The photo shows, not stretched.
- B3. Remove the photo, and open the event's `page_head` again.
  - Expect: The picture is the venue's photo or the events card.
**Part C: phone width (390×844)**
- C1. In Mason's window, open **Search and AI** in Site settings.
  - Expect: The share picture box shows with its hint, and nothing scrolls sideways.

#### 3.4 Decisions
- Cards are drawn ahead of time, one per kind. The server has nothing that draws text on a picture, and one card per page isn't worth adding it (setting: none, an engineering choice).
- The site-wide picture can be replaced (setting: Share picture, default blank, which uses the drawn card).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `communityfinder_tests --gtest_filter=*ShareImage*` passes. The tests cover the order, removed photos, 18+ pages and the setting.
- C3 *(judge, hard)* No path gives a shared link a photo that a signed-out visitor can't see on the site, or any photo from something 18+.
- C4 *(judge)* The six cards read clearly at 300 pixels wide. Their images are in the hand-over.
- C5 *(command)* The latest walkthrough run's Expects all held.
- C6 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 4 — The honuware half: canonical links, noindex, structured data, crawler rules

**Touches:** repos: server_components · hot files: none · migration: none · depends on: nothing

An app on honuware can give a page a canonical link, keep it out of search, answer "not found" honestly, add structured data and verification codes, and set rules for one crawler at a time. An app that registers nothing new gets exactly what it gets today, so Knotty Yoga doesn't change.

#### 4.1 The page head
- [ ] `PageTags` gains, each optional: `noIndex`, `notFound`, `structuredData` (a `Json::Value`), `imageAlt`, `imageWidth`, `imageHeight`, and `suppressDefaults` (no site description or logo picture filled in for this page).
- [ ] `RenderPageHead` adds, only when asked: `<link rel="canonical">`, `<meta name="robots" content="noindex">`, `og:image:alt`, `og:image:width`, `og:image:height`, and `<script type="application/ld+json" id="page-json-ld">`.
- [ ] The canonical link is the site's address plus the path, with no query. It's left out for a `noIndex` page and when the site has no address. It's on by registration, so an app that doesn't ask gets none.
- [ ] Every `<` in the structured data is written as `\u003c`, so no value can end the script block.
- [ ] `notFound` makes the page route answer 404 with the page still in the body, `noindex`, and `Cache-Control: no-store`. Without it the route answers 200, as now.
- [ ] `RegisterSiteHeadExtras`: a function of the transaction returning name and content pairs for every page's `<meta>` tags, and whether the whole site is `noindex`. Names are limited to letters, digits, `.`, `-`, `_` and `:`. Values are escaped.
- [ ] `GET /api/page_head` carries the new fields as strings (`structured_data` as JSON text), and leaves out the ones an app doesn't use.

#### 4.2 Robots and sitemap
- [ ] `SiteIndexSource` gains `crawlerRules`, a function of the transaction returning a user agent and the paths it may not open. Each becomes its own group after the group for everyone. A user agent with a line break or other control character is dropped and logged.
- [ ] `SiteIndexSource` gains `pagesWithDates`, which returns paths with an optional time and is used instead of `pages` when it's set. The time becomes `<lastmod>` as a UTC date. A list over 50,000 is cut there and logged.
- [ ] If a function throws, `/robots.txt` still answers with the private paths, so a database problem never opens them to crawlers.

#### 4.3 Tests
- [ ] In `page_head_test.cpp`, `site_index_test.cpp`, `robots_and_sitemap_test.cpp` and the page route's test: every tag on and off; structured data holding `</script>`, quotes and line breaks; a 404 page's status, body and caching; two crawler groups; a hostile user agent; dates; a function that throws.
- [ ] `RenderPageHead`, `RenderRobotsTxt` and `RenderSitemapXml` give byte-for-byte the same output as on the base commit when nothing new is set. The tests hold that expected text.
- [ ] The comments in the headers say what an app registers, with a short example.

#### 4.4 Walkthrough
Nothing to see: honuware has no site of its own. Phase 1 walks this in CommunityFinder.

#### 4.5 Decisions
- Everything new is off until an app asks for it (setting: none, an engineering choice).
- The policy for which crawlers are allowed belongs to the app, not the library (setting: none here; CommunityFinder's are in 1.5).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `honuware_test_runner --gtest_filter=*PageHead*:*SiteIndex*:*RobotsAndSitemap*:*PageRoute*` passes. The tests cover 4.3's list.
- C3 *(judge, hard)* With no new registration, the page route, `/api/page_head`, `/robots.txt` and `/sitemap.xml` answer exactly as on the base commit.
- C4 *(judge, hard)* No value from a database row can add a tag, end the script block, or add a line to robots.txt.
- C5 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

## Your steps

All of these come after the site is live on its real address.

1. **Google Search Console and Bing Webmaster Tools:** add the site, choose the HTML tag method, and paste each code into **Search and AI**. Then press verify, and submit `/sitemap.xml` in both.
2. **Check one shared link** in a text message and on Facebook. The picture and title should show.
3. **AI training:** it's blocked to start with. Turn it on in **Search and AI** if you'd rather be in the models.

# Open Questions

None. Mason's choices are the settings in 1.5.

# Change Log

- **12/22/2026 (v0.1)**: First draft, in four pipeline phases. Scope cut to what honuware's pinned version doesn't already do. The demo-data item is gone because CM3 did it on 11/18. Phase 4, the honuware half, was added at the end and is built first.
