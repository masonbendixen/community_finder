---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Levi Kuhn (owner) · Mason Bendixen
Last Updated: 12/6/2026
Version: 0.12
tags:
---

# Bucket EV3 — Submission pipeline

**Track:** EV — Events engine · **Size:** S · **Stream:** A · **Owner:** Levi
**Needs:** EV1 (done: `origin = 'user_submitted'` is reserved, and the review endpoint exists) · EV2 §3.7 (done: the `/admin/events` review queue) · accounts (done: registration has been public since SUTP Q7). **Feeds:** the Success Metrics "community signal" row (outside submissions per week) · CM1 (the same moderate-before-publish pattern, applied to listings) · RT2 (the terms of service must cover submissions before the public launch) · M3.

# Context

Implements [[Initial Project Implementation Outline]] Stream A bucket EV3: "Public submit form (the single-intake rule stated loudly), pending queue, admin review UI polish, submitter feedback. Light UGC — moderated before publish."

Where it comes from in [[Brainstorming on the website]]:

- **Pillar 1, intake stack item 1:** "a mandatory structured submission form as the only human intake." This is the NO STRAIGHT PLANS labor hack. Their rule, "events submitted via email/DM will NOT be considered," turns curation from research into moderation.
- **The freshness architecture, item 6:** the single-intake rule keeps human labor at moderation, not research.
- **Pillar 5, item 1:** "event submissions with review queue (the form IS the community feature)."
- **The Instagram/Facebook wall** (Appendix A, "Blocked/never"): IG and FB event traffic is "the biggest supply we route around via the submission form." Organizers who only post on Instagram reach us through this form.

**What already exists.** EV1 reserved `events.origin = 'user_submitted'`, and `created_by_person_id` records who entered an event. EV2 §3.7 built the curator side: a pending queue at `/admin/events` with Approve, Reject and Edit. EV2's OQ9 (j) left one gap for this bucket: "Reject asks for its note in the browser's own pop-up box. EV3 owns any queue polish."

So this bucket adds the **submitter's side** (the form, "my submissions," and the email when a decision is made), plus the queue polish that submissions need.

**Read before starting:** [[Bucket EV1 — Events domain, server]] (house conventions, the review endpoint, OQ8 (e) on person columns) and [[Bucket EV2 — Events public UI]] §3.7 (the queue and form this bucket extends, and the Pacific-time form rules in `manage-events-form.ts`).

# Scope

**In:**
- The `event_submissions` table and `events.submission_id`.
- Table helpers and a `SubmissionHelper`, covering validation, rate limits, duplicate hints, withdrawal, and the decision email.
- Submitter endpoints under `/api/event_submissions*`, plus an extension of the review endpoint.
- The `/events/submit` page and the `/account/submissions` page.
- Queue polish in `/admin/events`.
- The **Submission limits** admin page and its endpoint, so curators can change the rate limits without a deploy (OQ3). The page also has a **pause switch** that closes the form for everyone (OQ10).
- test_helper commands and tests at every layer.

**Out (explicit non-goals):**
- Anonymous submissions (OQ1).
- Photos from submitters (OQ7, and CM3's consent policy).
- Organizers editing an event after they submit it (OQ5).
- Venue or org self-service claiming (**CM1**).
- Feed and scanner intake (**EV6**/**EV5**, which are separate doors).
- Cross-source duplicate merging (EV5's follow-up). This bucket only *hints* at duplicates; it never merges.
- The terms-of-service text itself (**RT2**).

# Interface contracts this bucket must honor

1. **Namespaces (outline Contract 5):** Stream A owns `/api/events*`, `/api/event_*` and `manage_events`. Submitter routes are `/api/event_submissions*`. They follow EV1 OQ4's precedent of a sibling path rather than nesting under `/api/events/<int>`. Client routes are `/events/submit` and `/account/submissions`.
2. **Shared-file etiquette (Contract 4):** one-line, alphabetized additions to `web_app.cpp`, the CMakeLists, `create_app_tables.cpp` (own lines only) and `app.routes.ts`. The header and footer gain one "Submit an event" link each. Those are Stream C's files, so announce it in the PR.
3. **No outing (GD1 §6.9):** who submitted an event is never shown publicly. Curators see it; the public event page never does.

# Design pin-downs

- **Who can submit:** any signed-in account with a **verified email** (honuware's `email_verified`). No role or permission is needed, so a fresh registration can submit once it has confirmed its address. An unverified account gets a 403 with "Confirm your email address first," and the form shows that up front.
	- *As built (§3–4):* the 403 is a backstop. honuware's sign-in already refuses an account whose email isn't confirmed, so a signed-in caller is nearly always verified. The test reaches the 403 by clearing `email_verified_at` after signing in. This makes §5.2's "Unverified" state mostly moot (see §5.2).
- **The single-intake rule, stated loudly:** the form's header says *"This form is the only way we take event listings. We don't take events by email, DM, or comment, so please don't send them that way."* The footer, the empty events list ("Know of something? Submit it") and RT2's About page repeat it.
- **What a submission is:** one set of details (title, place, description, link, cost, tags) on **1–12 dates**. Each date becomes its own `events` row:
	- `origin = 'user_submitted'`, `status = 'pending'`
	- `created_by_person_id` = the submitter
	- `source_id` and `external_key` NULL. EV1's idempotency constraint ignores NULL sources, so nothing collides.
	- `submission_id` points at the shared envelope.

	"It happens every 2nd Saturday" means listing the next few dates and ticking **"This is a regular thing,"** which tells a curator to consider making a series. Series stay curator-made (EV1 pin 3: series are labels, not generators).
- **Times** are typed in Seattle time and stored as `_us` UTC instants. This reuses EV2's `manage-events-form.ts` rules: an end earlier than the start means the next morning, and DST edges are tested there.
- **Validation (server, `SubmissionHelper`):**
	- **Title:** 3–120 characters.
	- **Dates:** each start is at least 1 hour from now and at most 365 days out. An end must come after its start and at most 4 days after it, so multi-day festivals fit.
	- **Count:** 1–12 dates, no two identical.
	- **Links:** `http`/`https` only, at most 500 characters.
	- **Lengths:** description ≤ 4,000, place ≤ 300, cost ≤ 100, note ≤ 1,000.
	- **Tags:** at most 3 categories and 3 scene tags. Unknown or disabled slugs are dropped and reported, as EV1 OQ10 (c) does for ingest.
	- **Venue:** an unknown `venue_id` is a 400.
	- **Error codes:** `TITLE_LENGTH`, `START_TOO_SOON`, `START_TOO_FAR`, `END_BEFORE_START`, `TOO_LONG`, `TOO_MANY_DATES`, `DUPLICATE_DATE`, `BAD_URL`, `FIELD_TOO_LONG`, `VENUE_NOT_FOUND`, `RATE_LIMITED`, `EMAIL_NOT_VERIFIED`.
		- *As built:* four more codes: `NOT_AGREED` (the checkbox), `NO_DATES`, `BAD_RELATIONSHIP` and `TOO_MANY_TAGS` (more than 3 of a kind after unknown slugs are dropped).
		- Every 400 also says which form field it is about (`field`, by its JSON name). A date's error also says which date (`date_index`, counting from 0), so §5.2 can put the message beside the right row.
		- Titles and other one-line fields are trimmed, and control characters become spaces (a title ends up in an email subject). Lengths count characters, not bytes.
		- The checks run in the form's order, and the rate limits run last, so a form with a mistake hears about the mistake before it hears about a limit.
- **Place:** pick a venue from the list (type-ahead over the public `venues` read, which is already in `allowed_tables`), or type a place name and address into `location_text`. A curator can attach or create the venue while reviewing.
- **Rate limits (OQ3: admin-configurable, with a page of their own):**
	- at most **10 pending dates** per person across all their submissions, by default;
	- at most **5 submissions** per rolling 24 hours, by default.

	Exceeding either is a 429 with a plain message that uses the current number ("You have 10 dates waiting for review. We'll get to them soon."). The counts come from the tables, so they need no new infrastructure.
	- *As built:* the 429's `detail` is the message, its `error_code` is `RATE_LIMITED`, and its `field` names the limit (`max_pending_dates` or `max_submissions_per_day`). The two messages:
		- "You can have up to 10 dates waiting for review at a time. You have 9 waiting, and this would add 2. We'll get to them soon."
		- "You can send up to 5 submissions in 24 hours. Please try again later."
	- **Where the numbers live:** two app keys in `config_secrets`, with their defaults (10 and 5) in `app_secret_values.cpp`. That is honuware's store for site settings, and the seam `app_secret_keys.h` reserves for "a domain feature [that] needs a tunable." The generic table editor can't reach `config_secrets`, so the only way to change them is a dedicated endpoint that validates what it writes. honuware's Site Theme editor works the same way. There's no new table and no migration: a key missing from an older database reads as its default.
	- **Allowed ranges:** pending dates 1–100, and submissions per 24 hours 1–50. A stored value that is blank, not a number, or out of range reads as the default, so a bad value can never switch a limit off.
	- **The page:** `/admin/events/settings`, titled "Submission limits" and linked from the `/admin/events` header. It has two number fields, each with a one-line explanation and its default shown beside it, plus Save and "Reset to defaults." Anyone with `manage_events` can open it (OQ9).
- **Pause switch (OQ10, decided v0.5):** one switch that closes the submit form for everyone. It's for a spam wave from many new accounts, which the per-person limits can't stop.
	- **Where it lives:** a third app key next to the two limits, `event_submissions_paused`, `"false"` by default. Only the exact value `"true"` pauses submissions. A missing, blank or garbled value reads as open, so a bad value can never close the form by accident.
	- **What it stops:** while paused, `POST /api/event_submissions` refuses every submission with a **503**, `error_code` `SUBMISSIONS_PAUSED`, and the notice *"We're not taking event submissions right now. Please check back soon."*
		- It is checked right after "signed in and verified," before any field. Someone who sends a form gets the notice, not a list of field errors.
		- 503 means "not right now," the same status honuware uses when sign-in is temporarily unavailable.
	- **What keeps working:** "My submissions," withdraw, and curator review. Pausing closes the front door only. The queue still drains.
	- **How the form knows up front:** a public `GET /api/event_submissions/status` → `{accepting_submissions: true|false}`, with no sign-in needed. The submit page checks it on load and shows the notice instead of the form, so nobody fills in twelve dates for nothing.
	- **Who can flip it:** anyone with `manage_events`, on the Submission limits page (OQ9).
	- **So it isn't left on by accident:** while paused, `/admin/events` shows a banner, "Submissions are paused," with a link to turn them back on. Pausing asks for an in-page confirmation; unpausing doesn't.
- **Duplicate hints, never blocks.** For each date, the server looks for approved or pending events that start within ±3 hours and either have the same venue or the same normalized title (lower-cased, punctuation stripped). Matches come back to the submitter ("Is it one of these?") and show in the queue as "possible duplicate of #123." Nothing is refused for being similar.
	- *As built:* the hints sent back to the submitter cover **approved events only**. Another person's pending submission isn't theirs to see, and listing it would reveal what someone else sent in. The queue's "possible duplicate" flag (§5.5) is worked out in the browser from the queue's own rows, which include pending ones, so curators still see both kinds. The server's matching is `FindDuplicateHints`, a pure function; §5.5 mirrors its two rules.
- **Abuse basics:**
	- a hidden honeypot field: if it's filled in, the server answers 200 and writes nothing;
	- the agreement checkbox ("This is accurate, and I'm OK with it being listed publicly") must be ticked;
	- the `spam` reject reason;
	- the framework's account disable for repeat offenders.
- **Review (the queue polish):** EV2's queue gains, for submitted events:
	- an origin badge ("Submitted by {display name}");
	- the submitter's note and relationship ("I'm the organizer");
	- the dates of one submission grouped together, with **Approve all / Reject all**;
	- duplicate hints, and a "no link" flag;
	- an in-page reject panel replacing the browser pop-up: a **reason** (`duplicate` · `not-a-fit` · `missing-details` · `past` · `spam` · `other`), a curator-only note (`review_notes`, as today), and an optional **message to the submitter**.
- **Submitter feedback:**
	- **"My submissions"** (`/account/submissions`): each submission, its dates and their states ("Waiting for review" · "Listed" with a link · "Not listed" with the reason and message · "Withdrawn"), newest first.
	- **One email per submission**, sent when its last pending date is decided. It lists each date's outcome and the curator's message. It is stamped `decision_notified_us` so it is sent once. A per-date email would send twelve emails for a twelve-date submission.
	- Withdrawing sends no email.
	- If EV4's archive job closes a submission because its dates passed unreviewed, EV4 sends the same email with a "we didn't get to this in time, sorry" line (EV4 §2.3).
- **Withdraw:** a submitter can withdraw a submission while any of its dates are pending. Those dates become `rejected`, with reason `withdrawn` and the submitter recorded as reviewer. Approved dates stay listed, and the submitter asks a curator through the site's contact address to remove one.
	- *As built:* each withdrawn date carries the review note "withdrawn by the submitter." That note is how "My submissions" tells a withdrawn date apart from one a curator turned down. The reason becomes `withdrawn` only if a curator hasn't already given one. Withdrawing stamps `decision_notified_us`, so no later decision on the submission sends an email either.
- **After approval the event is the curators'.** The submitter's view is read-only (OQ5).
- **Mail:** the decision email uses the framework mail path that account verification uses (`util/mail/mail_helper.h`), with the From address resolved by `::Mail::LoadSenderAddress(secrets, txn)`. The body is built with `FormatString` templates and wrapped in `NormalizeCrLf`. The sender claims `decision_notified_us` first (`MarkDecisionNotified`, §2.1) and sends only if it won the claim. A send failure writes an `admin_alerts` row and clears the stamp, leaving `decision_notified_us` empty, so the next decision on that submission, or EV4's digest, surfaces it. It never fails the review.
	- *As built:*
		- The email is sent right away, inside the review's own transaction. That is how honuware sends its account-verification email (`person.cpp`). Both review responses say whether it went (`decision_emailed`).
		- **Two curators at once.** Every path that decides a submission's dates (review one date, review all, withdraw) first locks the submission's row (`GetSubmissionForUpdate`, §2.1).
			- Without the lock, two curators deciding the last two dates at the same moment would each still see the other's date as pending, and neither would send the email.
			- With it, the second curator waits for the first, then sees that curator's decisions.
			- The lock is always taken before any of the dates are touched, so the order is the same everywhere, and two reviews can't deadlock.

# Layered work items

*(Numbered; lower layers first; every item names its tests.)*

### 1. db_schema

*Done 11/2 — Windows: 2233 passed. Linux: 2233 passed (+2 new tests; floor unchanged at 2221 until the bucket exit). The live seed check (§7.3) hasn't been run yet: it's destructive and waits for the go-ahead.* *(It passed 11/3; see §7.3.)*

- [x] 1.1 `src/db_schema/event_submissions.{h,cpp}`. Columns:
	- `submitted_by_person_id` (BIGINT, required, a **plain id, not an FK**, per EV1 OQ8 (e): deleting an account must not delete its events)
	- `submitter_note` (text, default `''`)
	- `relationship` (CHECK `IN ('organizer','venue','performer','attendee','other')`, default `'other'`)
	- `regular_thing` (bool, default false)
	- `reject_reason` (nullable; CHECK in the six reasons plus `withdrawn` and `expired`, the last for EV4's expiry sweep, so "My submissions" can say "the date passed before we reviewed it")
	- `message_to_submitter` (default `''`)
	- `decision_notified_us` (nullable)
	- `created_us`, `updated_us`
	- Index `(submitted_by_person_id, created_us)`, which serves "my submissions" and the 24-hour count.

	*Note:* the reason lives on the submission, not the event. "Reject all" is the normal case, and a per-date reason would be noise.
- [x] 1.2 `events.submission_id`: a nullable FK to `event_submissions` (cascade: deleting a spam submission deletes its dates, which is wanted), plus index `events_submission_idx`. `make_app_tables.cpp` order: `event_submissions` goes **before** `events`.
	- **Pre-launch, a `--recreate_database` covers it.** Once real data exists, a column on an existing table needs a migration in `BuildAllMigrations`. Note it in the PR.
- [x] 1.3 `create_app_tables.cpp` (the three-place rule):
	- admin metadata for `event_submissions`: top-level, friendly names, display template `Submission #{id}`, and column info with the person id and timestamps read-only;
	- ~~nest it under `events`~~ **top-level only, not nested.** The editor nests a table under the tables it has an FK onto. Here the FK runs from `events` to `event_submissions`, so the only way to nest would be marking `events` itself as nested, which would also put it under venues, series and sources. *(Corrected in v0.2.)*
	- `events.submission_id` gets column info too, read-only: the pipeline sets it, and a curator never should;
	- add `event_submissions` to the events-domain `admin_table_permissions` list, which becomes 12 tables;
	- **not** in `allowed_tables`.

	**Tests:** `make_database_info_test.cpp` (columns, CHECKs, the FK) and `create_app_tables_test.cpp` (the metadata, the twelve-table permission map, staying off the public list, not nested, the read-only pipeline columns). The two indexes are live-only, as EV1's are (the harness builds tables from `MakeDatabaseInfo`), so §7.3's live seed check covers them.

### 2. table_helpers

*Done 11/2 — Windows: 2248 passed. Linux: 2248 passed (+15 new tests: 10 in `event_submissions_test.cpp`, 5 in `events_test.cpp`).*

- [x] 2.1 `event_submissions.{h,cpp}`: `AddSubmission`, `GetSubmission`, `GetSubmissionsForPerson(personId)` (newest first, `id` tiebreak), `CountSubmissionsSince(personId, sinceUs)` (the window includes `sinceUs`), `UpdateSubmission` (bumps `updated_us`), `MarkDecisionNotified(id, nowUs)`. **Test.**
	- *As built:* `MarkDecisionNotified` returns a `bool`. It stamps only while `decision_notified_us` is still empty (`UPDATE … WHERE decision_notified_us IS NULL RETURNING id`) and says whether this call did the stamping. Only the caller that wins the stamp sends the email. So if two curators decide a submission's last two dates at the same moment, the second waits on the row lock, finds it stamped, and sends nothing. A failed send clears the stamp again (see "Mail" above).
	- *Added while building §3:* `GetSubmissionForUpdate(id)`, which reads the submission and locks its row (`SELECT … FOR UPDATE`) until the transaction ends. Every path that decides dates takes it first (see "Mail" above for why). It has a test.
- [x] 2.2 `events.{h,cpp}` additions:
	- `GetEventsBySubmission(submissionId)`;
	- `GetEventsBySubmissions(ids)` (batch, ordered by submission, then start);
	- ~~`CountPendingForCreator(personId)`~~ **`CountPendingSubmittedBy(personId)`**. It counts through `event_submissions.submitted_by_person_id` rather than `events.created_by_person_id`, so an admin's own ingested or hand-entered pending events never count against their submission limit. *(Renamed in v0.3.)*
	- `GetEventsStartingBetween(fromUs, toUs, statuses)`, the duplicate-hint scan, half-open like `GetEventsInRange`, which reuses the `(status, starts_at_us)` index.

	**Tests** for each, including the cascade (deleting a submission deletes its dates and nothing else).

### 3. business_logic (`src/business_logic/events/`)

*§3.1–3.3 done 11/2, together with §4.1–4.5 (§3.4 was added in v0.5) — Windows: 2312 passed. Linux: 2312 passed. That is 64 new tests, 42 of them here:*
- *25 in `submission_helper_test.cpp`;*
- *8 in `submission_email_test.cpp`;*
- *7 in `submission_settings_test.cpp`;*
- *1 in `app_secret_values_test.cpp`;*
- *1 in `event_submissions_test.cpp`, for `GetSubmissionForUpdate`.*

*§3.4 done 11/2, together with §4.6 and §6.1 — Windows: 2324 passed. Linux: 2324 passed. That is 12 new tests: 2 here (§3.4), 4 in §4.6 and 6 in §6.1.*

- [x] 3.1 `submission_helper.{h,cpp}`, in the knottyyoga style: request/result structs and error-code strings, no exceptions.
	- `Submit(Transaction&, const SubmissionRequest&, personId) → SubmitResult`, in two passes like `IngestEvents`. The first validates everything and checks the rate limits, read through §3.3 on every call so a change on the settings page applies to the very next submission. The second writes the envelope, the dates and the tag assignments. The result carries the ids, any ignored slugs, and the duplicate hints per date.
	- `GetMySubmissions(Transaction&, personId) → std::vector<SubmissionView>`, with each date's status, and reason and message where decided.
	- `Withdraw(Transaction&, submissionId, personId)`: `NOT_YOURS`, `NOTHING_PENDING`.
	- `OnDateReviewed(Transaction&, eventId) → std::optional<DecisionNotice>`. When the event belongs to a submission with no pending dates left and no notice sent yet, it returns the notice (recipient, per-date outcomes, message).
	- `FindDuplicateHints(...)`, a free function that is unit-tested without a database: the normalization and the ±3-hour window.

	**Tests** (`submission_helper_test.cpp`):
	- every validation code;
	- both rate limits, at the boundary, at the defaults and at a lowered setting;
	- the honeypot writing nothing;
	- dates landing `pending`/`user_submitted` with the creator set and no source;
	- the 13th date refused;
	- duplicate hints by venue and by title, and none across a 4-hour gap;
	- withdraw by the owner and by someone else;
	- `OnDateReviewed` returning a notice only after the last pending date, and only once;
	- an unverified account refused.

	*As built:*
	- `Submit` also takes the `SecretsHelper`, which it needs to read the limits (§3.3).
	- **The curator's side moved in here too**, so `admin_review_event` stays thin (validate, authorize, delegate):
		- `ReviewDate(eventId, action, reviewer, notes, decision)` is EV1's `ReviewEvent`, plus the reason and message stored on the submission and the notice when this was the last pending date.
		- `ReviewSubmission(submissionId, …)` decides every pending date at once (§4.2's group route). It returns `SUBMISSION_NOT_FOUND`, `NOTHING_PENDING`, or a decision error.
		- `SendDecisionNotice(notice)` sends the email, or on failure writes the alert and releases the claim.
		- Two more codes: `BAD_REASON`, for a reason that isn't one of the six or comes with an approval, and `FIELD_TOO_LONG`, for a message over 2,000 characters.
	- **Reason and message:** a decision writes only what it states. An approval never clears an earlier reason, and a message replaces the earlier one only when one is sent. A reason or message sent with an event that didn't come from a submission is accepted and ignored.
	- **When the account is gone:** if the submitter's account was deleted before the last decision, the claim is taken and no email is sent.
	- `GetMySubmissions` returns no curator note (`review_notes`): it stays with the curators. Its dates come from one batch read.
	- The failed-send case is tested here (`AFailedSendAlertsAndReleasesTheClaim`, with a mail helper that throws), not at the endpoint (see §4.2).
- [x] 3.2 `submission_email.{h,cpp}`: `RenderDecisionEmail(notice, siteName, siteUrl) → {subject, body}`, using `FormatString` placeholders and `NormalizeCrLf`. **Test:** all listed, all not listed, a mix, the message included, no message.
	- *As built:*
		- **Subjects:** "Your event is listed: {title}", "Your event wasn't listed: {title}", or, for a mix, "Your event has been reviewed: {title}".
		- **The body:** one line per date ("November 13, 2026, 7:00 PM: Listed (see it)" or "…: Not listed"), in Seattle time. Then "Why: …" in plain words, but only when something wasn't listed and the reason has words (`other` has none). Then the curator's message, with its line breaks kept. Last, a link to "My submissions."
		- Everything the submitter or curator typed is HTML-escaped, including `{` and `}`, so typed text can't trigger a `FormatString` placeholder.
		- The tests also cover escaping, the `\r\n` line endings, and the words for each reason.
- [x] 3.3 `submission_settings.{h,cpp}` (OQ3), the rate limits as settings:
	- **Keys:** `kEventSubmissionMaxPendingDates` (`"event_submission_max_pending_dates"`) and `kEventSubmissionMaxPerDay` (`"event_submission_max_per_day"`) go in `app_secret_keys.h`, the app's first keys of its own. Their defaults, `"10"` and `"5"`, go in `app_secret_values.cpp`.
	- `struct SubmissionLimits { int64_t maxPendingDates; int64_t maxSubmissionsPerDay; }`, plus each limit's default and range as constants, so the endpoint and the page never hard-code them.
	- `LoadSubmissionLimits(SecretsHelper&, Transaction&) → SubmissionLimits`. A blank, non-numeric or out-of-range stored value reads as the default.
	- `SaveSubmissionLimits(SecretsHelper&, Transaction&, partial) → SaveLimitsResult`. Only the fields present are written. Any out-of-range field refuses the whole save with `LIMIT_OUT_OF_RANGE` and the field's name, and nothing is written (the Site Theme rule: a half-saved form is worse than a refused one).

	**Tests** (`submission_settings_test.cpp`):
	- the defaults with nothing stored;
	- save then load;
	- blank, junk and out-of-range stored values each read as the default;
	- a save with one bad field writes neither field;
	- saving one field leaves the other alone;
	- `AppSecretValuesTest.FrameworkAndAppKeySetsDoNotOverlap` still green with the two new keys.

	*As built:* as planned. Two tests were added: the registered defaults ("10" and "5") match the code's defaults, and the range ends (1 and 100, 1 and 50) save.
	- *Renamed in §3.4 (v0.6):* once the switch joined the limits, the names above became `SubmissionSettings`, `SubmissionSettingsUpdate`, `SaveSettingsResult`, `LoadSubmissionSettings` and `SaveSubmissionSettings` (`result.settings`). Nothing else changed.
- [x] 3.4 **The pause switch** (OQ10, added v0.5; see "Pause switch"):
	- the key `kEventSubmissionsPaused` (`"event_submissions_paused"`) in `app_secret_keys.h`, with its default `"false"` in `app_secret_values.cpp`;
	- the §3.3 load and save gain a third field, `submissionsPaused`. Only `"true"` reads as paused. A save writes `"true"` or `"false"`, and it is part of the same all-or-nothing save as the limits;
	- `Submit` returns `SUBMISSIONS_PAUSED` (with the notice as its message) right after the verified-email check.

	**Tests:**
	- the switch reads as open with nothing stored, and with a blank or junk value;
	- save then load;
	- saving the switch leaves the limits alone, and saving a limit leaves the switch alone;
	- a paused `Submit` writes nothing, and the same request goes through once it's unpaused;
	- the registered default matches the code's default.

	*As built:*
	- **Where the check sits:** right after the verified-email check, before the honeypot and every field. A paused form gets the notice even when a field is wrong; a bot gets it too.
	- **All or nothing:** a save with an out-of-range limit writes neither the limits nor the switch.
	- **Tests:**
		- `OnlyTrueStoredPausesSubmissions` (new): `""`, `"false"`, `"yes"`, `"TRUE"`, `"True"`, `"1"`, `" true"` and `"true "` all read as open;
		- `SaveThenLoad` now pauses and then resumes, and checks the stored `"true"` / `"false"`;
		- `SavingOneFieldLeavesTheOthers` covers the switch alone and a limit alone;
		- `OneBadFieldWritesNothing` checks the switch isn't written either;
		- `AppSecretDefaultsMatchTheCodeDefaults` (renamed from `…TheLimitDefaults`) covers the switch's `"false"`, and so does `AppSecretValuesTest.RegistersTheSubmissionSettingDefaults` (renamed);
		- `SubmissionHelperTest.APausedSubmitWritesNothing` (new): refused while paused, a bad form hears "paused" too, "My submissions" and withdraw still work, and the same request goes through once unpaused.

### 4. endpoints (EV1 §5 conventions: PascalCase methods, volatile anchors, `handle_full` tests with `ThreadPool::Shutdown()`)

*§4.1–4.5 done 11/2, together with §3.1–3.3 (§4.6 was added in v0.5) — Windows: 2312 passed. Linux: 2312 passed. 22 of the new tests are here:*
- *9 in `event_submissions_test.cpp`;*
- *5 in `admin_event_submission_settings_test.cpp`;*
- *4 in `admin_review_submission_test.cpp`;*
- *3 more in `admin_review_event_test.cpp`;*
- *1 more in `crud_test.cpp`.*

*§4.6 done 11/2, together with §3.4 and §6.1 — Windows: 2324 passed. Linux: 2324 passed. 4 of the 12 new tests are here.*

*The tests share two new helpers in `events_endpoint_test_support`: `SwitchTo` (sign back in as a person already created) and `AddSubmission` (a sample submission written through `SubmissionHelper`).*

- [x] 4.1 `event_submissions.cpp`, one TU and one anchor:
	- `POST /api/event_submissions`: signed in and verified. Body `{title, dates:[{starts_at_us, ends_at_us?}], venue_id?, location_text?, description?, url?, cost_text?, category_slugs?[], scene_tag_slugs?[], regular_thing?, relationship?, submitter_note?, agreed:true, website?}` (`website` is the honeypot). Response `{submission_id, event_ids, ignored_slugs, possible_duplicates}`.
	- `GET /api/event_submissions/mine`.
	- `POST /api/event_submissions/<int>/withdraw`.

	**Tests:** 401 signed out · 403 unverified · 400 per validation family, with `error_code` · 429 at each limit · the happy path's rows · `mine` lists only your own, with statuses · withdraw · someone else's withdraw is a 404, so another person's submission ids reveal nothing.

	*As built:*
	- **Ignored slugs are reported separately for each kind:** `ignored_category_slugs` and `ignored_scene_tag_slugs` replace `ignored_slugs`.
	- **Each `possible_duplicates` entry** is `{date_index, event_id, title, starts_at_us}`.
	- **Errors:**
		- A 400 carries `error_code`, `field` and, for a date, `date_index`.
		- A wrong JSON type (a number for the title, say) is a 400 naming the field. It is refused before the helper sees it.
		- `EMAIL_NOT_VERIFIED` is a 403, and `RATE_LIMITED` is a 429 (see "Rate limits").
	- **The honeypot** answers 200 with `submission_id: 0`.
	- **`GET …/mine`** returns `{items:[{id, created_us, relationship, regular_thing, submitter_note, reject_reason, message_to_submitter, dates:[{event_id, title, starts_at_us, ends_at_us|null, state}]}]}`, newest first.
		- `state` is `waiting`, `listed`, `not_listed`, `withdrawn` or `past`.
		- Dates are in start order.
		- No curator note is ever included.
	- **Withdraw** returns `{submission_id, withdrawn_event_ids}`.
		- Someone else's submission and a missing one both get the same 404 body.
		- A second withdraw is a 400 `NOTHING_PENDING`.
- [x] 4.2 Extend `admin_review_event.cpp`: optional `reason` and `message_to_submitter`, stored on the submission. After a successful review it calls `OnDateReviewed`, and on a notice it sends the email (§3.2) and stamps it. New sibling route `POST /api/admin/review_submission/<int>` `{action, reason?, notes?, message_to_submitter?}` approves or rejects every pending date of a submission in one transaction and sends one email.

	**Tests:**
	- a reviewed submitted date stores the reason and message;
	- the email is sent once, after the last date;
	- the group route decides all pending dates and leaves decided ones alone;
	- a mail failure still returns 200 and writes an `admin_alerts` row;
	- the existing review tests stay green.

	The fake mail sender is the framework's test hook. Check `util/mail/` for the exact seam before writing these.

	*As built:*
	- **Each route** checks `manage_events` first, then reads the body, then hands off to `SubmissionHelper` (§3.1). The body reader is shared by both routes (`review_request_body.{h,cpp}`).
	- **Responses:**
		- `review_event` returns `{event_id, status, decision_emailed}`.
		- `review_submission` returns `{submission_id, status, decided_event_ids, decision_emailed}`.
	- **Errors:**
		- A bad decision is a 400 with `error_code` and `field`: `BAD_REASON` names `reason`, and `FIELD_TOO_LONG` names `message_to_submitter`.
		- For the group route, an unknown submission is a 404, and one with nothing pending is a 400 `NOTHING_PENDING`.
	- **The failed send is tested one layer down.** honuware's endpoint test harness wires in a fake mail sender that always succeeds and can't be swapped, so an endpoint test can't make a send fail. The "returns 200 and writes an `admin_alerts` row" case is therefore tested in §3.1 (`AFailedSendAlertsAndReleasesTheClaim`). The endpoint only passes the result through.
	- **The other cases are tested here:**
		- the stored reason and message;
		- exactly one email, sent with the last date, and none on a later re-decision;
		- the group route leaving decided dates alone;
		- a reason on a feed's event, ignored with no email.
- [x] 4.3 The queue needs to read submissions. Rather than a new endpoint, `event_submissions` goes into the generic CRUD access through its `manage_events` table permission (§1.3), the way EV2 §3.7 reads `events`. **Test:** `crud_test.cpp`, where an admin reads it and a signed-out caller is refused.
	- *As built:* `OnlyManageEventsReadsEventSubmissions` runs the real seed. A curator with `manage_events` (not a full admin, since curators are the real audience) gets 200 and the row. A signed-out visitor and a signed-in member without the permission both get 400, the generic contract's "not an allowed table."
- [x] 4.4 Shared-file one-liners: the anchors, the CMakeLists sources.
	- *As built:* three new anchors in `web_app.cpp`, one per TU. The settings TU's GET anchor also carries its PUT. The submitter TU's `PostEventSubmission` anchor also carries `mine` and withdraw.
- [x] 4.5 `admin_event_submission_settings.cpp` (OQ3), one TU and one anchor, gated by `manage_events` (OQ9):
	- `GET /api/admin/event_submission_settings` → `{max_pending_dates: {value, default, min, max}, max_submissions_per_day: {…}}`;
	- `PUT /api/admin/event_submission_settings` with `{max_pending_dates?, max_submissions_per_day?}` → the same shape, as saved.

	**Tests:** 401 signed out · 403 without `manage_events` · GET returns the defaults and ranges · PUT one field leaves the other · 400 `LIMIT_OUT_OF_RANGE` names the field and writes nothing · after lowering the pending limit to 2, the next `POST /api/event_submissions` over it is a 429 whose message says 2.

	*As built:* as planned. In a PUT, a missing field and a `null` field both mean "leave it as it is." Three PUTs are 400s:
	- a field that isn't a whole number (`"ten"`, `2.5`), which names the field;
	- a body with neither field;
	- a body that isn't JSON.
- [x] 4.6 **The pause switch** (OQ10, added v0.5; see "Pause switch"):
	- `POST /api/event_submissions` answers `SUBMISSIONS_PAUSED` with a 503, its notice as `detail`;
	- new public route `GET /api/event_submissions/status` → `{accepting_submissions}`, with no sign-in needed. It is in the same TU, so it rides the existing anchor;
	- the settings GET and PUT gain `submissions_paused: {value, default}`. A PUT accepts `true` or `false`; anything else is a 400 that names the field. A PUT with only the switch is allowed.

	**Tests:**
	- while paused, a submit is a 503 with `SUBMISSIONS_PAUSED`, and `mine` and withdraw still work;
	- the status route answers signed out, both paused and open;
	- the PUT flips the switch and leaves the limits alone, and a non-boolean is a 400;
	- the 401 and 403 cases cover the switch too.

	*As built:* as planned.
	- **The 503's body** carries `error_code` and `detail`, and no `field`.
	- **The status route** is `GetEventSubmissionStatus` in `event_submissions.cpp`. It rides the `PostEventSubmission` anchor.
	- **The PUT:**
		- `submissions_paused` must be a JSON boolean. `"true"`, `1`, `0` and `"yes"` are each a 400, "submissions_paused must be true or false", naming the field.
		- `null` means "leave it," as for the limits.
		- A body with nothing to change is a 400, "No submission settings in the request."
		- An out-of-range limit sent beside the switch writes neither.
	- **Tests:**
		- in `event_submissions_test.cpp`, two new: `APausedSubmitIs503ButMineAndWithdrawStillWork` and `TheStatusRouteAnswersSignedOut`;
		- in `admin_event_submission_settings_test.cpp`, two new: `ThePauseSwitchFlipsOnItsOwn` and `PausingAppliesToTheNextSubmission` (pause by PUT, the next submit is a 503, resume, it goes through);
		- the existing five now check the switch in every response; the 401/403 test also sends a switch-only PUT, and `BadValuesAre400AndWriteNothing` covers the non-booleans.

### 5. client (`ui/src/app/`)

*§5 done 11/3. Client only, so no C++ run. vitest: 63 files, 419 passed (was 53 files, 303). `ng build` local, development and production all succeed; see §7.2.*

- [x] 5.1 Access layer: `core/event-submissions-access/` (interface, HTTP, mock, providers; the `events-admin-access` precedent), with `submit`, `getMine` and `withdraw`. The mock keeps submissions in memory and fakes duplicate hints. **Spec:** URLs and bodies, and the mock's behavior.
	- *Added v0.5:* `getStatus` (the public `GET /api/event_submissions/status`, §4.6). The mock can be paused.
	- *As built:*
		- **Errors.** Every call errors with a `SubmissionProblem` (`status`, `error_code`, `field`, `date_index`, `detail`), read from the server's problem body by `toSubmissionProblem`. Pages never see a raw HTTP error. A reply with no problem body gets a plain "Something went wrong" message.
		- **The offline loop works end to end.** The mock writes into the same in-memory store the `/admin/events` queue reads: an `event_submissions` row, plus pending `events` rows with `origin user_submitted` and their tags. So a form sent offline shows up in the queue, and a decision there shows up on "My submissions."
		- **The mock runs the server's checks with the server's messages,** in the server's order: signed in, the pause switch, the honeypot, the fields, the venue, then both limits. Its duplicate hints come from approved events only, by the same two rules (`core/utils/duplicate-hints.ts`, which the queue uses too).
		- **One settings store for the whole offline app** (`SubmissionSettingsMockStore`). Pausing on the Submission limits page closes the offline form too.
		- **The offline demo now seeds two submissions,** so the queue's grouping and flags show without sending one:
			- Ada's two-date "Queer Craft Night," a regular thing with a note and no link;
			- Grace's "Leather Night!", an hour after the listed Leather Night at the same venue, so it's flagged as a possible duplicate.
		- **`events-admin-access` changed too** (for §5.5 and §5.6):
			- `reviewEvent` takes a decision (`notes`, plus `reason` and `message_to_submitter` for a submitted event);
			- new `reviewSubmission`, `getSubmissionSettings` and `saveSubmissionSettings`;
			- the responses carry `decision_emailed`.
		- **Specs:** 10 for the HTTP side (URLs, bodies, `withCredentials`, the problem mapping, the 503, filling in missing fields), 12 for the mock (the rows it writes, hints, the 503, the honeypot, the field checks, both limits, each date state, withdraw), 6 + 8 for `events-admin-access`, 4 for the duplicate rules.
- [x] 5.2 `pages/events/submit-event.*` (`/events/submit`, ahead of `:id` in `events.routes.ts`).
	- Signed out: a short explainer with sign-in and register buttons that return here.
	- Unverified: "confirm your email" with a resend link.
		- *Note from §3–4 (v0.4):* honuware's sign-in refuses an unconfirmed account, so this state is nearly unreachable. Keep it as a small fallback that also handles the server's 403 `EMAIL_NOT_VERIFIED`, not as a designed screen.
	- **Paused** (*added v0.5*, OQ10): the page checks `getStatus` on load. When submissions are paused, it shows the notice, plus the single-intake line so nobody sends the event another way, instead of the form, whether the visitor is signed in or not. A 503 `SUBMISSIONS_PAUSED` on send (paused while the form was open) shows the same notice and keeps what was typed.
	- **The form:**
		- the single-intake banner;
		- title;
		- a date list (add or remove rows, 1–12, each a date, start time and optional end time in Seattle time);
		- venue type-ahead, or "Somewhere else" with a place field;
		- description, link and cost;
		- up to 3 category and 3 scene chips;
		- "This is a regular thing";
		- "How do you know about it?" (relationship);
		- a note to curators;
		- the agreement checkbox;
		- the hidden honeypot.
	- **After sending:** "Thanks, it's waiting for review. We'll email you when it's decided," any possible duplicates with links ("if it's already listed, you can withdraw yours"), and links to "My submissions" and "Submit another."

	**Specs:** Seattle time to `_us` for several dates (reuse the form-rule tests' DST fixtures); the 12-date cap; each server error code shown next to the right field; signed-out and unverified states; duplicates shown; the honeypot never visible; the paused notice on load, and on a 503 with the typed text kept.

	*As built:*
	- **The form's rules are in `submit-event-form.ts`** (`composeSubmission`), tested on their own. Each date row reuses the event editor's Seattle-time rule: an end time earlier than the start, with no end date, means the next morning.
	- **Additions to the spec:**
		- **An optional "End date, if another day" on each row,** so a festival spanning several days fits. The spec listed only an end time.
		- **The browser asks for a place:** a venue from the list, or "Somewhere else" with text. The server accepts neither, so this is the browser being stricter.
		- **"Check again" on the paused notice** re-reads the status, so nobody has to reload. A status that can't be read counts as open; the send says if it isn't.
	- **Sign-in returns here.** `/events` joined the app's `returnUrlAllowlist` so `/login?returnUrl=/events/submit` is honored.
		- **Register can't return here:** honuware's register page takes no return address. The notice says to confirm the email, then sign in and come back.
	- **Unverified:** a plain message, with no resend link. honuware has no resend-confirmation call, and the state is a fallback anyway (v0.4 note).
	- **A refusal shows in its place.** One with a field and a `date_index` shows under that date row. One with a form field shows under the field. Anything else (a rate limit) shows above Send. `EMAIL_NOT_VERIFIED` switches to the unverified notice, and `SUBMISSIONS_PAUSED` to the paused one, keeping what was typed.
	- **Tags:** once 3 of a kind are picked, the rest of that kind's chips are disabled.
	- **The honeypot** is a "Website" field moved off-screen by the stylesheet, with `aria-hidden`, `tabindex=-1` and `autocomplete=off`. It's sent only when something filled it in.
	- **After sending,** a possible duplicate says which of your dates it matches ("your date 2") when there's more than one. A note appears if some tags weren't available.
	- **Dates and times use honuware's picker** (`hw-simple-date` from `@honuware/ui/controls`; *changed v0.8*, at Mason's request). Each row has a calendar for the start date, a time list for the start time (every 15 minutes, and any time can be typed), then the same for the end time and end date.
		- **The form still holds text** ("2026-10-31", "22:00"), so `composeSubmission` is unchanged. `core/utils/date-picker-values.ts` converts both ways by reading the picker's local date and clock time, so what the picker shows is what's sent, whatever the browser's time zone.
		- **Three things the page handles around the control:**
			- The control announces only readable values, so clearing a box or typing something unreadable wouldn't reach the form. The page also reads the picker's own value as it's typed in.
			- A picker takes its starting value once. Feeding each pick back in would rewrite the box mid-typing. When the form comes back after a pause, the date rows are rebuilt, so the pickers show what was typed.
			- The control's own date-adapter import doesn't reach it inside another page, so the page provides Material's native adapter. It also sets the outline look so the pickers match the other fields.
		- *Added v0.9:* a row whose end time is earlier than its start, with no end date, says so underneath ("Ends the next day: Sat, Oct 31, 2:00 AM."). The note appears only in that case. It's the event editor's `nextDayEndNote`.
	- **Specs:** 7 for the form rules (including both 2026 DST nights in one submission), 28 for the page and 5 for the picker conversions. Among the page's: every refusal code in its place; the 503 bringing the form back with the title, description, venue and dates intact; and typing, picking and clearing in the pickers.
- [x] 5.3 `pages/account/my-submissions.*` (`/account/submissions`, signed in): cards per submission with date rows and status chips, the reason and message when not listed, a link when listed, and Withdraw while pending, with a confirm in the page, not a browser pop-up. **Specs:** each status renders; withdraw updates in place.
	- *As built:*
		- **The route** sits behind `AuthGuard`, beside `/account`. The page is in the initial bundle like the other account pages (see §7.2).
		- **Each card** has the title (with "(3 dates)" when there are several), when it was sent, the relationship, "A regular thing," and a row per date with its state chip. A listed date has a "See it" link.
		- **The reason** uses the decision email's words. It shows only when a date was turned down or went past (`not_listed`, `past`), so a withdrawal gets no "Why." The curator's message shows as a quote.
		- **Withdraw** appears while any date is waiting. Its confirm says how many dates it takes out, and that anything listed stays listed. On success, those dates turn to Withdrawn in place. A refusal toasts the server's message.
		- **No submissions** shows a link to the form.
		- **Specs:** 10 (each state, the reason and message, the link, Withdraw only while waiting, confirm and cancel, the in-place update, a refusal, empty, a failed load).
- [x] 5.4 Links: a "Submit an event" button on the events list header and the empty state; the header's account menu gets "My submissions"; the footer gets "Submit an event." **Specs:** the existing header and footer specs updated.
	- *As built:*
		- **The footer also gets a line:** "Know of an event? Submit it here. It's the only way we take listings." That repeats the single-intake message where people look for contact details.
		- **There was no footer spec,** so `footer.spec.ts` is new (3 tests). The header spec gains the menu test. The events list spec checks the button and the empty-state link.
		- **The header and footer are Stream C's files.** The PR should say so.
- [x] 5.5 Queue polish in `pages/admin/manage-events.*`:
	- the origin badge and submitter;
	- the note and relationship;
	- grouping by `submission_id` with Approve all / Reject all;
	- duplicate and no-link flags;
		- *Note from §3–4 (v0.4):* the duplicate flag is worked out in the browser from the queue's rows. The server's hints go only to the submitter and cover approved events only (see "Duplicate hints"). Use the same two rules as `FindDuplicateHints`:
			- same venue, or the same title once it is lower-cased with everything but letters and digits removed;
			- starts within 3 hours, either way.
	- the in-page reject panel (reason, curator note, message to the submitter), replacing `window.prompt`.
		- *Note from §3–4 (v0.4):* use the review responses' `decision_emailed` to confirm the email went, e.g. "Decided; the submitter has been emailed."

	- *Added v0.5 (OQ10):* while submissions are paused, a banner at the top reads "Submissions are paused," with a link to the Submission limits page to turn them back on.

	**Specs:** grouping; approve-all calls the group route once; the reject panel sends all three fields; non-submitted events look as before; the banner shows only while paused.

	*As built:*
	- **Grouping:** the queue stays in start order. A submission's dates sit together in one box, where its first date falls. A curator's or a feed's event stands alone and looks as it did. Approve all / Reject all appear only for a submission with more than one date waiting.
	- **The box's header:** "Submitted by Ada Lovelace," the relationship, "A regular thing," and the note as a quote.
		- **Names** come from the generic editor's people lookup. If that can't be read, it falls back to "member #2."
	- **The duplicate flag** applies to submitted events only. It compares against the rest of the queue and the latest 500 approved events, never the submission's own dates. Each flag links to the event it points at ("Possible duplicate of #103 Leather Night"). "No link" shows when the URL is blank.
	- **The reject panel** opens under the event, or under the submission for Reject all.
		- **The reason** (six choices: Already listed, Not a fit, Missing details, Already over, Spam, Other, or none) and **the message to the submitter** appear only for submitted events. For a curator's own event the panel is just the note, as before.
		- **A blank reason or message is left out of the request.**
	- **The toast** adds "The submitter has been emailed." when `decision_emailed` is true. For example: "Approved all 2 dates of "Queer Craft Night". The submitter has been emailed."
	- **The paused banner** links to the Submission limits page ("Turn them back on").
	- **Other details:**
		- the header also has the "Submission limits" button (§5.6);
		- if the settings can't be read, the banner stays hidden rather than the page failing.
	- **Specs:** the queue's 3 existing tests rewritten for the panel and the seeded submissions, plus 10 new. Among the new: approve-all is one `reviewSubmission` call and no `reviewEvent`; the panel's three fields reach the request and the stored submission; the email note appears only on the last date.
	- **Reworked v0.9, at Mason's request** ("hard to see," and the title came after who sent it):
		- **Each entry is a card.** It's white on the cream page, raised with the site's card shadow, with space between cards.
		- **The top line is what a decision needs:**
			- the title first, a size up, in the heading font;
			- the date and time ("Fri, Aug 14 · 10:00 PM – 12:00 AM"), plus ", and 1 more date" for a submission;
			- the flags (possible duplicate, no link);
			- Approve and Reject, or Approve all and Reject all.
		- **Kept on the top line on purpose:** the flags, so a curator sees a likely duplicate without opening the card.
		- **"Details" opens the rest, closed by default:**
			- who sent it, the relationship, "A regular thing," and the note;
			- Where, Cost, Link (opens in a new tab) and Description;
			- for one date, Edit and "See its page";
			- for a submission, each date with its own Approve, Reject, Edit and "See its page."
		- **The title is no longer a link.** It used to open the public page, which has no Approve or Reject. That page is now "See its page" in the details.
		- **Edit** opens the event in the Edit Event tab (EV2 §3.7) and scrolls to it.
		- **The sample submissions now have descriptions,** so the details show offline.
		- **Specs:** the queue's tests updated for the new fields, plus 7 for the cards: the order of the top line, the summed-up dates, closed until asked, the submitter in the details, each date's own buttons, the curator's own event, and Edit.
- [x] 5.6 **Submission limits page** (OQ3): `pages/admin/submission-settings.*` at `/admin/events/settings`, registered ahead of any `/admin/events/:id` route, with a "Submission limits" link in the `/admin/events` header.
	- `getSubmissionSettings` and `saveSubmissionSettings` go on `events-admin-access` (interface, HTTP and mock).
	- **The page:**
		- "Dates one person can have waiting for review" and "Submissions one person can send in 24 hours";
		- each a number field with its default and allowed range shown beside it, taken from the GET rather than hard-coded;
		- Save (enabled only when something changed) and "Reset to defaults";
		- a server `LIMIT_OUT_OF_RANGE` shown next to the field it names;
		- *added v0.5 (OQ10):* at the top, a **"Taking submissions / Paused"** switch. It saves on its own, apart from the limits' Save. Pausing asks for an in-page confirmation ("Nobody will be able to submit an event until you turn this back on"); unpausing doesn't. "Reset to defaults" resets the limits only, never the switch.

	**Specs:** loads and shows the values; Save sends only the changed fields; reset fills in the defaults; a server range error lands on the right field; signed-out and non-curator visitors are redirected, the same as `/admin/events`; pausing confirms first and sends only the switch; reset leaves the switch alone.

	*As built:*
	- **Each limit's hint** reads "Default 10 · allowed 1 to 100," from the GET.
	- **Save** sends only the limits that differ from what's saved.
		- **The browser checks the range first,** so a value out of range never leaves the page.
		- **A server `LIMIT_OUT_OF_RANGE`** shows under the field it names, in the page's own words ("Enter a whole number from 1 to 50."), not the server's.
	- **"Reset to defaults"** only fills in the fields. Save applies them, so a slip can be undone.
	- **The switch** saves on its own and sends only `submissions_paused`.
		- **Turning it off** shows the in-page confirm. The switch stays on until "Pause submissions" is pressed.
		- **The save updates only the switch,** so a limit being typed isn't lost.
	- **Access:** the route is under `/admin`, so it has `/admin`'s guards (`AuthGuard` + `AdminGuard`). A signed-out visitor goes to sign in, then back here. A signed-in non-admin goes home. That's the same as `/admin/events`, which is what the spec asks. (The server checks `manage_events`, per OQ9.)
	- **Specs:** 12, including the redirects through the app's real `/admin` route.

### 6. test_helper (`src/test_helper/commands/submission_commands.{h,cpp}`)

*§6.1 done 11/2, together with §3.4 and §4.6 — Windows: 2324 passed. Linux: 2324 passed. 6 of the 12 new tests are here.*

- [x] 6.1 Two commands:
	- `submit-event [se] --as=<email> --title=… --starts_in_hours=N [--dates=3] [--venue_id=N]`, which creates a verified non-admin demo person if the email is new;
	- `list-submissions [ls] [--as=<email>]`.

	**Tests** (`submission_commands_test.cpp`): rows created as that person; the limits enforced through the command too. *The "Demo:" title prefix convention from EV1 §7.4 applies.*

	*As built:* three commands, in a new "Submissions" category.
	- **`submit-event`** goes through `SubmissionHelper::Submit` with the helper's real settings, so the pause switch and both limits apply exactly as on the form.
		- The dates are weekly, the first N hours from now. "Demo: " is added to the title unless it's already there.
		- A new email becomes a verified member named "Demo Submitter," with no roles. Its random password is printed once, so you can sign in as them and see "My submissions."
		- A refusal prints the error code, the field, the date, and the message, and exits 1.
	- **`list-submissions`** shows each submission and each date's state. Without `--as`, it shows the logged-in person's.
	- **New: `submission-settings [ss] [--paused=true|false] [--max_pending_dates=N] [--max_submissions_per_day=N]`.** With no flags, it shows the settings. With flags, it saves them through `SaveSubmissionSettings`, with the same checks as the page. It's the command-line way to pause submissions during a spam wave, and the tests use it to prove the limits reach `submit-event`.
	- **One-shot mode:** `main.cpp` gains `--as`, `--dates`, `--paused`, `--max_pending_dates` and `--max_submissions_per_day`.
	- **Tests** (6 in `submission_commands_test.cpp`):
		- the submitter created verified, with the dates pending, weekly, titled "Demo: …" and made by them;
		- a second submit reusing the person, with no double prefix;
		- the command's own flag checks and the form's checks (too soon, 13 dates, unknown venue) refusing with nothing written;
		- a lowered pending limit and the pause switch, both set with `submission-settings`, holding `submit-event`;
		- `submission-settings` showing the values, and refusing a bad value without saving the good one beside it;
		- `list-submissions` showing "listed" and "waiting," the same with `--as` or logged in.

### 7. Gates

*(Bucket-exit gates run 11/3. 7.1–7.3 passed. The floor change is uncommitted (Mason commits). Remaining: 7.4, Mason's or Levi's manual loop.)*

- [x] 7.1 Docker suite green per slice, Windows too ("Windows: N passed. Linux: M passed."); raise the floor at bucket exit (EV1 §7.2 policy).
	- *Per slice:* each slice above records its run, and each was green on both platforms.
	- *Bucket exit, 11/3* (on `55f7a5f`, with the floor change below):
		- **Windows:** x64-Debug, 2324 passed. The tree was already current ("no work to do").
		- **Linux:** a strictly pinned Release gate:
			- no `HONUWARE_SRC_DIR`, so FetchContent cloned honuware at the pin, `04f88ee…`;
			- no build-cache volume, so all 807 sources compiled from scratch;
			- it printed `tests executed: 2324 (floor: 2314)` and `[communityfinder] OK`, and 2324/2324 passed.
	- **The floor** (`MIN_EXPECTED_TESTS` in `server/docker/build_and_test.sh`) went from 2221 to **2314**: the 2324 actual, minus 10. The header comment records the EV3 bucket-exit count. Uncommitted; Mason commits it.
	- The count hasn't moved since v0.6 (2324): §5 and the later client work added no C++ tests.
- [x] 7.2 `ng build` for local, development and production; vitest green, with the new count recorded.
	- *Done 11/3:*
		- **vitest:** 63 files, 419 passed (was 53 and 303; +116 tests in 10 new spec files and 7 extended ones).
		- **Builds:** local, development and production all build.
		- **Production budget warning:** it's the old one; the initial bundle has been over its 500 kB budget since before EV2 (OQ10 there). RT4's pre-launch pass owns it.
		- **Initial bundle:** 882.65 kB at `c30000b`, built from a copy of that commit, and 911.77 kB now. That's +29.1 kB, or +6.6 kB compressed. Almost all of it is in `main`:
			- the "My submissions" page (eager, like the other account pages);
			- the submissions access layer, with its offline mock;
			- the larger review-access layer.
			- As with EV2, the mock is demo code that production carries. Making "My submissions" load lazily would save a few kB; that's left for RT4's pass.
		- **The submit form loads separately.** The lazy `events-routes` file grew from 43 kB to 152 kB, mostly the Material form controls (autocomplete, chips, radio, select).
	- **A test-runner quirk, and the rule it sets.** The unit-test runner rewrites imports in its own way (Vite's SSR transform). It leaves an imported constant unrewritten when it's a class field's whole initializer, as in `readonly maxDates = MAX_SUBMISSION_DATES`.
		- **The symptom:** when the spec files are bundled together and the constant lands in another chunk, the field reads `undefined`. Here, the 12-date cap's button never disabled in the full run, though it passed alone.
		- **The app build is unaffected.** This was checked in the production bundle.
		- **The fix:** the three such fields (`maxDates`, `relationships`, `rejectReasons`) are now getters.
		- **The rule for client code:** expose an imported constant to a template through a getter, not a field. A constant from the component's own file is fine as a field.
- [x] 7.3 Live seed check after §1 (destructive, announced): `event_submissions` present with its CHECKs and index, `events.submission_id` FK and `events_submission_idx` present, twelve tables mapped to `manage_events`, nothing new in `allowed_tables`. The rate-limit keys and the pause key need no seed check: a database without them reads the defaults (§3.3, §3.4).
	- *Passed 11/3,* at Mason's request ("implement 7. Gates"). Claude ran it with the Windows x64-Debug `communityfinder_database_helper.exe`, built from the current tree, with the env from `launch_defaults.local.json`.
	- **Mason's dev data was kept.** Unlike EV1's check, this one didn't wipe the dev database:
		1. it was renamed aside (`communityfinder_kept_20261103`) with nothing connected;
		2. `--recreate_database` built a fresh `communityfinder` (exit 0), which the checks ran on;
		3. the fresh copy was dropped and the dev database renamed back.
		- A before-and-after fingerprint matched: 59 tables, 3 people, 29 events, 1 submission, and the same latest event update.
	- **`event_submissions`:**
		- all ten columns, with the specced defaults and nullability;
		- `event_submissions_relationship_check` (the five relationships) and `event_submissions_reject_reason_check` (the six reasons plus `withdrawn` and `expired`);
		- `event_submissions_person_created_idx` on `(submitted_by_person_id, created_us)`.
	- **`events`:** `fk_events_submission_id`, `ON DELETE CASCADE`, and `events_submission_idx` on `submission_id`.
	- **`manage_events`:** granted to `admin`, and mapped to exactly the 12 events-domain tables, `event_submissions` among them.
	- **`allowed_tables`** is unchanged: categories, neighborhoods, permission_implications, scene_tags, venues.
	- **Admin metadata:**
		- `event_submissions` is top-level and not nested, and `events` isn't nested either;
		- its friendly name is "Event Submissions" and its display template "Submission #{id}";
		- in its column info, the person id, "Decision Emailed," "Created" and "Updated" are read-only, as is `events.submission_id`.
	- **The settings keys are seeded after all.** `app_secret_values` writes them with the code's defaults: `event_submission_max_pending_dates` 10, `event_submission_max_per_day` 5, `event_submissions_paused` false. So a fresh database matches a database without them, and nothing needs changing. The note above was only imprecise.
	- **A rolled-back insert test,** all in one transaction and then rolled back:
		- **Defaults:** a submission given only its submitter took every default.
		- **Cascade:** three `user_submitted` dates pointing at it came in pending, and deleting the submission deleted all three.
		- **Accepted:** all eight reject reasons.
		- **Refused:**
			- an unknown relationship ("fan") and an unknown reason ("boring"), by their CHECKs;
			- a date pointing at a missing submission, by the FK;
			- a submission with no submitter, by NOT NULL.
- [ ] 7.4 **Manual loop (Mason or Levi):**
	1. Register a fresh account and confirm its email. The form refuses it before confirmation.
	2. Submit a three-date event.
	3. As an admin, open `/admin/events`: the three dates show grouped, with the badge.
	4. Approve two, then reject one with a message. One email arrives, listing all three outcomes.
	5. "My submissions" shows Listed, Listed, Not listed with the message.
	6. Submit again and withdraw it.
	7. Push past the pending limit and read the 429 message.
	8. On the Submission limits page, lower the pending limit to 2. The next submission that would go over 2 gets a 429 that says 2. Reset to defaults.
	9. Pause submissions (confirm the prompt). `/admin/events` shows the banner, and `/events/submit` shows the notice instead of the form, signed in and signed out. "My submissions" and withdraw still work. Turn submissions back on from the banner's link, and the form returns.

### 8. Date and time entry *(added 12/5/2026, at Mason's request)*

*(Mason, 12/5: put the start date and end date on one line, then the start time and end time — "On the create event, you have them at a diagonal." A new start date sets the end date when it's blank or earlier. Times default to 10 AM – 11 AM, and moving the start time moves the end time by the same amount: 10–11 to a 2 PM start ends at 3 PM, and 10–11:30 to a 3 PM start ends at 4:30 PM. "Exhaustively search the code base for this pattern." Built 12/5. Client only: no C++ changed.)*

- [x] 8.1 **Where the pattern is.** A search of `ui/src` for every start/end date or time entry found two forms:
	- the curator's event editor, the **New Event** and **Edit Event** tabs on `/admin/events` (`pages/admin/event-editor.*`);
	- the submit form's date rows, on `/events/submit` (`pages/events/submit-event.*`).
	- The other date boxes are single dates, not pairs (a listing report's "Since when?", for one).
	- **Manage Data's generic table editor** also edits `events.starts_at_us` and `ends_at_us`, but it's honuware's (`@honuware/ui`), so this change doesn't reach it. See OQ11.
		- *12/6 (OQ11):* it pairs them now too, through honuware. See §8.14.
- [x] 8.2 **The layout.** The start date sits beside the end date on one line, then the start time beside the end time, at every width.
	- One global class, `.date-time-pair` in `styles.scss`, draws both lines in both forms: two equal columns, at most 520px wide in all.
	- **Phone (≤600px):** at half a phone's width, a date box was too narrow and showed "12/23/20" (found in the walkthrough). The pickers' padding, gap, and calendar and clock buttons now tighten, so "12/23/2026" fits. The text stays 16px, below which iPhones zoom in on focus. The event editor's When box also has 4px less side padding on a phone.
- [x] 8.3 **New dates start at 10 AM – 11 AM**, with the dates blank:
	- the New Event tab, and the form it returns to when cleared (`NEW_EVENT_FORM`, with `DEFAULT_START_TIME` and `DEFAULT_END_TIME` in `manage-events-form.ts`);
	- every date row on the submit form, "Add another date" included (`NEW_SUBMIT_DATE` in `submit-event-form.ts`). See OQ12.
		- *Changed 12/6 (OQ12):* "Add another date" now copies the times of the row above. See §8.12.
- [x] 8.4 **The end date follows the start date.** A typed or picked start date becomes the end date when the end date is blank or earlier. A later end date is left alone, so a festival keeps its last day (`endDateForStartDate`). See OQ13.
	- *Changed 12/6 (OQ13):* once both dates are set, a new start date moves the end date by as many days. See §8.13.
- [x] 8.5 **The end time follows the start time,** by as much as the start moved (`endAfterStartTimeMove`):
	- 10:00–11:00, start moved to 2:00 PM: ends 3:00 PM;
	- 10:00–11:30, start moved to 3:00 PM: ends 4:30 PM;
	- **across midnight, the end date moves too:** 3:00–4:30 PM, start moved to 11:30 PM: ends 1:00 AM, and the end date becomes the next day. Moving the start back brings both back.
	- With no end time, the end stays blank. Each submit row follows its own start.
	- The pickers are updated through `setPicked` (`core/utils/date-picker-values.ts`).
- [x] 8.6 **An end date on the start's own day reads like a blank one.** The end date now fills in by itself, so a 10 PM – 2 AM night shows the start's date twice. An end time at or before the start is read as the next morning, with the "Ends the next day: …" note, as a blank end date always was. With no end time, that end date is fine too.
	- *Before,* the same date twice with an earlier end time was refused ("The end must be after the start."), and an end date with no end time was refused whatever its day. A blank end date behaved as it does now. A later end date with no end time is still refused ("Enter an end time too, or clear the end date.").
- [x] 8.7 **Opening an event always shows its end date.** *Done another way from v0.9,* which left the end date blank when the end time alone said it. Beside the start date, a blank end date looks unfinished, and the follow rules need a date to move. Leather Night now opens as Fri – Sat, 9:00 PM – 2:00 AM.
- [x] 8.8 **The submit form's remove button on a phone** (found in the walkthrough). A phone has no room for the row's × beside the pickers, so it had wrapped onto a line of its own, above the row's "Ends the next day" note.
	- Now, at 600px and under, the × gives way to a labelled **Remove date N** button under the row.
	- The note and any error sit directly under the row's times at every width.
	- Desktop keeps the ×.
- [x] 8.9 **Tests and builds** *(12/5)*:
	- **vitest:** 84 files, 733 passed (was 713). The 20 new tests cover the defaults, both follow rules (Mason's two examples, midnight and back, month end, multi-day, half-typed input), the same-day end date, the layout lines, and each submit row following on its own.
	- Type checks for the app and the specs are clean.
	- **Builds:** `ng build` local, development and production all succeed. The initial bundle is 916.65 kB (914.26 kB before); the production budget warning is the old one (§7.2).
	- No C++ changed, so there was no Windows or Linux run.
- [x] 8.10 **Checked in Playwright,** at 1440×900 and 390×844, on the offline demo: New Event, Edit Event (Leather Night), and Submit an event with two rows. Every rule in 8.3–8.7 behaved, at both sizes. The two phone bugs (8.2's clipped date, 8.8's remove button) were fixed and re-checked.
- [ ] 8.11 **Manual check (Mason):** the steps below, or the recording of them.
- [x] 8.12 **"Add another date" copies the times of the row above** (OQ12, 12/6). The new row's dates stay blank.
	- The first row, and a row added under one with no start time, still start at 10:00 AM – 11:00 AM.
	- A row above with no end time gives the new row none (`nextSubmitDate` in `submit-event-form.ts`).
- [x] 8.13 **A new start date keeps the end date as far after it** (OQ13, 12/6). Once both dates are set, moving the start date moves the end date by the same number of days:
	- a one-day event stays one day;
	- a three-day festival keeps three;
	- an overnight event keeps ending the morning after.
	- A blank end date still takes the start date, and the end never lands before the start (`endDateForStartDate(start, end, previousStart)` in `manage-events-form.ts`).
	- **While typing,** the distance is measured from the last whole start date, so a half-typed one (12/1 on the way to 12/18) doesn't lose it. The event editor keeps one (`lastStartDate`); the submit form keeps one per row.
- [x] 8.14 **Manage Data pairs a table's start and end columns too** (OQ11, 12/6). It's a honuware change, `@honuware/ui` 0.7.0. It's client only, so the C++ pin doesn't move.
	- **`hw-date-time-pair`** (`@honuware/ui/controls`) is a new control: start date beside end date, then start time beside end time, with §8's rules. A new row starts at 10–11, the end date and time follow the start, and the distance is kept. The rules are shared helpers in `@honuware/ui/foundation` (`endDateForStartDate`, `endAfterStartTimeMove`, `findStartEndColumns`).
	- **The generic row editor** (`hw-composite-row-control`) pairs two columns by name: the first `start` or `starts` word swapped for `end` or `ends`. So `starts_at_us` pairs with `ends_at_us`, and `lunch_start_us` with `lunch_end_us`.
		- Both must be shown, editable date columns, with no foreign key and no computed-date rule.
		- The pair sits where the start column was, and the rest of the form is unchanged.
		- Its time lists step by 20 minutes, like every honuware time box (CF's own forms step by 15).
	- **In CF,** `events.starts_at_us` and `ends_at_us` pair as "Starts" and "Ends". The offline demo's events table now has the server's labels and date type (`events-crud-mock.ts`), so the demo shows the pair too.
	- **Two honuware bugs, found in the walkthrough and fixed:**
		- *On a phone,* Manage Data's Edit page nested five padded boxes and left a 212px form, which clipped every field. The Edit and New pages now drop their side padding at 600px and under, which gives the form 292px.
		- *The table showed every future time as "just now"* (`formatMicroseconds`), so no upcoming event showed its date. A time more than a minute ahead now shows its date.
	- **knottyyoga** gets all of this when it moves to 0.7.0. See OQ14.
	- **The release:** `honuware-web-components` is shared with a knottyyoga session (Beta feedback Phase 12), which is adding its own `@honuware/ui` changes. That session says you've given it standing permission to commit and tag honuware.
		- Its plan: my files go in one commit, its own in another, and one 0.7.0 tag once both pass.
		- *Done 12/6:* this work is `b6c5f6f`, its own is `9b534c4`, and the release is `5a89453`, tagged `v0.7.0` and on npm.
		- CF's `ui` is on `@honuware/ui` 0.7.0 (`package.json` and the lock file, uncommitted). The walkthrough ran against a local build of the same code. With the published package, the vitest suite (743) and all three builds pass again, and the Manage Data checks pass at both sizes.
- [x] 8.15 **Tests and builds** *(12/6)*:
	- **CF vitest:** 84 files, 743 passed (was 733). The new tests cover:
		- OQ12: `nextSubmitDate`, and a second row copying 9 PM – 2 AM;
		- OQ13: a day moved earlier, a festival moved later, overnight across a year end and across spring DST, a half-typed date, and each row on its own;
		- the demo's Starts and Ends columns.
	- Type checks for the app and the specs are clean. `ng build` local, development and production all succeed; the initial bundle is 920.64 kB.
	- **honuware Karma:** 620 passed before the walkthrough's two fixes. With them, 631 ran on the shared tree: 628 passed. The 3 failures are the knottyyoga session's new developer-tool banner, still in progress; I told that session.
		- My new specs cover `date-time-pair` (the helpers and the control), the row editor's pairing, and the future-time format.
		- Lint is clean, and `ng build` succeeds.
	- No C++ changed, so there was no Windows or Linux run.
- [x] 8.16 **Checked in Playwright, and recorded** *(12/6)*, at 1440×900 and 390×844, on the offline demo: New Event, Edit Event, Submit an event and Manage Data.
	- The walkthrough asserts each step's Expect: desktop 34, phone 35, all passed.
	- It records the run, with a caption box that names each step and says what it does, and a red dot for the mouse (the knottyyoga review-packet recipe).
	- The recordings and every step's screenshot are in `Claude/Review/media/ev3-dt/`. The vault's `.gitignore` now leaves that folder out of git, as knottyyoga's vault does.
	- The two honuware bugs in §8.14 were found on the way and fixed.

#### 8.11 Manual verification steps

These are Mason's click-by-click steps for §8, including OQ11–OQ13. On 12/6, Claude ran each of them in Playwright on the offline demo, at desktop (1440×900) and phone (390×844) sizes, and recorded the runs. The bugs that run found are fixed (§8.14), so these steps describe what the screen shows now.

**The recording** (2¼ minutes; each step's caption says what to do and what follows):

![[Claude/Review/media/ev3-dt/ev3-dt-walkthrough-desktop.mp4]]

- **On a phone:** [[Claude/Review/media/ev3-dt/ev3-dt-walkthrough-phone.mp4|the same walkthrough at 390×844]].
- **A clip per part** is at the top of each section below.
- **Screenshots:** every step's screenshot, at both sizes, is in `Claude/Review/media/ev3-dt/`.
- **Only on this PC:** the recordings and the screenshots in that folder aren't in git. The pictures in these steps are, in `Sources/Images`.

##### Before you start

- **Use the offline demo.** It needs no server or database. In `ui`, run `npx ng serve` (the offline demo is its default) and open http://localhost:4201. The header says "CommunityFinder (mock)".
	- If your `ng serve -c development` is already using 4201, run `npx ng serve --port 4211` and open http://localhost:4211 instead.
- **Part 8.11.4 needs `@honuware/ui` 0.7.0,** which `ui/package.json` now asks for, and which your `ui/node_modules` already has. On another machine, run `npm install` in `ui` first.
- **Sign in** from the header's **Login** as `admin@communityfinder.local`, password `changeme`.
- **Use the app's own links and buttons.** The demo keeps you signed in only in memory, so reloading the page, or typing an address, signs you out.
- **Phone checks:** use Chrome's device toolbar (F12, then the phone icon, then "iPhone 12 Pro", which is 390×844). Each step is the same at both sizes unless it says otherwise.
- **The pickers:** click a time box for a list of times, and click one. The event editor's and the submit form's lists step by 15 minutes, and Manage Data's by 20. Click a date box's calendar button to pick a day, or type the date (like 12/18/2026) and press Tab.

##### 8.11.1 New Event

![[Claude/Review/media/ev3-dt/ev3-dt-desktop-part-A.mp4]]

1. Open your account menu ("Demo", at the right of the purple header), then **Admin Dashboard**, then the tile **Review, add, and edit events**.
2. Scroll past the review queue to the **New Event** tab, and click it if it isn't already the selected one.
	- *You'll see:* under **When**, "Times are Seattle time (Pacific). The end follows the start as you pick it. Clear the end time if it has no set end." Under that, **Start date** and **End date** side by side, both empty, and under them **Start time** 10:00 AM beside **End time** 11:00 AM.
3. In **Start date**, type `12/18/2026` and press Tab.
	- *You'll see:* **End date** 12/18/2026.
4. In **Start time**, pick **2:00 PM**.
	- *You'll see:* **End time** 3:00 PM.
5. Pick **Start time** 10:00 AM (the end goes to 11:00 AM), then **End time** 11:30 AM, then **Start time** 3:00 PM.
	- *You'll see:* **End time** 4:30 PM. The dates don't change.

![[ev3-dt-new-event-desktop.png|640]]

6. Pick **Start time** 11:30 PM.
	- *You'll see:* **End time** 1:00 AM, and **End date** 12/19/2026.
7. Click **Start date**'s calendar button and pick December 23.
	- *You'll see:* **End date** 12/24/2026. It moved the same 5 days as the start (OQ13), so the event still ends the night after. There's no note under the times, because the end date already says the next day.
	- *On a phone:* the dates and times show in full, like "12/23/2026" and "11:30 PM".

![[ev3-dt-new-event-next-day-phone.png|320]]

8. Pick **Start time** 10:00 AM.
	- *You'll see:* **End time** 11:30 AM, and **End date** back to 12/23/2026. The end moved back 13½ hours with the start.
9. In **Start date**, type `12/16/2026` and press Tab.
	- *You'll see:* **End date** 12/16/2026. A one-day event moved a week earlier stays one day. *(Before OQ13, the end date stayed on 12/23, a week later.)*
10. In **End date**, type `12/18/2026` and press Tab, making it a three-day festival. Then in **Start date**, type `12/22/2026` and press Tab.
	- *You'll see:* **End date** 12/24/2026. The festival keeps its three days.

![[ev3-dt-festival-desktop.png|640]]

##### 8.11.2 Edit Event: an overnight event

![[Claude/Review/media/ev3-dt/ev3-dt-desktop-part-B.mp4]]

1. On the same page, click the **Edit Event** tab.
2. In **Find an event to edit**, type `Leather`, and pick **Leather Night**, the one marked "Approved". (The demo puts it at 9:00 PM on this weekend's Friday, or the coming weekend's: on 12/6 that was Friday 12/4. While it's still ahead, it's under **Coming up** too.)
	- *You'll see:* **Start date** that Friday beside **End date** the Saturday after, and **Start time** 9:00 PM beside **End time** 2:00 AM.
3. In **Start date**, type the Friday a week later (on 12/6, `12/11/2026`) and press Tab.
	- *You'll see:* **End date** the Saturday after it (12/12/2026). The times don't change.
4. Pick **Start time** 10:00 PM.
	- *You'll see:* **End time** 3:00 AM. **End date** stays on the Saturday.

![[ev3-dt-edit-event-phone.png|320]]

There's no need to save.

##### 8.11.3 Submit an event

![[Claude/Review/media/ev3-dt/ev3-dt-desktop-part-C.mp4]]

1. Click **Events** in the header, then the **Submit an event** button.
	- *You'll see:* under **When**, a hint that includes "The end follows the start as you pick it; clear the end time if it has no set end.", then a date row: **Start date** and **End date** empty, **Start time** 10:00 AM, **End time** 11:00 AM.
2. Type **Start date** `1/15/2027` and press Tab. Pick **Start time** 9:00 PM, then **End time** 2:00 AM.
	- *You'll see:* **End date** 1/15/2027. While you pick, the 9:00 PM start moves the end to 10:00 PM, until you pick 2:00 AM.
	- Under the row: "Ends the next day: Sat, Jan 16, 2:00 AM."
3. Click **Add another date**.
	- *You'll see:* a second row, below a thin line, with its dates empty and the times of the row above: 9:00 PM – 2:00 AM (OQ12).
	- *On a desktop:* each row has an × at its right.
	- *On a phone:* under each row is a **× Remove date 1** / **× Remove date 2** button instead.

![[ev3-dt-submit-desktop.png|640]]

4. In the second row, type **Start date** `1/22/2027` and press Tab.
	- *You'll see:* its **End date** 1/22/2027, and under it "Ends the next day: Sat, Jan 23, 2:00 AM."
5. In the first row, type **Start date** `1/8/2027` and press Tab.
	- *You'll see:* the first row's **End date** 1/8/2027, and under it "Ends the next day: Sat, Jan 9, 2:00 AM." The second row stays on 1/22/2027.

![[ev3-dt-submit-phone.png|320]]

6. Remove the first row: its × on a desktop, or **Remove date 1** on a phone.
	- *You'll see:* one row left, 1/22/2027 – 1/22/2027, 9:00 PM – 2:00 AM.

There's no need to send it.

##### 8.11.4 Manage Data

![[Claude/Review/media/ev3-dt/ev3-dt-desktop-part-D.mp4]]

1. Open your account menu, then **Admin Dashboard**, then the tile **Manage Data** ("Browse and edit every admin table" in the demo). Under **Table**, choose **Events**.
	- *You'll see:* Leather Night (id 103), with **starts_at_us** "Dec 4, 2026, 9:00 PM" and **ends_at_us** "Dec 5, 2026, 2:00 AM": that Friday and Saturday. The upcoming events show their dates too; none says "just now".
	- *On a phone:* swipe the table left to see those two columns.
2. Click Leather Night's pencil.
	- *You'll see:* the edit form, with **Starts date** beside **Ends date**, then **Starts time** beside **Ends time**: that Friday – Saturday, 9:00 PM – 2:00 AM. The other fields are as before.
3. In **Starts date**, type the Friday a week later (on 12/6, `12/11/2026`) and press Tab. Then pick **Starts time** 10:00 PM.
	- *You'll see:* **Ends date** the Saturday after it (12/12/2026), and **Ends time** 3:00 AM.
	- *On a phone:* all four boxes show their whole value.

![[ev3-dt-manage-data-desktop.png|640]]

![[ev3-dt-manage-data-phone.png|320]]

4. Click **Update**.
	- *You'll see:* the table again, with Leather Night at "Dec 11, 2026, 10:00 PM" and "Dec 12, 2026, 3:00 AM". (The demo keeps the change in memory only.)
5. Click **New Item**.
	- *You'll see:* **Starts date** and **Ends date** empty, **Starts time** 10:00 AM, **Ends time** 11:00 AM.
6. In **Starts date**, type `12/18/2026` and press Tab.
	- *You'll see:* **Ends date** 12/18/2026.

There's no need to create it.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

1. **Must people sign in to submit an event?** Signing in means registering and confirming an email first. That's a small hurdle for an organizer, but it gives us a real email to reply to, a way to stop a repeat spammer (disable the account), and a "My submissions" page with no extra machinery. The alternative is a no-account form that emails a confirmation link to whatever address is typed. That is friendlier, but it needs its own confirmation tokens, its own spam defenses, and a way to show status without an account. *Rec: signed in with a confirmed email at launch; revisit if the submission numbers say the hurdle is costing us.*
	- Mason- They need to sign in to submit events.
	- Claude- Decided (11/2) — signed in with a confirmed email, as pinned ("Who can submit"); no body change.
2. **Up to 12 dates, no "repeats forever."** A weekly event is listed by adding its next few dates and ticking "This is a regular thing," and a curator then decides whether it deserves a series page. The alternative is letting submitters set up a rule ("every 2nd Saturday"), but EV1 deliberately has no repeat rules (series are labels, not generators). *Rec: 12 dates, with series made by curators.*
	- Mason- works for me
	- Claude- Decided (11/2) — 1–12 dates, with series made by curators, as pinned; no body change.
3. **Rate limits: 10 dates waiting for review per person, and 5 submissions a day.** Enough for a busy organizer, small enough that one bad account can't flood the queue. *Rec: as stated; both are constants and easy to change.*
	- Mason- Let's make this configurable in the admin console with bespoke UI.
	- Claude- Decided (11/2) — configurable, with a page of its own. 10 and 5 stay as the defaults.
		- **Storage:** two app keys in `config_secrets`, honuware's store for site settings. It's out of the generic editor's reach, so only the new endpoint can change it. This is the Site Theme editor's pattern, and it needs no new table or migration.
		- **Ranges:** 1–100 and 1–50. A bad stored value reads as the default.
		- **The page:** "Submission limits," at `/admin/events/settings`.
		- **Where it's in the doc:** the "Rate limits" pin-down, new items §3.3, §4.5 and §5.6, and step 8 of the manual loop.
		- Two follow-ups are new questions: OQ9 (who can change the limits) and OQ10 (a pause switch).
4. **One email per submission, when it's fully decided.** It lists each date's outcome and the curator's message. Per-date emails would spam a twelve-date organizer. No email at all would leave submitters guessing, which is how SGN's mail-and-fax calendar feels. *Rec: one email per submission; withdrawals send none.*
	- Mason- I'll go with your recommendation.
	- Claude- Decided (11/2) — one email per submission, sent when it's fully decided; withdrawals send none. As pinned; no body change.
5. **No edits after submitting.** To fix a typo, a submitter withdraws and resubmits while it's still waiting, or writes to us once it's listed. Letting submitters edit approved events would reopen review every time. Letting them edit pending ones is possible, but it adds a form state and a race with a curator mid-review. *Rec: no edits at launch. CM1's correction flow covers listed events later.*
	- Mason- I'll go with your recommendation.
	- Claude- Decided (11/2) — no edits after submitting; withdraw and resubmit instead. As pinned; no body change.
6. **Does submission need the terms of service first?** Submissions are user-generated content, so RT2's terms should say how we use what's submitted. *Rec: build it now. The public launch (M3) already requires RT2, so the terms exist before strangers can reach the form. No feature switch is needed.*
	- Mason- I'll go with your recommendation.
	- Claude- Decided (11/2) — build it now. RT2's terms gate the public launch, not this bucket. No body change.
7. **Photos from submitters: not yet.** A flyer image would make listings nicer, but photos raise the consent and no-outing questions CM3 exists to answer (a party photo can out someone), and they invite storage abuse. *Rec: no submitter photos in EV3; a curator can add the flyer on review through the existing photo pipeline.*
	- Mason- I'll go with your recommendation.
	- Claude- Decided (11/2) — no submitter photos; a curator adds the flyer on review. As scoped; no body change.
8. **Is a link required?** A link (ticket page, Instagram post, venue page) is the fastest way for a curator to check that an event is real. But some grassroots events have none. *Rec: optional, with the queue flagging "no link" so the curator knows to look harder.*
	- Mason- I'll go with your recommendation.
	- Claude- Decided (11/2) — optional, with the "no link" flag in the queue. As pinned; no body change.
9. **Who can change the submission limits?** Anyone with `manage_events` (the curators reviewing the queue), or full admins only? The curators are the people who feel a flood first and who know when a big weekend needs more room. A full admin can already do everything a curator can. The risk of letting curators change them is small: the ranges are capped (100 dates, 50 submissions a day), and a curator can already approve or reject anything. *Rec: anyone with `manage_events`.*
	- Claude- Built as recommended (11/2) so §4.5 wasn't blocked: both settings routes check `manage_events`. If you'd rather limit it to full admins, it's a one-line change in each route plus its test. Please confirm.
	- Mason- manage events seems like the better choice.
	- Claude- Decided (11/2) — anyone with `manage_events`, as built in §4.5. The pause switch (OQ10) uses the same gate. No code change.
10. **Should the limits page also have a "pause submissions" switch?** If a spam wave hits from many new accounts at once, the per-person limits don't help, and today the only fix is disabling accounts one by one. A switch would close the form for everyone with a "we're not taking submissions right now" notice. It's about an hour's work on the same page, but it's one more thing that can be left on by accident. *Rec: not at launch. Add it the first time a wave happens, since the page and endpoint will already exist. The minimum of 1 means the limits themselves can't be used to close the form.*
	- Claude- Built as recommended (11/2): there's no pause switch. Please confirm.
	- Mason- Let's add this in the admin console. This seems like if we need it, we would really need to have it.
	- Claude- Decided (11/2) — build it now, on the Submission limits page. The full design is the "Pause switch" pin-down. In short:
		- a third app key, where only `"true"` pauses;
		- a paused submit is a 503 `SUBMISSIONS_PAUSED`;
		- a public status read lets the form show the notice up front;
		- "My submissions," withdraw and review keep working;
		- a banner on `/admin/events` while paused, so it isn't left on.
		- **Where it's in the doc:** the Scope line, new items §3.4 and §4.6, additions to §5.1, §5.2, §5.5 and §5.6, §7.3, and step 9 of the manual loop.
11. **Should Manage Data's event editor pair its dates and times too?** *(Added 12/5, from §8.1.)* Manage Data's generic table editor can also edit an event's start and end (`events.starts_at_us`, `ends_at_us`). That editor is honuware's (`@honuware/ui`), shared with knottyyoga, so §8's layout and follow rules don't reach it. Curators make and change events in the event editor on `/admin/events`; Manage Data is the raw-table view for everything else.
	- *Rec:* leave Manage Data as it is. Changing it is a honuware change: the generic editor would have to know which columns pair up. That means a new `@honuware/ui` release and a re-pin, for a screen curators shouldn't need for events.
	- *Alternative:* ask for a honuware change that lets an app mark a start/end column pair, so the generic editor lays them out and follows the start the same way. It would help knottyyoga's tables too.
	- **What I need from you:** "agreed", or say if you want the honuware change.
	- Mason- Let's update honuware. I am fine with the repin. The bigger change will be syncing it with knotty yoga.
	- Claude- Decided (12/6): the honuware change, §8.14. Manage Data pairs a table's start and end date columns by name and follows the same rules. It's client only (`@honuware/ui` 0.7.0); the C++ pin doesn't move. knottyyoga's side is OQ14.
12. **Should "Add another date" copy the row above's times?** *(Added 12/5, from §8.3.)* As you asked, every new row on the submit form starts at 10:00 AM – 11:00 AM with no date. But the form's hint asks people with a regular thing to add its next few dates, and those almost always share their hours. A weekly 9 PM – 2 AM night means re-picking both times on each new row.
	- *Rec:* a new row copies the start and end times of the row above it, and the dates stay blank. The first row, and a row added when the one above has no times, still start at 10–11.
	- *Alternative:* keep 10–11 on every row, as built.
	- **What I need from you:** "agreed" for copying the times, or "keep 10–11".
	- Mason- Yes, I'll go with your recommendation.
	- Claude- Decided (12/6): copy the times, §8.12.
13. **When the start date moves, should the end date keep its distance?** *(Added 12/5, from §8.4.)* As you asked, a new start date sets the end date only when the end date is blank or earlier. So a one-day event moved a week earlier becomes a week-long event:
	- an event on 12/18 – 12/18, with its start date changed to 12/11, keeps the end date 12/18. Nothing warns, because the end is still after the start, so it saves as ending a week after it starts.
	- A three-day festival moved later loses its length the other way: 12/18 – 12/20, start changed to 12/22, becomes 12/22 – 12/22.
	- The time rule (§8.5) already keeps the distance: the end time moves by as much as the start time.
	- *Rec:* once both dates are set, moving the start date moves the end date by the same number of days, so a one-day event stays one day and a festival keeps its length. A blank end date still takes the start date, as now.
	- *Alternative:* keep your rule as built: the end date changes only when it's blank or earlier.
	- **What I need from you:** "agreed" to keep the distance, or "keep it as built".
	- Mason- Yes, I will go with your recommendation.
	- Claude- Decided (12/6): keep the distance, §8.13.
14. **knottyyoga's side of the pairing: does it keep it?** *(Added 12/6, from OQ11.)* Manage Data's pairing (§8.14) is in honuware, so knottyyoga gets it as soon as it moves to `@honuware/ui` 0.7.0, with no knottyyoga code. That move is already happening: a knottyyoga session (Beta feedback Phase 12) cut 0.7.0 with its own changes, and knottyyoga takes it in that phase.
	- *Update 12/6:* that phase is done. knottyyoga is on `@honuware/ui` 0.7.0 and server_components `6908d29`, so the pairing below is already live there. The question is now whether to keep it.
	- **By the naming rule, these knottyyoga forms would pair:**
		- `event_sessions`: `start_time_us` with `end_time_us`;
		- `provider_shifts`: `shift_start_us` with `shift_end_us`, and `lunch_start_us` with `lunch_end_us` (two pairs on one form).
	- The read-only period columns on `subscriptions` and `subscription_charges` don't pair, because read-only columns are left alone.
	- knottyyoga also gets the two honuware fixes: Manage Data fits a phone, and future times show their dates.
	- *Rec:* keep it. These are the same start/end entries you asked to pair "every where", and the rules are the same ones you set for CF. I've told the Phase 12 session which forms change, so its walkthrough can check them.
	- *Alternative:* an opt-out for a table whose columns shouldn't pair: a list of column pairs to leave alone, given to the row editor. It's about an hour in honuware and a new release.
	- **What I need from you:** "agreed", or name the knottyyoga tables that shouldn't pair.
	- Mason- I'll go with OQ14's recommendation.
	- Claude- Decided (12/6): keep the pairing in knottyyoga. No change needed.
15. **The next honuware server pin needs CF changes.** *(Added 12/6. It isn't EV3's, but it came out of the shared 0.7.0 release.)* The same knottyyoga session has changed honuware's server too. It's pushed, but CF isn't pinned to it yet:
	- `GET /api/get_db_schema`, which Manage Data reads, now needs a new framework permission, `manage_data`. The admin role doesn't imply it.
	- honuware's migration `0006_manage_data_permission` makes the permission and a "Developer" role holding it, and gives that role to everyone with the admin role, the first time it runs.
	- A new honuware test, `RouteCensusTest.EverySignedOutRouteIsRefusedUnlessPublic`, runs in CF's test exe too. It fails on any route a signed-out caller can reach that isn't on a reviewed public list, and CF would register its own list.
	- Signed out, `add_item`, `add_item_fetch_primary_key`, `update_item` and `update_user_password` now answer 401 before reading the body. A test that posts to them signed out and expects a 400 must sign in first; honuware had 11 such tests. In CF, only `crud_test.cpp` and `roles_permissions_test.cpp` call those routes.
	- On the `permissions` table, adding or deleting a row, or renaming one, now needs the admin role.
	- **The pin with all of this:** server_components `6908d29` (pushed 12/6; knottyyoga moves to it).
	- **Not affected now:** CF stays pinned at `0925eec` until you move it. The 0.7.0 client works with that pin: the new `hasManageData` and `ManageDataGuard` are optional. So CF takes the 0.7.0 client for §8.14 without any of this.
	- **When CF does move the pin, it needs a slice of its own:**
		- grant `manage_data` to CF's Administrator role and both curator roles, so curators keep Manage Data (CM3 §12.5, OQ24). That goes in the seed (`PopulateAppPermissions`) and in an idempotent app migration;
		- grant it in `crud_test`'s two `get_db_schema` tests, and sign in first in any test that expects a signed-out 400 from those four routes;
		- review and register CF's public routes for the census test;
		- in the client, guard `/admin/tables` with `ManageDataGuard`, and show the Manage Data tile only with `hasManageData`.
		- Then both gates, Windows and Linux, and a live seed check.
	- *Rec (changed 12/6, once knottyyoga's phase finished):* do it as CF's next slice. honuware is no longer changing under it, so the pin won't move mid-slice. It also brings hardening CF should have: signed-out callers are refused before their request is read, and the census check lists any CF route a signed-out caller can reach, for review. Curators keep Manage Data, exactly as today.
	- *Alternative:* wait until CF next needs a honuware server fix. Nothing breaks meanwhile, but CF and knottyyoga stay on different server pins.
	- **What I need from you:** "agreed" (a slice when you want the pin), or "do it now". Also say if curators shouldn't keep Manage Data.
	- Mason- For OQ15, yes, let's move to the new server version. I only want manage data to be a developer hack. If there is anything that curators need it for, let's add that functionality through the admin portal instead of needing manage data to do it.
	- Claude- Decided (12/6): re-pin now. Curators don't get `manage_data`. Everything they used Manage Data for gets an admin-portal editor. The plan is its own bucket, [[Bucket AD1 — Curator tools, Manage Data for developers]].
		- Claude- *Update 12/6:* AD1 is built and checked: Windows 2855 and Linux 2855 passed, and a recorded walkthrough ran. Your manual steps are its §4.4.

# Change Log

- **12/6/2026 (v0.12)** — **OQ11, OQ12 and OQ13 built, with a recorded walkthrough,** at Mason's request.
	- **OQ12 (§8.12):** "Add another date" copies the times of the row above.
	- **OQ13 (§8.13):** a new start date moves a set end date by as many days, so an event keeps its length.
	- **OQ11 (§8.14):** Manage Data pairs a table's start and end columns, through a honuware change: `hw-date-time-pair`, in `@honuware/ui` 0.7.0.
		- The walkthrough found two honuware bugs, both fixed: Manage Data's Edit page was too narrow on a phone, and its table showed every future time as "just now".
		- The release is shared with a knottyyoga session, which committed and pushed it (`b6c5f6f` is this work) and published 0.7.0. CF's `ui` is now on 0.7.0.
	- **Results (§8.15):**
		- CF vitest: 84 files, 743 passed (was 733). `ng build` local, development and production all succeed.
		- honuware Karma: 620 passed alone, 628 of 631 on the shared tree. The 3 failures were the other session's, and it has since fixed them.
		- No C++ changed.
	- **The walkthrough (§8.16, §8.11):** Playwright ran §8.11's steps at both sizes and asserted every Expect: desktop 34/34, phone 35/35. It recorded them with a caption on each step.
		- The recordings are embedded in §8.11, with a clip per part.
		- They live in `Claude/Review/media/ev3-dt/`, which the vault's `.gitignore` now leaves out.
		- §8.11's steps are rewritten for the new rules, with a new part for Manage Data.
	- **New questions:**
		- OQ14: knottyyoga's side of the pairing;
		- OQ15: the CF changes the next honuware server pin needs.

- **12/5/2026 (v0.11)** — **Date and time entry (§8, new), at Mason's request.** Client only.
	- In the event editor (New Event and Edit Event) and the submit form, the start date now sits beside the end date, then the start time beside the end time.
	- New dates start at 10 AM – 11 AM.
	- A new start date fills a blank or earlier end date.
	- Moving the start time moves the end time by as much, across midnight too.
	- **Two behaviors changed with it:**
		- an end date on the start's own day reads like a blank one (§8.6);
		- an opened event always shows its end date, done another way from v0.9 (§8.7).
	- **The Playwright walkthrough found two phone bugs, both fixed:** a clipped date (§8.2) and a stray remove button (§8.8).
	- **Results:** vitest, 84 files, 733 passed (was 713). `ng build` local, development and production all succeed; the initial bundle is 916.65 kB. No C++ changed, so there was no Windows or Linux run.
	- **Manual steps:** §8.11.
	- **New questions:**
		- OQ11: Manage Data's generic editor;
		- OQ12: should "Add another date" copy the times;
		- OQ13: should the end date keep its distance when the start date moves.
- **11/3/2026 (v0.10)** — **The bucket-exit gates (§7) run, at Mason's request.** 7.1 and 7.3 passed; 7.2 was already done.
	- **7.1:** Windows: 2324 passed. Linux: 2324 passed, in a strictly pinned Release gate (a fresh clone of honuware `04f88ee`, no override, no build cache) against the raised floor. The floor went from 2221 to 2314 in `build_and_test.sh`. That change is uncommitted, for Mason to commit.
	- **7.3:** the live seed check passed on a fresh `--recreate_database`. Everything §7.3 lists is present, and a rolled-back insert test confirmed the defaults, the cascade and each refusal.
		- **Mason's dev database was kept, not wiped.** It was renamed aside for the check and renamed back, and a before-and-after fingerprint matched.
		- **A correction:** the three submission settings keys *are* seeded, with the code's defaults. That's by design (`app_secret_values`), and it matches a database without them.
	- **Remaining:** 7.4, the manual loop, which is Mason's or Levi's. After that, EV3 is complete.
- **11/3/2026 (v0.9.1)** — **The New Event / Edit Event tabs look like tabs,** at Mason's request ("just text items next to each other with an underline").
	- They're folder tabs now:
		- each tab is a box with rounded top corners;
		- the unselected tab is lavender;
		- the selected tab is white, with a plum top edge and bold label, and opens into the white panel below it;
		- the panel is raised like the queue cards.
	- The styles are a global `.folder-tabs` class in `styles.scss`, so another page's tab group can use it.
	- **Fixed along the way:** Edit on a queue card scrolled the tabs under the sticky header. The editor now stops below the header.
	- **Results:**
		- vitest: 65 files, 449 passed;
		- `ng build` local, development and production all succeed; the initial bundle is 912.40 kB;
		- no C++ changed;
		- checked in headless-Chrome screenshots at desktop and phone width: both tabs, hover, and the scroll from a queue card.
- **11/3/2026 (v0.9)** — **The review queue and the event editor reworked**, from Mason's walk-through of `/admin/events`.
	- **The queue (§5.5):**
		- each entry is a raised card with the title first;
		- the top line has the date, the flags and Approve / Reject;
		- the rest sits behind "Details," closed by default.
	- **The editor (EV2 §3.7):**
		- it moved into its own component, `pages/admin/event-editor.*`;
		- New Event and Edit Event are now two tabs, each with its own form;
		- dates and times use `hw-simple-date`;
		- the always-on "Earlier than the start… means the next morning" hint is now a note that appears only when the end really is the next day;
		- the Cost hint no longer runs into the field below;
		- an opened event's end date is filled in only when the end time alone wouldn't say it. A same-evening or 10 PM – 2 AM event loads with it blank, matching the form's hint; a festival keeps it.
	- **The submit form (§5.2)** shows the same next-day note.
	- **Results:**
		- vitest: 65 files, 449 passed (was 64 and 427);
		- `ng build` local, development and production all succeed; the initial bundle is 911.04 kB;
		- no C++ changed;
		- checked in headless-Chrome screenshots of the mock build, at desktop and phone width: cards closed and open, both tabs, and the note.
- **11/3/2026 (v0.8)** — **The submit form's dates and times use honuware's picker** (`hw-simple-date`), at Mason's request, in place of the browser's own date and time boxes. The details are in §5.2's as-built notes.
	- vitest: 64 files, 427 passed (was 63 and 419). `ng build` local, development and production all succeed; the initial bundle is 909.96 kB. No C++ changed.
	- The curator's event editor (`/admin/events`, EV2) still uses the browser's boxes. Switching it is a follow-up, if Mason wants it. *(Done in v0.9.)*
- **11/3/2026 (v0.7)** — **§5 (client) implemented, and §7.2 done.**
	- **Results:**
		- vitest: 63 files, 419 passed (was 53 and 303).
		- `ng build` local, development and production all succeed.
		- The production budget warning predates EV2.
		- The initial bundle is +29.1 kB (+6.6 kB compressed).
	- No C++ changed, so there was no Windows or Linux run.
	- The as-built notes are under each item. The decisions worth knowing:
	- **The offline demo runs the whole loop.**
		- The submissions mock writes into the store the review queue reads, so an offline submission can be reviewed and then seen on "My submissions."
		- The demo seeds two sample submissions, so the grouping and flags show.
		- One settings store links the limits page, the pause switch and the form.
	- **Sign-in returns to the form;** `/events` joined the return-address allowlist. Register can't return there, and there's no resend link, because honuware has neither.
	- **The form is a little stricter and roomier than specified:**
		- it asks for a place;
		- each date row can end on another day;
		- the paused notice has "Check again."
	- **The queue's duplicate flag** checks the rest of the queue and the latest 500 approved events.
	- **The footer gained a single-intake line.** The header and footer are Stream C's files, so the PR should say so.
	- **A test-runner quirk sets a client rule:** expose an imported constant to a template through a getter, not a class field (§7.2).
	- **Still to do:**
		- 7.1's floor at bucket exit;
		- 7.3's live seed check (destructive, needs Mason's go-ahead);
		- 7.4's manual loop.
		- *(7.1's floor and 7.3 done in v0.10.)*
- **11/2/2026 (v0.6)** — **The pause switch (§3.4, §4.6) and the test_helper commands (§6.1) implemented.** Windows: 2324 passed. Linux: 2324 passed (12 new tests). The as-built notes are under each item. The decisions worth knowing:
	- **Renamed:** the §3.3 limits types and functions became "settings" (`SubmissionSettings`, `LoadSubmissionSettings`, `SaveSubmissionSettings`, …), since they now carry the switch too.
	- **The switch is checked before the honeypot and every field,** so a paused form always gets the notice.
	- **A third command, `submission-settings [ss]`:** it shows or changes the limits and the switch from the command line. It's the way to pause without the page (§5.6 isn't built yet), and the tests use it to prove the limits reach `submit-event`.
	- **`submit-event` prints a new demo submitter's random password once,** so you can sign in as them and see "My submissions."
- **11/2/2026 (v0.5)** — Mason answered OQ9 and OQ10.
	- **OQ9:** anyone with `manage_events` can change the submission settings, as built. No code change.
	- **OQ10:** the pause switch is now in scope; Mason decided against the recommendation to wait. It adds the "Pause switch" pin-down, the Scope line, new items §3.4 and §4.6, additions to §5.1, §5.2, §5.5 and §5.6, §7.3, and step 9 of the manual loop.
- **11/2/2026 (v0.4)** — **§3 (business_logic) and §4 (endpoints) implemented.** Windows: 2312 passed. Linux: 2312 passed (64 new tests). The as-built notes are under each item and in the pin-downs. The decisions worth knowing:
	- **The curator's side lives in `SubmissionHelper`** (`ReviewDate`, `ReviewSubmission`, `SendDecisionNotice`), so the review endpoints stay thin.
	- **A row lock makes the email reliable when two curators work at once.** Every path that decides dates first locks the submission (`GetSubmissionForUpdate`, added to §2.1). That way, two curators finishing a submission at the same moment can't both miss the email.
	- **Duplicate hints:** the ones sent back to a submitter are approved events only. The queue works out its own flag in the browser (§5.5).
	- **Response details:**
		- ignored slugs are reported per kind;
		- errors carry `field` and `date_index`;
		- review responses carry `decision_emailed`.
	- **New codes:** `NOT_AGREED`, `NO_DATES`, `BAD_RELATIONSHIP`, `TOO_MANY_TAGS`, `SUBMISSION_NOT_FOUND`, `BAD_REASON`.
	- **Withdraw** keeps a curator's reason, and stamps the submission so no email follows.
	- **The failed-send case is tested at the business layer.** honuware's endpoint test harness can't make a send fail.
	- **Signed in but unverified** is nearly unreachable, because honuware's sign-in refuses unconfirmed accounts. §5.2's state shrinks to a fallback.
	- **OQ9 and OQ10** were built as recommended (curators can change the limits; no pause switch), pending Mason's confirmation.
- **11/2/2026 (v0.3)** — **§2 (table_helpers) implemented.** Two refinements made while building it:
	- `CountPendingForCreator` became `CountPendingSubmittedBy`. It counts through the submission, so an admin's other pending events don't count against them.
	- `MarkDecisionNotified` became a claim that returns whether it stamped. The decision email now goes out exactly once even when two curators finish a submission at the same moment. The "Mail" pin-down says how a failed send releases the claim.
- **11/2/2026 (v0.2)** — Mason answered OQ1–OQ8, and all but OQ3 went with the recommendation.
	- **OQ3:** the rate limits become admin-configurable on a "Submission limits" page. This adds the Scope line, the rewritten "Rate limits" pin-down, new items §3.3, §4.5 and §5.6, and step 8 of the manual loop. It also raises two new questions, OQ9 and OQ10.
	- **Two §1 corrections found while implementing it:**
		- `event_submissions` is top-level, not nested under `events`, because the FK runs the other way (1.3);
		- `reject_reason` also allows `expired`, for EV4's expiry sweep (1.1).
	- **§1 (db_schema) implemented.**
- **11/1/2026 (v0.1)** — Initial draft from the outline's EV3 blurb, the brainstorm's intake stack, EV1's reserved `user_submitted` origin and review endpoint, and EV2 §3.7's queue (including its OQ9 (j) hand-off of the reject pop-up). Eight open questions.
