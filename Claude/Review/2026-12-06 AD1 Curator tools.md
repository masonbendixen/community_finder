---
Category: Claude
Status: Waiting for review
Stream: Bucket AD1 (on master, uncommitted)
Recorded: 12/6/2026
---
# AD1 — Manage Data becomes a developer's tool; curators work in the admin portal

A recording of AD1's walkthrough, a screenshot of every step with what it should show, and what I did and why. Watch the recording and flip through the screenshots; write anything you'd like different under **Anything you'd like different?** The plan and its items are in [[Bucket AD1 — Curator tools, Manage Data for developers]].

## The recording

The whole walkthrough, about three minutes. Part A is you, as the developer; Part B is Robin, an events curator; Part C is Sky, a guide curator. Each step's caption is at the bottom left, and the red dot is the mouse.

![[Claude/Review/media/ad1/ad1-walkthrough.mp4]]

Recorded on 12/6 against a throwaway database built from the sample data, with the server pinned to honuware **`6908d29`** and `ui\` on `@honuware/ui` **0.7.0**: the same code you'd commit. The script makes 34 checks, word for word against the screen, and all 34 pass. The same script also passed all 34 at phone size (390×844); only the desktop run is recorded here.

## What I did and why

**OQ14:** nothing to build. The start/end pairing stays in knottyyoga, as decided.

**OQ15, the honuware `6908d29` pin** (AD1 §1):
- Manage Data's table list (`get_db_schema`) now needs the `manage_data` permission, held only by the new **Developer** role.
	- *New database:* the seed gives Developer to persons 1–3.
	- *Your database:* honuware's migration `0006` gives it to every admin.
- A curator who asks for the table list gets 403, "Missing required permission" (Part B, step 2).
- honuware's new route census test checks that every route refuses a signed-out visitor unless it's on the app's list of public routes. I wrote CF's list, with a reason for each route.
- The census caught CF's own admin create-user and reset-password routes answering a stranger 400 before checking sign-in. They now check sign-in first.

**Manage Data for developers only** (§2):
- Its tile, its header link and its page need `manage_data`.
- The page shows the developer-tool banner (Part A, step 2).
- The feedback queue's gallery-photo link used to open Manage Data. It now opens the event's or series' editor.

**Curator editors in the admin portal** (§3), for everything curators used Manage Data for:
- **Events curators:** Venues, Series, Lists (categories, scenes and neighborhoods) and Event sources.
- **Guide curators:** Venues, and the Guide (pages, venue profiles, organizations, places, services, and scenes' links).
- **What each editor has:** add, edit and delete where the record is made, photos where the table takes them, and scene and category checkboxes. They're all one page driven by a description of each table, so they behave the same way.
- **A new guide_curator role** (holding `manage_guide`), so you make a guide curator on Roles (Part A, step 4). Migration `app/0001` adds the role to your database.

**Choices I made without asking:**
- **Developer is a separate role, not part of Admin**, as in knottyyoga. Easy to change: add `manage_data` to the admin role on Roles.
- **A delete is refused while anything still uses the record.** The refusal says what uses it and what to do instead, such as closing a venue. Every foreign key cascades, so deleting a venue would otherwise quietly delete its events. Easy to change: one function.
- **"Verified" is a read-out with a "Mark verified now" box**, not an editable date, because the field's hint says to set it only after checking.
- **A new guide page's re-check cadence follows its section** (Adult monthly, Health twice a year, the rest yearly), as the server's hint says (Part C, step 6). You can still pick another.
- **A scene's links are edited under Guide ▸ Scene links**, because a guide curator can't edit the scene itself (Part C, step 3).
- **No Markdown preview for guide pages.** A "View page" link opens the real page instead.

## Found while recording it

- [x] **No curator could delete a venue, even an unused one.**
	- The delete check read every table that uses a venue, and neither kind of curator can read all of them: an events curator can't read the guide's profiles, and a guide curator can't read events.
	- The server now does the counting (`/api/curation/record_references`), so Robin's count includes the guide profile and Sky's includes the events (Part B, step 3; Part C, step 10).
- [x] **A date typed into a guide page's Goes public was lost, so saving failed.**
	- The date box reset itself on every keystroke.
	- I fixed it the way the event editor already works, and added a spec that types a date one key at a time.
	- Part C, step 8 shows the typed date kept.
- [x] **Two layout fixes:**
	- a field beside one with a longer hint grew a taller box (Section beside Slug, and Status beside Re-check cadence);
	- "Add a link" sat on the first field's label.
- [ ] **OQ1: anyone but an admin is refused their own photo in the header**, with a 400 on every page. It predates AD1 and needs a honuware change. Which way do you want it? The options are in the AD1 doc's OQ1.

## Anything you'd like different?

Write each under its Part, or here. I'll apply them and note what changed, with new screenshots where you can see it.

- [ ] 

## Step by step

### Part A: you, as the developer (§1, §2). Signed in as person 1.

**1. Account menu ▸ Admin Dashboard.** Expect the **Manage Data** tile, "Developer tool: the raw tables, with no undo".
![[Claude/Review/media/ad1/desktop-01-A1-developer-dashboard.png]]

**2. Manage Data.** Expect its first table under the banner "**Developer tool:** this edits the raw tables, with no undo and no checks beyond the database's own."
![[Claude/Review/media/ad1/desktop-02-A2-manage-data-banner.png]]

**3. Admin Dashboard ▸ Roles & Permissions ▸ the role curator ▸ add Robin.** Expect "Robin Events - robin.events@example.org" under **People with this role**.
![[Claude/Review/media/ad1/desktop-03-A3-robin-curator.png]]

**4. The role guide_curator ▸ add Sky.** Expect "Sky Guide - sky.guide@example.org". That's all a curator needs: there's no Manage Data step.
![[Claude/Review/media/ad1/desktop-04-A4-sky-guide-curator.png]]

### Part B: Robin, an events curator (§2, §3)

**1. Sign in as Robin ▸ Admin Dashboard.** Expect no **Manage Data** in the account menu. The tiles are **Events, Venues, Series, Lists, Event sources** and **Feedback**.
![[Claude/Review/media/ad1/desktop-05-B1-robin-dashboard.png]]

**2. `/admin/tables`, then `/api/get_db_schema`.** Expect the first to go to the home page, and the second to answer 403, `"detail":"Missing required permission"`.
![[Claude/Review/media/ad1/desktop-06-B2-db-schema-403.png]]

**3. Venues ▸ The Lantern Room ▸ Delete venue.** Expect "It can't be deleted while 5 events, 1 series and 1 guide profile use it. When a venue has gone, set its status to Closed instead." There's no **Delete it** button.
![[Claude/Review/media/ad1/desktop-07-B3-venue-in-use.png]]

**4. Series ▸ Bear Happy Hour. Set the video to `https://example.org/clip`, then Save changes.** Expect "Only YouTube and Vimeo videos can be shown. Put other links in the website field." Nothing is saved.
![[Claude/Review/media/ad1/desktop-08-B4-video-refused.png]]

**5. Lists ▸ Add category. Name `Bar nights`, then replace the Slug with `bar`.** Expect the Slug to fill in as `bar-nights` first. After **Add category**, expect "Another category already has that slug. Pick another."
![[Claude/Review/media/ad1/desktop-09-B5-slug-taken.png]]

**6. Cancel ▸ Add category ▸ `Zines`.** Expect its own page, titled **Zines**.
![[Claude/Review/media/ad1/desktop-10-B6-zines-added.png]]

**7. Delete category.** Expect "Delete Zines? Nothing uses it. This can't be undone." Then click **Delete it**, and expect the Categories list without Zines.
![[Claude/Review/media/ad1/desktop-11-B7-delete-zines.png]]
![[Claude/Review/media/ad1/desktop-12-B7-zines-gone.png]]

### Part C: Sky, a guide curator (§3)

**1. Sign in as Sky ▸ Admin Dashboard.** Expect three tiles: **Venues, Guide** and **Feedback**.
![[Claude/Review/media/ad1/desktop-13-C1-sky-dashboard.png]]

**2. Guide.** Expect the tabs **Pages, Venue profiles, Organizations, Places, Services** and **Scene links**. **Beat the Freeze** reads "Freeze · Goes public Sun, Dec 13": a page waiting for its date says when it goes public. On a phone, the ‹ › arrows beside the tabs page through the ones that don't fit.
![[Claude/Review/media/ad1/desktop-14-C2-guide-pages.png]]

**3. Scene links ▸ Leather & kink.** Expect "Its name and description are edited under Lists, by an events curator. Its links are below." There's no Save or Delete, and one link: Leather scene chat.
![[Claude/Review/media/ad1/desktop-15-C3-scene-links.png]]

**4. Add a link (Seattle Leather Weekend, Website, `https://example.org/leather-weekend`), then Up.** Expect it added last, then moved first.
![[Claude/Review/media/ad1/desktop-16-C4-link-moved.png]]

**5. Remove it.** Expect "Remove Seattle Leather Weekend? It comes off the page right away." Then click **Remove it**, and expect only Leather scene chat.
![[Claude/Review/media/ad1/desktop-17-C5-remove-link.png]]

**6. Pages ▸ Add guide page ▸ Title `After-dark etiquette`, Section Adult (18+).** Expect the Slug `after-dark-etiquette`, and **Re-check cadence** set to **Monthly**. Section is the same height as Slug.
![[Claude/Review/media/ad1/desktop-18-C6-adult-page.png]]

**7. Uncheck Draft. Goes public 12/20/2026 at 10:00 AM ▸ Add guide page.** Expect "A page in the Adult section must be marked 18+."
![[Claude/Review/media/ad1/desktop-19-C7-needs-18.png]]

**8. Check 18+ ▸ Add guide page, then Pages.** Expect **After-dark etiquette**, "Adult (18+) · Goes public Sun, Dec 20". The date typed in step 7 was kept.
![[Claude/Review/media/ad1/desktop-20-C8-page-listed.png]]

**9. After-dark etiquette ▸ Delete guide page.** Expect "Delete After-dark etiquette? Its scenes and photo go with it, and any reports about it. This can't be undone." Then click **Delete it**, and expect it gone.
![[Claude/Review/media/ad1/desktop-21-C9-delete-page.png]]

**10. Venues ▸ Iron & Oak ▸ Delete venue.** Expect "It can't be deleted while 1 event and 1 guide profile use it." Sky can't read events, but the server counts them for the check.
![[Claude/Review/media/ad1/desktop-22-C10-venue-counts-events.png]]

## Gates

All on 12/6, after the last change:
- **CommunityFinder server**, pinned to honuware `6908d29`: **2855 on Windows and on Linux**. The Linux build cloned exactly `6908d29`. The test-count floor is now 2845.
- **CommunityFinder `ui\`**, on `@honuware/ui` 0.7.0:
	- 846 tests pass, and the type check is clean.
	- All three builds succeed. The production build's warning that its first download is over budget predates AD1: it's 423 KB over now, and was 418 KB over before.
- **The walkthrough:** 34 of 34 checks, at desktop and at phone size.

## Try it yourself

Only what the recording can't show:
- **Migrate your database once.** Build the server, stop yours, and run `communityfinder_database_helper --migrate` (in `src\database_helper` under the build folder).
	- I rehearsed it on a copy of your database. Your database has no migrations recorded yet, so it applies all seven: honuware `0001`–`0006` and the app's `0001`. A second run changes nothing.
	- Persons 1–3 get Developer. **guide_curator** is added, with nobody in it.
- **Your dates differ from the recording's.** In your database, Beat the Freeze goes public Sat, Dec 12, not Sun, Dec 13.
- **Click-by-click steps for your own database** are in the AD1 doc, under 4.4.

## Committing

The working tree also holds earlier buckets' uncommitted work. AD1's new files are:
- **Server:** `record_references*`, `get_record_references*`, `app_seed_test_support.*`, `migration/app_migrations_test.cpp` and `endpoints/app_public_routes_test.cpp`.
- **UI:** `ui/src/app/core/curation-access/`, `ui/src/app/core/mock/curation-crud-mock*` and `ui/src/app/pages/admin/curation/`.

## Sign-off

- [ ] Approved. *(Ticking it is your go-ahead to commit.)*
