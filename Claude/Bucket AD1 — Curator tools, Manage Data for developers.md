---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/6/2026
Version: 0.1
tags:
---

# Bucket AD1 — Curator tools, Manage Data for developers

**Track:** AD — Admin portal · **Size:** M · **Streams:** A and B (events and guide curators)
**Needs:** honuware server_components `6908d29` (pushed 12/6) and `@honuware/ui` 0.7.0 (on npm, CF already on it) · CM3 §12.5 and OQ24 (curators in `/admin`). **Feeds:** every bucket whose curators edit data.

# Context

From [[Bucket EV3 — Submission pipeline]] OQ15, decided 12/6. A knottyyoga session changed honuware's server so that Manage Data, the raw table editor, is a developer's tool:

- `GET /api/get_db_schema`, which Manage Data reads, now needs the `manage_data` permission. The admin role doesn't imply it.
- honuware seeds a **Developer** role holding only `manage_data`. Nobody holds it on a new database until the app's seed gives it. Migration `honuware/0006` gives it to every admin of an older database, so nobody loses the page when the pin moves.
- Signed out, `add_item`, `add_item_fetch_primary_key`, `update_item` and `update_user_password` answer 401 before reading the request.
- On the `permissions` table, only an admin adds, deletes or renames a row.
- A new honuware test, `RouteCensusTest.EverySignedOutRouteIsRefusedUnlessPublic`, sends every route signed out and fails on anything but 401 unless the route is on a reviewed public list. It runs in CF's test exe, so CF lists its own public routes.

**Mason's decision (12/6):** "I only want manage data to be a developer hack. If there is anything that curators need it for, let's add that functionality through the admin portal instead of needing manage data to do it."

**What curators use Manage Data for today** (CM3 §12.5, OQ24): curators reach these tables only there.

| Who | Tables | In the admin portal today? |
|---|---|---|
| Events curators (`manage_events`, the `curator` role) | `events`, their category and scene assignments, `event_gallery_photos` | **Yes**, the event editor on `/admin/events` |
| | `event_submissions` | **Yes**, the review queue shows them |
| | `venues` | No: the event editor only picks one |
| | `series`, and its category and scene assignments | No: the event editor only picks one |
| | `categories`, `scene_tags`, `neighborhoods` | No |
| | `event_sources` | No |
| Guide curators (`manage_guide`, no seeded role) | `venues` | No |
| | `venue_profiles`, `organizations`, `places`, `service_listings`, `guide_pages`, their four scene-tag assignment tables, `guide_links` | No: GD2 §6.3 planned the guide's entry "via the admin CRUD editor" |
| Everyone in `/admin` | The feedback queue's "gallery photos" link | Opens Manage Data |

There's no admin-portal way to make a guide curator either: there's no seeded role holding `manage_guide`, and making one needs Manage Data (`roles` and `role_permissions`).

# Scope

**In:**
- Re-pin honuware to `6908d29`, and do what it asks of CF: the Developer role in the seed, the public-route list, and the tests it changes.
- **Manage Data for developers only:** the route takes `ManageDataGuard`, and its tile, header link and the feedback queue's link show only with `manage_data`. The page shows honuware's developer-tool banner.
- **Curator editors in the admin portal** for every table in the "No" rows above: Venues, Series, Lists (categories, scenes, neighborhoods), Event sources, and the Guide (pages, venue profiles, organizations, places, services, with their scenes and links). Each has full CRUD where it's made, photos where the table takes them, and the same permission gates the server already uses.
- A seeded **guide curator** role holding `manage_guide`, with an app migration for existing databases, so an admin makes a guide curator on the Roles page.

**Out:**
- Any server write path beyond the generic CRUD the curators' table grants already allow. The editors use the endpoints the event editor uses.
- Changing what each permission reaches. The table grants stay as they are.
- A Markdown preview for guide pages: a "View page" link opens the real page instead.

# Pin-downs

- **Who holds Developer.**
	- *New database:* the seed gives it to its three admins (Mason, Levi and Caleb), who are the site's developers.
	- *Existing database:* honuware/0006 gives it to every admin when `--migrate` runs. Take it from anyone on the Roles page.
- **Curators lose Manage Data entirely.** The server already refuses them the schema (403), so the client stops offering the page instead of showing a broken one.
- **The editors are one component driven by a description of each table** (`pages/admin/curation/`). Each kind of record gets the same list, form, delete, photos, scene and category checkboxes, and links, so all ten behave the same way.
	- The fields come from CF's own description of each table, not from `get_db_schema`. Labels, hints and choices match the server's table metadata.
	- The choice lists (status, re-check cadence, kind, section, region, coverage, platform, price band) are drop-downs holding exactly the values the server's checks allow.
	- Links to another record (neighborhood, venue) are drop-downs by name.
	- Ids, `created_us` and `updated_us` aren't shown as fields.
	- **"Verified"** is a read-out of the last check plus a "Mark verified now" box, because the hint says to set it only after checking.
	- **Delete** asks for confirmation on the page, and says what else goes with the record, as the server's hints do (a venue's or series' events).
	- A save stamps `updated_us`, which the generic update doesn't.
- **Routes:** `/admin/edit/:kind` (the list), `/admin/edit/:kind/new`, and `/admin/edit/:kind/:id`.
	- *Kinds:* `venues`, `series`, `categories`, `scene-tags`, `neighborhoods`, `event-sources`, `guide-pages`, `venue-profiles`, `organizations`, `places` and `services`.
	- *Guards:* venues take events *or* guide curators, the guide kinds take `manage_guide`, and the rest take `manage_events`. The server checks each table grant on every call anyway.
- **Dashboard tiles**, each shown only to the people who can use it:
	- Venues;
	- Series;
	- Lists (categories, scenes and neighborhoods, as tabs);
	- Event sources;
	- Guide (pages, venue profiles, organizations, places and services, as tabs).
	- Manage Data moves to developers only.
- **A scene's links** (`guide_links.scene_tag_id`) are the guide's. They show on the scene editor only for someone holding `manage_guide`.

# Work items

### 1. Server: the honuware `6908d29` pin

- [x] 1.1 `CMakeLists.txt` `GIT_TAG` → `6908d29af728fcecfaf961c374507c823a11e128`.
- [x] 1.2 **Seed:** `create_database.cpp` `PopulateRoleAssignments` gives the Developer role to the three seeded admins.
- [x] 1.3 **The guide curator role:**
	- `PopulateAppPermissions` adds `guide_curator`, holding only `manage_guide`, looked up by name like `curator`. **Test:** in `create_app_tables_test`.
	- App migration `0001_guide_curator_role` adds it to an existing database, and does nothing when it's there already. **Tests:** both cases.
- [x] 1.4 **Public routes:** `endpoints/app_public_routes_test.cpp` registers CF's reviewed public routes with `RouteCensus::PublicRouteRegistrar`, each with its reason. **Test:** each entry is well formed.
- [x] 1.5 **The tests the pin changes:**
	- `crud_test`: `AdminGetDbSchemaReturnsShape` grants `manage_data`.
	- `EachCuratorsTableListHoldsOnlyTheirOwnTables` becomes two tests. First, curators get 403 from `get_db_schema` and a developer gets 200. Second, each kind of curator's table grants (read through the generic CRUD) still reach their own tables and not the other's.
	- Any test expecting a signed-out 400 from the four routes signs in first.
	- *Done another way, 12/6: the census also caught CF's own admin create-user and reset-password endpoints answering a signed-out caller 400 (they read the body first). They now check sign-in first, as honuware's do, and use `crow::HTTPMethod::Post` (they had the SCREAMING_CASE `POST`). **Test:** `SignedOutIsRefusedBeforeTheBodyIsRead`. Linux, 12/6: 2848 passed.*
- [ ] 1.6 Raise the test-count floor. Run both gates, Windows and Linux, then the strict pinned gate. *(12/6: after the review's fixes, strict pinned Linux 2849 and Windows 2849 passed, and the floor went to 2839. After 3.6, strict pinned Linux 2855 passed and the floor is 2845; Windows is next.)*
- [x] 1.7 *Added 12/6, found while preparing the walkthrough:* `GET /api/curation/record_references/<table>/<id>`, the curator editors' delete check (see 3.6).
	- `business_logic/record_references`: `Curation::CountReferences` gives one count for every foreign key that points at the table, read from the schema, so a table added later is counted with no change. It refuses a table the schema doesn't have.
	- It's gated like a delete: 401 signed out, 403 without write access to the table, 400 for an unknown table.
	- **Tests:** `RecordReferencesTest` (3) and `GetRecordReferencesTest` (3): each curator counts the other's tables.
	- `AssignSeededRole` and `SignInWithSeededRole` moved into the shared test helpers.

### 2. Client: Manage Data for developers

- [x] 2.1 `/admin/tables` takes `ManageDataGuard`. The Manage Data tile and the header link show only with `hasManageData`. **Specs:** the routes, the dashboard and the header.
	- *Done another way, 12/6: CF reads the permission with its own `canManageData`, as it reads `manage_events` and `manage_guide`: a session whose permission list is missing holds none. honuware's `hasManageData` assumes the list is there.*
- [x] 2.2 Manage Data shows `hw-developer-tool-banner`.
- [x] 2.3 The feedback queue's gallery-photo link opens the event's editor (`/admin/events?edit=<id>`), where the gallery lives. **Spec.**
	- *12/6: a series' photo report opens the series editor (`/admin/edit/series/<id>`), which now holds the series' gallery. The email to curators says the same.*
- [x] 2.4 **The offline demo:**
	- the demo admin holds `manage_data` (Developer) and `manage_guide`, as the live seed's admins do;
	- a demo curator account (`curator@communityfinder.local`) shows the curator's view.
	- *12/6: and a demo guide curator (`guide@communityfinder.local`).*

### 3. Client: the curator editors

- [x] 3.1 `pages/admin/curation/curation-kinds.ts`: each kind's table, names, fields, choices, links to other records, scenes and categories, links, photos, and delete warning, plus who may use it. **Spec:** each kind's fields and choices match the server's columns and checks.
- [x] 3.2 `CurationListPage`:
	- the kind's sibling tabs, a search box and "Add …";
	- rows showing the name, a short line and a status chip.
	- **Specs.**
- [x] 3.3 `CurationEditPage`:
	- **the form:** fields by kind, the slug filled in from the name, and "Mark verified now";
	- **saving:** a new record goes to its own page once it's saved, so photos and links can be added;
	- **the extras:** scene and category checkboxes written as assignments, guide links (add, edit, remove), photos;
	- **delete** with an on-page confirmation.
	- **Specs.**
- [x] 3.4 Routes, guards and dashboard tiles. **Specs:** each kind of person sees and reaches only their own.
- [x] 3.5 **The offline demo:** the mock store holds every table the editors use, seeded from the demo's events and guide data.
- [x] 3.6 *Added 12/6, found while preparing the walkthrough:* **the delete check counts on the server.**
	- Every foreign key cascades, so before a delete the editor checks what still uses the record. It used to read each dependent table itself.
	- An events curator can't read the guide's venue profiles, and a guide curator can't read events. So neither could ever delete a venue, even an unused one. The page said "only someone who curates both events and the guide can delete it."
	- Now a new `CurationAccess` seam asks the server for the counts (1.7). It has an HTTP version and an offline one, which counts from the mock schema's foreign keys.
	- A count that fails still blocks the delete: "What uses it couldn't be checked…".
	- **Specs:** the seam's HTTP and mock specs; `countDependents` / `deleteBlocker`.
- [x] 3.7 *Added 12/6, from the walkthrough's screenshots:*
	- the form's fields are top-aligned. A field next to one with a longer hint had grown a taller box: Section beside Slug, and Status beside Re-check cadence on a new guide page.
	- "Add a link" has room above and below. It sat on the first field's label.

### 4. Checks

- [x] 4.1 A thorough code review before any testing, as a picky senior developer. Fix what it finds. *(12/6: two independent reviews, one of the server and one of the client. Fixed:)*
	- **Server:**
		- The admin create-user and reset-password endpoints check `admin_portal` before they read the body, so a signed-in non-admin gets 403 for any body. **Test.**
		- They use the shared `DbSchema::kPermissionAdminPortal`.
		- Migration `0001` refuses a database with no `manage_guide` permission instead of granting nothing. **Test.**
		- The seed-checking helpers are shared by the seed, migration and CRUD tests. The guide-curator test checks the role's description.
		- Stale comments that still sent curators to Manage Data now name the admin portal's editors.
	- **Client:**
		- **Deletes and saves:**
			- A delete is refused while anything that would cascade with the record exists, and the page says what uses it and what to do instead (close it, retire it, move it).
			- A taken slug, or a venue that already has a profile, is caught before saving.
			- Only the columns that changed are written on an edit.
			- A scene or category that fails to save says so, and the page reloads so it shows what was saved.
		- **Checks on what's typed:**
			- Web addresses and video links are checked.
			- An Adult-section page must be 18+.
			- A new guide page's or service's re-check cadence follows its section or health-care box.
		- **Accessibility and layout:**
			- The confirmations are alert dialogs with focus and Escape.
			- The link buttons name their link.
			- Heading levels are right.
			- Back and Cancel are inert while saving.
		- **Where things are edited:** a scene's links moved to Guide ▸ Scene links, since a guide curator can't edit the scene itself.
		- **Robustness:** a stored reference the list didn't load stays on offer.
	- *Follow-ups for honuware, not fixed here:*
		- `hasPermission` assumes the session's permission list is there.
		- `hw-fk-picker` can't clear a nullable reference.
- [ ] 4.2 Tests and builds: CF vitest, the three `ng build`s, and the server on Linux and Windows. *(12/6, after the review and 3.6–3.7: vitest 92 files, 845 tests passed; all three builds succeed, production with its old initial-bundle budget warning; strict pinned Linux 2855 passed. Windows is next.)*
- [ ] 4.3 **Live walkthrough** on a throwaway copy of the database, at desktop and phone sizes, with screenshots and a captioned recording. It covers:
	- the developer and Manage Data;
	- an events curator with no Manage Data, using the new pages;
	- a guide curator;
	- the server refusing a curator the schema.
- [ ] 4.4 **Manual check (Mason):** the steps below, or the recording.

#### 4.4 Manual verification steps

*Written from the walkthrough once it has run.*

# Open Questions

### OQ1 — Anyone but an admin is refused their own photo in the header

**Background:** the header asks for the signed-in person's photo, `/api/get_scaled_photo/people/<their id>/300/300`, on every page.
- For an admin it answers 404 when there's no photo, and the header hides the broken image.
- For anyone else, a member or a curator, the server refuses it with 400 ("people is not an allowed table"). So a non-admin never sees a photo they uploaded, and every page logs a 400.

The walkthrough found this; it isn't AD1's change. The refusal is honuware's generic photo read, which uses the table read allow-list.

**Rec:** in honuware, let a signed-in person read their *own* `people` photo through `get_scaled_photo` (the row id is their person id), with a test. Then re-pin.

**Alternative:** CF's header asks for the photo only for admins. That's simpler, but members lose their own photo in the header.

**What I need from you:** which way, and whether it goes in the next honuware slice.

# Change Log

- **12/6/2026 (v0.1)** — Created from EV3 OQ15, decided 12/6: re-pin honuware to `6908d29`, make Manage Data a developer's tool, and give curators admin-portal editors for everything they used it for.
