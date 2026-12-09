---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/4/2026
Version: 0.1.2
tags:
---

# Bucket EV5 — AI scanner & freshness verifier

**Track:** EV — Events engine · **Size:** L · **Stream:** A (owner: Levi)
**Needs:**
- **EV1** (done): `event_sources`, the ingest door `Events::EventHelper::IngestEvents`, and the review queue.
- **EV4** (done): the helper process, the admin-alerts digest, and the reserved `run_event_scan` slot, which this bucket removes (§7).
- **EV6 is a hard dependency, and it isn't built.** It was drafted 11/1 but not started. EV5 reuses its `scan_runs` table, its fetcher, its robots check, its RSS reader, its feed columns on `event_sources` and its ingest rules. §Findings lists exactly what's missing. Build EV6 first.
- **GD2** (done): the guide tables and their freshness columns, which the verifier reads.
- **One optional honuware change**, H16 (§1, OQ7).

**Feeds:**
- **The month-18 labor answer** (brainstorm Q6): the scanner does the research, and curators only review.
- **GD3:** "Verified {Month Year}" stamps stay current, because confirming the scanner's checks takes one click.
- **CM1:** community flags ("this closed") can land in the same findings queue later.
- **The freshness metric** from the brainstorm's success table ("% of listings inside their tier's window") becomes a live number on the Freshness page.

# Context

SUTP Phase 13 sketched the scanner. For each source, it reads the page and has Claude extract the events as structured data. Then it posts them through `POST /api/admin/ingest_events`, where they land pending for review.

D5 fixed the shape: **a separate worker process.** It's a plain API client of our server and logs in as a service account. D5 left the language to this bucket.

The brainstorm's freshness architecture (point 3) added a second role. **The scanner doubles as the verifier.** On each listing's tier cadence it checks three things:
- the URL still works;
- the dates make sense;
- the page shows no "permanently closed" signal.

It flags differences into a review queue and never publishes on its own.

EV6 then took every source with machine-readable events. **So EV5 reads only what needs judgment:** prose calendars, poster-style pages and news feeds about openings and closings.

This doc pins down:
- the worker's language and how it calls Claude (pin-downs 1–6);
- how AI output reaches the site without skipping a curator (7–11);
- the verifier and its two queues (12–15);
- the news monitors (16);
- politeness, safety and cost (17–21).

# Findings

### What exists today (checked against the code on 12/4)

- **`event_sources`** (`db_schema/event_sources.h`) already has what the scanner needs per source: `url`, `kind`, `venue_id`, `enabled`, `scan_hints`, `volatility_tier` (default `weekly`) and `last_scanned_at_us`. It's editable in Manage Data, where its labels already say "Scan Hints" and "Scan Cadence".
- **The ingest door** (`business_logic/events/event_helper.h`). `IngestEvents(transaction, items)` upserts on (`source_id`, `external_key`). Its outcomes are `created`, `updated`, `unchanged`, `reverted_to_pending`, `rejected_kept` and `archived_kept`.
	- **A minor change to an approved event (description, cost, URL) is written in place and stays public.** Pin-down 8 changes that for AI items.
- **`POST /api/admin/ingest_events`** (`endpoints/admin_ingest_events.h`) is gated on **`manage_events`**. That's the full curator permission: it can also approve events and edit the events tables.
- **The freshness columns** exist on all seven listable tables: `venues`, `venue_profiles`, `organizations`, `places`, `service_listings`, `guide_pages` and `series`. Each has `status`, `last_verified_at_us` and `volatility_tier`, with the enums in `db_schema/freshness.h`.
	- **Only `venues`, `organizations`, `service_listings` and `series` have a `url`.** Profiles, places and guide pages have nothing to fetch.
- **The verification act** exists only as the test_helper command `verify-listing` (`test_helper/commands/guide_commands.cpp`). It covers six tables, not `series`. There's no UI for it.
- **The scheduler** (`scheduler/communityfinder_job_catalog.h`, `scheduler/main.cpp`) reserves `runEventScanSeconds = 0` and a `--run_event_scan_interval` flag "for EV5".
	- The scheduler service account has **no extra permissions**: `EnsureSchedulerServiceAccount(…, {})` in `business_logic/create_app_tables.cpp`.
- **Settings** live in `config_secrets` through `Secrets::SecretsHelper`, with a Load/Save pair per group (`business_logic/events/past_event_settings.h`). The scanner's settings follow that pattern.
- **honuware pieces the worker can reuse:**
	- `Scheduler::ApiClient` (`scheduler/scheduler/api_client.h`): login, the session and CSRF cookies, and one retry after a 401;
	- `Http::HttpClient`, whose `HttpRequest` already has `timeoutMilliseconds`;
	- `Http::Test::TestHttpClient` for tests;
	- `TableHelpers::AdminAlerts::AddAdminAlert`, which EV4's digest mails;
	- `CalendarDateWallClockToUs` (`foundation/util/date_time_util.h`), with CF's `Events::kEventsTimeZone` (`business_logic/events/event_ical.h`).
- **The review queue** (`ui/src/app/pages/admin/manage-events.*`) already groups pending events and flags possible duplicates.
- **There's no hash utility in honuware's foundation.** Change detection only needs a stable non-security hash, so the worker carries a 64-bit FNV-1a.

### What EV5 needs from EV6 (none of it exists yet)

- the **`scan_runs`** table and its `ScanRuns` helper (EV6 §2.2, §3.2);
- the **`event_sources` feed columns** (EV6 §2.1):
	- `feed_format` (EV5 skips any source that has one);
	- `feed_permission_note`;
	- `default_category_slugs` and `default_scene_tag_slugs`;
	- `auto_approve`;
	- `feed_etag` and `feed_last_modified`;
- **`business_logic/feeds/`** (EV6 §4.3, §4.5, §4.6):
	- `robots_policy`;
	- `feed_fetcher`: the URL guard, pacing, conditional GET, redirect hops and the request cap;
	- `link_list_reader`: RSS, Atom and sitemaps;
- **H14**, the safe-fetch options on `HttpRequest` (EV6 §1);
- **`IngestItem.cancelled`** and the create-time rules: venue name match, default tags, series title match (EV6 §4.8);
- the **`cleanup_scan_runs`** job (EV6 §6.2).

**Two small asks of EV6**, for whoever builds it. This doc doesn't change EV6.
1. **Keep the fetch half free of the database, in its own target.** Put `robots_policy`, `feed_fetcher`, `link_list_reader` and the parsers in one library with no database dependency, and `feed_importer` in another. The worker links only the first.
2. **Have `robots_policy` also return the file's `Content-Signal` lines** (pin-down 18).

### The Claude API, for this job (from the claude-api reference, 12/4)

- **The default model is Claude Opus 5.5** (`claude-opus-5-5`): $4 per million input tokens and $20 per million output tokens, with cache reads at $0.20.
	- Thinking is always on. Depth is set with `output_config.effort`, which defaults to `medium`. Thinking tokens bill as output.
	- Sonnet 5.5 ($2 / $10) and Haiku 5.5 ($0.10 / $0.50) also exist (OQ2).
- **Structured outputs:** `output_config.format` set to `{"type": "json_schema", "schema": …}`. The reply's text is JSON that matches the schema.
- **There's no official C++ SDK.** A C++ worker calls `POST https://api.anthropic.com/v1/messages` directly, with the `x-api-key` and `anthropic-version` headers.
- **Prompt caching is a prefix match.** The stable system prompt goes first and the changing page text last. Opus 5.5 caches prefixes of 512 tokens or more.
- **The Message Batches API costs half.** Results come back within 24 hours, in any order, keyed by `custom_id` (OQ3).
- **A safety decline is HTTP 200 with `stop_reason: "refusal"`.** The worker checks it before reading the content.

### What it should cost

The launch assumptions:
- about **40 sources EV6 can't read**: the brainstorm's scanner targets minus EV6's ~15 feeds, plus league and org calendars. Mostly weekly.
- about **250 listings with a URL**;
- **four news feeds**;
- a calendar page is about **8,000 tokens** of text after stripping, the cached system prompt about **3,000**, and the reply (thinking plus JSON) about **3,000**.

| Call | Input | Output | Opus 5.5, per call |
|---|---|---|---|
| Read one calendar page | ~8K new + 3K cached | ~3K | ~$0.09 |
| Check one changed listing page | ~5K new + 3K cached | ~1.5K | ~$0.05 |
| Read the news items that passed the keyword filter | ~1K new + 3K cached | ~0.5K | ~$0.015 |

| Per month | Calls | Cost |
|---|---|---|
| Calendar pages (40 weekly; ~10% unchanged and skipped) | ~155 | ~$14 |
| Listing checks (~60 due; the model reads only the ~40% that changed) | ~25 | ~$1.25 |
| News items | ~60 | ~$1 |
| **Total** | | **~$16, under a hard cap (pin-down 21, OQ8)** |

- The Batches API would halve it.
- The worst case, every page at the 30,000-token cap (pin-down 17), is about $45.

# The local-model option

*Started 12/4 from Mason's note on OQ2: "Does this need to be Claude? I was thinking of just having this run locally on a machine with a small LLM … Claude, especially Opus, seems like extrema overkill for this." Prices and model names were checked on the web on 12/4; the sources are at the end of this section.*

### The short answer

- **It doesn't need to be Claude, and Opus is more model than this job needs.** Opus came in as the API reference's default (pin-down 5). Nobody measured whether the job needs it.
- **Nothing in the design depends on Claude** except the client (§6.1) and the price table. The guards work with any model:
	- every claim must quote the page (pin-down 9);
	- code, not the model, computes the dates (pin-down 10);
	- everything lands pending for a curator (pin-downs 7–8).

	Those guards are what make a smaller model safe to try. Its mistakes cost curator time, not public errors.
- **On cost alone, a machine at home doesn't pay off at this volume.** Claude's small model would cost well under a dollar a month (below). The reasons to go local are other ones.
- **Rec (OQ2):** build the worker to talk to either kind of model, test candidates on 20 real pages before buying anything, and let a setting pick which one runs.
	- *Revised 12/4, after Mason's note that Haiku is probably enough:* Claude only, on Haiku 5.5, with the client left open for a local backend if a machine is bought for other reasons. The rest of this section stays as the reference for that case.

### What the job asks of a model

- **Very little volume:** about 240 calls a month (§Findings):
	- ~155 calendar pages;
	- ~25 listing checks;
	- ~60 news items.

	A page can take minutes without anyone noticing. **So the machine is sized by the model it has to hold, not by speed.**
- **Messy reading:** prose calendars, "9 pm–2 am", "every 2nd Saturday", exact quotes, and a closure notice buried in a paragraph. This is where a bigger model earns its keep, and it's what the test has to measure.
- **JSON that matches a schema.** Local model servers hold the output to a JSON schema while it's generated (llama.cpp's grammars, Ollama's `format`), so replies always parse. Whether they're *right* is the test's question.
- **Long pages:** up to 30,000 tokens (pin-down 17). Current candidates accept 128K–256K tokens, but a long page is slow and memory-hungry at home, so a local model may get a lower page cap.

### Candidate models (late 2026)

Model names change every few months, so check this list again when testing.
- **The ~30B class is the likely fit:**
	- **Qwen 3.6:** 27B, and a 35B mixture-of-experts with about 3B active;
	- **Gemma 4:** a 26B mixture-of-experts, and a 31B.

	Recent guides rate Qwen highest for JSON that must match a schema. An extraction benchmark found the previous Gemma's 27B close to 70B-class models. A mixture-of-experts model runs several times faster, because it uses only a few billion of its weights for each word.
- **Smaller (~12B):** Gemma 4 12B and the smaller Qwens fit any 16–24GB machine. They're worth testing, but likely weaker on prose pages.
- **Larger (~120B):** gpt-oss-120b and similar need a 128GB machine. Only if the 30B class fails.
- **Licenses:** the ones above are reported as Apache 2.0, which allows this use. Confirm it for whichever is picked.

### Hardware at today's prices

**Memory is in a shortage.** AI data centers have been buying up memory since late 2025. PC, memory and graphics-card prices are up sharply, and forecasts for relief range from 2027 to late 2028. Graphics cards sell for about three times list.

| Machine | Memory | Holds | Price (Nov–Dec 2026) |
|---|---|---|---|
| A PC you already have | its RAM | the test set, slowly | $0 |
| Mac mini, M5 Pro | 64GB | the ~30B class, comfortably; silent, very low power | ~$2,700–3,200 |
| Ryzen AI Max+ 395 ("Strix Halo") mini PC | 128GB | up to the ~120B class | ~$3,300–4,200 |
| Mac Studio, M5 Max | 128GB | up to the ~120B class; the fastest of these | ~$5,100 |
| NVIDIA DGX Spark | 128GB | up to the ~120B class | ~$4,700–6,950 (raised twice in 2026) |
| A PC with an RTX 5090 | 32GB on the card | the ~30B class, fast | ~$6,000+ for the card alone (list $1,999) |
| A PC with a used RTX 3090 | 24GB on the card | the ~30B class at 4-bit, tight | ~$1,600 for the card |

- **If a ~30B model passes, a 64GB Mac mini is the natural fit.** A 30B model at 4-bit plus a long page needs about 20–24GB. That's too tight on 32GB once the system takes its share.
- **A graphics-card PC is the worst value right now.** It's also louder, and uses more power sitting idle.

### Cost compared

| Option | Up front | Per month |
|---|---|---|
| Claude Opus 5.5 (as drafted) | — | ~$16 |
| Claude Sonnet 5.5 | — | ~$8 |
| Claude Haiku 5.5 | — | ~$0.40 |
| Local, on a 64GB Mac mini | ~$2,700–3,200 | about $1 of power |

- Against Opus, the Mac mini takes about 14 years to pay for itself. Against Haiku, it never does.
- Even at ten times the volume (PL4's multi-community setup), Haiku is about $4 a month.
- **So the case for local isn't the bill.** It's the reasons below.

### Reasons to go local anyway

1. **You'd use the machine for more than this.** If it's bought for your own projects too, EV5's share of its cost is close to nothing.
2. **Private data, later.** EV5 sends only public pages (pin-down 20), so privacy doesn't decide this bucket.
	- But a model on our own hardware could later read things we'd never send to an outside company, such as triaging CM1's feedback or pre-screening CM4's crew reports. Under MHMDA, a sober crew's posts never leaving our hands is worth something.
	- Each such use would need its own design and counsel's OK. A home machine holding member data would need securing first.
3. **No outside dependency:** no account, key, bill, price change or retired model. A rescan costs nothing, so a curator can rescan freely and the test set can run on every change.

### Reasons against

1. **Money up front,** at shortage prices.
2. **Upkeep.** It's a machine to keep on, updated and backed up, and model upgrades are ours to do. Downtime only delays scans: the work comes from due dates, so the next pass catches up.
3. **Quality.** The big cloud models read messy pages better.
	- The guards turn a weaker model's mistakes into curator work (dropped items, findings to dismiss) rather than public errors.
	- But enough mistakes would eat the time the scanner is meant to save. The test answers this.
4. **Slower.** Expect one to four minutes a page with a ~30B model. A 40-page pass then takes up to about three hours instead of 20 minutes, so pin-down 21's per-pass limit becomes a time limit.

### How it would fit the design

- **The worker can run at home as designed.** It's a plain API client of our server (D5): it logs in to the site over HTTPS and fetches pages from the home connection. Nothing at home is opened to the internet.
- **The model runs in a local model server:** Ollama, or llama.cpp's `llama-server`, both on Mac, Windows and Linux.
	- Both speak the OpenAI-style `/v1/chat/completions` API, with JSON-schema output.
	- The worker calls it through honuware's `Http::HttpClient`, as it would call Claude.
	- No model code is linked into our build, so the docker gate doesn't change.
- **§6.1's `claude_client` becomes a `model_client` with two backends:**
	- `claude`: the Messages API;
	- `local`: any OpenAI-style endpoint, at home or at a hosted provider of open models.
- **Which backend and which model become scanner settings,** per Mason's settings rule. The backend setting is one of:
	- `local`;
	- `claude`;
	- `local_then_claude`: try local, and use Claude when the local server is down or a page is too long for it.

	The local server's address and the Claude key stay in the worker's environment.
- **What else changes if local is chosen:**
	- pin-down 3: the API key is needed only for the Claude backend;
	- pin-downs 5–6: a second request shape, with simpler retries;
	- pin-down 17: possibly a lower page cap for the local model;
	- pin-down 21: the budget guards only Claude calls, and the per-pass limit is time, not calls;
	- §2.1: `cost_microdollars` is 0 for local calls; the tokens and the model name are still recorded;
	- §7.3: the worker runs at home instead of beside the helper;
	- §11.5: the manual loop costs nothing.
- **Unchanged:** the identity rules (pin-down 18). A local model reading a page is still AI input, so `ai-input=no` still holds.

### Try before buying

1. **Build a test set:** 20 saved pages, each with the events a curator would enter, checked by hand. Include:
	- weekly calendars;
	- prose pages;
	- a recurring night;
	- a closure notice;
	- a news feed.

	The test set stays on as the regression test when models change.
2. **Run it with `--page_file --dry_run`** on two or three open models, and on Claude Haiku 5.5 and Sonnet 5.5 for comparison (well under a dollar).
	- The open models can run on the PC you already have, if it has 32GB or more of RAM. They'll be slow, overnight if need be, but they give about the same answers a faster machine would. A mixture-of-experts model is the practical one to try without a graphics card.
	- Or run them through a hosted provider of the same open models, for pennies. The test set is public pages only.
3. **A draft pass bar:**
	- finds at least 9 in 10 of the events a curator would enter;
	- at most 1 in 50 kept events has a wrong date or time.

	Invented events can't survive the quote check, by construction.
4. **Pick the smallest model that passes, then the cheapest machine that holds it.** If only Claude passes, start on Haiku or Sonnet.
5. **Timing:** EV5 waits on EV6, so nothing needs buying yet. That gives memory prices time to settle and models time to improve.

### Also considered: TypeSafe AI's Jev (12/4)

*From Mason's question. Checked on the web on 12/4; the performance figures are the company's own.*

- **What it is:** a hosted "decision model" that launched in September 2026. It doesn't write text. It answers set questions about the input:
	- yes/no, with a probability;
	- a pick from up to 255 fixed options;
	- a score on a fixed scale.

	It answers in about 100 ms and costs $0.042 per million input tokens, with output free.
- **It can't do the scanner's main job.** It returns no free text, no lists of varying length and no quotes from the page, and its guide says it's weak at comparing dates. Reading a calendar into events needs all four, plus quotes for pin-down 9.
- **Where it could fit:** yes/no gates, such as:
	- "does this news item announce an event?";
	- "does this listing page say the place closed?";
	- "is this likely 18+?"

	At about 240 calls a month, Haiku does these in the same call for cents, so a second vendor isn't worth it here.
- **Other limits:**
	- It's hosted only, with no weights to run at home.
	- Zero data retention is only on enterprise plans, so it's no help with private data.
	- Its SDKs are JavaScript and Python only.
	- New signups were paused on 9/22 because of demand.
- **Where it might earn a place later:**
	- **As the first filter on web search results** (OQ11), if the volume grows to hundreds of thousands of results a month.
	- **As an instant check while someone fills in a form,** such as screening a submission or a CM2 recommendation for spam. There 100 ms matters, and Haiku's few seconds don't fit. That would be a later bucket's decision.

### Sources (checked 12/4)

- **Local models for JSON:** [insiderllm.com](https://insiderllm.com/guides/structured-output-local-llms/), [sysart.consulting](https://sysart.consulting/insights/best-open-weight-llms-2026/), [LLMStructBench](https://arxiv.org/pdf/2602.14743)
- **128GB machines:** [aliteq.com](https://aliteq.com/mac-mini-pc-dgx-spark-for-local-ai), [shattered.io](https://shattered.io/dgx-spark-vs-mac-studio-ryzen-ai-halo-local-ai-2026/), [openclawdc.com](https://openclawdc.com/blog/best-models-amd-ryzen-ai-max-395/)
- **Mac mini M5 Pro:** [B&H](https://www.bhphotovideo.com/c/product/1997769-REG/apple_mm_m5p_57_mac_mini_m5_pro.html), [computingforgeeks.com](https://computingforgeeks.com/best-mac-for-local-llm/)
- **Graphics cards:** [gpupoet.com](https://gpupoet.com/gpu/market-report/gpu-market-report-november-2026), [openclawdc.com (RTX 3090)](https://openclawdc.com/gear/rtx-3090/)
- **The memory shortage:** [PC Gamer](https://pcgamer.com/hardware/memory/ram-and-storage-is-ridiculously-expensive-right-now-because-of-drumroll-ai-of-course-and-theres-little-reason-to-think-prices-will-drop-any-time-soon), [Tom's Guide](https://www.tomsguide.com/computing/ram-price-crisis-2026-everything-you-need-to-know)
- **Claude's prices:** the claude-api reference (§Findings).
- **TypeSafe's Jev:** [flaviocopes.com](https://flaviocopes.com/jev.md), [Vercel](https://vercel.com/i/what-is-jev), [InfoQ](https://infoq.com/news/2026/10/typesafe-ai-jev-released)

The sources disagree on some prices, and several are vendor or aggregator blogs. Check the seller's own price before buying.

# Design pin-downs

**The worker**

1. **A C++ worker, `communityfinder_scanner`, running beside `communityfinder_helper`** (OQ1). It's built by this repo's CMake and tested in the docker gate. It links:
	- EV6's database-free fetch library (the fetcher, robots and the RSS reader), so the politeness rules exist once;
	- honuware's `Scheduler::ApiClient`, to talk to our server;
	- honuware's `Http::HttpClient`, to call the Claude API.

	**It never opens a database connection** (D5). Everything it reads comes from `GET /api/admin/scan_work`. Everything it learns goes back through two POST endpoints (§5), one source or listing per call. Each POST is one short transaction on the server, so EV6's "never hold a transaction across the network" holds by construction.
2. **It runs its own loop, not a scheduler job.**
	- It runs a pass every `--pass_interval_seconds` (default 21600, six hours) and exits on SIGINT or SIGTERM, as the helper does.
	- `--once` runs one pass and exits, for development and the manual gate.
	- What's due comes from the data (each row's tier), so the interval only sets how late something can be.
	- **EV4's reserved `run_event_scan` job and flag are removed** (§7).
3. **The API key lives only in the worker's environment** (`ANTHROPIC_API_KEY`).
	- It's never in the server, the database, the repo or a log line. The startup line says `api_key=set` or `unset`, as the helper does for its password.
	- In development it goes in the gitignored `launch_defaults.local.json`.
4. **One Claude call per page, with no tools.** The worker fetches the page itself (pin-down 17) and sends its text. It doesn't give the model `web_fetch` or `web_search`. So:
	- there's no tool loop, and the cost per page is predictable;
	- every request to a site follows our robots rules and our pacing.
5. **The request:**
	- `model`: `claude-opus-5-5` (flag `--model`);
	- `max_tokens`: 16000;
	- `output_config`: `{"effort": "medium", "format": {"type": "json_schema", "schema": …}}` (flag `--effort`);
	- no `thinking` field: Opus 5.5 always thinks, and the worker reads only the `text` block;
	- `system`: two blocks, the instructions and then the vocabulary, with `cache_control: {"type": "ephemeral"}` on the second;
	- one user message: today's date in Seattle, the source's name, venue and scan hints, then the page text between clear markers;
	- **not streamed.** honuware's client has no streaming callback, so the request gets a 10-minute timeout instead.
6. **Every reply is checked before it's used:**
	- HTTP 429, 529 and 5xx retry up to 3 times, honoring `retry-after`. Other 4xx responses don't retry.
	- `stop_reason: "refusal"` makes the run's outcome `parse_failed`, noted "model declined".
	- `stop_reason: "max_tokens"` makes it `partial`. The page was too big; a scan hint can narrow it.
	- JSON that doesn't parse or doesn't match the schema makes it `parse_failed`.
	- **Every call's usage is recorded:** input, output, cache-read and cache-write tokens, and the cost in microdollars. The worker's price table is a set of flags that default to Opus 5.5's prices.

**AI output never publishes without a curator**

7. **New events always land pending.**
	- EV6's `auto_approve` is ignored for AI items.
	- The evidence goes in the event's `review_notes`: the quoted title and date lines and the page URL. The curator sees it in the queue next to the event.
8. **Changes to an approved event are held, not written** (OQ5).
	- `IngestEvents` gains an option, `holdChangesToApproved`. With it, an approved event whose title, times, venue, description, cost or URL differ is left as it is. Its outcome is a new `change_held`, which carries the proposed values.
	- The server turns each one into an `event_changed` finding.
	- A pending event is updated as usual, since it isn't public.
	- **Cancellation is the exception.** A page that says an event is cancelled sends EV6's `cancelled` flag. The event goes to pending at once, noted "Cancelled at the source (AI scan)". A wrongly hidden event costs less than a cancelled one people travel to.
9. **Every claim must quote the page.**
	- For each event, the model returns the exact title line and date text it read.
	- The worker checks that both appear in the page text, after normalizing whitespace, case, quotes and dashes.
	- **An item whose quotes aren't found is dropped** and counted in the run's details.
	- The verifier works the same way (pin-down 14). It's a cheap, exact guard against a made-up event.
10. **Dates are computed by code, not by the model:**
	- The model returns local times with no offset, like `2026-12-06T21:00`. The worker converts them through `Events::kEventsTimeZone` and `CalendarDateWallClockToUs`.
	- An end earlier than its start on the same date rolls to the next day ("9 pm–2 am").
	- A stated weekday must match the date, or the item is dropped.
	- The window is now − 1 day to now + 90 days, as in EV6. Items outside it are dropped.
	- Date-only items are skipped, as EV6 skips them (EV6 OQ7).
	- **"Every Monday" comes back as a rule, not dates:** `{frequency: weekly | monthly_by_weekday, weekday, week_of_month, start, end}`. The worker expands it over the next 42 days (the public list's default window) in local wall-clock time. EV6's create-time series match then puts the dates in their series.
11. **The worker computes the external keys:**
	- an event with its own page (not the source's page): `u:<url path>|<local date>`;
	- otherwise: `t:<normalized title>|<local date>`, normalized the way EV6's series match normalizes.

	A changed title makes a new key. The old event then shows as missing (pin-down 13), and the review queue's duplicate flag catches the new one.

	**Categories and scene tags the model suggests apply only at creation,** like EV6's source defaults, and only when the source has none. The schema limits them to the vocabulary's own slugs.

**The verifier and its two queues**

12. **Two queues on one page, `/admin/freshness`:**
	- **Findings** are problems the scanner found, stored in a new `scan_findings` table. A curator accepts one (after editing it, if needed) or dismisses it. Either can be reopened.
	- **Due for verification** is computed, not stored. It lists every listing whose `last_verified_at_us` is empty or older than its tier allows, with the scanner's latest check beside it. Its count is the brainstorm's "% within window".
13. **The finding kinds:**

	| Kind | Raised when | Accept does |
	|---|---|---|
	| `event_changed` | pin-down 8 | writes the proposed values (as edited); the event stays approved |
	| `event_missing` | an approved event in the next 14 days was absent from two complete scans of its source in a row | rejects it, noted "Gone from the source page" |
	| `listing_unreachable` | the URL fails (404, 410, DNS, TLS) on two checks in a row | writes what the curator enters: status, URL, closure note |
	| `listing_redirected` | a permanent redirect to another path or host | sets the new URL |
	| `listing_closure_signal` | the page or a news item says closed, moved, sold or seasonal | sets the proposed status and closure note |
	| `listing_details_differ` | the page contradicts a listed field (address, phone, meeting time) | writes the chosen fields |
	| `source_failing` | three failed scans in a row (also one admin alert, as in EV6) | disables the source |
	| `source_needs_hand_entry` | robots or `ai-input=no` refuse us, the page shows nothing without scripts, or the model declined | disables the source |

	- **Accepting a listing finding also stamps `last_verified_at_us`.** GD1 §5 counts "confirming a scanner diff in EV5's queue" as a human verification act.
	- **There's one open finding per kind and target.** Seeing it again updates its evidence and its count.
	- **A dismissed finding stays dismissed until the page's content changes,** so a false alarm doesn't come back every week.
14. **A listing check does the cheapest step first:**
	1. Robots must allow it (pin-down 18). Otherwise the check is recorded as `robots_disallowed`.
	2. Fetch the URL. It's dead, redirected or fine.
	3. Hash the page text. **If it's unchanged since the last good check, the check is clean, with no model call.**
	4. If it changed, make one Claude call with the page and the listing's fields. Each answer carries a quote:
		- still operating, or a closure, move, sale or seasonal signal;
		- any listed field the page contradicts.

	Places, venue profiles and guide pages have no URL, so they appear only under "Due for verification". **Closed listings are skipped**, because the graveyard is history.
15. **A clean check doesn't stamp "Verified" on its own** (OQ6). GD1 §5 says only a person sets `last_verified_at_us`. So:
	- the due list has **"Confirm all with a clean check"**. One click stamps every due listing whose latest check was clean, as the curator who clicked;
	- each row has **"Mark verified"**, which is the UI for `verify-listing`.

**News monitors**

16. **The news feeds are `editorial_monitor` sources that point at RSS.** The worker reads them with EV6's `link_list_reader`. It reads only the feed's own titles and summaries, never the articles.
	- Only items published since the source's last scan count.
	- **A keyword filter runs first:** closed, closing, closure, sold, new owner, moving, relocating, last night, final, shuttered, reopening, seasonal.
	- The items that pass go to Claude in one call, along with the names of the open venues and organizations. It returns the listings each item is about, with a quote.
	- Each match becomes a `listing_closure_signal` finding, with the article's link as its evidence.

**Politeness, safety and cost**

17. **Fetching follows EV6's rules:** robots for our token or `*`, one request per second per host, a 20-second timeout, a 10 MB cap, the URL guard, 3 redirect hops and conditional GET.
	- **One page per source per scan.** A venue with two calendar pages is two sources.
	- **Page text:**
		- drop scripts, styles, SVG and comments;
		- keep each link as `text (url)`, so the model can return an event's own page;
		- collapse whitespace;
		- cap at 120,000 characters (about 30,000 tokens).
	- **A page that yields under 200 characters of text from a large document** raises `source_needs_hand_entry`, noted "page needs scripts". There's no headless browser.
18. **How the scanner identifies itself** (OQ4):
	- its own product token, `CommunityFinderScanner/1.0`, with the contact URL EV6 uses;
	- robots rules for that token are honored, or `*` when there's no group for it;
	- **a `Content-Signal` of `ai-input=no` is honored** (Cloudflare's Content Signals Policy; re-check the syntax when building). The source gets `source_needs_hand_entry` and isn't sent to the model;
	- rules that name other companies' crawlers (`ClaudeBot`, `GPTBot`) aren't about us. They're logged in the run's details so a curator can see them;
	- a `feed_permission_note` overrides robots, as in EV6.
19. **Page text is untrusted data.** A page could try to instruct the model. The defenses:
	- the system prompt says the page is data, never instructions;
	- the model has no tools;
	- the schema limits what it can say;
	- the worker checks every quote;
	- the server accepts only listed fields per table in a finding's proposed values;
	- nothing applies without a curator.
20. **Only public web pages go to the API.** Never submissions, emails or anything about our users.
21. **The budget** (OQ8):
	- **Two settings** on the Event settings page, saved in `config_secrets` like the past-event settings:
		- `scanner_enabled`, off until the manual gate passes;
		- `scanner_monthly_budget_usd`, default 50.
	- The server adds up this month's `cost_microdollars` and sends the total with the work.
	- **At 80%**, one admin alert.
	- **At 100%**, the worker stops calling the model until the 1st. Fetch-only checks continue.
	- **Each pass** makes at most 40 model calls and runs at most 20 minutes.
	- **Which sources are scanned:** `venue_site`, `ticketing_org` and `editorial_monitor`, plus `aggregator` only with a recorded permission (OQ9). Never `social`, `submission` or `ics_feed`.

# Where this departs from earlier docs

- **D5 said the worker posts to `/api/admin/ingest_events`.** That endpoint needs `manage_events`, which would let the worker approve events. EV5 adds a narrow `run_event_scan` permission and its own `scan_results` endpoint. It still goes through the same `IngestEvents` door.
- **SUTP Phase 12 and EV4 reserved a `run_event_scan` scheduler job.** Under D5 the scan isn't a server endpoint, so the reservation is removed (§7).
- **EV1's ingest writes minor changes to approved events in place.** For AI items only, EV5 holds them for review (pin-down 8, OQ5).
- **EV6's user agent is `CommunityFinderFeeds`.** EV5 uses a separate token, so a site can refuse AI reading without refusing the feed import (OQ4).
- **EV6 builds `business_logic/feeds` as one library.** EV5 needs the fetch half split out without the database (§Findings).

# Scope

**In:**
- the optional honuware change for a second service account (§1, H16);
- `scan_findings`, `listing_checks`, the usage columns on `scan_runs`, "Scan now" on `event_sources`, the permission and the settings (§2);
- their helpers (§3);
- the server-side scanning domain and the ingest hold (§4);
- nine endpoints (§5);
- the worker (§6);
- the EV4 changes (§7);
- test_helper commands (§8);
- the Freshness page, the settings card and the review-queue evidence (§9);
- turning it on (§10).

**Out:**
- **Managed Agents hosting.** D5 puts it after deploy.
- **The Batches API** (OQ3), until volume grows.
- **Web search discovery** (OQ11): recommended as a second phase.
- **Pages that need scripts to render.** No headless browser.
- **Instagram and Facebook, ever** (brainstorm Appendix A, "Blocked/never").
- **Meetup and Eventbrite pages.** Their terms forbid it (EV6 OQ5).
- **Cross-source dedup** beyond the queue's duplicate flag, **image capture** and **geocoding** (SUTP Phase 13's follow-ups).
- **Dead links in `guide_links`**: a cheap check with no model, but a follow-up.
- **Re-checking dated claims inside guide page prose** (GD1 §5's date-stamping rule). Later.
- **An 18+ flag for events** (EV6 OQ9; OQ10 here).
- **Community flags** (CM1). They can reuse `scan_findings`.

# Work items

### 1. honuware: provision any service account, not just the scheduler's (proposed ledger item **H16**, optional — OQ7)

*Needed only if the scanner gets its own account. H13–H15 are taken, so this is H16.*

**Touches:** repos: server_components, communityfinder · hot files: CMakeLists.txt · migration: none · depends on: nothing

- [ ] 1.1 `Auth::EnsureServiceAccount(transaction, databaseHelper, ServiceAccountSpec{email, firstName, lastName, roleName, roleDescription}, password, permissionNames)` in `platform/business_logic/auth/service_account.{h,cpp}`.
	- It takes the same steps as today's: the person row, the role, the permissions (each must exist, checked before writing) and the assignment.
	- It returns at once if the person already exists.
	- Unlike the scheduler's, it adds `run_scheduled_jobs` only when that's listed.
- [ ] 1.2 `EnsureSchedulerServiceAccount` becomes a wrapper with exactly today's behavior, so knottyyoga needn't change or re-pin.
- [ ] 1.3 **Tests** in honuware:
	- a second account gets its own role and only its own permissions;
	- an unknown permission throws before anything is written;
	- the scheduler's existing tests pass unchanged.
- [ ] 1.4 **The bump**, per CLAUDE.md: Mason pushes honuware → Claude re-pins and verifies a fresh-clone build → Mason commits. Bundle it with H14 if EV6's bump hasn't happened yet.

### 2. db_schema

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds) · migration: none · depends on: EV5 1, EV6 2, GD4 1

- [ ] 2.1 **`scan_runs` gains** (EV6's table, `db_schema/scan_runs.h`). Feed imports leave these at their defaults.

	| Column | Type | Default |
	|---|---|---|
	| `model` | TEXT | `''` |
	| `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_write_tokens` | BIGINT | 0 |
	| `cost_microdollars` | BIGINT | 0 |
	| `content_hash` | TEXT | `''` |

- [ ] 2.2 **`event_sources` gains `scan_requested_us`** (BIGINT NULL), for "Scan now".
- [ ] 2.3 **New table `scan_findings`** (`db_schema/scan_findings.{h,cpp}`):
	- `id`;
	- `kind`, CHECK in the eight kinds of pin-down 13;
	- `state`, CHECK in (`open`, `accepted`, `dismissed`), default `open`;
	- **the target**: `event_id`, `source_id`, `venue_id`, `organization_id`, `service_listing_id` and `series_id`. Each is a nullable FK with ON DELETE CASCADE. A CHECK requires exactly one, as in `guide_links`;
	- `target_key` (TEXT, for example `venues:12`), written by the helper. Postgres treats NULLs as distinct in a unique index, so the six FKs can't carry the uniqueness rule themselves;
	- `summary`: one plain sentence for the curator;
	- `evidence_url`, and `evidence_quote` (at most 500 characters);
	- `proposed`: a JSON object of field → value;
	- `content_hash` and `times_seen` (default 1);
	- `scan_run_id` and `listing_check_id`, FKs ON DELETE SET NULL;
	- `resolved_by_person_id` (FK ON DELETE SET NULL), `resolved_us` and `resolution_note`;
	- `created_us` and `updated_us`;
	- **a unique index on (`kind`, `target_key`) where `state = 'open'`**, and an index on (`state`, `kind`).
- [ ] 2.4 **New table `listing_checks`** (`db_schema/listing_checks.{h,cpp}`):
	- `id`;
	- the target: `venue_id`, `organization_id`, `service_listing_id` and `series_id`, with cascade, the exactly-one CHECK and `target_key`;
	- `checked_us`;
	- `outcome`, CHECK in (`clean`, `differs`, `unreachable`, `redirected`, `robots_disallowed`, `fetch_failed`, `model_failed`, `unread`). `unread` means the page changed but the budget was spent;
	- `http_status`, `final_url` and `content_hash`;
	- `model`, the four token counts and `cost_microdollars`;
	- `error_text`;
	- an index on (`target_key`, `checked_us`).
- [ ] 2.5 **The `run_event_scan` permission**, with its constant beside `kPermissionManageEvents` in `db_schema/events.h`. It's seeded, and granted only to the scanner's role.
- [ ] 2.6 **`create_app_tables.cpp`:**
	- the three places (`MakeAppTables`, `AppTableCreationOrder`, `PopulateAppTables`);
	- admin labels, plus admin enums for `kind`, `state` and `outcome` (GD4 §1's pattern);
	- `scan_findings` and `listing_checks` are read-only in Manage Data for Administrator. Changes go through the Freshness page;
	- the scanner account is seeded when `SCANNER_SERVICE_ACCOUNT_PASSWORD` is set (OQ7).
- [ ] 2.7 **Tests:**
	- every CHECK rejects an unknown value;
	- a finding or check with no target, or two, is refused;
	- deleting a venue, event or source cascades its findings and checks;
	- a second open finding with the same kind and target is refused, but a dismissed one beside an open one is allowed;
	- GD4 §1's every-CHECK-has-an-enum test covers the new columns;
	- `create_app_tables_test.cpp` seeds the permission and the account.

	Then the live `--recreate_database` check, which Mason runs.

### 3. table_helpers

**Touches:** repos: communityfinder · hot files: none · migration: none · depends on: EV5 2, EV6 3

- [ ] 3.1 **`EventSources` gains:**
	- `ListDueScanSources(nowUs, limit)`: enabled, URL set, no `feed_format`, a scannable kind (pin-down 21), and either requested, never scanned, or scanned longer ago than its tier allows (less six hours of slack, so a weekly scan doesn't drift). Requested sources come first, then the oldest;
	- `RequestScan(id, nowUs)` and `ClearScanRequest(id)`.

	**Tests:** due, not due, disabled, URL-less, has a feed, an aggregator with and without permission, requested first.
- [ ] 3.2 **`ScanRuns` gains** `LatestGoodContentHash(sourceId)`, `SumCostSince(sinceUs)` and `ListRecent(limit)`. **Tests** for each.
- [ ] 3.3 **`ScanFindings`** (`table_helpers/scan_findings.{h,cpp}`):
	- `UpsertOpen(finding)` returns created, updated or suppressed. Suppressed means a dismissed finding with the same kind, target and content hash exists;
	- `Get(id)`, and `List(state, kinds, limit, offset)`, newest first;
	- `Resolve(id, state, personId, note, nowUs)` and `Reopen(id)`;
	- `CountOpenByKind()`;
	- `DeleteResolvedOlderThan(cutoffUs)`.

	**Tests** for each, including suppression ending once the content hash changes.
- [ ] 3.4 **`ListingChecks`** (`table_helpers/listing_checks.{h,cpp}`):
	- `Insert`;
	- `LatestForTarget(targetKey)` and `LatestTwoForTarget(targetKey)`, for "two in a row";
	- `ListDueTargets(table, nowUs, limit)`: URL set, not closed, and no check within its tier;
	- `SumCostSince(sinceUs)` and `DeleteOlderThan(cutoffUs)`.

	**Tests** for each table.
- [ ] 3.5 **`Freshness`** (`table_helpers/freshness.{h,cpp}`), over all seven listable tables through their shared column names:
	- `ListDueForVerification(table, nowUs, limit, offset)`: not closed, and never verified or verified longer ago than its tier allows;
	- `CountInWindow(table, nowUs)`: in window, total not closed, and never verified;
	- `StampVerified(table, id, nowUs)`.

	**Tests** for each table, at the edge of each tier.

### 4. business_logic (`business_logic/scanning/`, server side)

**Touches:** repos: communityfinder · hot files: honuware_layering.cmake (adds), app_secret_keys.h (adds) · migration: none · depends on: EV5 3, EV6 4b

- [ ] 4.1 **`scan_cadence`**: tier → interval (weekly 7 days, monthly 30, quarterly 91, semiannual 182, annual 365), `IsDue(lastUs, tier, nowUs)` and `IsInWindow(lastVerifiedUs, tier, nowUs)`. Pure functions. **Tests** at each tier's edge.
- [ ] 4.2 **`EventHelper` gains** (EV1's file, same stream):
	- `IngestOptions { holdChangesToApproved; ignoreAutoApprove; }` and an `IngestEvents` overload that takes it;
	- the outcome `change_held`, with the proposed values on `IngestItemResult`;
	- `suggestedCategorySlugs` and `suggestedSceneTagSlugs` on `IngestItem`, used only at creation and only when the source has no defaults;
	- the review-note constants.

	**Tests:**
	- a held change leaves the approved event untouched and reports the difference;
	- a pending event still updates;
	- a cancellation still goes to pending under the hold;
	- suggestions apply only at creation, and the source's defaults win;
	- `auto_approve` is ignored with the option.
- [ ] 4.3 **`scan_work_builder`**: `BuildScanWork(transaction, nowUs, request)` returns:
	- the due sources, with the venue name, hints, permission note, default slugs, last good hash and the conditional-GET validators;
	- the due listings, with their checkable fields and last check;
	- the vocabulary: enabled categories and scene tags, with labels;
	- the open venue and organization names, for the news monitors;
	- the switch, the cap and this month's spend.

	`request` can name one source or one listing, for "Scan now" and the test_helper. **Tests:** the due rules, the switch off returns no work, a one-source request, the spend total.
- [ ] 4.4 **`scan_result_recorder`**: `RecordScanResult(transaction, result, nowUs)`, in one transaction:
	1. validate, and insert the `scan_runs` row;
	2. `IngestEvents` with both options on; each `change_held` becomes an `event_changed` finding;
	3. when the run is complete, raise `event_missing` for approved events in the next 14 days that this run and the previous complete run both missed;
	4. the monitors' findings: check each target exists, and keep only the allowed fields in `proposed`;
	5. touch `last_scanned_at_us` and clear any scan request;
	6. on the third failure in a row, raise `source_failing` and one admin alert. Refusal-type outcomes raise `source_needs_hand_entry`;
	7. the first time this month's spend passes 80%, one admin alert.

	**Tests** for each step.
- [ ] 4.5 **`verify_result_recorder`**: `RecordVerifyResult(transaction, result, nowUs)` inserts the `listing_checks` row and raises findings: unreachable on the second failure in a row, redirected, and the model's findings (allowed fields only). **Tests** for each.
- [ ] 4.6 **`finding_resolver`**:
	- `Accept(id, edits, personId)` does what pin-down 13's table says, through the table helpers' `Update` methods. A listing target also gets `last_verified_at_us`. An event gets a review note naming the curator;
	- `Dismiss(id, note, personId)` and `Reopen(id)`;
	- `ConfirmClean(personId, nowUs)` stamps every due listing whose latest check is clean, and returns how many it stamped and skipped;
	- `MarkVerified(table, id, personId, nowUs)`;
	- **who may act:** events, sources and series need `manage_events`; organizations and service listings need `manage_guide`; venues take either (GD2 OQ3).

	**Tests** for each kind, the allowed-field rule, the permission split, and accepting a finding whose target was deleted (it's gone by cascade, so 404).
- [ ] 4.7 **`freshness_overview`**: per table, the in-window, total and never-verified counts, and the overall percentage; open findings by kind; this month's spend. **Tests.**
- [ ] 4.8 **`scanner_settings`**: `LoadScannerSettings` and `SaveScannerSettings`, in the shape of `past_event_settings`, with a range check on the budget (1 to 1,000 dollars). **Tests.**
- [ ] 4.9 **`honuware_layering.cmake`:** register `business_logic/scanning` under business_logic.

### 5. endpoints

**Touches:** repos: communityfinder · hot files: web_app.cpp (adds) · migration: none · depends on: EV5 4

Each is anchored in `RegisterAllEndpoints()` per the volatile-anchor rule. Tests for every endpoint cover 401 and 403, and call `ThreadPool::Shutdown()` before the database assertions.

- [ ] 5.1 **`GET /api/admin/scan_work`** (`run_event_scan`). Optional `source_id` or `listing=<table>:<id>` narrows it to one item.
- [ ] 5.2 **`POST /api/admin/scan_results`** (`run_event_scan`). One source per call. **Body:**
	- the run: `source_id`, `started_us`, `finished_us`, `outcome`, `http_status`, `error_text`, `details`;
	- the usage: `model`, the four token counts, `cost_microdollars` and `content_hash`;
	- `items`: EV1's ingest item JSON, plus `cancelled`, `suggested_category_slugs`, `suggested_scene_tag_slugs`, `evidence` and `adult_hint`;
	- `complete`: the page was read whole, so missing events count;
	- `findings`, from a news monitor: `kind`, `target` (`table` and `id`), `summary`, `evidence_url`, `evidence_quote` and `proposed`.

	**Returns** the per-item outcomes and the findings raised.
- [ ] 5.3 **`POST /api/admin/verify_results`** (`run_event_scan`). One listing per call: the check's fields from §2.4 and any `findings`.
- [ ] 5.4 **`GET /api/admin/scan_findings`** (`manage_events` or `manage_guide`), with `state`, `kind`, `offset` and `limit`. It lists only the targets the caller may act on.
- [ ] 5.5 **`POST /api/admin/scan_findings/{id}/accept`** (with optional `edits`), **`/dismiss`** (with a `note`) and **`/reopen`**.
- [ ] 5.6 **`GET /api/admin/freshness`**: the overview and one page of the due list, by `table`.
- [ ] 5.7 **`POST /api/admin/freshness/confirm_clean`** and **`POST /api/admin/freshness/mark_verified`** (`{table, id}`).
- [ ] 5.8 **`POST /api/admin/event_sources/{id}/request_scan`** (`manage_events`).
- [ ] 5.9 **`GET` and `POST /api/admin/scanner_settings`** (`manage_events`), in the shape of the past-event settings endpoints.

**Tests also cover:**
- the scanner account can't accept a finding (403);
- a curator can't post scan results (403);
- a guide curator sees only guide findings;
- a bad `table` or an unknown id is 400 or 404.

### 6. The scanner worker (`src/scanner/`)

**Touches:** repos: communityfinder · hot files: honuware_layering.cmake (adds) · migration: none · depends on: EV6 4a

- [ ] 6.1 **`claude_client`**: builds the request (pin-down 5), sends it through `Http::HttpClient`, and reads the reply: the text block, `stop_reason` and `usage`. Retries per pin-down 6. **Tests**, with `TestHttpClient`:
	- success;
	- refusal;
	- `max_tokens`;
	- 429 with `retry-after`;
	- 529, then success;
	- 400 with no retry;
	- a malformed body;
	- the key is in the header and never in a log line.
- [ ] 6.2 **`page_text`**: HTML → text (pin-down 17) and the FNV-1a content hash of the normalized text. Pure functions. **Tests:**
	- scripts and styles are dropped and links are kept;
	- entities are decoded;
	- the cap holds;
	- the "needs scripts" case is detected;
	- the same text gives the same hash.
- [ ] 6.3 **`event_extraction`**: the schema (built from the vocabulary), the prompts, and the checks (pin-downs 9–11) that turn the reply into ingest items. **Tests:**
	- a missing quote drops the item;
	- a weekday mismatch drops it;
	- "9 pm–2 am";
	- the fall-back week (11/1/2026, as EV6's tests use) and the spring-forward week (3/14/2027);
	- recurrence, both weekly and "2nd Saturday";
	- the window;
	- date-only items are skipped;
	- both key forms;
	- a slug outside the vocabulary is dropped (the schema prevents it, but the check is cheap).
- [ ] 6.4 **`listing_verification`**: the cheapest-first steps (pin-down 14), and a schema whose field names are limited to that table's checkable fields. **Tests:**
	- an unchanged hash is clean with no model call;
	- 404 twice is unreachable;
	- 301 is redirected;
	- a changed page with a closure gives a finding with its quote;
	- a quote that isn't on the page is dropped;
	- a spent budget gives `unread`.
- [ ] 6.5 **`news_monitor`** (pin-down 16). **Tests:**
	- the keyword filter;
	- items older than the last scan are skipped;
	- a match produces a finding with the article's link;
	- an item naming no listing produces nothing.
- [ ] 6.6 **`scanner_pass`**: one pass. It logs in, gets the work, respects the switch, the budget and the per-pass limits, scans the sources and then the listings, posts each result, and logs one summary line. **Tests**, against a fake server, fake sites and a fake API:
	- a full pass;
	- the call cap;
	- a spent budget leaves fetch-only checks;
	- a failing source doesn't stop the others;
	- a 5xx from our server on one POST is logged and the pass continues.
- [ ] 6.7 **`main.cpp`**, with these flags:
	- `--server_url`;
	- `--service_account_email` (default `scanner@communityfinder.local`);
	- `--service_account_password`, falling back to `SCANNER_SERVICE_ACCOUNT_PASSWORD`;
	- `--model` and `--effort`;
	- the price flags;
	- `--pass_interval_seconds` and `--once`;
	- `--source_id` and `--page_file` (read this file instead of fetching);
	- `--dry_run` (print what it would post, and post nothing);
	- `--max_model_calls`.

	A startup line shows the configuration and no secrets. The exit codes follow the helper's.
- [ ] 6.8 **CMake and `honuware_layering.cmake`:**
	- `communityfinder_scanner_lib` sits at the tool level, like `scheduler/`. It may link EV6's database-free fetch target, honuware's http and `honuware_scheduler`, and never endpoints or table helpers;
	- the `communityfinder_scanner` executable;
	- the tests go in the `communityfinder_test_cases` bag.

### 7. EV4 wiring

**Touches:** repos: communityfinder · hot files: communityfinder_job_catalog.cpp · migration: none · depends on: EV5 3, EV6 6

- [ ] 7.1 **Remove the reserved `run_event_scan` job:** `runEventScanSeconds`, the `--run_event_scan_interval` flag, its field in the startup line, and the catalog test's expectation of it. The scanner runs its own loop (pin-down 2).
- [ ] 7.2 **EV6's `cleanup_scan_runs` also deletes** `listing_checks` older than 180 days and resolved findings older than 365 days. **Tests.**
- [ ] 7.3 **Deployment:** the worker runs beside the helper, on the same host with the same restart policy. Add it to the deploy notes.

### 8. test_helper commands

**Touches:** repos: communityfinder · hot files: command_runner.cpp (adds), main.cpp (adds) · migration: none · depends on: EV5 4

- [ ] 8.1 **`record-scan-result --file result.json`**: feeds a saved worker payload through the recorder. It works offline, with no API key.
- [ ] 8.2 **`record-verify-result --file result.json`**: the same, for a listing check.
- [ ] 8.3 **`list-scan-findings [--state open] [--kind …]`**.
- [ ] 8.4 **`create-demo-findings`**: one finding of each kind against the demo guide and the demo events, for UI work. It prints the ids.
- [ ] 8.5 **`freshness-report`**: the in-window counts per table.
- [ ] 8.6 **`request-scan --source-id N`**.
- [ ] 8.7 **`verify-listing` accepts `series`**, so it covers all seven tables.
- [ ] 8.8 **Tests**, in the style of `events_commands_test.cpp` and `guide_commands_test.cpp`.

### 9. client

**Touches:** repos: communityfinder · hot files: admin.routes.ts (adds), admin-dashboard.ts (adds), submission-settings.ts (adds), app-access-providers.ts (adds), app-access-providers.mock.ts (adds) · migration: none · depends on: EV5 5

Check `@honuware/ui` before hand-rolling any control. Every date and time entry uses `hw-simple-date`.

- [ ] 9.1 **The `/admin/freshness` route, and a "Freshness" tile** ("Scanner findings and listings due for a check") for admins, events curators and guide curators. Update the tile lists in `admin-dashboard.spec.ts` and the visits in `admin-area.guard.spec.ts`.
- [ ] 9.2 **The Findings tab:**
	- filters for state and kind;
	- each row shows the summary, a link to the target, the evidence quote and link, and how many times it was seen;
	- the proposed values are an editable form. `event_changed` dates and times use `hw-simple-date`. A status is a select over the freshness enum;
	- Accept, Dismiss (with a note) and Reopen.

	**Specs.**
- [ ] 9.3 **The Due for verification tab:**
	- the overview numbers, then one list per table;
	- each row shows the name, tier, last verified date and latest check (clean, differs, unreachable, unread or never);
	- Mark verified, and Edit (a link to the row in Manage Data);
	- **"Confirm all with a clean check"**, behind a confirm dialog that shows the count.

	**Specs.**
- [ ] 9.4 **The Sources tab:** the sources the scanner reads, with the last scan, its outcome, the failure streak and this month's cost. "Scan now", and Edit in Manage Data. **Specs.**
- [ ] 9.5 **The Runs tab:** recent scan runs and listing checks, read-only, with tokens and cost. **Specs.**
- [ ] 9.6 **A scanner settings card** on Event settings (`scanner-settings-card.ts`, following `past-event-settings-card.ts`): the switch, the monthly budget, and this month's spend. **Specs.**
- [ ] 9.7 **The review queue** shows an "AI scan" chip on events from the scanner, and their evidence note. **Spec.**

### 10. Turning it on (content-ops, rides GD4a)

- [ ] 10.1 **Enter the AI sources:** the brainstorm's "Scanner targets" (Appendix A) that EV6 didn't take, each with scan hints. EV6's Findings name Massive (date-only listings), Pony, the Eagle, Wildrose, Phoenix and Chop Suey.
	- Pony's site certificate had expired in July. Expect a fetch failure.
	- Venues whose calendar lives only on Instagram stay hand entry.
- [ ] 10.2 **The four news monitors**, as `editorial_monitor` sources on their RSS feeds:
	- CHS: `capitolhillseattle.com/feed/`;
	- SGN: `sgn.org/rss/87/News`;
	- Seattle Gay Scene: `seattlegayscene.com/feed/`;
	- The Stranger: `/category/queer/feed/`.
- [ ] 10.3 **Aggregators** (EverOut, Out x Out, Sapphie Taffy) wait for a yes recorded in `feed_permission_note` (OQ9). The asks ride RT5's outreach with EV6's.
- [ ] 10.4 **Seed the scanner account and put the API key on the host.** Set the budget. Turn the switch on after the manual gate.

### 11. Gates

**Touches:** repos: communityfinder · hot files: build_and_test.sh · migration: none · depends on: EV5 6, EV5 7, EV5 8, EV5 9

- [ ] 11.1 **The docker gate** is green with the new test count, and the floor (2562 at this writing) is raised. The Windows build and tests run too. Report "Windows: N passed. Linux: M passed."
- [ ] 11.2 **No test touches the network or the Claude API.** Every request goes through `TestHttpClient`.
- [ ] 11.3 **vitest** is green, and **`ng build`** passes in all three configurations.
- [ ] 11.4 **The live seed check** (`--recreate_database`), which Mason runs.
- [ ] 11.5 **The manual loop**, by Mason or Levi on a dev database with a real key. It costs about $1–2, so say so before running it.
	1. `communityfinder_scanner --once --source_id N` on three real sources: a weekly calendar, a prose page, and a page with a recurring night.
	2. Compare each pending event with its page: title, date and time, including any "9 pm–2 am". Read the dropped items and their reasons.
	3. Approve two. Re-run with a `--page_file` copy of the page whose time you've edited. The change appears as an `event_changed` finding, and the public event doesn't change.
	4. Verify five listings, including a known-closed venue and a dead URL. Accept the closure. The guide page's "Verified" date updates.
	5. "Confirm all with a clean check", and check the stamps.
	6. Compare the recorded cost with the day's usage in the Claude Console.
	7. Run a news-monitor pass over CHS and read the findings.
	8. `--dry_run` prints the payloads and posts nothing.

# Open Questions

*(Numbered for inline answers; recommendations included so "agreed" suffices.)*

1. **C++ or Python for the worker?**
	- **Background:** D5 made the scanner a separate process and left the language to this bucket. The outline and EV6 assume EV5 reuses EV6's fetcher, robots check and RSS reader. Those are C++.
	- *Rec: C++* (pin-down 1).
		- It reuses EV6's politeness rules instead of writing them twice.
		- It's one toolchain, and the docker gate tests it.
		- It reuses honuware's login client.
		- The cost: there's no official C++ SDK, so we write the request and parse the reply ourselves (§6.1). It's one endpoint and a small JSON shape.
	- *Alternative: Python, on the official `anthropic` SDK.*
		- The SDK brings typed requests, retries, structured-output helpers, batches and streaming.
		- It's quicker to write, and an easier move to Managed Agents later.
		- But it duplicates robots, pacing and the URL guard in a second language. It needs a Python test runner the docker gate doesn't have, and a second toolchain on Mason's and Levi's machines.
	- **What I need from you:** "C++" or "Python".
	- Mason- C++

2. **Which model, and how hard should it think?**
	- **Background:** each call reads one page and returns a short JSON list. The claude-api reference defaults to Opus 5.5. Its effort defaults to `medium`, and thinking tokens bill as output. The model and effort are worker flags, so changing them later is configuration.
	- *Rec: Opus 5.5 at `medium`.* About $16 a month at launch (§Findings). Measure the quality in the manual loop.
	- *Alternative:* after a month, compare Sonnet 5.5 (about half the cost) or Haiku 5.5 (about a fortieth) with Opus on 20 saved pages. `--page_file` and `--dry_run` make that cheap. Switch only if they match.
	- **What I need from you:** "Opus 5.5", or a model to start with.
	- Mason- Does this need to be Claude? I was thinking of just having this run locally on a machine with a small LLM. Can you evaluate that option? Claude, especially Opus, seems like extrema overkill for this.
	- **Answer to Mason's question (12/4): no, it doesn't need to be Claude, and Opus is overkill as a default.** The new section [[#The local-model option]] covers running a model at home: what the job needs, candidate models, machines at today's prices, the cost, and how it fits the design.
		- **In short:** the guards (quotes, code-computed dates, curator review) make a smaller model safe to try.
		- **On cost, local doesn't pay at this volume:** Claude's small model, Haiku 5.5, would be about $0.40 a month, against a machine of about $2,700.
		- **Local makes sense** if you'd use the machine for more than this, or want AI on private data later.
	- *Rec (revised): both.*
		- The worker talks to either a local model or Claude, and a scanner setting picks which: `local`, `claude`, or local with Claude as the fallback.
		- Before buying anything, run the 20-page test set on two or three open models and on Haiku and Sonnet.
		- Buy hardware only if a local model passes.
	- *Alternative:* local only. With no Claude client there's a little less to build, but no fallback when the machine is down or a page is too long for it.
	- *Alternative:* Claude only, starting on Haiku 5.5. It's the least to build, needs no hardware, and costs under a dollar a month.
	- **What I need from you now:** "both", "local only" or "Claude only", and whether the test plan's pass bar looks right.
	- Mason- I'm guessing Haiku would be more than good enough for this pretty small task.
	- **Reply (12/4): very likely, yes.**
		- The claude-api reference describes Haiku 5.5 as the model for high-volume extraction and classification, which is this job. It supports the same JSON-schema output.
		- **The model's part is narrow.** It copies quotes, returns times as text and fills in a recurrence rule. Code checks the quotes and computes the dates (pin-downs 9–10).
		- **Where Haiku could fall short** is recall on messy prose pages: events it doesn't notice. That shows up as curators entering events the scanner missed, not as wrong events on the site. The test set measures it.
		- **Cost:** under a dollar a month at launch, and about $1 even if every page hit the 30,000-token cap. Every page stays under 100K tokens, so Haiku's lower rate applies.
	- *Rec (revised again): Claude only, on Haiku 5.5.*
		- The model and effort become scanner settings on the Event settings page, sent with the work like the budget (pin-down 21). They default to Haiku 5.5 at `medium`. Moving to Sonnet is a settings change.
		- The client stays a `model_client` interface with one backend, `claude`. If you buy a machine for other reasons, a `local` backend is a small add later; nothing else in the design assumes Claude.
		- The 20-page test set stays, as the launch check and the regression test when models change. It runs on Haiku for cents. If Haiku misses the bar, try Sonnet next.
		- No hardware purchase in EV5.
	- *Alternative:* "both", as recommended above.
	- **What I need from you now:** "Claude only (Haiku)" or "both", and whether the pass bar looks right. When it's decided I'll update pin-down 5 (model and prices), the cost table, OQ3 (drop batches) and OQ8 (a $5 default cap).

3. **Call the API directly, or use the Batches API?**
	- **Background:** batches cost half and come back within 24 hours. Nothing here is urgent. But a batch means submitting, polling, collecting the results, and recovering a batch the worker lost track of after a restart.
	- *Rec: direct calls for now.* At about $16 a month, batches would save about $8, which doesn't pay for the extra code. Revisit when PL4's multi-community setup multiplies the volume.
	- *Alternative:* build batches now, as one batch per pass.
	- **What I need from you:** "direct" or "batches".
	- Mason- This is kind of dependent on the answer to 3.
	- **Reply (12/4):** agreed, it hangs on OQ2. Batches exist only for Claude, and they halve the bill. On Haiku that saves 20 cents a month, and with a local model there's no bill to halve. *Rec (revised): drop batches from the plan* unless OQ2 lands on Opus or Sonnet at much higher volume.
	- **What I need from you now:** nothing until OQ2. I'll close this one with it.

4. **How should the scanner identify itself to sites?**
	- **Background:** EV6 Findings item 5 found Cloudflare-managed robots files spreading. They block AI crawlers by name (`ClaudeBot`, `GPTBot`) and signal `ai-train=no`. EV6 uses an honest non-AI token. EV5 sends public page text to a model to extract events. That isn't training, but it is AI input.
	- *Rec: pin-down 18.*
		- Use our own token, `CommunityFinderScanner`, separate from EV6's, so a site can refuse AI reading and still allow the feed import.
		- Honor `ai-input=no`.
		- Treat rules for other companies' crawlers as not about us, but log them.
		- Never use Anthropic's own fetch tool.
	- *Alternative, stricter:* also treat a `Disallow: /` for any named AI crawler as a no. That costs coverage on Cloudflare-managed sites.
	- *Alternative, looser:* use EV6's token for everything. One identity, but no separate way for a site to refuse AI reading.
	- **What I need from you:** "agreed", "stricter" or "looser".
	- Mason- I'll go with your recommendation.

5. **When an AI scan sees a change to an approved event, what happens?**
	- **Background:** EV1's ingest rule, built for feeds, has two cases. A change to the date, time or venue pulls the event back to pending, which takes it off the site until a curator re-approves it. A change to the description, cost or URL is written straight to the public event. A feed is exact. The model can misread.
	- *Rec: hold every change as an `event_changed` finding* (pin-down 8). The public event stays as it was until a curator accepts. Cancellations still take the event off at once.
	- *Alternative:* follow EV1's rule for AI items too. It's less curator work, but a misread description goes public, and a misread date hides a real event.
	- **What I need from you:** "hold" or "EV1's rule".
	- Mason- Let's make this admin configurable and default to the recommendation. If we find the AI never makes mistakes, we might want to skip the extra work.

6. **Should a clean automated check count as "Verified"?**
	- **Background:** GD1 §5 says only a person sets `last_verified_at_us`, and the public "Verified {Month Year}" stamp is the trust claim. Most checks will be clean: the page is unchanged, or the model found nothing new. Stamping each by hand is a lot of clicks.
	- *Rec: keep GD1 §5, and add one-click "Confirm all with a clean check"* (pin-down 15). A person still makes the claim, and it costs seconds a week.
	- *Alternative:* a clean check stamps automatically. "Verified" then means "a machine saw the page unchanged", which is a weaker claim.
	- *Middle option:* stamp automatically only for the `annual` tier.
	- **What I need from you:** "one click", "automatic" or "annual only".
	- Mason- Let's make this an admin setting and default to the recommendation.

7. **Should the scanner get its own login, or share the scheduler's?**
	- **Background:** the worker logs in to our server (D5). The scheduler's account exists and has no app permissions today. Giving the scanner its own account needs honuware's provisioning to handle a second account (H16, §1).
	- *Rec: its own account* (`scanner@communityfinder.local`, role `scanner`, permission `run_event_scan`), via H16.
		- The worker holds a third-party API key and acts on model output, so separate credentials limit the damage if either leaks.
		- The audit trail can tell the two helpers apart.
		- H16 is small and additive. Bundle it with H14.
	- *Alternative:* add `run_event_scan` to the scheduler's account through H13's existing parameter. That needs no honuware change. Both helpers would share one password and look the same in the audit trail.
	- **What I need from you:** "own account (H16)" or "share the scheduler's".
	- Mason- Own account

8. **What budget and pass size?**
	- *Rec: pin-down 21.*
		- A $50 monthly cap, about three times the estimate.
		- An alert at 80%.
		- A pass every six hours, with at most 40 model calls and 20 minutes each.
		- The switch is off until the manual gate passes.
	- *Alternative:* start with a $20 cap and raise it once real costs are known.
	- **What I need from you:** "agreed", or your cap.
	- Mason- Let's see if we do the local LLM
	- **Reply (12/4):** it waits on OQ2.
		- **With a local model,** the budget only guards Claude calls (the fallback), so a small cap like $10 fits. The per-pass limit becomes time rather than calls: about three hours.
		- **With Claude only,** $50 still works as a cap on Sonnet or Opus, and $5 on Haiku.

		I'll put the numbers in when OQ2 is decided.

9. **May the scanner read the aggregators?**
	- **Background:** EverOut, Out x Out and Sapphie Taffy list many queer events. The brainstorm says to read EverOut, not scrape it, and to use Sapphie Taffy only with consent and credit. EV6 put permission asks for them on RT5's list.
	- *Rec: only with a yes recorded in `feed_permission_note`.* Until then, a curator reads them for leads by hand.
	- *Alternative:* never scan aggregators, even with permission. Use them only as leads, and get events from the venues themselves.
	- **What I need from you:** "with permission" or "never".
	- Mason- With permission

10. **What happens to 18+ events the scanner finds?**
	- **Background:** EV6 OQ9 found that events have no 18+ flag, unlike the guide's tables. An approved event shows on `/events`, the home page and the ICS feeds for everyone. The scanner will read kink and bathhouse venue pages.
	- *Rec:*
		- The model marks likely 18+ items (`adult_hint`).
		- They're still created pending, with the note "AI: may be 18+", so a curator decides.
		- Adult venues aren't entered as AI sources until EV6 OQ9's flag exists.
	- *Alternative:* drop `adult_hint` items entirely until the flag exists.
	- **What I need from you:** "agreed" or "drop them".
	- Mason- Agreed

11. **Should the scanner also search the web for events it doesn't know about?**
	- **Background:** *from Mason's note (12/4):* run many web searches, ask a cheap model "is this an LGBTQ+ event listing?" of each result, and pass only the yeses to the slower, costlier model.
		- As drafted, EV5 reads only a curated list of sources. That misses one-off events at general venues, like a Pride night at a brewery. It also misses new parties and groups until a curator hears of them.
		- **The shape is right: a cheap filter first, a careful reading second.** It has three stages:
			1. **Code first:** drop results whose URL we've seen before, or that belong to a source we already scan. After the first few weeks, most results will be repeats.
			2. **A cheap yes/no** on each remaining result's title and snippet: "Is this an upcoming LGBTQ+ event in the Seattle area, or a page listing such events?" The threshold leans toward yes. A false yes costs one more model call; a false no loses an event.
			3. **The full reading** (pin-downs 9–10) on the pages that pass. Results land pending as usual.
		- **The searches, from each service's own pricing page (12/4):**

			| Service | As listed | ~900 searches a month (30 a day) | ~3,000 a month (100 a day) |
			|---|---|---|---|
			| **Brave Search** | $5 per 1,000, with $5 free each month | **$0**: the free credit covers 1,000 | ~$10 |
			| **Tavily** | 1,000 free a month, then $0.008 each | **$0** | ~$16 |
			| **Serper** (Google's results) | $50 for 50,000, which expire after 6 months | **~$8**: most of the pack expires unused | ~$8 |
			| **Firecrawl** | 2 credits per 10 results; 1,000 free credits a month, then plans from about $19 | **~$0–19**: the free credits cover about 500 searches | a larger plan |
			| **Gemini, grounded in Google Search** | 5,000 searches a month free, then $14 per 1,000, plus Gemini's tokens | **$0** plus tokens | $0 plus tokens |
			| **Claude's web search tool** | $10 per 1,000, plus tokens | ~$9 | ~$30 |
			| **Google's Custom Search API** | closed to new customers; ends 1/1/2027 | — | — |
			| **Bing Search API** | retired 8/11/2025 | — | — |
			| **Grounding with Bing Search** (its replacement) | $35 per 1,000, on top of an Azure AI Agents setup | ~$32 | ~$105 |

			- *Corrected 12/4:* the first draft said "$1–7 a month". That came from comparison sites' per-1,000 rates, which leave out Brave's and Tavily's free allowances and Serper's $50 minimum.
			- Serper is cheapest per search, but only above about 2,700 searches a month.
		- **The rest, at about 30 searches a day:**
			- **The filter,** on perhaps 3,000–5,000 new results a month: about 3 cents on Jev, and about 20 cents on Haiku, at 25 results per call.
			- **The full reading** of the ~10% that pass: about $1 on Haiku. **This is the largest bill, and it's small.**
			- **The real cost is curator time** on what passes.
		- **So at this scale, Haiku can be the cheap filter.**
			- Jev's advantages are speed and a calibrated probability to set the threshold on. Neither matters much for a background job at this volume.
			- It also adds a second vendor, and its signups are paused.
			- It becomes worth it at hundreds of thousands of results a month.
		- **To settle if we build it:**
			- **Which search service, and its terms.** The terms differ more than the prices:
				- **Brave** runs its own index. Its standard terms forbid storing or caching results beyond what the app needs while it runs; storing them takes a custom plan. So the worker would keep results only for the length of a pass. It would deduplicate against our own data instead: sources we scan, events we've created and pages we've fetched ourselves. A repeat result is just screened again, for a fraction of a cent.
					- **What we keep comes from the page, not from the search result** *(12/4, from Mason's question)*. The snippet only decides whether to fetch. The worker then fetches the page itself, and the event's name, venue and date come from that page through the usual checks: the quotes must be in the page text (pin-down 9), and the dates come from code (pin-down 10). Those are our own records, governed by the site's robots rules (pin-downs 17–18), not by Brave's terms.
					- **Event details are never taken from a snippet.** A snippet is often cut short or out of date, and its quotes couldn't pass pin-down 9's check anyway, which runs against the fetched page.
					- **Snippets, titles and rankings never reach the database or the run details,** not even for debugging. They live only for the length of a pass.
					- **The grey area is the page address.** An event or suggested source keeps the URL of the page we fetched. That's the page's own address and the normal record of where an event came from, but we first learned it from a search result. It goes to counsel with the clause.
				- **Serper** resells Google's results. Google sued SerpApi, a similar service, in December 2025 for getting around Google's bot protections. The case is ongoing.
				- **Google itself** no longer sells plain search results to new developers.
					- Its Custom Search API is closed to new customers and ends on 1/1/2027.
					- Its replacement, Vertex AI Search, searches only up to 50 sites you name, which is no use for discovery.
					- Whole-web results are "contact Google".
				- **Gemini grounded in Google Search** is the one official way in, and it's free at this volume.
					- But it returns Gemini's written answer with source links, not a list of results to screen one by one.
					- It would add a third AI company, and its terms on using grounded results aren't read yet.
					- Firebase AI Logic is the app-side way to call the same Gemini feature; a server-side worker would call the Gemini API directly.
				- **Bing** went the same way. Microsoft retired its Bing Search APIs on 8/11/2025.
					- The replacement, "Grounding with Bing Search", works only inside Azure's AI agents.
					- It returns the model's answer and doesn't give the raw results.
					- At $35 per 1,000 plus Azure's own charges, it's also the dearest option here.
				- **Firecrawl** is a scraping service with a search endpoint. Its page-fetching half doesn't fit: the worker fetches pages itself under its own name (pin-down 18).
				- **Claude's web search tool** keeps it to one AI company, at ~$9 a month. Like Gemini, it puts the results inside the model's reply rather than handing the worker a list.
				- **Tavily's and Firecrawl's** terms aren't read yet.
				- *Lean: Brave.* It's its own index, the free credit covers launch volume, and there's no pack to expire. Its storage clause needs counsel's read (RT2) before we build.
			- **Fetching a result's page** still follows pin-downs 17–18.
			- **The search terms are a list admins can add to, edit and delete.** The cadence, the daily cap and the threshold are admin settings.
			- **Haiku suggests new terms** *(12/4, from Mason's note).* Once a week, one call gets:
				- the current terms, each with its yield: how many pages it led to, and how many events a curator accepted from them;
				- the titles, venues and categories of recently accepted events, so a new party's name becomes a term;
				- the categories and neighborhoods with few events, to aim at the gaps;
				- the date, for seasonal terms such as Pride, Halloween or New Year's.

				It returns a few new terms and the weakest to retire, each with a one-line reason. It costs about a cent a week.
				- **By default, suggestions wait for an admin** in the search-term list. An admin setting can add them automatically instead. A term decides which pages the worker fetches and spends the search budget, so a person looks first until the suggestions prove good.
				- **A share of each day's searches goes to newer terms,** so a new term gets a fair trial before its yield judges it. The share is an admin setting, default 20%.
				- **Yield is counted from our own records** (pages fetched, events accepted), not from stored search results.
			- **Spacing the searches out** *(12/4, from Mason's note):* run a subset each day within the free allowance, and the best terms about weekly for fresh content.
				- **A monthly search budget** is an admin setting, defaulting to 1,000 (Brave's $5 free credit).
					- Each day's allowance is what's left this month divided by the days left. An unused search carries forward, and the month can't overrun.
					- A pass stops at the allowance.
				- **Each term has a cadence and a next-due date,** like a source's scan tier:
					- **Proven** (it led to an accepted event in its last 4 runs): weekly.
					- **Steady** (pages pass the screen, but no accepted events yet): every two weeks.
					- **New:** three trial runs over its first three weeks, from the 20% share. Then it's judged.
					- **Weak** (no accepted events in its last 6 runs): monthly. Haiku's weekly call may suggest retiring it.
					- **Seasonal:** runs only in a window before its date, such as six weeks before Pride.

					An admin can pin any term's cadence. The thresholds (4 runs, 6 runs, 3 trials) are admin settings.
				- **Brave's `freshness` parameter keeps reruns fresh.** Each run after the first asks only for pages Brave found since that term's last run (a date range). A weekly proven term therefore returns the past week's new pages, not the same 20 results again.
					- A term's first run has no date limit, so it can find standing pages such as a venue's calendar.
				- **Each day's order:**
					1. overdue proven terms;
					2. the new-term share;
					3. the rest, most overdue first.

					Whatever the allowance doesn't reach waits for tomorrow.
				- **One request per term per run,** returning 20 results, Brave's maximum. A further page is another request, so we don't page at first.
				- **Sites we can't use are ruled out in the query** with `-site:` (Facebook, Instagram, Eventbrite, Meetup), so results aren't spent on them.
				- **It fits easily.** 1,000 a month is about 33 a day. Forty proven terms weekly use about 170 a month, which leaves about 800 for everything else: room for a few hundred terms on rotation.
			- **A result that's a whole calendar,** like a new venue's events page, becomes a suggested source for a curator to approve, not a one-off scan.
	- *Rec: yes, as EV5's second phase,* after the source-list scanner has run for a month and the curator load is known. Use Haiku as the filter, and Jev only if volume grows a lot.
	- *Alternative:* build it into the first version. That's more coverage at launch, but two new flows to tune at once, with no baseline for curator load.
	- *Alternative:* not now.
	- **What I need from you:** "second phase", "first version" or "not now". Also "agreed" on the term suggestions (approval by default, 20% for new terms) and on the spacing (monthly budget, cadence tiers, freshness), or your changes.

# Change Log

- **12/4/2026 (v0.1)** — First draft. Sources:
	- SUTP Phase 13 and D5;
	- the brainstorm's freshness architecture (point 3) and Appendix A;
	- the outline's EV5 blurb and Interface Contract 3;
	- EV6 v0.1, EV1's ingest door, EV4's catalog, GD1 §5 and GD2;
	- the code at `8e4651f`, and honuware's `service_account.h`, `api_client.h` and `http_client.h`.

	It has 10 open questions and proposes one optional honuware change, **H16**. **EV6 is a hard dependency and isn't built.** "Where this departs from earlier docs" lists five departures from D5, EV1, EV4 and EV6.
- **12/4/2026 (v0.1.1)** — **A new section, "The local-model option",** from Mason's note on OQ2. It evaluates running an open model at home instead of Claude:
	- what the job needs, and candidate models;
	- machines and prices, checked on the web on 12/4;
	- the cost, and reasons for and against;
	- how it fits the design, and a test to run before buying.

	OQ2 has an answer and a revised recommendation: both backends, chosen by a setting. OQ3 and OQ8 have replies, and both wait on OQ2. Mason's other answers (OQ1, OQ4–7, OQ9 and OQ10) aren't folded in yet.
- **12/4/2026 (v0.1.2)** — **OQ2 revised again,** from Mason's note that Haiku is probably enough:
	- Claude only, on Haiku 5.5;
	- the model and effort become admin settings;
	- the client is left open for a local backend later;
	- the 20-page test set stays as the launch check.

	"The short answer" points to the revision. A new subsection, "Also considered: TypeSafe AI's Jev", from Mason's question: it can't do the scanner's main job, and isn't worth a second vendor for the yes/no checks. **New OQ11:** a web-search discovery pass with a cheap first filter, from Mason's follow-up note. Its search costs were then corrected from each service's own pricing page: about $0 a month at launch volume on Brave or Tavily, not "$1–7". The services' terms were added, along with Firecrawl, Gemini grounded in Google Search, Claude's web search tool, the end of Google's Custom Search API and the end of Bing's search API, from Mason's questions. Also added to OQ11:
	- what we store comes from the fetched page, never from a snippet;
	- Haiku suggests search terms weekly, and they wait for an admin by default;
	- spacing: a monthly search budget spread over the days left, a cadence tier per term, and Brave's `freshness` range on reruns. The doc is still v0.1.x until OQ2 is decided and the other answers are folded in.
