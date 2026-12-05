---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/5/2026
Version: 0.1
tags:
---

# CM1 — Manual verification

These are the steps for [[Bucket CM1 — Feedback loops]] §7.4. On 12/5, Claude ran every one of them in Playwright, at desktop (1440×900) and phone (390×844) sizes. The run used a throwaway copy of the database, and a local catcher took all the mail. The bugs it found are fixed (CM1 v0.6), so these steps describe what the screen shows now. The pictures come from that run.

**Phone checks:** use your phone on the same network, or Chrome's device toolbar (F12, then the phone icon, then "iPhone 12 Pro", which is 390×844). Each step below is the same at both sizes unless it says otherwise. Your **account menu** is your first name, at the right of the purple header. It holds My account, My submissions, Your contributions and Logout, and for admins and curators **Admin Dashboard** and **Manage Data** too.

# Before you start

- **Your database needs CM1's tables first.** As of 12/5 your `communityfinder` database has none (no `listing_reports`), so the server's startup check will say the database is older than the build. Run the §7.3 live check first: `communityfinder_database_helper.exe --recreate_database --populate_sample_data`, with `HONUWARE_ALLOW_DESTRUCTIVE=1`. **It wipes the database.** The sample data has the listings these steps name (Queer Craft Fair with its photos, Board Game Night, Neighborhood Health Clinic, Night Owls Book Club).
- **Run the app:** start the server from Visual Studio (port 18081), then `ng serve` in `ui` (port 4201). Open http://localhost:4201.
- **Email is real.** Your dev Gmail sends real mail, and it can land in spam. For the test accounts, use plus-addresses of your own Gmail (`you+riley@…`, `you+casey@…`, `you+gale@…`) so every email comes to you.
- **The other admins get curator email too.** Everyone holding the events or guide permission with a confirmed email gets the queue emails (step 8) and photo-removal emails (step 9). On your database that includes the two other admin accounts. To keep them out of it, run these steps on a copy of the database.
- **Three test accounts.** Register each from the header's **Register**, then click the link in its confirmation email:
	- **Riley**, a member (steps 4–6);
	- **Casey**, who becomes an events curator (step 7);
	- **Gale**, who becomes a guide curator (step 7).
- **Use a private window for "signed out"**, so you stay signed in as admin in the main one.
- **Rate limits.** One visitor can send 5 signed-out reports and 3 photo-removal requests an hour. Restarting the server clears both.
- **Queue emails need the scheduler,** which sends them every five minutes. Without it, send them at once with the test helper, from `server\communityfinder_server\out\build\x64-Debug\src\test_helper`: `communityfinder_test_helper.exe --command=run-job --name=notify_feedback_queue`. It prints what it sent, for example `{"emails_sent":4,"items_told":8,"workers":5}`.

# 1. Report a venue closed, signed out

1. In the private window, open **Guide**, then **Venues**, then a venue whose page ends with "Verified" and a month **before** this one. Step 2 changes that month, so a venue already verified this month shows nothing.
2. At the bottom of the page, under the "Verified …" line, click **Something wrong or out of date? Tell us**.
	- *You'll see:* a card headed "Something wrong with *venue*?", the line "Sign in to follow this report and see our answer. Sent without signing in, it can't be changed or taken back later.", and **What's changed?** with four choices: It's closed, It moved, Something here is wrong or out of date, There's something new.
3. Click **It's closed**.
	- *You'll see:* a **Since when? (optional)** box with a calendar button.
4. Click the calendar button and pick a date earlier this month.
5. Type in **What did you notice?**. In **Your email (optional)**, type an address you can read. The hint under it says "If you'd like to hear back."
6. Click **Send**.
	- *You'll see:* "Thanks. We'll check it." and a **Close** button.

![[cm1-mv-venue-report-phone.png|320]]

**Also try:** click Send with **What did you notice?** empty. You'll get an error. Start typing and the error goes away at once.

# 2. Resolve it, and mark the venue verified

1. In the main window, as admin, open **Admin Dashboard** from your account menu.
	- *You'll see:* a **Feedback** tile, "Reports, tips and claims about listings", with "*N* waiting".
2. Click **Feedback**.
	- *You'll see:* an **Email me about new items** card, then the tabs **Reports & tips** and **Claims**. Under them are the filters **New / Done / Dismissed / All**, a **Members only** switch and an **Add a tip** button.
3. Find your report's card. It shows "Waiting for a look", "It's closed · Venue · Sent *date* · Since *date*", your message, and "Reply to *address*".
4. Click **Resolve**.
	- *You'll see:* a **Notes** box with the hint "What you checked, and what you did. If you let them know, the email carries these words.", then **I checked the facts: mark the listing verified today** (not ticked) and **Let them know** (ticked).
5. Type a note, tick **I checked the facts…**, and click **Resolve it**.
	- *You'll see:* the toast "Resolved. We let them know." The card now says **Done**, and it stays where it is until you reload or change the filter. That's by design.
6. Open the venue's page again. The bottom line now says **Verified** and this month.
7. The reply address gets "About your note on *venue*": "Thanks for telling CommunityFinder about *venue*. We looked into it. We've acted on it. What we found: *your note*."

![[cm1-mv-resolve-phone.png|320]]
![[cm1-mv-verified-desktop.png|640]]

# 3. Send a tip, signed out

1. In the private window, scroll to the footer and click **Tell us what we're missing**.
	- *You'll see:* "Know a bar, a group, a place or a service we don't list?…", then **Know of an event?** "Events go through the event submission form instead, so we can list its date and details.", and a **Your tip** card.
2. Type in **What is it, and where?** and click **Send**.
	- *You'll see:* "Thanks. We'll check it."
3. As admin, it's on Feedback as **A tip**.

# 4. A member's reports

1. Sign in as Riley (private window). Open **Guide**, then **Services**. On a health listing's card (in the sample data, "Neighborhood Health Clinic"), click **Something wrong or out of date? Tell us**.
2. Choose **Something here is wrong or out of date**, type, and click **Send**.
	- *You'll see:* "Thanks. We'll check it. We don't keep reports about health services with your account, so this one won't be under Your contributions."
3. Open an organization (**Guide**, then **Organizations**), report **There's something new**, and Send.
	- *You'll see:* "Thanks. We'll check it. You'll find it under Your contributions."
4. Open **Your contributions** from Riley's account menu.
	- *You'll see:* the organization report, with **Edit** and **Withdraw**. The health report isn't there. The page says "Reports about health services aren't kept with your account, so they don't show here."
5. Click **Edit** and change the kind to **It's closed**. Pick a date, change the message, and click **Save**. The card shows the new kind and date.
6. Click **Withdraw**, then **Keep it**. Nothing changes. Click **Withdraw**, then **Withdraw it**, and the card goes.
7. As admin, the health report's card says **From a member**. Click **Dismiss**: there is **no** "Let them know" box, because no account or address goes with a health report.

# 5. Claim an organization, approve it, and use the owner tools

1. As Riley, open an organization and click **Is this yours? Claim it**.
	- *You'll see:* "Is *name* yours?" and **How are you connected to it?** (I own it, I manage it, I organize it, I work there, Something else). Then **How can we check? Tick any you can do.**, with three boxes, and **Anything else that helps us check (optional)**.
2. Click **Send** with nothing chosen. You'll see the error "How are you connected to it?". Pick **I organize it** and the error goes.
3. Tick **The business can answer your message at its listed contact**, type a note, and click **Send**.
	- *You'll see:* "Thanks. We'll check and email you either way. You'll find it under Your contributions."
4. As admin, go to **Feedback**, then the **Claims** tab. The filters are **Waiting / Approved / Declined / Ended / All**; on a phone they fit on one line. The card shows the listing, "Waiting for a look", "Organization · Claimed *date*", "Riley … (*email*) · I organize it", the ticked ways as a bulleted list, and Riley's note under them.
5. Click **Approve**, type **Notes** (the hint says "What you checked. The email to them carries these words."), and click **Approve it**.
	- *You'll see:* the toast "Approved. We've emailed them."
6. Riley gets "Your claim on *name* is approved": "Hi Riley, We've approved your claim on *name*. From Your contributions you can now send us updates about it, or tell us everything's still right… What we checked: *your notes*."
7. As Riley, open **Your contributions**, then the **Listings you manage** tab. The card says **Approved**, shows "Our note: …", and has **Send an update**, **Everything's still right** and **Stop managing this**.
8. Click **Everything's still right**. Toast: "Thanks. We've noted it's all still right."
9. Click **Send an update**, type in **What changed?**, and click **Send**. Toast: "Sent. We'll take a look and update the listing."
10. As admin, Feedback has two new cards for it, "Everything's still right · Organization" and "An update from the owner · Organization". Each says **From the listing's owner**.

![[cm1-mv-claim-desktop.png|640]]
![[cm1-mv-approve-phone.png|320]]

# 6. Claim a series, and report one of its dates

1. As Riley, open a series (**Events**, then **Recurring**, then a series such as "Board Game Night"). Claim it as in step 5. As admin, approve it.
2. As Riley, on the series page, open one of its **Upcoming dates**. Click **Something wrong or out of date? Tell us**.
	- *You'll see:* the first choice reads **It's cancelled**, not "It's closed". Choosing it shows **no** "Since when?" box, because an event is a single date.
3. Choose **It's cancelled**, type, and click **Send**. You'll see "Thanks. We'll check it. You'll find it under Your contributions."
4. In **Your contributions**, open **Listings you manage**, then the series card, then **Send an update**. There's an **About** list, with **The whole series** and then **Just** *each upcoming date*. Pick a date, type, and click **Send**.
5. As admin, Feedback shows "It's cancelled · Event" and "An update from the owner · Event". Both say **From the listing's owner**.

![[cm1-mv-event-cancelled-phone.png|320]]
![[cm1-mv-about-date-phone.png|320]]

# 7. Each curator sees only their own items

Casey gets the existing **curator** role (events). Gale gets a new **Guide Curator** role (guide).

1. **Make the role.** Open **Manage Data** from your account menu. In the **Table** list, choose **Roles**, then click **New Item**. Enter Name "Guide Curator" and a description, then click **Create**.
	- The page stays on the form, with no message. That's honuware's page. To check that it worked, choose **Roles** in the Table list again: Guide Curator is now a row.
2. **Give it the permission.** On the **Guide Curator** row, click the **Role Permissions** chip, then **New Item**. If **Role** isn't already filled in, pick **Guide Curator**. For **Permission**, type `manage_guide` and pick it. Click **Create**. Back on Role Permissions, the role's list shows "Guide Curator · manage_guide".
3. **Give out the roles.** Open **Admin Dashboard**, then the **Roles & Permissions** tile. Under **Role**, choose **curator**. In **Add a person**, type "casey", pick Casey, and click **Add**. Then choose **Guide Curator** and add Gale the same way.
4. **Casey.** Sign in fresh, in a private window, so the new role takes effect. Open **Admin Dashboard** from Casey's account menu.
	- *You'll see:* the tiles **Events**, **Feedback** ("*N* waiting") and **Manage Data** ("Browse and edit the events tables").
	- On Feedback: event reports, venue reports and tips, but no organization or service reports. The pace card ends "Photo-removal requests still email you at once." **Claims** shows series and venue claims, but no organization or service claims.
5. **Gale.** Sign in fresh. The tiles are **Feedback** and **Manage Data** ("Browse and edit the guide tables").
	- On Feedback: organization, service and venue reports and tips, with no event reports and no photo-removal line. **Claims** shows organization, venue and service claims, and no series claims. A venue belongs to both kinds of curator, so its reports and claims show for both.

![[cm1-mv-role-permission-desktop.png|640]]
![[cm1-mv-curator-dashboard-phone.png|320]]
![[cm1-mv-guide-claims-phone.png|320]]

# 8. Email paces

1. At the top of Feedback, each curator picks a pace under **Email me about new items**: **Each one**, **At most hourly**, **At most daily**, or **Never (I'll check the site)**. Each change shows the toast "Saved."
	- Picking a pace starts it from now, so you won't get a backlog. Neither does a curator the job meets for the first time.
2. Set **Casey** to **Each one** and **Gale** to **Never**. Leave yourself on **At most hourly**.
3. In a private window, send two signed-out reports: one on an event, and one on an organization. Put an address in **Your email (optional)** and use words you'll recognize.
4. Wait up to five minutes for the scheduler, or run the test-helper command from "Before you start".
	- **Casey:** one email per event item, "New on Feedback: Something out of date: *event*", ending "You get these emails for each new item."
	- **You:** one email, "2 new on Feedback", listing both and ending "You get these emails at most once an hour."
	- **Gale:** nothing.
	- **No email** contains the reporter's address or words. Each has only the kind and the listing's name, and an **Open Feedback** link.
5. Send one more event report and run the job again. Casey gets another email. You get nothing until an hour has passed since your last one; after that, a single item reads "New on Feedback: …" and still says "at most once an hour".

# 9. Photo removal

1. In a private window, open an event with photos (in the sample data, "Queer Craft Fair"). Click a photo.
	- *You'll see:* the photo full size, its caption, and under it "2 of 3" and **Ask us to remove this photo**.
2. Click **Ask us to remove this photo**.
	- *You'll see:* "About photo 2 of 3 ("…") on *event*.", **Anything we should know (optional)** and **Your email (optional)**.
3. Type, add an address, and click **Send**. You'll see: "Thanks. Your request has gone to the people who look after this site. If the photo shouldn't be up, we'll take it down."
4. The email arrives **at once**, whatever anyone's pace is, even Never. It goes to the site address and every events curator. The subject is "Photo removal request: *event*", and it gives which photo, their message, the reply address, and where to take the photo down.
5. As admin, Feedback has a card, "Remove a photo · Event", with "Photo: photo 2 of 3 (…)" and "Take the photo down in **the event editor**, then resolve this." Click **the event editor**. The Events page opens on **Edit Event** with that event loaded, and its **Gallery** has a **Remove** button on each photo.
6. Back on Feedback, click **Resolve**, leave **Let them know** ticked, and click **Resolve it**. Toast: "Resolved. We let them know." The requester gets "About your note on *event*".
7. **Also try:**
	- **Ask us to remove a photo**, under the grid. Its box reads "Which photo, and anything we should know", and you have to fill it in.
	- A fourth request within the hour shows "You've sent several requests in the last hour. Please email us at *address* instead."

![[cm1-mv-photo-viewer-phone.png|320]]
![[cm1-mv-photo-queue-phone.png|320]]

# 10. The signed-out switch

1. As admin, open **Admin Dashboard**, then the **Site settings** tile. In the **Feedback** card, turn off **Accept reports and tips from people who aren't signed in**. Click **Save**; the toast says "Saved."
2. In a private window, on any guide page, click **Something wrong or out of date? Tell us**. You'll see only **Sign in to tell us** and **Cancel**. **Tell us what we're missing** shows **Your tip** with **Sign in to tell us**. **Ask us to remove a photo** still opens its form.
3. Click **Sign in to tell us**. It goes to the sign-in page, and after you sign in it brings you back to the page you were on.
4. Turn the switch back on and click **Save**.

![[cm1-mv-sign-in-only-phone.png|320]]
![[cm1-mv-settings-phone.png|320]]

# Things you may notice that are expected

- A decided card stays where it was, showing its new status, until you reload or change the filter.
- The curators' email calls an event report "Reported closed: *event*". The site says "It's cancelled".
- Manage Data's **Create** gives no confirmation (step 7).
- The browser console shows `get_scaled_photo` 400/404 errors for accounts with no profile photo. This predates CM1.
