---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.1
tags:
---

# Bucket EV7 — 18+ events

**Track:** EV — Events engine · **Size:** M · **Stream:** A
**Needs:**
- EV1–EV4 (done): events, series, the public pages, submissions and the past-events window.
- GD3 (done): the 18+ gate, `app-adult-gate`.
- **`PL5 1`:** a slot that can walk the site.

**Feeds:**
- **EV6:** Pan Eros, Club Z and Gallery Erato can be turned on once this ships.
- **EV5:** its "may be 18+" hint sets the flag instead of only leaving a note.
- **GD10 and GD9:** adult events can sit beside the adult pages.
- **RT3 and RT4:** the newsletter and the sitemap leave these events out, by the one rule in pin-down 3.

# Context

The guide can mark a venue, organization, place or page as 18+, and it sits behind a gate. **Events can't.** An approved event shows to everyone on `/events`, the home page and the calendar feeds. So the richest feed EV6 found, Pan Eros's kink and sex-positive classes, has nowhere to go.

Mason settled what they want in EV6 OQ9 (12/7), word for word:

> This is important functionality. We should have in the user profile if the user is 18+ and if they want to see 18+ events as a setting in their profile and then we can put the events in the main calendar and hide them otherwise. This is important enough that we might want to have it be an option on account registration

GD10 says the same thing from its side: adult events "have no 18+ flag yet", and wait for one.

# Status

- **Nothing is built.** `events`, `series` and `event_sources` have no 18+ column (checked 12/22 at `2df4f5f`). The guide's four tables do, and so does the gate.
- **Two phases:** the flag and the gate, then the member's own setting.
- **The conflict EV6 left open is settled** in pin-down 1: the unstored gate stays for signed-out visitors, and a member's choice is saved on their account.
- **It ships off.** 18+ events aren't public anywhere until **List 18+ events** is turned on.
- **Waits on Mason:** counsel's word in RT2's review, then the switch, then Pan Eros ("Your steps"). None of it blocks the build.

# Scope

**In:**
- an 18+ mark on events and series, and a default on event sources;
- who sees such an event, in every place an event appears (the table in pin-down 4);
- the 18+ choice on the submit form, in the ingest door and in the curators' editors;
- a member's setting, "I'm 18 or older and want to see 18+ events";
- the admin switch.

**Out:**
- **age checks of any kind.** This is a person's own word, as the guide's gate is. GD3 OQ1 says to revisit only if Washington passes an age-verification law;
- **the guide's own gate**, which doesn't change. A member's setting doesn't open guide pages;
- a private calendar feed for one member with their 18+ events in it. It needs a secret link per person, so it's a later idea;
- 21+ and "all ages" marks. A 21+ bar night isn't 18+ content; the cost or description says it;
- turning on Pan Eros (EV6's sources, "Your steps").

# Design pin-downs

1. **Two rules that looked opposed, and how they fit.**
	- GD3 OQ1 decided the guide's 18+ answer is kept in `sessionStorage` only: "no persistence, no cookie, no server round-trip". The built gate promises that on screen.
	- EV6 OQ9 asks for "a setting in their profile". A profile setting is stored on the server, against an account.
	- **The reading that honors Mason's answer:** it's the later decision, it's about events, and it's explicit. So **a signed-in member may choose to save it.** GD3's rule was about people who are asked a question while reading, and it stays exactly as it is for them: signed-out visitors, and everyone at the guide's gate.
	- What makes them different is who acts. The gate asks everyone, so it must not keep the answer. The setting is something a member goes and turns on, for a benefit they can see, and can turn off.
	- **The least is stored:** that the member said yes, and when. Never a birth date, never a "no", and never which 18+ events they looked at. Turning it off deletes the row.
	- It isn't shown in the admin user pages or written to a log. A curator can't see who has it on.
2. **What counts as 18+.** The hint in every editor and on the submit form is: "Nudity, sex, kink, or an adult venue's own event. A 21+ bar night or a drag show isn't 18+ by itself."
3. **One rule decides, in one place: `Events::EventMayAppear`** (`business_logic/events/event_visibility.{h,cpp}`). It answers "may this event appear here?" for one event, one place and one viewer.
	- The places are `kList`, `kOwnPage`, `kCalendarFeed`, `kNewsletter`, `kSitemap` and `kShareCard`. It covers everything that decides it: the status (approved, or archived inside the past-events window where the place shows past events), the **List 18+ events** switch, and the 18+ mark.
	- **`RT3 1` (newsletter), `RT4 1` (sitemap and page heads) and any later list call this rule** and never test `adult` or the status themselves. For the calendar feed, the sitemap and the share card an 18+ event is always a no. For the newsletter it's a no unless `RT3 1`'s own setting asks for them.
	- Series have the same rule, `Events::SeriesMayAppear`.
	- An event **is 18+** when `events.adult` is true, or its series' `series.adult` is.
	- `Events::AdultVisibility` has three values: `kHide` (the default everywhere), `kInclude`, and `kGate` (one event or series opened by its link).
	- Every public read in `EventHelper` takes it, and SQL applies it. The default is `kHide`, so a new caller that forgets is safe. `EventMayAppear` picks the value, and a test holds the SQL and the function to the same answer.
4. **Where an event appears, and what happens to an 18+ one** once **List 18+ events** is on:

	| Place | Signed out, or a member with it off | A member with it on (Phase 1) |
	|---|---|---|
	| `/events` list, its filters and "Past events" | Left out. A line says 18+ events are hidden, when any were | Shown, with an "18+" badge |
	| `/events/calendar` | The same | The same |
	| The home page strip | Left out, with no line | Shown with the badge |
	| A guide page's upcoming strip (scene, venue) | Left out, with the line | Shown with the badge |
	| "Recurring events" (`/events/series`) | An 18+ series is left out, with the line | Shown with the badge |
	| An event's or series' own page, from a link | Behind the 18+ gate | Opens |
	| The subscription feed (`/api/events/feed.ics`), filtered or not | Never in it | Never in it: a calendar app isn't signed in |
	| One event's "Add to calendar" file | Works from behind the gate, titled as on the page | Works |
	| Structured data, the description and the share card | None. The title is "18+ event | {site name}", with `noindex` | The same: a crawler never signs in |
	| Photos | Served once the event is public, as adult venues' photos are | The same |
	| "These listed events look similar", after submitting | An 18+ event is left out | Left out |
	| Admin: the review queue, search and editors | Always shown, with the badge | — |

	**With the switch off**, an 18+ event is not public at all: every list omits it with no line, its own page and calendar file answer 404, and its photos aren't served. Curators still see it, and can open its page as a preview the way they do a pending event.
5. **An event's 18+ mark is set when it's created, then belongs to the curator.** In order: what the item says; else the source's **18+ by default**; else whether its venue's guide profile is 18+. A later import never changes it, in either direction.
6. **Answers that differ by person mustn't be shared by a cache.** The list, past, series and detail endpoints send `Cache-Control: private, no-cache`. `feed.ics` keeps its one-hour cache, since it's the same for everyone.
7. **The gate's words change for events.** It says "This event is for people 18 and older" and takes a decliner back to `/events`. It keeps its promise that the answer isn't sent anywhere, which stays true. A yes at either gate counts for both until the tab closes, since it's one stored key today (`cf_adult_ok`).
8. **How this fits with the terms and the minimum age** ([[Bucket RT2 — Trust & legal pages]], `RT2 1`). They're two separate answers, and either can be built first.
	- `RT2 1` asks "I'm {minimum_age} or older" to **have an account that sends things in**, and keeps it with the version of the terms. This setting says "and **I want to see** 18+ events". Being old enough isn't the same as wanting them.
	- **Neither stands in for the other.** Agreeing to the terms never turns 18+ events on. Turning them on never counts as agreeing to the terms. Neither reads the other's table, so a minimum age set below 18 can't let someone into 18+ events.
	- The setting's words are the same whether or not someone has agreed to the terms. It isn't behind `TERMS_REQUIRED`, because it's about reading, not sending something in.
	- Both add one line under the form on `/register`. Whichever merges first makes our page around `RegisterComponent`; the second adds its line to that page. With both on, the terms line comes first.

# Implementation plan

### Phase 1 — 18+ events

**Touches:** repos: communityfinder · hot files: create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), make_app_tables.cpp (adds), app.routes.ts · migration: app · depends on: PL5 1

An 18+ flag on events and series with the guide's gate in front of them, and a choice saved on the account to see them. It ships switched off.

Build the slices in this order, and commit each once its own tests pass:
1. The 18+ flag and gate
2. "I'm 18 or older" on the account

#### Slice 1 — The 18+ flag and gate
A curator can mark an event, a series or a whole source as 18+. Until an admin turns on **List 18+ events** (Site settings, off by default), such events aren't public. Once it's on, they stay out of every list and feed, and someone with the link gets the 18+ gate first.

#### 1.1 Schema
- [x] `events.adult`, `series.adult` and `event_sources.default_adult`: BOOLEAN NOT NULL DEFAULT false, with constants beside the others in `db_schema/`. *As built:* the constants are `kEventsAdult`, `kSeriesAdult` and `kEventSourcesDefaultAdult` (`40783c7`).
- [x] An idempotent app migration adds all three. Existing rows become false. It doesn't guess from the venue. *As built:* migration `0002_adult_events` (`40783c7`).
- [x] `create_app_tables.cpp`: admin labels "18+" and, on sources, "18+ by default". *As built:* the labels, each with a hint (`40783c7`).
- [x] Tests: the defaults, and the migration run twice on a database made without the columns. *As built:* in `make_database_info_test`, `create_app_tables_test` and `app_migrations_test` (`40783c7`).

#### 1.2 Table helpers
- [x] `Events`, `Series` and `EventSources` read and write the columns. An update that doesn't mention `adult` leaves it alone. *As built:* as planned (`40783c7`).
- [x] Every public event and series query takes `AdultVisibility` and applies pin-down 3's rule in SQL, so limits and paging count only what's shown. Default `kHide`. *As built:* `AdultVisibility` lives in `sql_util/table_helpers/adult_visibility.h`; a list given `kGate` treats it as `kHide` (`40783c7`).
- [x] Tests: an 18+ event; a plain event in an 18+ series; an 18+ event in a plain series; a page of results that's full although 18+ events fell inside it. *As built:* in `events_test`, `series_test` and `event_sources_test` (`40783c7`).

#### 1.3 Business logic
- [x] `event_visibility.{h,cpp}`: `Events::EventMayAppear(event, place, viewer, settings)` and `Events::SeriesMayAppear`, as pin-down 3 says. Existing public reads, `IsPhotoRowPublic` and the calendar files go through it. Its header says that a new list, feed or email must too. *As built:* `AdultVisibilityFor(place, viewer, settings)` picks the visibility the reads take; both rules also take a visibility directly (`40783c7`).
- [x] `PublicEvent` and the public series carry `adult`, the combined value. *As built:* as planned; the curators' search carries it too (`40783c7`).
- [x] `adult_event_settings` (`LoadAdultEventSettings`, `SaveAdultEventSettings`): `adult_events_listed`, default **false**. A missing or bad value reads as false. *As built:* as planned (`40783c7`).
- [x] `EventHelper`'s reads follow pin-down 4: upcoming, past, feed, series list, series detail, event detail and the curators' search. A list's result has `adult_hidden`: true only when the switch is on and at least one event was left out for being 18+ under the same filters. *As built:* as planned; the event and series details also carry `gated`, so the server decides whether the page asks (`40783c7`).
- [x] An 18+ series' own page returns its dates, since the page is gated. A plain series' page leaves out its 18+ dates and sets `adult_hidden`. *As built:* as planned (`40783c7`).
- [x] Ingest: `IngestItem` gains optional `adult`, and creation follows pin-down 5. Re-imports leave it alone. *As built:* as planned; `IsAdultVenue` reads the venue's guide profile (`40783c7`).
- [x] Submissions: `SubmissionRequest` gains `adult`, copied to each date's event. A submission at an 18+ venue is marked even if the box wasn't ticked. The submitter's duplicate hints leave out 18+ events; the curators' hints keep them. *As built:* as planned; the member's own list of dates returns `adult` (`40783c7`).
- [x] `Events::IsPhotoRowPublic`: an 18+ event's photo and gallery are public only while the switch is on, and so are an 18+ series'. *As built:* as planned; it reads the switch each time, so it now takes the secrets helper (`40783c7`).
- [x] `populate_sample_data`: one new approved 18+ event, "Rope Basics Workshop", at Iron & Oak, two weeks out. "Leather Night" at the same venue states that it isn't 18+. *As built:* as planned (`40783c7`).
- [x] Tests: `EventMayAppear` for every place, status, mark and switch, and the SQL agreeing with it; each row of pin-down 4's table with the switch on and off; `adult_hidden` true, false, and false with the switch off; each step of pin-down 5; a re-import after a curator cleared the mark; the duplicate hints; the photo rule; the sample data's counts. *As built:* in the test beside each file (`40783c7`).

#### 1.4 Endpoints
- [x] `/api/events/upcoming`, `/past`, `/<int>`, `/api/event_series` and `/api/event_series/<string>` return `adult` per item and `adult_hidden` per list, and send `Cache-Control: private, no-cache`. *As built:* as planned; the two detail routes send the same header (`40783c7`).
- [x] `/api/events/<int>` and `/api/events/<int>/ical`: 404 for an 18+ event while the switch is off, except the detail for someone who manages events. `/api/events/feed.ics` never has one. *As built:* as planned; a curator can also open an 18+ series' page with the switch off (`40783c7`).
- [x] `POST /api/event_submissions` and `POST /api/admin/ingest_events` accept an optional `adult`. *As built:* as planned (`40783c7`).
- [x] `GET` and `PUT /api/admin/adult_event_settings`, administrators only (401 signed out, 403 for a curator), anchored and in the permission matrix. *As built:* `admin_adult_event_settings.{h,cpp}` (`40783c7`).
- [x] `/api/events/settings` also returns `adult_events_listed`, so the submit form and the pages can word themselves. *As built:* as planned (`40783c7`).

#### 1.5 UI
- [x] An "18+" badge (words, not only color) on `event-row`, calendar entries, series rows, the event and series pages, the review queue, and "My submissions". *As built:* `app-adult-badge`; also on the home and guide strips and the curators' event finder (`731e6c8`).
- [x] `event-detail` and `series-detail` wrap their body in `app-adult-gate`. The gate takes its words and its way back as inputs, with today's guide wording as the default, so no guide page changes. *As built:* the inputs are `heading`, `message` and `backPath` (`731e6c8`).
- [x] The line "18+ events are hidden." under the lists, the calendar, the series index and the guide strips, when `adult_hidden` is true. A guide strip with nothing else to show says the line instead of "Nothing on the calendar here in the next six weeks." *As built:* `app-adult-hidden-note` (`731e6c8`).
- [x] The page head for an 18+ event or series: the title is "18+ event | {site name}" (or "18+ series | {site name}"), honuware's form, with `<meta name="robots" content="noindex">` and no description, share tags, image or structured data. It's the same before and after the gate, and the next page clears it. *As built:* `RT4 1` hasn't merged, so it's `PageMeta.setAdultPage`; it sets no canonical address either (`731e6c8`).
	- Use whichever is there. If `RT4 1` hasn't merged, this goes in `PageMeta` (`core/utils/page-meta.ts`), for these two titles only. If it has, `PageMeta` is gone: the server's page tags already treat a row whose `adult` is true this way, so switch them, and the site index, to `EventMayAppear` and `SeriesMayAppear`, and add no head code in the browser.
- [x] The event editor, the series editor and the submit form gain a checkbox, **This is an 18+ event** (**This is an 18+ series**), with pin-down 2's hint. The event source editor gains **18+ by default**, with the hint "New events from here start as 18+." *As built:* as planned (`731e6c8`).
- [x] With the switch off, the submit form's hint adds "We aren't listing 18+ events yet, so it may wait." *As built:* as planned (`731e6c8`).
- [x] An **18+ events** card on Site settings (`/admin/settings`): the **List 18+ events** checkbox and the sentence "When this is off, events marked 18+ aren't public anywhere." *As built:* `app-adult-event-settings-card`, with a **Save** button like the cards beside it (`731e6c8`).
- [x] The offline mock has the sample 18+ event and honors the switch. Specs: the badge, the gate on both pages, the line, the head tags set and cleared, each editor's checkbox, the card. *As built:* as planned; the mock's switch starts off, as the server's does (`731e6c8`).

#### Slice 2 — "I'm 18 or older" on the account
A signed-in member can turn on "I'm 18 or older and want to see 18+ events" in My Account. From then on, 18+ events are in their calendar and lists with a badge, and open without the gate. Turning it off hides them again and deletes the record. It's offered only while **List 18+ events** is on.

#### 1.6 Schema
- [x] New table `adult_event_opt_ins` (`db_schema/adult_event_opt_ins.{h,cpp}`): `id`; `person_id`, FK to `people`, UNIQUE, ON DELETE CASCADE; `created_us`. A row means yes. There's no other column. *As built:* as planned (`667a2cd`).
- [x] An idempotent app migration makes it. It's in the creation order, and **not** in any admin table list, so Manage Data doesn't show it. *As built:* in the same migration as 1.1, `0002_adult_events`. The curators' delete check (`record_references`) leaves the table out too, since it would have shown who has a row (`667a2cd`).
- [x] Tests: one row per person; deleting the person deletes it; it's absent from the admin lists; the migration run twice. *As built:* as planned; one test also asks for the table as an administrator and is refused (`667a2cd`).

#### 1.7 Table helpers
- [x] `AdultEventOptIns`: `Has(personId)`, `Add(personId)` (a second call changes nothing) and `Remove(personId)`. Tests for each. *As built:* as planned (`667a2cd`).

#### 1.8 Business logic
- [x] `ResolveAdultVisibility(transaction, session, settings)`: `kInclude` only when the switch is on, the person is signed in, and their row exists. Otherwise `kHide` for lists and `kGate` for one event or series. The endpoints from 1.4 use it. *As built:* in `event_preferences.{h,cpp}`; it also takes the place, which says whether the answer is `kHide` or `kGate` (`667a2cd`).
- [x] Turning the switch off hides 18+ events from members too, and keeps their rows for when it's back on. *As built:* as planned (`667a2cd`).
- [x] Merging two accounts keeps a yes if the account being kept has it, and otherwise drops it. If honuware's person merge isn't in the pin yet, note it in the code beside the table for `PL5 3`. *As built:* honuware's person merge isn't in the pin (`6a252e5`), so it's a comment in `db_schema/adult_event_opt_ins.h` (`667a2cd`).
- [x] If `RT2 1` has merged, add this table to its rules for data about a person: deleted with the account, and in the member's download. Its test fails without a rule. If it hasn't, its own test will ask for one. *As built:* `RT2 1` hasn't merged, so there was no rule to add (`667a2cd`).
- [x] No log line names the person or the choice. *As built:* nothing in this code writes to the log (`667a2cd`).
- [x] Tests: the four combinations of switch and row; signed out; an expired session reads as signed out. *As built:* in `event_preferences_test`, through the routes (`667a2cd`).

#### 1.9 Endpoints
- [x] `GET` and `PUT /api/event_preferences`, signed-in people only, always about the caller: `{"show_adult_events": true, "available": true}`. `available` is the switch. *As built:* sent with `Cache-Control: private, no-store` (`667a2cd`).
	- 401 signed out. A `person_id` in the body is ignored.
	- `PUT` with `true` while the switch is off is 409, "18+ events aren't listed here right now." `false` always works.
- [x] Anchored and in the permission matrix as signed-in access. Tests include one person's setting not affecting another's. *As built:* as planned (`667a2cd`).

#### 1.10 UI
- [x] An **18+ events** card on My Account (`/account`), shown when `available` is true or the person has it on: the checkbox **I'm 18 or older and want to see 18+ events**, and under it "This is saved on your account so you don't have to say it again. We store only that you turned it on. Turn it off and it's deleted." It saves on its own, not with the profile form, and shows "Saved" or "That didn't save. Please try again." *As built:* `app-adult-events-card`; a 409 shows the server's sentence instead of "That didn't save." (`667a2cd`).
- [x] "18+ events are hidden." gains, for a member, a link **Show them** to the card, and for a signed-out visitor, "Members can turn them on." with a sign-in link that comes back. *As built:* the first links to `/account#adult-events` (`667a2cd`).
- [x] The gate shows a signed-in member "Turn on 18+ events in My Account to skip this." *As built:* as planned; nothing extra for a signed-out visitor (`667a2cd`).
- [x] A member with it on passes the event and series gates with no question. The guide's gate still asks. *As built:* the server sends `gated: false` (`667a2cd`).
- [x] Registration: `/register` is a small page of ours around the library's `RegisterComponent`. If `RT2 1` has already made one, use it and put this line after its terms line; if not, make it. While `available` for visitors (`adult_events_listed` from `/api/events/settings`), it shows under the form: "18 or older? Once you've signed in, you can turn on 18+ events in My Account." Nothing is asked or stored there. *As built:* `RT2 1` hasn't made one, so it's `pages/register/register.ts` (`667a2cd`).
- [x] After signing out, no 18+ event is left on screen or in memory. *As built:* the app builds the page again when a member signs out on home, an events page or the guide. The submit form is left alone, so what's typed isn't lost (`667a2cd`).
- [x] The mock store keeps the setting. Specs: the card's states, the 409, the links, the gate skipped for events and not for the guide, the registration note shown and hidden. *As built:* as planned (`667a2cd`).

#### 1.11 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

**Slice 1: The 18+ flag and gate.** On a blank slot database. First run the test helper's `populate_sample_data`. Mason's window is signed in as the first seeded administrator. A second, private window stays signed out.

**Part A: off, so nobody sees it**
- A1. In the signed-out window, open `/events` and look two weeks ahead.
  - Expect: "Rope Basics Workshop" isn't there, and nothing says that anything is hidden.
- A2. In Mason's window, open `/admin/events`, choose **Edit Event**, find "Rope Basics Workshop" with the search, pick it, and click **View page**.
  - Expect: Its page opens for Mason, with an **18+** badge.
- A3. Copy that address into the signed-out window.
  - Expect: The page says the event wasn't found.
**Part B: turning it on**
- B1. In Mason's window, open `/admin/settings`, tick **List 18+ events** in the **18+ events** card, and save.
  - Expect: The card says it's saved.
- B2. In the signed-out window, reload `/events`.
  - Expect: "Rope Basics Workshop" still isn't listed, and a line says "18+ events are hidden."
- B3. Open `/events/calendar`, at the month two weeks from now, and the home page.
  - Expect: Neither shows "Rope Basics Workshop".
- B4. Open the event's address again.
  - Expect: A page says this event is for people 18 and older, with **I'm 18 or older** and **Take me back**.
  - Expect: The browser tab starts "18+ event", and doesn't have the event's name.
- B5. Click **Take me back**.
  - Expect: You're on `/events`.
- B6. Open the address again and click **I'm 18 or older**.
  - Expect: The event's page opens, with **Add to calendar**.
**Part C: marking things 18+**
- C1. In Mason's window, open `/admin/edit/series`, open "Bear Happy Hour", tick **This is an 18+ series**, and click **Save changes**. In a new signed-out private window, open `/events/series`.
  - Expect: "Bear Happy Hour" isn't listed.
- C2. In Mason's window, open `/events/submit`. Fill in the title "Leather Social Mixer", a date next week at 7:00 PM, **Somewhere else** with "The back room at Pike Hall", and a description; tick **This is an 18+ event** and the box saying it's accurate; click **Send for review**. Then open `/admin/events`.
  - Expect: It's waiting for review with an **18+** badge.
- C3. Approve it, and reload `/events` in the signed-out window.
  - Expect: It isn't listed.
**Part D: at phone size (390×844)**
- D1. In a new signed-out private window, open the workshop's address.
  - Expect: The gate's text and both buttons fit with no sideways scrolling.

**Slice 2: "I'm 18 or older" on the account.** On a blank slot database with the test helper's `populate_sample_data`. Mason's window is signed in as the first seeded administrator, and Ari's window as the second. A third, private window stays signed out. In Mason's window, turn on **List 18+ events** in `/admin/settings`.

**Part E: turning it on**
- E1. In Ari's window, open `/events` and look two weeks ahead.
  - Expect: "Rope Basics Workshop" isn't listed. "18+ events are hidden." has a **Show them** link.
- E2. Click **Show them**, and tick **I'm 18 or older and want to see 18+ events**.
  - Expect: The card says "Saved" and explains what's stored.
- E3. Open `/events`, then `/events/calendar` at the month two weeks from now.
  - Expect: Both show "Rope Basics Workshop" with an **18+** badge.
- E4. Open it.
  - Expect: Its page opens with no question first.
- E5. Open the guide's page for Iron & Oak.
  - Expect: The guide's 18+ gate still asks.
**Part F: only Ari's**
- F1. In Mason's window, reload `/events`.
  - Expect: "Rope Basics Workshop" isn't listed.
- F2. In the signed-out window, open `/events`.
  - Expect: It isn't listed, and the line offers signing in.
- F3. Open `/register`.
  - Expect: A line under the form says you can turn on 18+ events in My Account once you've signed in.
**Part G: turning it off**
- G1. In Ari's window, open `/account`, untick the box, then open `/events`.
  - Expect: "Rope Basics Workshop" is gone from the list.
- G2. In Mason's window, turn **List 18+ events** off. In Ari's window, reload `/account`.
  - Expect: The **18+ events** card is gone.
**Part H: at phone size (390×844)**
- H1. In Mason's window, turn the switch on again. In Ari's window, open `/account`.
  - Expect: The card's checkbox and text fit with no sideways scrolling.

#### 1.12 Decisions
- 18+ events aren't public until an admin says so (setting: `adult_events_listed`, default off).
- A signed-out visitor never sees an 18+ event in a list, only through its link and the gate (setting: none, Mason's answer in EV6 OQ9).
- An event at an 18+ venue starts as 18+ when it's imported or submitted, and a curator can clear it (setting: `event_sources.default_adult`, default off, for a whole source).
- In the event editor the box isn't ticked for you at an 18+ venue, because the curator is looking at it (setting: none, an engineering choice).
- The choice is saved only when a member turns it on, and deleted when they turn it off (setting: none, pin-down 1).
- It's offered only while 18+ events are listed (setting: `adult_events_listed`, default off).
- Registration points to the setting instead of adding a box to the form. The library's register form has no place for one, and the account doesn't exist until its email is confirmed, so the answer would have to be parked somewhere first. `RT2 1` handles its terms the same way (setting: none, an engineering choice).
- This choice and `RT2 1`'s terms and minimum age are kept apart, and neither waits for the other (setting: none, pin-down 8).
- The setting doesn't open the guide's gate, because Mason's answer is about events and GD3 OQ1 still covers the guide (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `communityfinder_tests --gtest_filter=*Adult*:*EventVisibility*:*EventHelper*:*SubmissionHelper*:*PhotoVisibility*:*PopulateSampleData*:*IcsFeed*` passes. The tests cover every row of pin-down 4 with the switch on and off, and pin-down 5's order.
- C3 *(judge, hard)* Slice 1: No public response, page head, calendar feed or photo gives a signed-out visitor an 18+ event's name or details with the switch off. With it on, only the event's or series' own address does, and its page shows the gate first. Every read of events in the code was checked, not only the ones listed here, and each goes through `EventMayAppear` or the visibility it picks.
- C4 *(judge)* Slice 1: The guide's gated pages behave and read exactly as before.
- C5 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*` passes
- C6 *(command)* Slice 2: `communityfinder_tests --gtest_filter=*AdultEventOptIns*:*AdultVisibility*:*EventPreferences*:*EventHelper*` passes. The tests cover the lists in 1.8 and 1.9.
- C7 *(judge, hard)* Slice 2: The choice can be read or changed only by the person it belongs to. It's in no admin page, log line, URL or shared cache, and turning it off leaves no record of it.
- C8 *(judge)* Slice 2: For a signed-out visitor nothing about 18+ is sent to the server or kept past the tab, on events or in the guide.
- C9 *(command)* The latest walkthrough run's Expects all held.
- C10 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

**Completed 12/23/2026** (CF EV7 1 18+ events, merged as `e9d6257`; [the work item's note](obsidian://open?vault=Agent%20Work&file=CF%20EV7%201%2018%2B%20events) has the screenshots and recording for a month):
- Built:
  - 1.1 to 1.4: events and series can be marked 18+, and nothing marked 18+ is public while the admin's **List 18+ events** switch is off (it starts off)
  - 1.5: an **18+** mark, a question before an 18+ page opens, "18+ events are hidden." under the lists, and checkboxes to mark things 18+
  - 1.6 to 1.10: a member can say once on **My Account** that they're 18 or older, and take it back
  - Replies to reports and claims, and their emails, don't name an 18+ event the site isn't showing
  - 1.11: the walkthrough's steps now name every click
  - Fixes from Break it: My submissions and the approval email no longer call a hidden 18+ date listed, and keyboard users keep their place at the gate and the My Account box
  - Fix found by the walkthrough: on the month calendar a long title cut off the 18+ mark, which now comes before the title
- Choices made without asking:
  - On the month calendar the 18+ mark comes before the title, so a narrow day never cuts it off (setting: none, an engineering choice)
  - The 18+ mark is also on the home strip, the guide strips and the curators' event finder (setting: none, an engineering choice)
  - The **List 18+ events** card has a **Save** button, like the cards beside it (setting: none, an engineering choice)
  - If the site stops listing 18+ events while My Account is open, the card says "18+ events aren't listed here right now." (setting: none, an engineering choice)
- Code review:
  - A curator's preview of an approved 18+ event looked public while the switch was off: fixed
  - "18+ events are hidden." ignored the upcoming list's filters: fixed
  - The calendar said it for 18+ events already over: fixed
  - A plain series' page never said its 18+ dates were left out: fixed
  - An 18+ series' page offered a calendar feed that was always empty: fixed
  - The review queue didn't mark events that are 18+ through their series: fixed
  - A claimant was told a hidden 18+ listing had been removed: fixed
- Your tweaks: none.
- Gates on the merged tree:
  - CommunityFinder Linux (pinned 062db2e): 4275 passed
  - CommunityFinder ui Linux: 949 passed

# Your steps

1. **Add this to counsel's list for RT2:** a member can save "I'm 18 or older and want to see 18+ events" on their account. We store that one yes and its date. Does the privacy policy's draft wording cover it, and is anything more needed under Washington's health-data law?
2. **Turn on List 18+ events** in Site settings when you're happy with the answer.
3. **Then turn on Pan Eros** (with **18+ by default** ticked, and "Retail Hours" left out) and **Club Z**, in Event sources.

# Open Questions

None. The one EV6 left for this bucket, whether a saved setting reverses GD3 OQ1, is settled in pin-down 1 from Mason's own answer. If you read it differently, say so there: only slice 2 would change.

# Change Log

- **12/22/2026, later** — Regrouped into fewer, larger phases, as Mason asked: 2 became 1. The requirements didn't change. Entries below use the old phase numbers.
- **12/22/2026 (v0.1)** — First draft, from Mason's answer to EV6 OQ9, GD10's note, GD3 OQ1 and the built gate. Two phases. It settles the conflict between a saved setting and the unstored gate, and lists every place an event appears.
