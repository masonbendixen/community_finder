---
Category: Claude
Status: Waiting for review
Stream: Bucket EV3 §8, date and time entry (on master, uncommitted)
Recorded: 12/6/2026
---
# EV3 §8 — Start and end dates and times that follow each other

A recording of §8's walkthrough, a screenshot of every step with what it should show, and what I did and why. Watch the recording and flip through the screenshots; write anything you'd like different under **Anything you'd like different?** The plan and its items are in [[Bucket EV3 — Submission pipeline]], §8.

## The recording

The whole walkthrough, about two and a quarter minutes:
- **Part A:** New Event;
- **Part B:** Edit Event, with an overnight event;
- **Part C:** Submit an event, with two dates;
- **Part D:** Manage Data.

Each step's caption is at the bottom left, and the red dot is the mouse.

![[Claude/Review/media/ev3-dt/ev3-dt-walkthrough.mp4]]

Recorded on 12/6 on the offline demo, with `@honuware/ui` **0.7.0**. The script checks every step against the screen, and all its checks pass: 34 at desktop size, and 35 at phone size (390×844), which also checks the phone's Remove buttons. Only the desktop run is recorded here.

## What I did and why

**Your request (12/5):** the start date beside the end date, then the start time beside the end time; new times default to 10–11 AM; and the end follows the start. Then OQ11–OQ13 (12/6).
- **The layout** (8.2):
	- Both forms that take a start and an end use the same two lines: the curator's event editor (New Event and Edit Event) and Submit an event.
	- It's one shared style, `.date-time-pair`.
	- On a phone the pickers tighten, so "12/23/2026" fits at half the width.
- **New dates start at 10:00 AM – 11:00 AM**, with the dates blank (8.3).
- **The end date follows the start date** (8.4, OQ13):
	- a blank end date takes the start's day;
	- once both are set, moving the start moves the end by the same number of days. A one-day event stays one day, a festival keeps its length, and an overnight event keeps ending the morning after.
- **The end time moves with the start time** (8.5):
	- 10–11 moved to 2 PM ends at 3 PM, and 10–11:30 moved to 3 PM ends at 4:30 PM;
	- past midnight, the end date moves too.
- **"Add another date" copies the times of the row above** (OQ12).
- **Manage Data pairs a table's start and end columns too** (OQ11). That needed a honuware change: a new control, `hw-date-time-pair`, released in `@honuware/ui` 0.7.0.

**Choices I made without asking:**
- **The same date twice with an earlier end time means the next morning** (8.6). The end date now fills in by itself, so a 10 PM – 2 AM night shows the start's date twice. Before, that was refused ("The end must be after the start."). It now gets the "Ends the next day: …" note, as a blank end date always did. Easy to change.
- **Opening an event always shows its end date** (8.7). Beside the start date, a blank one looks unfinished, and the follow rules need a date to move. Easy to change.
- **On a phone, a submit row's × becomes a labelled "Remove date N" button under the row** (8.8). There's no room for the × beside the pickers.
- **Manage Data's time lists step by 20 minutes**, like every honuware time box; CF's own forms step by 15. Changing it is a honuware change.
- **Manage Data pairs columns by name:** the first `start` or `starts` in the name swapped for `end` or `ends`. So `starts_at_us` pairs with `ends_at_us`. It's honuware's rule, so it applies to knottyyoga's tables too.

## Found while recording it

- [x] **On a phone, a date box was too narrow** and showed "12/23/20". The pickers' padding and buttons tighten at 600px and under (8.2).
- [x] **On a phone, the submit row's ×** wrapped onto a line of its own, above the row's note. It's now the **Remove date N** button (8.8).
- [x] **On a phone, Manage Data's Edit page** nested five padded boxes and clipped every field. Fixed in honuware (8.14).
- [x] **Manage Data showed every future time as "just now"**, so no upcoming event showed its date. Fixed in honuware (8.14; Part D, step 1).

## Anything you'd like different?

Write each under its Part, or here. I'll apply them and note what changed, with new screenshots where you can see it.

- [ ] 

## Step by step

Signed in as the demo admin (`admin@communityfinder.local`, `changeme`).

### Part A: New Event (8.2–8.5, OQ13). Admin Dashboard ▸ Review, add, and edit events.

**2. The New Event tab.** Expect "The end follows the start as you pick it." under **When**. Below it, **Start date** and **End date** are empty, and **Start time** 10:00 AM sits beside **End time** 11:00 AM.
![[Claude/Review/media/ev3-dt/desktop-01-A2-new-event.png]]

**3. Start date `12/18/2026`, then Tab.** Expect **End date** 12/18/2026.
![[Claude/Review/media/ev3-dt/desktop-02-A3-end-date-follows.png]]

**4. Start time 2:00 PM.** Expect **End time** 3:00 PM.
![[Claude/Review/media/ev3-dt/desktop-03-A4-start-2pm.png]]

**5. Start time 10:00 AM, End time 11:30 AM, then Start time 3:00 PM.** Expect **End time** 4:30 PM, with the dates unchanged.
![[Claude/Review/media/ev3-dt/desktop-04-A5-start-3pm.png]]

**6. Start time 11:30 PM.** Expect **End time** 1:00 AM, and **End date** 12/19/2026.
![[Claude/Review/media/ev3-dt/desktop-05-A6-past-midnight.png]]

**7. Pick December 23 from Start date's calendar.** Expect **End date** 12/24/2026, still the night after. Every box shows its whole value.
![[Claude/Review/media/ev3-dt/desktop-06-A7-calendar-keeps-distance.png]]

**8. Start time 10:00 AM.** Expect 12/23/2026 – 12/23/2026, 10:00 AM – 11:30 AM. The end moved back 13½ hours with the start.
![[Claude/Review/media/ev3-dt/desktop-07-A8-daytime.png]]

**9. Start date `12/16/2026`.** Expect **End date** 12/16/2026. A one-day event moved a week earlier stays one day.
![[Claude/Review/media/ev3-dt/desktop-08-A9-one-day-moved-earlier.png]]

**10. End date `12/18/2026`, then Start date `12/22/2026`.** Expect **End date** 12/24/2026. The three-day festival keeps its three days.
![[Claude/Review/media/ev3-dt/desktop-09-A10-festival-keeps-length.png]]

### Part B: Edit Event, an overnight event (8.7, OQ13)

**1. Edit Event ▸ find Leather ▸ Leather Night (Approved).** Expect Friday 12/4/2026 beside Saturday 12/5/2026, and 9:00 PM beside 2:00 AM.
![[Claude/Review/media/ev3-dt/desktop-10-B1-leather-night.png]]

**2. Start date `12/11/2026`.** Expect **End date** 12/12/2026, still the Saturday after. The times don't change.
![[Claude/Review/media/ev3-dt/desktop-11-B2-moved-a-week.png]]

**3. Start time 10:00 PM.** Expect **End time** 3:00 AM, with **End date** still on the Saturday. There's no need to save.
![[Claude/Review/media/ev3-dt/desktop-12-B3-start-10pm.png]]

### Part C: Submit an event, two dates (8.3, 8.6, 8.8, OQ12). Events ▸ Submit an event.

**1.** Expect the first date row: no dates, 10:00 AM – 11:00 AM.
![[Claude/Review/media/ev3-dt/desktop-13-C1-submit.png]]

**2. Start date `1/15/2027`, Start time 9:00 PM, End time 2:00 AM.** Expect **End date** 1/15/2027. While you pick, the 9:00 PM start moves the end to 10:00 PM, until you pick 2:00 AM. Under the row: "Ends the next day: Sat, Jan 16, 2:00 AM."
![[Claude/Review/media/ev3-dt/desktop-14-C2-late-night.png]]

**3. Add another date.** Expect a second row with no dates and the times of the row above: 9:00 PM – 2:00 AM. On a phone, a **Remove date 1** and a **Remove date 2** button sit under the rows.
![[Claude/Review/media/ev3-dt/desktop-15-C3-add-another-date.png]]

**4. In the second row, Start date `1/22/2027`.** Expect its **End date** 1/22/2027, and "Ends the next day: Sat, Jan 23, 2:00 AM."
![[Claude/Review/media/ev3-dt/desktop-16-C4-second-date.png]]

**5. In the first row, Start date `1/8/2027`.** Expect that row on 1/8/2027 with "Ends the next day: Sat, Jan 9, 2:00 AM." The second row stays on Jan 22.
![[Claude/Review/media/ev3-dt/desktop-17-C5-rows-on-their-own.png]]

**6. Remove the first row.** Expect one row: 1/22/2027 – 1/22/2027, 9:00 PM – 2:00 AM. There's no need to send it.
![[Claude/Review/media/ev3-dt/desktop-18-C6-removed.png]]

### Part D: Manage Data (OQ11, 8.14). Admin Dashboard ▸ Manage Data ▸ Events.

**1.** Expect Leather Night (103) at "Dec 4, 2026, 9:00 PM" and "Dec 5, 2026, 2:00 AM". The upcoming events show their dates; none says "just now".
![[Claude/Review/media/ev3-dt/desktop-19-D1-events-table.png]]

**2. Leather Night's pencil.** Expect **Starts date** beside **Ends date**, then **Starts time** beside **Ends time**: 12/4/2026 – 12/5/2026, 9:00 PM – 2:00 AM.
![[Claude/Review/media/ev3-dt/desktop-20-D2-paired.png]]

**3. Starts date `12/11/2026`, then Starts time 10:00 PM.** Expect **Ends date** 12/12/2026, and **Ends time** 3:00 AM.
![[Claude/Review/media/ev3-dt/desktop-21-D3-moved.png]]

**4. Update.** Expect Leather Night at "Dec 11, 2026, 10:00 PM" and "Dec 12, 2026, 3:00 AM". The demo keeps the change in memory only.
![[Claude/Review/media/ev3-dt/desktop-22-D4-saved.png]]

**5. New Item, then Starts date `12/18/2026`.** Expect no dates and 10:00 AM – 11:00 AM at first, then **Ends date** 12/18/2026. There's no need to create it.
![[Claude/Review/media/ev3-dt/desktop-23-D5-new-item.png]]

## Gates

On 12/6 (8.15). It's client only, so no C++ changed and there was no Windows or Linux server run.
- **CF `ui\`:** vitest 84 files, 743 passed. Type checks are clean, and all three `ng build`s succeed. With the published `@honuware/ui` 0.7.0, they pass again. (AD1's later run: 846 passed, with this work included.)
- **honuware Karma:** 628 of 631 passed on the shared tree. The 3 failures were the knottyyoga session's developer-tool banner, still in progress then; it has since shipped in 0.7.0. Lint is clean, and `ng build` succeeds.
- **The walkthrough:** 34 of 34 checks at desktop size, and 35 of 35 at phone size.

## Try it yourself

Nothing here needs a server or a database. The offline demo shows all of it: `npx ng serve` in `ui`, then sign in as `admin@communityfinder.local` / `changeme`. Leather Night sits on this weekend's Friday, so your dates differ from the recording's. Click-by-click steps are in the EV3 doc, under 8.11.

## Sign-off

- [ ] Approved. *(Ticking it is your go-ahead to commit.)*
