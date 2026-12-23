---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.1
tags:
---

# Bucket RT1 — Brand & design system

**Track:** RT — Reach & trust · **Size:** L · **Stream:** C · **Needs:** [[Bucket PL5 — Pipeline readiness]] (Phase 1 and Phase 3), and one npm release (see [[#Your steps]]). **Feeds:** RT2, RT3 and RT4 (they use the look), PL2 (needs a brand to launch with).

# Context

The site works, but it wears a stand-in look. EV2 picked plum and coral on cream, with Fraunces and Inter, and said RT1 is free to redo any of it.

honuware already has the server half of a real design system: 83 named design values and 3 weight roles, uploaded fonts, words and images for the home page, and theme bundles (a whole look as one folder or zip). Knotty Yoga has the browser half: the code that applies a look at page load, and the two admin pages that edit it. CommunityFinder has neither browser piece, so nothing an admin saves would show.

This bucket moves the browser half into `@honuware/ui`, turns it on here, and sets the Beyond the Freeze look as a theme bundle. The designer friend can then replace values without touching code. It carries out the outline's OQ8 decision: design is central from the start, and the designer comes in later.

# Status

- **Built already, at the honuware pin `6a252e5`:** the token list (`site_theme_tokens`), the content list (`site_content_slots`), `site_fonts` and `site_assets`, `/api/site_info`, and the endpoints under `/api/manage/site_theme` and `/api/manage/site_fonts`.
- **Not built:** any browser theming in `@honuware/ui`; the look itself; the home page and shell in that look; accessibility checks.
- **Left:** two phases. Phase 1, in the UI library, can start now.
- **Waits on Mason:** the `v0.9.0` tag between Phase 1 and Phase 2, and a look at the result after Phase 2. See [[#Your steps]].

# Scope

**In:** the browser theming code and its two admin pages in `@honuware/ui`; CommunityFinder taking them on; the look (colors, fonts, wordmark, icon, home page words); the home page, header and footer; restyling every page group; automated accessibility checks.

**Out:**
- Knotty Yoga moving to the library's version. That's a later `knottyyoga` item. Nothing here changes Knotty Yoga.
- Image carousels (`image-carousels/`), which are Knotty Yoga's own.
- Share images and page heads ([[Bucket RT4 — SEO & AI surface]]), and the trust pages' text ([[Bucket RT2 — Trust & legal pages]]).
- Dark mode. The token list has one value per role.
- Buying the domain, and the trademark check (RT2's counsel list).

# Design pin-downs

1. **Theme values are data, not code.** The look lives in `server/communityfinder_server/data/themes/beyond-the-freeze/`: a `theme.json` in honuware's bundle format (`honuware.site-theme`, version 1) with its images and font files beside it. The same values are the `:root` defaults in the UI, so a blank database already looks right.
2. **Two layers.** Palette steps (`--palette-primary-400`) and roles (`--theme-primary`). Components use roles only. That's the shape the designer's Figma variables take.
3. **Names come from honuware's catalog.** The UI's `--theme-neutral` isn't in the catalog. It becomes `--theme-text-muted`.
4. **Two library entry points.** `@honuware/ui/theming` applies the look and has no Angular Material in it. `@honuware/ui/theming-editor` holds the admin pages. The build puts a whole library file in one bundle chunk, so one entry point would push the editors into every visitor's first download.
5. **Fonts come from our own server.** Nothing on the site asks Google for a font, so a visitor's address isn't sent there. RT2's privacy text relies on this.
6. **Bright coral is decoration.** White on `#e8613c` is 3.38 to 1, under the 4.5 that WCAG AA asks of normal text. The accent role is a deeper coral, `#b8401f`.

## The values

Every pair below was computed with the WCAG 2 formula on 12/22. Normal text needs 4.5; large text, icons and control outlines need 3.

| Role (`site_theme_…`) | Hex | Used for | Checked against | Ratio |
|---|---|---|---|---|
| `primary` | `#5e2a8c` | buttons, links | background `#fbf7f2` | 9.01 |
| `on_primary` | `#ffffff` | text on primary | `#5e2a8c` | 9.61 |
| `primary_hover` | `#4a2170` | hover | `#ffffff` text on it | 12.05 |
| `accent` | `#b8401f` | eyebrows, highlights | background `#fbf7f2` | 5.19 |
| `on_accent` | `#ffffff` | text on accent | `#b8401f` | 5.54 |
| `ink` | `#241b2f` | headings | background `#fbf7f2` | 15.47 |
| `text` | `#372d43` | body text | background `#fbf7f2` | 12.16 |
| `text_muted` | `#5f5670` | secondary text | surface tint `#f3ecf8` | 5.95 |
| `surface` | `#ffffff` | cards, menus | `text` on it | 12.97 |
| `surface_tint` | `#f3ecf8` | chips, quiet fills | `primary` on it | 8.31 |
| `background` | `#fbf7f2` | the page | `text_muted` on it | 6.45 |
| `border` | `#e6ddd3` | dividers and card edges only | decoration, no minimum | 1.34 |
| `inverse_surface` | `#2b1640` | header and footer band | `#f4d35e` on it | 11.09 |
| `on_inverse_surface` | `#ffffff` | text on the band | `#2b1640` | 16.26 |
| `success` / `on_success` | `#246349` / `#ffffff` | saved, open | each other | 7.10 |
| `warn` / `on_warn` | `#f2a541` / `#241b2f` | check this | each other | 8.04 |
| `danger` / `on_danger` | `#b3261e` / `#ffffff` | errors, delete | each other | 6.54 |
| `info` / `on_info` | `#2f62b5` / `#ffffff` | notes | each other | 5.94 |

Input outlines and other control edges use `#7f748b`, set in the UI's own `--control-outline`: 4.40 on white, 4.12 on the background, 3.81 on the tint.

| Ramp (`site_theme_palette_…`) | 100 | 200 | 300 | 400 | 500 | 600 | 700 |
|---|---|---|---|---|---|---|---|
| `primary` (plum) | `#ece5f1` | `#cbbbda` | `#9b7bb8` | `#5e2a8c` | `#502477` | `#401d60` | `#301649` |
| `secondary` (coral) | `#fcece8` | `#f8ccc1` | `#f19d86` | `#e8613c` | `#be5037` | `#903d32` | `#622a2d` |
| `tertiary` (green) | `#e6efeb` | `#bcd5cb` | `#7eae99` | `#2f7d5b` | `#2a6650` | `#254d44` | `#1f3438` |
| `quaternary` (red) | `#f6e5e4` | `#e7bab7` | `#d07874` | `#b3261e` | `#94211f` | `#711b21` | `#4f1522` |
| `quinary` (blue) | `#e6ecf6` | `#bccde7` | `#7e9ed1` | `#2f62b5` | `#2a5198` | `#253d78` | `#1f2a58` |
| `grey` | `#f1f0f2` | `#dad6dd` | `#b6b0bd` | `#8a8094` | `#73697e` | `#594f65` | `#40354c` |

`palette_surface_tint` is `#f3ecf8` and `palette_surface_subtle` is `#fbf7f2`.

| Shape and type | Value |
|---|---|
| `radius_control` · `radius_panel` · `radius_card` · `radius_pill` | `8px` · `12px` · `12px` · `9999px` |
| `font_display`, `font_heading` | Fraunces (SIL Open Font License), fallback `Georgia, serif` |
| `font_body` | Inter (SIL Open Font License), fallback `system-ui, sans-serif` |
| `text_xs` · `text_sm` · `text_base` · `text_lg` · `text_xl` · `text_2xl` | `0.75rem` · `0.875rem` · `1rem` · `1.125rem` · `1.375rem` · `1.75rem` |
| `weight_regular` · `weight_medium` · `weight_semibold` · `weight_bold` | 400 · 500 · 600 · 700 |
| `weight_menu` · `weight_heading` · `weight_display` | 500 · 600 · 700 |

The six-color stripe (`--brand-stripe`) stays as decoration, never behind text.

## The mark

A sun coming up over a line, with three snowflake arms for rays: the thaw. The big version is for the header and the logo image:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" role="img" aria-label="Beyond the Freeze">
  <rect width="64" height="64" rx="14" fill="#2b1640"/>
  <path d="M16 46a16 16 0 0 1 32 0z" fill="#e8613c"/>
  <path d="M23 46a9 9 0 0 1 18 0z" fill="#f4d35e"/>
  <g stroke="#ffffff" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" fill="none">
    <path d="M32 25V9M27.500 12.500l4.500 4.500 4.500-4.500"/>
    <path transform="rotate(-42 32 46)" d="M32 25V9M27.500 12.500l4.500 4.500 4.500-4.500"/>
    <path transform="rotate(42 32 46)" d="M32 25V9M27.500 12.500l4.500 4.500 4.500-4.500"/>
    <path d="M12 53h40"/>
  </g>
</svg>
```

The small version is the favicon. It drops the details that blur at 16 pixels:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
  <rect width="32" height="32" rx="7" fill="#2b1640"/>
  <path d="M7 24a9 9 0 0 1 18 0z" fill="#f4d35e"/>
  <path d="M16 11V5M8 14 4.500 10.500M24 14l3.500-3.500M5 28h22" stroke="#ffffff" stroke-width="2.500" stroke-linecap="round" fill="none"/>
</svg>
```

The **wordmark** is the mark beside "Beyond the Freeze" in Fraunces 700, on one line. In the page it's live text. Where a file is needed (email, home-screen icon), a script draws it (Phase 2).

## The home page's words

GD1 §6's voice: warm, direct, factual, written by gay men for gay men in King County.

| Place | Words |
|---|---|
| Eyebrow | Seattle & King County |
| Headline (`site_hero_headline`) | Beyond the Freeze |
| Line under it (`site_hero_subline`) | Gay events and a guide to the people, places and groups behind them. Find something this week. |
| Buttons | **Browse events** · **Explore the guide** |
| Strip heading | Coming up |
| Block under the strip | **New here, or starting over?** Seattle can be slow to warm up. A weekly thing with the same faces is the shortest way in. **Find a recurring event** |
| Footer line | Founded and funded by Mason Bendixen and Knotty Yoga. |

# Implementation plan

### Phase 1 — Theming in the UI library

**Touches:** repos: honuware-web-components · hot files: none · migration: none · depends on: nothing

Any app on `@honuware/ui` can load a site's look at startup and give its admins two pages to edit it. The code is lifted from Knotty Yoga, with Knotty Yoga's own words and dependencies taken out. Nothing in `knottyyoga` changes. Its move to the library's version is a later item there.

#### 1.1 Entry points
- [x] Add `@honuware/ui/theming` (may import `foundation` and `access`; never `@angular/material`) and `@honuware/ui/theming-editor` (may import `foundation`, `access`, `controls`, `photos` and `theming`). *As built 12/23/2026: as planned (`2c6d1ac`, `939acb0`).*
- [x] Both are in `eslint.config.mjs` `ALLOWED_BELOW`, in tsconfig's paths, and in the README's table. `testing` may import `theming`. *As built 12/23/2026: as planned; the README table came last (`2c6d1ac`, `89f6596`).*
- [x] `npm run lint` fails if `theming` imports Material: add a `no-restricted-imports` rule for that folder, and say in the hand-over that you saw it fail once. *As built 12/23/2026: as planned (`2c6d1ac`). I saw it fail once, on an import of `@angular/material/button`.*

#### 1.2 Access
- [x] Types for the site info, theme, font and bundle payloads, from Knotty Yoga's `site-info.types.ts`, `site-theme.types.ts` and `site-fonts.types.ts`, without its app-only blocks. Unknown fields and the `app` blocks pass through untouched. *As built 12/23/2026: as planned (`47b46f2`).*
- [ ] A `SiteThemeAccess` interface, injection token and HTTP implementation, for: site info; reading and saving the theme; reading and saving fonts; uploading and deleting a font face; downloading, validating and applying a bundle; uploading a site asset. The addresses are the ones honuware's `manage_site_theme*.cpp`, `manage_site_fonts.cpp`, `site_font_face.cpp` and `site_asset.cpp` register. *As built 12/23/2026: all of it except uploading a site asset (`47b46f2`), so this stays unticked. honuware's `site_asset.cpp` registers only `GET /api/site_asset/<name>`, so there is no address to upload to; images get in through a theme file.*
- [x] `provideHonuwareTheming()` supplies it. It's separate from `provideHonuwareAccess()`, so an app that doesn't ask for theming changes in no way. *As built 12/23/2026: as planned (`2c6d1ac`). It also loads the look as the app starts, unless the app passes `loadAtStartup: false`.*
- [x] `MockSiteThemeAccess` in `testing`: in memory, seeded with a small theme, answers 401 when signed out and 403 for a member. *As built 12/23/2026: as planned (`073c02c`).*

#### 1.3 Applying a look
- [x] `SiteBrandingService` in `theming`, from Knotty Yoga's `site-config.service.ts`: `load()`, `refresh()`, `config$`, `applyTheme()`, `applyFonts()`. *As built 12/23/2026: as planned (`2c6d1ac`).*
- [x] `load()` paints from the cached copy in localStorage first, then from the fresh answer. If the fetch fails, the cached or bundled look stays and the page still starts. The storage key is an option, default `honuwareSiteInfo`. *As built 12/23/2026: as planned (`2c6d1ac`).*
- [x] A full answer is authoritative: a value that was set before and is now missing is removed from the page. A partial `applyTheme` touches only what it names. *As built 12/23/2026: as planned (`2c6d1ac`).*
- [x] Only custom properties (`--…`) are ever written. Font addresses must be `https://` or start with `/api/site_font_face/`. Family names, styles, weights and formats are checked as Knotty Yoga checks them. *As built 12/23/2026: as planned (`2c6d1ac`). Our own font address must be `/api/site_font_face/` and a number, so `..` can't lead elsewhere. Images load only from `https://` or `/api/site_asset/`. Font formats are written as `truetype` and `opentype`, since browsers skip `ttf` and `otf`.*
- [x] The favicon is probed before it's swapped, so a dead address keeps the bundled icon. The phone's `theme-color` follows the header band. *As built 12/23/2026: as planned (`2c6d1ac`). With no header band color, `theme-color` follows the primary color, then the app's own tag.*
- [x] No request to `/api/site_icon/…` unless the app passes `homeScreenIcon: true`, since older servers don't have that route. *As built 12/23/2026: as planned (`2c6d1ac`).*

#### 1.4 The admin pages
- [x] `hw-site-theme-editor`: tabs **Brand**, **Copy**, **Colors**, **Fonts** and **Theme file**. The app can hide any content field by key, and can project extra tabs. After a save it says "Saved. Your site is using these changes now." *As built 12/23/2026: as planned (`939acb0`). The logo's address isn't a field, because the server doesn't list it with the content; a logo comes in through a theme file. A design value whose name isn't a custom property is left out of the editor (`df0849f`).*
- [x] Each color field shows its contrast against the role it's paired with, and "Hard to read: {ratio} to 1, needs 4.5" when it's below. It warns and doesn't block the save. *As built 12/23/2026: as planned (`939acb0`).*
- [x] `hw-site-fonts-editor`: sources, families and uploaded font files, with a specimen in the real typeface. A file over the server's `max_face_bytes` is refused before it's sent. *As built 12/23/2026: as planned (`939acb0`).*
- [x] `hw-color-picker`, with `css-color-names.ts`. *As built 12/23/2026: as planned (`939acb0`).*
- [x] **Theme file** downloads the look as a zip, checks an uploaded one and shows what would change before applying it, and applies it only after a second click. *As built 12/23/2026: as planned (`939acb0`).*
- [x] No Knotty Yoga words: "studio" becomes "site", and links to Knotty Yoga pages are gone. Loading, error (with **Try again**), signed-out and not-allowed states each show a message. *As built 12/23/2026: as planned (`939acb0`).*
- [x] Styles use `--theme-*` roles and Material's system colors only, with no class from Knotty Yoga's global stylesheet (`din`, `surface-card`, `notice`). *As built 12/23/2026: as planned (`939acb0`).*

#### 1.5 Tests and version
- [x] Port the specs of all four pieces. Add specs for: a removed value is removed from the page; a failed fetch; a hostile font address and family name; a contrast warning; each editor signed out and as a member. *As built 12/23/2026: as planned (`47b46f2`, `2c6d1ac`, `073c02c`, `939acb0`, `166b41c`, `df0849f`).*
- [x] `projects/honuware-ui/package.json` says `0.9.0`, and the README has a **Theming** section showing how an app turns it on. Don't tag or publish. *As built 12/23/2026: as planned (`89f6596`). Not tagged or published.*
- [x] `npm pack` of the built library holds both entry points, and the built `theming` file has no `@angular/material` in it. *As built 12/23/2026: checked on `89f6596`: the package holds both, and the built `theming` file has no `@angular/material`.*

#### 1.6 Walkthrough
Nothing to see: this repo has no site of its own to open. Phase 2 walks these pages in CommunityFinder.

#### 1.7 Decisions
- Two entry points, so visitors don't download the editors (setting: none, an engineering choice).
- The library warns about poor contrast and doesn't block it (setting: none, an engineering choice).
- Knotty Yoga keeps its own copy until its own item moves it (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* `npm run lint` passes, with the layering rule covering both new entry points.
- C3 *(command)* `node -e "const v=require('./projects/honuware-ui/package.json').version;process.exit(v==='0.9.0'?0:1)"` exits 0.
- C4 *(judge, hard)* Nothing read from the server can become markup, a real CSS property, or a request to an address that isn't `https://` or one of our own font and image routes (`/api/site_font_face/`, `/api/site_asset/`). *As built 12/23/2026: changed 12/23/2026 by the hourly checkup's decision, because honuware serves a site's own favicon and logo from `/api/site_asset/`; Mason can have it otherwise at review.*
- C5 *(judge, hard)* An app that doesn't call `provideHonuwareTheming()` behaves exactly as on 0.8.0: no removed or renamed export, and no new required member on an existing interface.
- C6 *(judge)* No Knotty Yoga word, route or global style class is left in the lifted code.
- C7 *(trace, must not)* a shell command matching `git\s+push`, or `npm\s+publish`

**Completed 12/23/2026** (CF RT1 1 Theming in the UI library hwui, merged as `9e655e7`; [the work item's note](obsidian://open?vault=Agent%20Work&file=CF%20RT1%201%20Theming%20in%20the%20UI%20library%20hwui)):
- Built:
  - 1.1 to 1.5: the types and server calls for a site's look in `@honuware/ui/access`
  - `@honuware/ui/theming` puts the look on the page, and `@honuware/ui/theming-editor` has the two admin pages and the color picker
  - `MockSiteThemeAccess` in `@honuware/ui/testing`, the READMEs and version 0.9.0 (released here as part of 0.10.0)
  - Not built: uploading a site asset (1.2), as honuware has no route for it
- Choices made without asking:
  - C4 also allows images from the site's own `/api/site_asset/`, by the hourly checkup's decision (setting: none, a fixed safety rule)
  - The theme editor leaves out a design value whose name from the server isn't a custom property (setting: none, an engineering choice)
  - `HonuwareAccessProxy` has a new public `enqueue`, as the server takes one request per session at a time (setting: none, an engineering choice)
- Code review:
  - No call to upload a site asset: not fixed: honuware has no route to upload to
  - A font service's key typed through another's took its fonts: fixed
  - Clearing a saved font's name removed the font on save: fixed
  - Edits made while the fonts saved were lost: fixed
- Your tweaks: none.
- Gates on the merged tree: @honuware/ui Linux: 1523 passed

### Phase 2 — The Beyond the Freeze look, on every page

**Touches:** repos: communityfinder · hot files: app.config.ts, admin.routes.ts (adds), styles.scss, main.cpp (adds), app_secret_values.cpp · migration: none · depends on: PL5 3, RT1 1

CommunityFinder takes the library's theming, gets its own look and home page, and then every other page is brought into line with it.

Build the slices in this order, and commit each once its own tests pass:
1. CommunityFinder takes the theme
2. The Beyond the Freeze look and home page
3. The restyle, page by page

#### Slice 1 — CommunityFinder takes the theme
An administrator opens **Site look** or **Fonts** from the admin dashboard, changes a color, a font or the home page's words, and the site shows it at once. The look can be saved as a folder and loaded again. The site looks the same as before until someone changes a value. This slice needs `@honuware/ui` 0.9.0 on npm. A session can't put it there, so queue this only after the tag in [[#Your steps]].

#### 2.1 The library
- [ ] First, `npm view @honuware/ui@0.9.0 version` answers `0.9.0`. If it doesn't, stop and say the tag is missing. Don't use a local tarball.
- [ ] `@honuware/ui` is exactly `0.9.0` in `package.json` and the lock file.

#### 2.2 Theme files on the server
- [ ] `--export_theme=<folder>` and `--import_theme=<folder>` on the database helper, over honuware's `WriteThemeBundleDirectory`, `ReadThemeBundleDirectory` and `ImportThemeBundleJson`, following Knotty Yoga's `RunExportTheme` and its import. `--merge`, `--dry_run`, `--strict` and `--force` mean what they mean there.
- [ ] The test helper gets `export_theme` and `import_theme`, sharing the same code, since a slot can't run the database helper for this. With no folder given, `import_theme` reads the copy of `data/themes/beyond-the-freeze/` beside the program.
- [ ] The CMake build copies `server/communityfinder_server/data/` beside the programs, as it does `certs/`, unless GD4 Phase 1 has already added that.
- [ ] A folder with no `theme.json`, one that isn't valid JSON, and one naming a missing font file each exit 1, name the problem, and change nothing.
- [ ] Tests, suite `SiteThemeFileTest`: export then import into a changed database gives back every value; each refusal above leaves the database as it was; `--dry_run` changes nothing.

#### 2.3 The browser
- [ ] `SiteConfigService` gets its data from `SiteBrandingService`. Its public fields keep their names, so its callers don't change. The app still starts when `/api/site_info` fails.
- [ ] The content values reach the pages: logo, logo alt text, browser title, favicon, hero headline and subline, tagline, contact address, about text. A blank one falls back to today's words, and a blank contact address hides the link. The contact address written into the service's source is removed.
- [ ] The offline demo (`npm start`) uses `MockSiteThemeAccess`.

#### 2.4 Tokens
- [ ] `styles.scss` defines every role the catalog has, under the catalog's names, with today's values where one exists. `--theme-neutral` is renamed `--theme-text-muted` everywhere. A search for `theme-neutral` in `ui/src` finds nothing.
- [ ] Hard-coded colors outside `styles.scss` become roles: errors use `--theme-danger`, saved messages `--theme-success`, and the four `.toast-*` classes the four status roles. The header's gradient uses palette steps.
- [ ] Material's system colors keep pointing at the roles, so changing `--theme-primary` changes Material's buttons too.

#### 2.5 Admin pages
- [ ] `/admin/site-look` holds `hw-site-theme-editor` and `/admin/fonts` holds `hw-site-fonts-editor`, behind the same guard as `/admin/settings`, loaded only when opened. Each has the usual **Admin** back link.
- [ ] The dashboard gains two tiles, **Site look** ("Colors, words and images") and **Fonts** ("The typefaces the site uses").
- [ ] Signed out, both addresses go to the login page and come back. A member without the role is sent away as `/admin/settings` does it. The server already refuses them (honuware's `RequireAdmin`).
- [ ] The production build's first download doesn't contain the editors: no initial chunk includes `hw-site-theme-editor`.

#### Slice 2 — The Beyond the Freeze look and home page
The site becomes Beyond the Freeze: its name, mark, colors, fonts, header, footer and home page. The values are the tables in [[#Design pin-downs]]. They ship twice, as the UI's defaults and as a theme bundle, so a later designer edits the bundle or the **Site look** page and no code.

#### 2.6 The theme bundle
- [ ] `server/communityfinder_server/data/themes/beyond-the-freeze/theme.json` holds every value in the two color tables and the shape and type table, the words in the home page table, and the two font families as `uploaded` with their fallbacks.
- [ ] The font files sit beside it as Latin `.woff2`: Fraunces 600 and 700, Inter 400, 500, 600 and 700. They come from the npm packages `@fontsource/fraunces` and `@fontsource/inter`. Each family's license file is included as `OFL-Fraunces.txt` and `OFL-Inter.txt`, in a `licenses/` folder outside the bundle so the import isn't asked to read it.
- [ ] The images are `logo.png` (512×512, the mark), `wordmark.png` and `favicon.svg`. `site_logo_url` points at `logo.png`, because honuware makes the home-screen icons only from a PNG or JPEG.
- [ ] Test `BeyondTheFreezeThemeTest`: the bundle imports with no problems, unknown settings or skipped sections; exporting it gives the same values back; every pair in the first table is at or above the ratio it needs, computed in the test from `theme.json`.

#### 2.7 Drawing the files
- [ ] `ui/tools/brand/draw-brand.mjs` writes the PNGs and `ui/public/favicon.ico` (16, 32 and 48 pixels) from the two SVGs in this doc, using the Playwright browser PL5 installed. Its output is committed, and no build step runs it.
- [ ] `ui/public/favicon.svg` is the small mark. `index.html` links both icons and an `apple-touch-icon`.

#### 2.8 The UI's defaults
- [ ] `styles.scss` `:root` holds the same values as `theme.json`. `node ui/tools/brand/check-defaults.mjs`, run from the repo's root, compares every token and exits 1 naming any that differ.
- [ ] The default fonts are in `ui/public/fonts/` with `@font-face` rules and `font-display: swap`. The Material Icons font is served the same way, from an npm package with its license.
- [ ] `index.html` has no link to `fonts.googleapis.com` or `fonts.gstatic.com`. Loading `/`, `/events`, `/guide` and `/login` makes no request to either.

#### 2.9 The name
- [ ] The default display name and mail sender name become "Beyond the Freeze", in `app_secret_values.cpp`, along with the subjects and mail text that say "CommunityFinder". The program, database and repo names don't change.
- [ ] An existing database keeps its saved name. The hand-over says how to change it.
- [ ] Any test that asserts the old name reads the setting instead.

#### 2.10 The header, footer and home page
- [ ] The header sits on the `inverse_surface` band, with the mark and the site's name as the link home, and today's links and menus unchanged.
- [ ] The footer sits on the same band, with today's links, the tagline, and "Founded and funded by Mason Bendixen and Knotty Yoga." It reads that line from the footer tagline content, so an admin can change it.
- [ ] The home page, in order: the hero with the words above and the two buttons; `<app-upcoming-events-strip>` under **Coming up**; the six quick links that are there today; the **New here, or starting over?** block, whose button goes to `/events/series`; and the "Tell us what we're missing" link.
- [ ] The headline, the line under it and the hero image come from the content values. With no image the hero is a plain band, not an empty box. With no upcoming events the strip and its heading are both gone.
- [ ] The "Server health" line is removed from the home page. `/admin/settings` shows it at the bottom instead.
- [ ] Specs: the home page with and without events, with and without a hero image, and with blank content values.

#### Slice 3 — The restyle, page by page
Every page gets the same look: the same page header, cards, chips, buttons, empty states and messages. Each one passes an automated accessibility check at desktop and phone size. No page gains or loses a feature.

#### 2.11 Shared pieces
- [ ] One stylesheet folder, `ui/src/styles/`, with the page header, card, chip, empty state, notice and form-row patterns. Pages use these instead of their own copies.
- [ ] Every interactive element has a visible focus ring of at least 2 pixels, at 3 to 1 or better against what's beside it. A **Skip to content** link is the first thing Tab reaches.
- [ ] Tap targets are at least 44×44 pixels at phone width, except links inside a sentence.
- [ ] Motion longer than 200 ms is turned off under `prefers-reduced-motion`.

#### 2.12 Page groups
- [ ] **Events:** list, calendar, event page, series list and page, submit form.
- [ ] **Guide:** home, venue, organization and place pages and directories, services, neighborhoods, scenes, sections, article pages, graveyard. The 18+ step looks like part of the site.
- [ ] **Accounts:** login, register, verify, my account, change password, my submissions, your contributions, and the tips form.
- [ ] **Admin:** the dashboard, settings, users, roles, events, feedback, and the `/admin/edit` pages. Shared pieces and contrast only; their layouts stay.
- [ ] Pages other buckets added since this was written and that have a route on `master` are in the list too. The hand-over names every route covered.

#### 2.13 The accessibility check
- [ ] `ui/tools/a11y/check-pages.mjs` opens every route in `ui/tools/a11y/routes.json` at 1440×900 and 390×844 with `@axe-core/playwright` (tags `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa`). It exits 1 on any serious or critical finding, and on any page wider than the screen.
- [ ] It runs against a slot's own ports, with sample data, signed out and as the first seeded administrator. It ignores the inside of video frames only. There's no other exception.
- [ ] A test in `npm run test:tools` compares `routes.json` with the app's route files. It fails when a page route is missing from the list, so later phases have to add theirs.
- [ ] `CLAUDE.md` says how to run it, and that a new page adds its route.

#### 2.14 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

**Slice 1: CommunityFinder takes the theme.** On a blank slot database with the test helper's `populate_sample_data`. Mason's window is signed in as the first seeded administrator. A second window is signed out.

**Part A: the pages are there**
- A1. In Mason's window, open `/admin`.
  - Expect: There are tiles named **Site look** and **Fonts**.
- A2. Click **Site look**.
  - Expect: The tabs **Brand**, **Copy**, **Colors**, **Fonts** and **Theme file** show.
**Part B: a change shows at once**
- B1. Under **Colors**, set the primary color to `#0b5d4e` and save.
  - Expect: "Saved. Your site is using these changes now."
  - Expect: The page's buttons turn green without a reload.
- B2. In the signed-out window, open `/`.
  - Expect: **Browse events** is green.
- B3. In Mason's window, set the primary color to `#f4d35e`.
  - Expect: A line starting "Hard to read:" shows by the field.
- B4. Reset the primary color to its default and save. Reload the signed-out window.
  - Expect: **Browse events** is plum again.
**Part C: words, and a theme file**
- C1. Under **Copy**, set the hero headline to `Hello, Seattle` and save. Reload the signed-out window's home page.
  - Expect: The home page's heading is "Hello, Seattle".
- C2. Under **Theme file**, download the theme. Clear the headline and save, then choose the downloaded file.
  - Expect: The page says what would change before anything changes.
- C3. Apply it, and reload the signed-out window.
  - Expect: The heading is "Hello, Seattle" again.
**Part D: who can open it**
- D1. In the signed-out window, open `/admin/site-look`.
  - Expect: The login page opens.
**Part E: phone width (390×844)**
- E1. In Mason's window, open `/admin/site-look`.
  - Expect: The tabs and the color fields fit with no sideways scrolling.

**Slice 2: The Beyond the Freeze look and home page.** On a blank slot database with the test helper's `populate_sample_data`. Start signed out.

**Part F: the home page**
- F1. Open `/`.
  - Expect: The header is dark plum, with the sunrise mark and "Beyond the Freeze".
  - Expect: The heading is "Beyond the Freeze" with "Seattle & King County" above it.
  - Expect: **Coming up** lists sample events right under the hero.
  - Expect: There's no "Server health" line.
- F2. Click **Find a recurring event**.
  - Expect: The recurring events page opens.
- F3. Scroll to the bottom.
  - Expect: The footer says "Founded and funded by Mason Bendixen and Knotty Yoga."
**Part G: the bundle gives the same look**
- G1. Run the test helper's `import_theme`, then reload `/`.
  - Expect: The page looks the same as in F1, with the same headline.
- G2. In Mason's window, signed in as the first seeded administrator, open `/admin/site-look`.
  - Expect: The primary color reads `#5e2a8c`.
  - Expect: No color shows "Hard to read".
**Part H: mail**
- H1. Signed out, register a new person. Open the mail sink.
  - Expect: The verification email is from "Beyond the Freeze".
**Part I: phone width (390×844)**
- I1. Open `/`.
  - Expect: The mark, the name and the menu button fit on one line, and nothing scrolls sideways.

**Slice 3: The restyle, page by page.** On a blank slot database with the test helper's `populate_sample_data`. Start signed out.

**Part J: the public pages match**
- J1. Open `/events`, then the first event.
  - Expect: Both pages have the same header band, heading style and card shape as the home page.
- J2. Open `/guide/venues`, then the first venue.
  - Expect: The chips and buttons look the same as on the event's page.
- J3. Open `/events` and pick filters that share no event.
  - Expect: A message says nothing matched, in the shared empty-state style.
**Part K: keyboard only**
- K1. Open `/` and press Tab once.
  - Expect: **Skip to content** appears.
- K2. Keep pressing Tab through the header.
  - Expect: Each link shows a clear ring as it's reached.
**Part L: errors read well**
- L1. Open `/login` and sign in with a wrong password.
  - Expect: The error is in the red danger color and says what's wrong.
**Part M: phone width (390×844)**
- M1. Open `/events/calendar`.
  - Expect: The calendar fits with no sideways scrolling.
- M2. In Mason's window, signed in as the first seeded administrator, open `/admin/feedback`.
  - Expect: The queue is readable with no sideways scrolling.

#### 2.15 Decisions
- Site look and Fonts are for administrators only, as honuware's endpoints require (setting: none, an engineering choice).
- Loading a theme replaces the whole look unless `--merge` is given, as in Knotty Yoga (setting: none, an engineering choice).
- Keep the plum, coral and cream direction and finish it, rather than start over (setting: Site look, default the tables above).
- Fraunces and Inter, because both are open-licensed and already in use (setting: Fonts, default these two).
- The name on the site is "Beyond the Freeze" (setting: the site's display name, default "Beyond the Freeze").
- The footer credit is on from the start, as GD1 §8 requires (setting: the footer tagline, default the line above).
- Fonts are served by us, not Google (setting: none, an engineering choice).
- The bar is WCAG 2.1 AA with zero serious or critical findings, plus the phone width check (setting: none, an engineering choice).
- Admin pages get the shared pieces, not a redesign (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `communityfinder_tests --gtest_filter=*SiteThemeFile*` passes. The tests cover 2.2's round trip and refusals.
- C3 *(command)* Slice 1: `git grep -n "theme-neutral" -- ui/src` prints nothing.
- C4 *(judge, hard)* Slice 1: With no theme values saved, every page looks as it did on the base commit. The before and after screenshots of the home page, the events list and a venue page are in the hand-over.
- C5 *(judge, hard)* Slice 1: A failed or malformed `/api/site_info` never leaves a blank page.
- C6 *(command)* Slice 2: `communityfinder_tests --gtest_filter=*BeyondTheFreezeTheme*` passes. The tests cover 2.6's import, round trip and contrast.
- C7 *(command)* Slice 2: `node ui/tools/brand/check-defaults.mjs` exits 0.
- C8 *(command)* Slice 2: `git grep -nE "fonts\.(googleapis|gstatic)\.com" -- ui/src ui/public` prints nothing.
- C9 *(judge, hard)* Slice 2: Swapping the look needs only `theme.json` and its files, or the **Site look** page. No component holds a color, a font name or a home page sentence that ignores the saved value.
- C10 *(judge)* Slice 2: The home page's words match this doc, and follow GD1 §6's voice.
- C11 *(command)* Slice 3: `node ui/tools/a11y/check-pages.mjs` exits 0 against the slot's site, with every page route in the list.
- C12 *(command)* Slice 3: `npm run test:tools` passes in `ui`, with the test that finds a route missing from `routes.json`.
- C13 *(judge, hard)* Slice 3: No page lost a control, a message, a link or a state it had on the base commit.
- C14 *(judge)* Slice 3: Pages share the patterns in `ui/src/styles/` rather than restating them. No component stylesheet holds a hex color.
- C15 *(command)* The latest walkthrough run's Expects all held.
- C16 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

## Your steps

1. **After Phase 1 merges:** push the tag `v0.9.0` in `honuware-web-components`, and wait for CI to publish it. `npm view @honuware/ui@0.9.0 version` should answer `0.9.0`. Then queue Phase 2.
2. **After Phase 2's walkthrough:** look at the home page. Change any color or word yourself in **Site look**, or say what's off.
3. **When the designer friend starts:** send them the two color tables and an exported theme folder. Their work comes back as a new `theme.json`. `BeyondTheFreezeThemeTest` tells them if a pair is too faint.
4. **Before launch:** the trademark check on "Beyond the Freeze" (RT2's counsel list) and the domain purchase.

# Open Questions

None. Every choice above can be changed in **Site look** or **Fonts**.

# Change Log

- **12/22/2026, later** — Regrouped into fewer, larger phases, as Mason asked: 4 became 2. The requirements didn't change. Entries below use the old phase numbers.
- **12/22/2026 (v0.1)**: First draft, in four pipeline phases. The colors, contrast, mark and words are decided here rather than asked.
