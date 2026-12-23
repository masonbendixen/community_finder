---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.1
tags:
---

# Bucket RT2 — Trust & legal pages

**Track:** RT — Reach & trust · **Size:** M–L · **Stream:** C · **Needs:** [[Bucket PL5 — Pipeline readiness]] (Phase 1 and Phase 3). **Feeds:** launch (outline M3), CM2, CM4, RT3 and GD10, which all wait on these pages or on the counsel review.

# Context

The site has no About page, no listing policy, no privacy policy and no terms. People can already make accounts, submit events, report listings and claim them. There's also no way for a member to get a copy of their data or delete their account. An administrator can delete a person in Manage Users, but that leaves traces behind and also deletes the person's reports.

This bucket adds six pages an administrator can edit, a record of who agreed to which terms, and a page where a member downloads or deletes their data. It holds first drafts of all six texts, and one numbered list of questions for a lawyer.

**The texts are drafts written by Claude. They aren't legal advice, and none is public until Mason publishes it.**

# Status

- **Built already:** accounts, submissions, reports, claims, and the cleanup jobs the privacy text describes.
- **Not in any honuware version:** account deletion, a data download, or a way to make a person anonymous. I looked in the pinned `6a252e5`, in `master` at `29ad0cc`, in Knotty Yoga and in `@honuware/ui`. What newer honuware does have is person merge, whose way of finding every column that points at a person is the pattern for Phase 1.
- **Left:** one phase in two slices.
- **Waits on Mason:** reading and publishing the texts, the counsel review, and turning on **Ask members to agree to the terms**. The build waits on none of them. See [[#Your steps]].

# Scope

**In:** the six pages, their editor and footer links; agreeing to the terms, with the version recorded; the minimum age; asking again after a material change; download and delete my data; the counsel question list.

**Out:**
- "I'm 18 or older" on the account, and gating 18+ events ([[Bucket EV7 — 18+ events]]). See pin-down 5.
- The rules inside crews (CM4 §8 adds to these pages), and a newsletter's own unsubscribe (RT3).
- A cookie banner. The site sets only the cookies signing in needs, and has no ads or trackers. If that changes, this changes.
- Deleting data from old backups on request ([[Bucket PL3 — Ops hardening]] sets how long backups last).

# Design pin-downs

1. **Pages are data.** An administrator edits them in the site. A published version never changes; an edit makes a new one, and old versions stay readable. This copies Knotty Yoga's `waiver_versions`.
2. **Nothing publishes itself.** The seed puts each text in as a draft. Until one is published, its address says the page isn't ready and the footer doesn't link it.
3. **Agreeing happens at the first sign-in, not inside the register form.** honuware's register endpoint gives the app no part of the request, and `hw-register` has no place for a checkbox. So the register page says what you'll be asked, and the first sign-in asks it. That also covers accounts made by an administrator, accounts that existed before, and Google or Microsoft sign-ins later. Browsing never asks.
4. **The server enforces it.** With the setting on, a member who hasn't agreed can browse and sign out, but can't submit, report while signed in, or claim. Reports sent while signed out don't ask.
5. **Two different ages.** The minimum age here is for having an account (default 18). EV7's "I'm 18 or older" is about seeing 18+ events. The two are separate answers: agreeing to the terms never switches 18+ events on (EV7 pin-down 8).
6. **Deleting is real.** Rows about the person go. Rows the site needs lose their link to the person and any personal text. A test fails when a new column points at a person and has no rule.

## Every place that points at a person

| Table and columns | On deletion | Why |
|---|---|---|
| `people` (name, email, password hash) | Delete the row, last | It's the account |
| `sessions`, `device_tokens`, `email_verifications`, `password_reset_tokens`, `role_assignments` | Delete (they go with the person's row) | No use without the account |
| `person_external_logins`; `external_login_codes` with the same email | Delete | Same. Newer honuware only |
| The profile photo (`table_item_photos` for `people`) | Delete through `DeletePhotoForItem` | It isn't a foreign key, so nothing removes it by itself |
| `login_attempts` with the same email | Delete | Holds the email and the IP address |
| `auth_events` for the person, or whose detail names the email | Keep the kind and time; blank the person, IP address, browser and detail | The count of sign-ins and lockouts stays useful for security. The person isn't needed |
| `person_merges` naming the person | Keep the row; blank the names and email | It records an administrator's action |
| `idempotency_keys` | Leave | They expire and a job removes them |
| `terms_agreements` | Delete | Proof isn't needed once the account is gone (counsel question 6) |
| `event_submissions`, waiting for review | Withdraw through `SubmissionHelper`, then as the next row | The person can't answer questions about it |
| `event_submissions`, decided | Keep; `submitted_by_person_id` = 0, blank `submitter_note` and `message_to_submitter` | The table's own comment says deleting an account must not delete its events |
| `events` (`created_by_person_id`, `reviewed_by_person_id`) | Keep; blank the person | Public listings, no personal text |
| `listing_reports.person_id` | Keep; blank the person and `reply_email` **before** the person's row goes | Its foreign key would delete the report, and a report that a clinic closed still matters. The message goes with `feedback_keep_days` |
| `listing_reports.reviewed_by_person_id`, `listing_claims.reviewed_by_person_id` | Keep; blank the person | A curator's decision stands |
| `listing_claims.person_id` | Delete | A claim is only about that person and the listing |
| `feedback_email_paces` | Delete | A personal setting |
| `event_gallery_photos.consent_confirmed_by_person_id` | Keep; set to 0 | The record that consent was confirmed stays |
| `trust_page_versions.created_by_person_id` | Keep; blank the person | The site's own text |
| `admin_alerts`, `work_items` | Leave | Site records. The build checks whether either holds a member's email, and adds a rule if so |

# The page texts

Tokens in braces are filled in by the server: `{site_name}`, `{contact}`, `{minimum_age}`, `{feedback_keep_days}`, `{published_date}`. `{contact}` is a mail link when the site has a contact address, and otherwise a link to the feedback form at `/tips`.

## About

```markdown
{site_name} is a guide to gay life in Seattle and King County: what's on, where people go, and which groups are worth showing up to.

Seattle has a reputation for being friendly and hard to get to know. The fix most of us found was a regular thing: a league, a chorus, a run club, a bar on the same night each week. This site is here to make that easier to find.

**Who runs it.** Founded and funded by Mason Bendixen and Knotty Yoga, a yoga studio. Knotty Yoga appears here under the same rules as everyone else. [How we choose listings](/about/listing-policy) says what those rules are.

**How it's made.** People here read, check and choose what goes up. Software helps gather event listings and draft some pages, and a person approves them before they're public.

**What we'd like from you.** Tell us when something is wrong, closed or missing. Every listing has a **Something wrong?** link, and there's [a form for everything else](/tips).

**What we can't do.** We're a directory, not a clinic, a lawyer or a crisis line. If you're in crisis, call or text 988 any time.
```

## Listing policy

```markdown
**Listings are free, and nobody can buy one.** We list events, places, groups and services because we think gay men in King County would want to know about them.

**What gets in.** It's in or near King County. It's for gay men, or clearly welcomes us. It's real, current, and we can check it. We leave out anything that's closed, unsafe, or misleading about what it is.

**Money.** If we ever sell advertising, it will be labeled as advertising. Paying will never add a listing, remove one, or move it up.

**Our own interests.** This site is founded and funded by Mason Bendixen and Knotty Yoga. Knotty Yoga is listed under the same rules. We don't rank our own businesses.

**Adult places.** Saunas, clubs and other adult places are part of gay life here. We list them plainly, behind an 18+ step.

**Health services.** We list them as a directory. A listing isn't medical advice or a recommendation.

**Getting things right.** Listings show when we last checked them. If something is wrong, use **Something wrong?** on its page. If you run the place, use **Is this yours?**

**Coming down.** We remove a listing when its owner asks, when the law requires it, or when it no longer meets this policy. We may keep a note that a place has closed.

Questions or a disagreement: {contact}.
```

## Privacy

```markdown
Last updated {published_date}.

This page says what {site_name} stores, why, and how to get it deleted. The short version: you can read the whole site without an account, we have no ads and no trackers, and we don't sell your information.

## If you just look around

We don't ask who you are. Our server sees your IP address, as every website does. The site remembers a few choices in your own browser, such as your calendar view and whether you said you're an adult. The adult answer is forgotten when you close the tab and is never sent to us.

Some event pages show a video from YouTube or Vimeo. Your browser contacts that company when the video loads, and its own privacy policy applies. Links to other sites work the same way once you click them.

## If you make an account

We store your name, your email address and a scrambled form of your password that we can't read. You can add a photo.

To keep accounts safe, we record sign-ins and failed attempts with the time, the IP address and the browser. Failed attempts are normally deleted after 30 days. The security record of your sign-ins stays until you delete your account.

We set cookies to keep you signed in and to stop other sites from acting as you. If you choose to stay signed in, one of them lasts longer. We set no advertising or tracking cookies.

We record which version of the terms you agreed to, when, and the minimum age you confirmed.

## If you send us something

- **Events:** the event, your note to us, and how you're connected to it. The event becomes public if we approve it. Your name doesn't.
- **Reports and tips:** your message, and your email address if you give one. We delete these {feedback_keep_days} days after we've dealt with them. You don't need an account.
- **Reports about health services:** we never connect these to your account, even when you're signed in. If you give a reply address, we have that address and nothing else.
- **Claims on a listing:** how you're connected to the place and how we can check it.
- **Photos:** a picture you send with an event becomes public if we approve it. If you're in a photo here and want it gone, use the link under the photo.

## Health and other sensitive information

What you read here can say something about you. We don't keep a history of the pages your account visits. We don't build profiles, and we don't share information about anyone's health, sexuality or HIV status with anyone.

## Who else handles it

We use a hosting company to run the site and an email company to send its mail. They handle your information only to do that work. We'd share information if the law required it. We would tell you first if we're allowed to.

We don't sell personal information, and we don't share it for advertising.

## What you can do

Signed in, open **My account** and then **Your data** to download what we hold about you or to delete your account. Deleting is immediate. Events you sent that are already public stay up, with nothing connecting them to you. Copies in backups go when those backups expire.

If you can't sign in, or you want something corrected, write to us: {contact}. We answer within 45 days.

## Age

Accounts are for people {minimum_age} and older. If you think someone younger has one, tell us and we'll delete it.

## Changes

If we change something that matters, we'll say so when you next sign in. Older versions stay readable from this page.
```

## Terms

```markdown
Last updated {published_date}.

These are the rules for using {site_name}. Using the site means you accept them. Making an account means you've said so.

1. **Who can have an account.** You must be {minimum_age} or older. Use your own email address. One account per person.
2. **Your account.** Keep your password to yourself. Tell us if someone else is using your account.
3. **What you send us.** You keep the rights to what you write and the photos you send. You let us show, edit, resize and store them on this site and in our emails about it, for as long as they're here. Send only what you have the right to send. If there are people in a photo, make sure they're fine with it being public.
4. **What we do with it.** We choose what to publish. We may edit it, decline it, or take it down.
5. **How to behave.** Follow the [community guidelines](/about/community-guidelines). We may limit or close an account that breaks them.
6. **Not allowed.** Breaking the law. Pretending to be someone else. Sharing private information about another person, including their orientation or HIV status. Selling or advertising sex for money. Anything sexual involving a minor, which we report. Attacking the site, or copying it in bulk.
7. **Listings.** We work to keep them right and we get some wrong. Check with the place before you travel. A listing isn't a promise about the place, or advice about your health or your legal rights.
8. **Meeting people and going places.** You decide who you meet and where you go. We don't check who anyone is.
9. **Other sites.** We link to sites we don't run and aren't responsible for them.
10. **Copyright.** If something here is yours and shouldn't be, write to us with what it is, where it is and how to reach you: {contact}. We'll look into it and take it down if you're right.
11. **As it is.** The site comes without warranties, as far as the law allows. As far as the law allows, we aren't liable for losses that come from using it.
12. **Ending.** You can delete your account at any time under **Your data**. We may stop running the site.
13. **Changes.** If we make a change that matters, we'll ask you to agree again before you send us anything else.
14. **The law.** Washington State law applies, and its courts in King County decide disputes.
```

## Community guidelines

```markdown
This is a site by and for gay men in King County, and for everyone who's welcome in the places we list. These rules cover anything you send us or write here.

- **Be decent.** Disagree with people without going after who they are. No slurs aimed at anyone. Nothing about race, body, age, HIV status, or being trans as a reason someone doesn't belong.
- **Never out anyone.** Don't name a private person, or say where they'll be, what their status is, or that you saw them somewhere.
- **Tell the truth.** Say what an event is, what it costs and who it's for. If you run it, say so.
- **Ask first with photos.** Everyone who can be recognized should know it's going up.
- **Adult is fine. Crude isn't the point.** Plain words are good. Explicit pictures aren't allowed.
- **No selling sex, and no selling drugs.**
- **Nothing sexual about minors. Ever.** We remove it, close the account and report it.
- **No spam.** One listing for one event.

If you see something that breaks these, use **Something wrong?** or write to us: {contact}. A person reads it. We may edit or remove what was sent, warn someone, or close an account. If we got it wrong, tell us, and someone will look again.
```

## Contact

```markdown
**Something wrong on a page?** Use **Something wrong?** on that page. It's the fastest way, because we see which listing you mean.

**Something missing?** [Tell us about it](/tips), or [submit an event](/events/submit).

**You run a place we list?** Use **Is this yours?** on its page.

**You're in a photo and want it down?** Use the link under the photo.

**Your data?** Sign in, open **My account**, then **Your data**.

**Anything else:** {contact}.

We're a few people, not a help desk. Most messages get an answer within a week. We can't help in an emergency. Call 911, or call or text 988 if you're in crisis.
```

# Implementation plan

### Phase 1 — Trust pages, agreeing to the terms, and your data

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations, web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app public routes (adds), app_secret_values.cpp (adds), app.routes.ts (adds), admin.routes.ts (adds) · migration: app · depends on: PL5 3

The legal and trust pages an administrator can edit and publish, agreeing to the terms at sign-up, and a member's own download and deletion of their data.

Build the slices in this order, and commit each once its own tests pass:
1. The trust pages, and agreeing to the terms
2. Your data: download and delete

#### Slice 1 — The trust pages, and agreeing to the terms
An administrator reads, edits and publishes six pages: About, listing policy, privacy, terms, community guidelines and contact. Each published page is linked in the footer. With **Ask members to agree to the terms** on (it starts off), a member agrees to the current terms and confirms their age before they can submit, report while signed in, or claim. After a change that matters, they're asked again.

#### 1.1 Schema
- [ ] `trust_pages`: `id`; `slug` (unique, lowercase letters, digits and hyphens, 1–60); `title` (1–80); `footer_label` (0–40, blank = not in the footer); `ordinal`; `hidden` (default false); `built_in` (default false); `created_us`; `updated_us`.
- [ ] `trust_page_versions`: `id`; `trust_page_id` (foreign key); `version_number`; `body_markdown` (1–60,000); `change_note` (0–300, public); `asks_again` (default false); `published_us` (null while a draft); `created_by_person_id` (plain, nullable); `created_us`; `updated_us`. Unique on page and version number, and at most one draft per page (a partial unique index).
- [ ] `terms_agreements`: `id`; `person_id` (foreign key to `people`); `trust_page_version_id` (foreign key); `minimum_age_confirmed` (integer); `agreed_us`. Unique on person and version.
- [ ] A migration that can run twice creates the three tables and adds any of the six pages that's missing by slug. A new database gets the same rows from `PopulateAppTables`.
- [ ] The seed: `about` (footer **About**), `listing-policy` (**How we choose listings**), `privacy` (**Privacy**), `terms` (**Terms**), `community-guidelines` (**Community guidelines**), `contact` (**Contact**). All are `built_in`, each with version 1 as a draft holding the text in [[#The page texts]].
- [ ] The three tables aren't in the generic table reads. A test shows a member and a signed-out visitor can't read a draft that way.

#### 1.2 Business logic
- [ ] `Trust::TrustPageHelper`: list and read what's public; list, read, create, edit and delete for administrators; publish. The current version is the newest published one. The draft is separate and never public.
- [ ] A published version can't be edited or deleted. A `built_in` page can't be deleted, and its slug can't change. `terms` and `privacy` can't be hidden once published.
- [ ] Tokens are filled in as a page is read, never in the stored text. A word in braces that isn't a known token refuses the save: "`{word}` isn't something we can fill in."
- [ ] `Trust::TermsHelper`: `RequiredVersion` is the newest published version of `terms` with `asks_again` set. The first published version counts as asking, whatever its box says. A person is up to date if they've agreed to that version or a later one.
- [ ] `TermsHelper::Agree(person, versionId, ageConfirmed)` refuses a version that isn't the current one (`TERMS_CHANGED`, "The terms changed while you were reading. Here's the new version.") and a missing age confirmation (`AGE_REQUIRED`, "Confirm your age to go on."). Agreeing twice leaves one row.
- [ ] Settings, with a reader where a missing or bad value gives the default: `terms_agreement_required` (default `false`) and `account_minimum_age` (default 18, from 13 to 21).
- [ ] `terms_agreement_required` can't be turned on until both `terms` and `privacy` are published: "Publish the terms and the privacy page first."
- [ ] Tests, suites `TrustPageHelperTest` and `TermsHelperTest`: every rule above; a wording fix that doesn't ask again; an older agreement that's still good enough; one that isn't.

#### 1.3 Endpoints
- [ ] Public: `GET /api/trust_pages` (slug, title and footer label of the pages that are published and not hidden), `GET /api/trust_pages/<string>` (title, filled-in Markdown, version number, date, change note), and `GET /api/trust_pages/<string>/versions/<int>` for an older published version. A draft, a hidden page and an unknown slug all answer the same 404.
- [ ] Signed in: `GET /api/terms_agreement` (`required`, `up_to_date`, `minimum_age`, `version_id`) and `POST /api/terms_agreement`.
- [ ] Administrators: `GET` and `POST /api/admin/trust_pages`; `GET`, `PATCH` and `DELETE /api/admin/trust_pages/<int>`; `PUT` and `DELETE /api/admin/trust_pages/<int>/draft`; `POST /api/admin/trust_pages/<int>/publish`; `GET` and `PUT /api/admin/terms_settings`. Same check as `admin_event_submission_settings.cpp`.
- [ ] While the setting is on, these answer 403 with the code `TERMS_REQUIRED` for a member who isn't up to date: `POST /api/event_submissions`, its photo upload, `POST /api/listing_claims`, `PATCH /api/listing_claims/<int>`, `PATCH /api/listing_reports/<int>`, and `POST /api/listing_reports` when signed in. Withdrawing and deleting your own things always work. One shared function does the check, for later buckets to call.
- [ ] Rows for every route in the permission matrix, and the three public ones in the public routes list with a reason. A test calls each gated route as a member who hasn't agreed, with the setting on and with it off.

#### 1.4 UI
- [ ] `/about/<slug>`, with About itself at `/about`. Loaded only when opened, using the guide's Markdown component. It shows the title, the date, the text, and **Older versions** when there are any. A page that isn't published says "This page isn't ready yet." with a link home.
- [ ] The footer lists published pages by `ordinal`. With none, that part of the footer isn't there.
- [ ] `/agree`: the current terms in a scrolling box, links to the privacy page and the guidelines, a box "I've read these and I agree", a box "I'm {minimum_age} or older", and the buttons **Agree and continue** (off until both are ticked) and **Not now**. After agreeing you go back where you were headed. **Not now** leaves you signed in and browsing.
- [ ] After signing in, a member who isn't up to date goes to `/agree` when the setting is on. The same happens when any call answers `TERMS_REQUIRED`. What they'd typed in the form is still there when they come back.
- [ ] `/register` says under the form, when the setting is on: "When you first sign in, we'll ask you to agree to our terms and confirm you're {minimum_age} or older.", linking the terms and the privacy page.
- [ ] `/admin/trust-pages`, with a dashboard tile **Trust pages**: each page with its state (**Draft**, **Published** or **Hidden**), and **New page**. The editor has the title, footer label, order, text with a preview, a change note, **Save draft**, **Throw away draft** and **Publish**. For the terms there's also **Ask everyone to agree again**. **Publish** asks once more: "This is public right away."
- [ ] A **Terms** card on `/admin/settings` with the two settings, their limits and the refusal text.
- [ ] Each seeded draft shows this notice above the editor until it's published: "Drafted by Claude. Not legal advice. Read it all before you publish."
- [ ] Access service, mock and specs for each screen: loading, error, signed out, not allowed and empty.

#### 1.5 The text is true
- [ ] Check every factual sentence of the privacy draft against the code as it is that day, and fix the seeded text where it's wrong. In particular: which cookies are set; how long failed sign-ins are kept; whether any page still asks Google for a font (true until RT1 Phase 2 lands; if so, the draft says so); whether person merge or provider sign-in stores more; and **Your data**, which is slice 2's page. Until that's built, the three texts that name it (privacy, terms, contact) say to write to us instead.
- [ ] The hand-over lists each claim with the file that proves it.

#### Slice 2 — Your data: download and delete
A member opens **Your data** from **My account**, downloads everything the site holds about them, or deletes their account. Deleting asks for the password, happens at once, and can't be undone. An administrator deleting someone in Manage Users now follows the same rules. **Members can delete their own account** starts on.

#### 1.6 Business logic
- [ ] `Accounts::AccountDataRules()`: one entry for each column that points at a person, saying delete, blank or keep, whether it's in the download, and why. It covers every row of [[#Every place that points at a person]], corrected against the schema as built.
- [ ] Test `AccountDataRulesTest.EveryPersonColumnHasARule`: it walks the composed `DatabaseInfo` for foreign keys to `people.id` and for columns ending in `person_id`, and fails naming any without a rule, or any rule whose column is gone. If PL5 Phase 3 added a similar test for person merge, share the code that finds the columns.
- [ ] `Accounts::AccountDataHelper::Export(transaction, personId)` returns one JSON object: profile; photo address; roles; sign-ins (time, IP address, browser); terms agreed to; submissions with their decision and any message sent to the member; reports and claims; email settings.
- [ ] The download never holds: the password hash; any token or its hash; curators' notes (`review_notes`); who reviewed something; anyone else's details; or anything about a report on a health service, which has no link to the person.
- [ ] `Accounts::AccountDataHelper::Erase(transaction, personId)` applies the rules in one transaction, the person's own row last. Any failure leaves everything as it was.
- [ ] It refuses, changing nothing: the last administrator (`LAST_ADMINISTRATOR`, "You're the only administrator. Make someone else one first."), and the scheduler's service account.
- [ ] After the commit, one email goes to the old address: "Your account was deleted." A mail failure doesn't bring the account back.
- [ ] A curator deciding on, or a job looking at, a submission whose submitter is 0 sends no email and doesn't fail.
- [ ] Tests, suite `AccountDataHelperTest`: a person with a row in every table, then after `Erase` a search of every text column in the database for their email finds nothing except in the kept free text named in the rules; reports survive with no person and no reply address; approved events stay public; the photo is gone; another person's rows are untouched; each refusal.

#### 1.7 Settings and endpoints
- [ ] Setting `account_deletion_enabled` (default `true`), on the **Terms** card as **Members can delete their own account**. When it's off, the page says to write to us, with the contact link.
- [ ] `GET /api/account/data`: the signed-in person's own JSON, sent as the attachment `my-data.json` with `Cache-Control: no-store`. It takes no person id.
- [ ] `POST /api/account/delete` with `{ "password": … }`. A wrong password is 403, "That password isn't right.", and counts toward the same lockout as a failed sign-in. On success the session and remember-me cookies are cleared.
- [ ] An account with no password (possible only once Google or Microsoft sign-in is on) is refused with `PASSWORD_NEEDED`: "This account has no password. Write to us and we'll delete it."
- [ ] `DELETE /api/admin/accounts/<int>`, administrators only, through `Erase`. Deleting your own account this way is refused, as Manage Users does today. **Delete** in Manage Users uses it in place of the generic delete.
- [ ] Permission matrix rows for all three. None is public.

#### 1.8 UI
- [ ] `/account/data`, linked from **My account** as **Your data**. It has two parts, **Download your data** and **Delete your account**.
- [ ] The delete part says what goes and what stays in plain words: "Events you sent that are already public stay up, with nothing connecting them to you." Then the password box, a box "I understand this can't be undone", and **Delete my account**, off until both are filled in.
- [ ] After deleting, the home page opens signed out, with the message "Your account is deleted."
- [ ] Signed out, the page goes to login and back. A failed download or delete shows the server's message and keeps the page.
- [ ] The seeded drafts of privacy, terms and contact point at **Your data** again. Where one is already published, make a new draft with that sentence and leave publishing to an administrator.
- [ ] Access service, mock and specs, including the setting off and each refusal.

#### 1.9 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

**Slice 1: The trust pages, and agreeing to the terms.** On a blank slot database. Mason's window is signed in as the first seeded administrator. A second window belongs to a new member, Alex.

**Part A: nothing is public yet**
- A1. In a signed-out window, open `/about/privacy`.
  - Expect: "This page isn't ready yet."
  - Expect: The footer has no **Privacy** link.
**Part B: publish**
- B1. In Mason's window, open `/admin`, then **Trust pages**.
  - Expect: Six pages, each marked **Draft**.
- B2. Open `/admin/settings` and turn on **Ask members to agree to the terms**.
  - Expect: "Publish the terms and the privacy page first."
- B3. Publish **Terms**, **Privacy** and **About**. Reload the signed-out window.
  - Expect: The footer links **About**, **Privacy** and **Terms**, and not **Contact**.
- B4. Click **Privacy**.
  - Expect: The policy shows, with today's date and no words in braces.
- B5. In Mason's window, turn the setting on again.
  - Expect: It saves.
**Part C: a member agrees**
- C1. In Alex's window, open `/register`.
  - Expect: A line says you'll be asked to agree and to confirm you're 18 or older.
- C2. Register, confirm the email from the mail sink, and sign in.
  - Expect: The terms page opens, and **Agree and continue** is off.
- C3. Click **Not now**, open `/events/submit`, fill in an event and send it.
  - Expect: The terms page opens instead of a saved event.
- C4. Tick both boxes and click **Agree and continue**.
  - Expect: The submit form is back, with what you typed.
**Part D: asking again**
- D1. In Mason's window, edit **Terms**, add a line, leave **Ask everyone to agree again** unticked, and publish. In Alex's window, sign out and in.
  - Expect: Alex isn't asked.
- D2. Publish another change with the box ticked. In Alex's window, sign out and in.
  - Expect: The terms page opens with the new line in it.
**Part E: phone width (390×844)**
- E1. In Alex's window, look at the terms page.
  - Expect: The text, both boxes and both buttons can be reached without scrolling sideways.

**Slice 2: Your data: download and delete.** On a blank slot database with the test helper's `populate_sample_data`. Alex's window is a new member who registered and confirmed their email. Mason's window is signed in as the first seeded administrator.

**Part F: download**
- F1. In Alex's window, submit an event, then report a problem with a venue. In Mason's window, approve the event.
  - Expect: The event is on `/events`.
- F2. In Alex's window, open **My account**, then **Your data**, and click **Download your data**.
  - Expect: A file named `my-data.json` downloads. It has Alex's name, the event and the report.
**Part G: delete**
- G1. Tick the box, type a wrong password and click **Delete my account**.
  - Expect: "That password isn't right." Alex is still signed in.
- G2. Type the right password and click **Delete my account**.
  - Expect: The home page opens, signed out, with "Your account is deleted."
  - Expect: The mail sink has an email saying the account was deleted.
- G3. Try to sign in as Alex.
  - Expect: It's refused, as for an address with no account.
**Part H: what stayed**
- H1. In a signed-out window, open the event Alex sent.
  - Expect: It's still there.
- H2. In Mason's window, open `/admin/feedback`.
  - Expect: The venue report is still in the queue, with no name and no reply address.
**Part I: the only administrator**
- I1. In Mason's window, take the Administrator role from the other two seeded administrators, then try to delete your own account from **Your data**.
  - Expect: "You're the only administrator. Make someone else one first."
**Part J: phone width (390×844)**
- J1. In Mason's window, look at **Your data**.
  - Expect: Both parts fit with no sideways scrolling.

#### 1.10 Decisions
- Agreeing is off until Mason turns it on (setting: Ask members to agree to the terms, default off).
- Accounts are for adults (setting: Minimum age for an account, default 18).
- A wording fix doesn't ask again; the administrator says when a change matters (setting: Ask everyone to agree again, on each version, default off).
- Agreement is recorded at first sign-in, since the register form can't carry it (setting: none, an engineering choice).
- Curators' tools never ask for agreement, so nobody is locked out of running the site (setting: none, an engineering choice).
- Deleting is immediate, with no waiting period, because a waiting period keeps data someone asked us to remove (setting: none, an engineering choice).
- Members can delete their own account (setting: Members can delete their own account, default on).
- Reports outlive the account without the person's name, until `feedback_keep_days` removes them (setting: the existing feedback keep days, default 365).
- The download is one JSON file (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `communityfinder_tests --gtest_filter=*TrustPage*:*Terms*` passes. The tests cover 1.2's rules, each gated route with the setting on and off, and the migration run twice.
- C3 *(judge, hard)* Slice 1: A draft's text can't be read by anyone but an administrator, by any route, including the generic table reads and older versions.
- C4 *(judge, hard)* Slice 1: With the setting on, no signed-in member route that saves something new skips the check, and with it off nothing changes for anyone.
- C5 *(judge, hard)* Slice 1: Every factual claim in the seeded privacy text is backed by a named file in the hand-over.
- C6 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*` passes
- C7 *(command)* Slice 2: `communityfinder_tests --gtest_filter=*AccountData*` passes. The tests cover the rule for every person column, the search for the deleted email, the reports and events that stay, and each refusal.
- C8 *(judge, hard)* Slice 2: No request can download or delete anyone's data but the caller's own, except an administrator's delete.
- C9 *(judge, hard)* Slice 2: After a deletion nothing in the database ties a kept row to the person. The free text that could still name them is listed in the hand-over.
- C10 *(judge, hard)* Slice 2: The download holds no secret, no curator's note, and nothing about another person.
- C11 *(command)* The latest walkthrough run's Expects all held.
- C12 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

## Your steps

1. **After Phase 1:** read the six pages in **Trust pages** and change what doesn't sound like you. About, the listing policy, the guidelines and Contact can be published on your own say. Hold the terms and privacy page for step 2.
2. **Before the public launch:** send a lawyer the six texts, the table in [[#Every place that points at a person]] and the questions below. The brainstorm expected a flat fee of about $1,500 to $3,500. QLaw, Communities Rise and the GSBA were the places to ask for a referral.
3. **Then:** publish the terms and privacy page, and turn on **Ask members to agree to the terms**.
4. **Set the site's contact address** in **Site look** (RT1 Phase 2), and make sure someone reads it.

**Questions for counsel**

*The basics (needed for launch)*

1. Are the terms and the privacy page right for what the site does? Do the limits of liability and the King County courts clause hold up in Washington?
2. Washington's My Health My Data Act: does reading about, or reporting on, a health service here make us a regulated entity handling consumer health data? If so, do we need a separate consumer health data policy with its own link on the home page? (**New page** in Trust pages can add one without code.)
3. A report about a health listing is never tied to an account, though the sender can give a reply address on purpose. Is that enough? Is it needed? (CM1 OQ11)
4. Is an 18+ checkbox enough as the minimum age for accounts, given Washington's age-verification bills?
5. Which breach notice, access and deletion duties apply at our size, and is 45 days the right promise?
6. When someone deletes their account, may we also delete the record that they agreed to the terms? The build does.
7. Is "Beyond the Freeze" clear to use as a name for this in Washington, and is a trademark filing worth it?
8. Do we need to register a DMCA agent now, when only curators publish photos, or only once members post directly? (CM4 §1.2)

*The adult pages (before the 18+ section is linked)*

9. Is the law paragraph in `adult-etiquette-safety-law` right, and is the 18+ step enough? (GD10)
10. FOSTA/SESTA: does listing saunas, clubs and sex-positive groups factually need anything beyond the terms' item 6?

*Recommendations (before CM2 goes live)*

11. Are the words "Recommend" and "Recommended by N members" fine for businesses and for groups? (CM2 §0.2)
12. Do member tips need terms the member agrees to beyond these?
13. Do "no recommending yourself" and the minimum counts meet the FTC's endorsement rules, including for businesses connected to Mason?

*Crews (before CM4 goes live)*

14. Where does §230 stand, and what do the bills to end it mean for hosting members' posts?
15. FOSTA/SESTA again, for posts: are the guidelines and the crew rules enough?
16. Sober and health-related crews: is membership itself consumer health data? Is a 30-day hold on removed posts allowed, and is there a minimum? May emails carry members' words?
17. What must we do when police ask for data, or when we find illegal content? What must be reported, and to whom?
18. What must the terms, privacy page and guidelines add for crews?

# Open Questions

None. Mason's calls are the settings, the texts he publishes, and the steps above.

# Change Log

- **12/22/2026, later** — Regrouped into fewer, larger phases, as Mason asked: 2 became 1. The requirements didn't change. Entries below use the old phase numbers.
- **12/22/2026 (v0.1)**: First draft, in two pipeline phases, with the six texts, the data table and one counsel list gathered from CM1 OQ11, CM2 §0.2, CM4 §1.2, GD1 §8 and GD10.
