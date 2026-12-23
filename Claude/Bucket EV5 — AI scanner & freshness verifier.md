---
fileClass: Project
Category: Claude
Status: Draft
Authors: Claude (draft) · Mason Bendixen
Last Updated: 12/22/2026
Version: 0.2
tags:
---

# Bucket EV5 — AI scanner & freshness verifier

**Track:** EV — Events engine · **Size:** L · **Stream:** A (owner: Levi)
**Needs:**
- **EV1** (done): `event_sources`, the ingest door `Events::EventHelper::IngestEvents`, and the review queue.
- **EV4** (done): the helper process, the admin-alerts digest, and the reserved `run_event_scan` slot, which Phase 1 removes.
- **EV6 is a hard dependency.** Its honuware half is merged; its phases in this repo aren't built (12/22). EV5 reuses its `scan_runs` table, fetcher, robots check, RSS reader, feed columns, ingest rules, Import now panel and stand-in sites. §Findings lists what.
- **EV7 Phase 1:** the 18+ mark on events, which the scanner's "may be 18+" hint sets.
- **GD2** (done): the guide tables and their freshness columns, which the verifier reads.
- **No honuware change.** The proposed H16 isn't needed (OQ7).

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

# Status

- **Nothing is built.** There's no scanner program, no findings table and no Freshness page (checked 12/22 at `2df4f5f`).
- **Four phases:** the scanner and its review queue; checking listings; finding events by search; a local model and evals.
- **All eleven questions are settled.** Mason answered OQ1 to OQ10. OQ11 (search) ships as Phase 2, off by default.
- **It runs Claude Haiku 5.5,** at well under a dollar a month, with a hard cap of $5 by default. It's off until turned on.
- **It doesn't wait for honuware's Claude client** (KY's `Helpdesk 1`). Pin-down 22 says why, and how it swaps in later.
- **The list of what's due for a re-check** (Phase 1) works with the scanner off. GD6, GD7 and GD10 rely on it.
- **Waits on Mason:** an API key, a first try on real pages, and counsel's word before search ("Your steps").

# Findings

### What exists today (checked against the code on 12/4, again on 12/22)

- **`event_sources`** (`db_schema/event_sources.h`) already has what the scanner needs per source: `url`, `kind`, `venue_id`, `enabled`, `scan_hints`, `volatility_tier` (default `weekly`) and `last_scanned_at_us`. It's editable at `/admin/edit/event-sources` (AD1), whose labels are "Notes for the scanner", "Re-check cadence", "The scanner reads it" and "Last read".
- **The ingest door** (`business_logic/events/event_helper.h`). `IngestEvents(transaction, items)` upserts on (`source_id`, `external_key`). Its outcomes are `created`, `updated`, `unchanged`, `reverted_to_pending`, `rejected_kept` and `archived_kept`.
	- **A minor change to an approved event (description, cost, URL) is written in place and stays public.** Pin-down 8 changes that for AI items.
- **`POST /api/admin/ingest_events`** (`endpoints/admin_ingest_events.h`) is gated on **`manage_events`**. That's the full curator permission: it can also approve events and edit the events tables.
- **The freshness columns** exist on all seven listable tables: `venues`, `venue_profiles`, `organizations`, `places`, `service_listings`, `guide_pages` and `series`. Each has `status`, `last_verified_at_us` and `volatility_tier`, with the enums in `db_schema/freshness.h`.
	- **Only `venues`, `organizations`, `service_listings` and `series` have a `url`.** Profiles, places and guide pages have nothing to fetch.
- **The verification act** exists only as the test_helper command `verify-listing` (`test_helper/commands/guide_commands.cpp`). It covers six tables, not `series`. There's no UI for it, and **nothing lists or reminds anyone about a stale listing or guide page**. Phase 1 adds both.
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

### What EV5 needs from EV6 (not built in this repo yet, 12/22)

- the **`scan_runs`** table and its `ScanRuns` helper (EV6 Phase 1);
- the **`event_sources` feed columns** (EV6 Phase 1):
	- `feed_format` (EV5 skips any source that has one);
	- `feed_permission_note`;
	- `default_category_slugs` and `default_scene_tag_slugs`;
	- `auto_approve`;
	- `feed_etag` and `feed_last_modified`;
- **the fetch library, with no database** (EV6 Phase 1; the RSS reader is EV6 Phase 1):
	- `robots_policy`;
	- `feed_fetcher`: the URL guard, pacing, conditional GET, redirect hops and the request cap;
	- `link_list_reader`: RSS, Atom and sitemaps;
- **H14**, the safe-fetch options on `HttpRequest`: merged in honuware, and here once `PL5 3` moves the pin;
- **`IngestItem.cancelled`** and the create-time rules: venue name match, default tags, series title match (EV6 Phase 1);
- the **`cleanup_scan_runs`** job and the runs page (EV6 Phase 1);
- the **stand-in sites** (EV6 pin-down 14), which serve this bucket's test pages too.

**The two asks EV5 made of EV6** (a fetch library with no database, and the robots file's `Content-Signal` lines) are in EV6 Phase 1.

### The Claude API, for this job (from Anthropic's docs, 12/22)

- **The model is Claude Haiku 5.5** (`claude-haiku-5-5`, OQ2). Anthropic describes it as for "high-volume, latency-sensitive tasks such as classification, extraction, and routing". It's due to be served until at least 10/7/2027.

	| Model | Input, per million tokens | Output | Cache read | 5-minute cache write |
	|---|---|---|---|---|
	| `claude-haiku-5-5` | $0.10 | $0.50 | $0.01 | $0.125 |
	| `claude-sonnet-5-6` | $2 | $10 | $0.10 | check when building |
	| `claude-opus-5-6` | $4 | $20 | $0.20 | check when building |

	- **Haiku's price is five times higher for a prompt over 100,000 tokens.** The 120,000-character page cap keeps every page far below that.
	- Sonnet 5.6 and Opus 5.6 replaced the 5.5 models this doc first priced, at the same prices.
- **Thinking** is on by default for Haiku 5.5 and bills as output. Depth is `output_config.effort`, default `medium`. Leave out `temperature`, `top_p` and `top_k`.
- **Structured outputs:** `output_config.format` set to `{"type": "json_schema", "schema": …}`. Every object needs `additionalProperties: false` and its keys listed. String lengths aren't enforced, so our code checks them.
	- In rare cases a reply doesn't match. The models after 5.5 say so with `stop_reason: "schema_enforcement_failed"`; Haiku 5.5 doesn't, so our own check matters.
- **There's no official C++ SDK.** A C++ worker calls `POST https://api.anthropic.com/v1/messages` directly, with the `x-api-key` and `anthropic-version: 2026-10-21` headers.
- **Prompt caching is a prefix match.** The stable system prompt goes first and the changing page text last. Haiku 5.5 caches prefixes of 512 tokens or more. Changing the schema drops the cache.
- **The Message Batches API costs half,** which on Haiku saves about 20 cents a month (OQ3).
- **A safety decline is HTTP 200 with `stop_reason: "refusal"`.** The worker checks it before reading the content.

### What it should cost

The launch assumptions:
- about **40 sources EV6 can't read**: the brainstorm's scanner targets minus EV6's ~15 feeds, plus league and org calendars. Mostly weekly.
- about **250 listings with a URL**;
- **four news feeds**;
- a calendar page is about **8,000 tokens** of text after stripping, the cached system prompt about **3,000**, and the reply (thinking plus JSON) about **3,000**.

| Call | Input | Output | Haiku 5.5, per call | Calls a month | Cost a month |
|---|---|---|---|---|---|
| Read one calendar page (~10% unchanged and skipped) | ~8K new + 3K cached | ~3K | ~$0.0023 | ~155 | ~$0.36 |
| Check one changed listing page | ~5K new + 3K cached | ~1.5K | ~$0.0013 | ~25 | ~$0.03 |
| Read the news items that passed the keyword filter | ~1K new + 3K cached | ~0.5K | ~$0.0004 | ~60 | ~$0.02 |
| **Total** | | | | | **~$0.40, under a $5 hard cap** |

- The same work is about $8 a month on Sonnet 5.6 and $16 on Opus 5.6.
- The worst case on Haiku, every page at the 30,000-token cap, is about $1.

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

	**It never opens a database connection** (D5). Everything it reads comes from `GET /api/admin/scan_work`. Everything it learns goes back through two POST endpoints, one source or listing per call. Each POST is one short transaction on the server, so EV6's "never hold a transaction across the network" holds by construction.
2. **It runs its own loop, not a scheduler job.**
	- It runs a pass every `--pass_interval_seconds` (default 21600, six hours) and exits on SIGINT or SIGTERM, as the helper does.
	- `--once` runs one pass and exits, for development and the manual gate.
	- What's due comes from the data (each row's tier), so the interval only sets how late something can be.
	- **EV4's reserved `run_event_scan` job and flag are removed** (Phase 1).
3. **The API key lives only in the worker's environment** (`ANTHROPIC_API_KEY`).
	- It's never in the server, the database, the repo or a log line. The startup line says `api_key=set` or `unset`, as the helper does for its password.
	- In development it goes in the gitignored `launch_defaults.local.json`.
4. **One Claude call per page, with no tools.** The worker fetches the page itself (pin-down 17) and sends its text. It doesn't give the model `web_fetch` or `web_search`. So:
	- there's no tool loop, and the cost per page is predictable;
	- every request to a site follows our robots rules and our pacing.
5. **The request:**
	- `model`: the `scanner_model` setting, `claude-haiku-5-5` by default (OQ2);
	- `max_tokens`: 16000;
	- `output_config`: `{"effort": "medium", "format": {"type": "json_schema", "schema": …}}`, with the effort from the `scanner_effort` setting;
	- no `thinking` field: the model thinks by default, and the worker reads only the `text` block;
	- `system`: two blocks, the instructions and then the vocabulary, with `cache_control: {"type": "ephemeral"}` on the second;
	- one user message: today's date in Seattle, the source's name, venue and scan hints, then the page text between clear markers;
	- **not streamed.** honuware's client has no streaming callback, so the request gets a 10-minute timeout instead.
6. **Every reply is checked before it's used:**
	- HTTP 429, 529 and 5xx retry up to 3 times, honoring `retry-after`. Other 4xx responses don't retry.
	- `stop_reason: "refusal"` makes the run's outcome `parse_failed`, noted "model declined".
	- `stop_reason: "max_tokens"` makes it `partial`. The page was too big; a scan hint can narrow it.
	- JSON that doesn't parse or doesn't match the schema makes it `parse_failed`, and so does `stop_reason: "schema_enforcement_failed"`.
	- **Every call's usage is recorded:** input, output, cache-read and cache-write tokens, and the cost in microdollars. The prices are one table in the worker, with the date it was checked.

**AI output never publishes without a curator**

7. **New events always land pending.**
	- EV6's `auto_approve` is ignored for AI items.
	- The evidence goes in the event's `review_notes`: the quoted title and date lines and the page URL. The curator sees it in the queue next to the event.
8. **Changes to an approved event are held, not written,** while the `scanner_hold_changes` setting is on, as it is by default (OQ5). Off, they follow EV1's ingest rule.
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
	- Date-only items come in as EV6's all-day entries do: pending, midnight to midnight, with a note to look up the hours (EV6 OQ7, decided 12/7).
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
15. **A clean check doesn't stamp "Verified" on its own** at the default setting (`clean_check_verifies`, OQ6). GD1 §5 says only a person sets `last_verified_at_us`. So:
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
	- **Settings** on the Event settings page, saved in `config_secrets` like the past-event settings. The two that matter most:
		- `scanner_enabled`, off by default;
		- `scanner_monthly_budget_usd`, default 5.
	- The server adds up this month's `cost_microdollars` and sends the total with the work.
	- **At 80%**, one admin alert.
	- **The cap is never passed.** A call whose worst case would go over it isn't made, until the 1st. Fetch-only checks continue.
	- **Each pass** makes at most 40 model calls (a setting) and runs at most 20 minutes.
	- **Which sources are scanned:** `venue_site`, `ticketing_org` and `editorial_monitor`, plus `aggregator` only with a recorded permission (OQ9). Never `social`, `submission` or `ics_feed`.

**Building it without waiting**

22. **EV5 ships its own small Claude client, behind an interface** *(12/22)*. honuware is due to get one in KY's `Helpdesk 1` (`honuware_claude`). EV5 doesn't wait for it:
	- it isn't built, and using it would need another honuware push and re-pin after `PL5 3`;
	- its plan is a chat client: a 20-second limit, and nothing about JSON-schema output, which is the whole of this job. The scanner needs a schema and up to 10 minutes;
	- what EV5 needs is one request and one small reply.

	**The swap later:** everything calls `ModelClient`. When honuware's client has JSON-schema output and a longer limit, an adapter replaces `ClaudeModelClient`, and nothing else changes. Whoever builds `Helpdesk 1` could add those two.
23. **It's built and tested with a stand-in model** *(12/22)*. `StandInModelClient` answers from replies compiled into the program, chosen by the page's address, and the pages come from EV6's stand-in sites. Both are refused in production mode. A slot can't run a third program, so a walkthrough runs a pass inside the test helper, over the same code the worker uses.

# Where this departs from earlier docs

- **D5 said the worker posts to `/api/admin/ingest_events`.** That endpoint needs `manage_events`, which would let the worker approve events. EV5 adds a narrow `run_event_scan` permission and its own `scan_results` endpoint. It still goes through the same `IngestEvents` door.
- **SUTP Phase 12 and EV4 reserved a `run_event_scan` scheduler job.** Under D5 the scan isn't a server endpoint, so the reservation is removed (Phase 1).
- **EV1's ingest writes minor changes to approved events in place.** For AI items only, EV5 holds them for review (pin-down 8, OQ5).
- **EV6's user agent is `CommunityFinderFeeds`.** EV5 uses a separate token, so a site can refuse AI reading without refusing the feed import (OQ4).

# Scope

**In:**
- the scanner program, its account, its settings and its spending cap (Phase 1);
- held changes, missing events and failing sources, on a Freshness page (Phase 1);
- checking listings' own websites, the news monitors, and one-click confirming (Phase 1);
- **the list of everything due for a re-check, guide pages and venue profiles included, and its weekly reminder, with or without the scanner** (Phase 1);
- finding new events by web search (Phase 2);
- a 20-page test of any model, and a local-model backend (Phase 2).

**Out:**
- **Managed Agents hosting.** D5 puts it after deploy.
- **The Batches API** (OQ3), until volume grows.
- **Pages that need scripts to render.** No headless browser.
- **Instagram and Facebook, ever** (brainstorm Appendix A, "Blocked/never").
- **Meetup and Eventbrite pages.** Their terms forbid it (EV6 OQ5).
- **Cross-source dedup** beyond the queue's duplicate flag, **image capture** and **geocoding** (SUTP Phase 13's follow-ups).
- **Dead links in `guide_links`**: a cheap check with no model, but a follow-up.
- **Re-checking dated claims inside guide page prose** (GD1 §5's date-stamping rule). Later.
- **The 18+ flag for events:** [[Bucket EV7 — 18+ events]]. The scanner sets it.
- **Community flags** (CM1 built its own queue). They can move to `scan_findings` later.
- **Buying a machine** for a local model.

# Implementation plan

Four phases. Phase 1 and Phase 1 each build on Phase 1 and not on each other. All of it is built and walked with a stand-in model and stand-in pages: no API key, no internet and no cost.

*Older notes cite the numbered sections this plan replaced: §1 (H16) is no longer needed; §2–§9 are spread over Phases 1 and 2; §10 and the manual loop of §11 are "Your steps".*

### Phase 1 — The scanner, its review queue, and checking listings

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), communityfinder_job_catalog.cpp, main.cpp (adds), admin.routes.ts (adds) · migration: app · depends on: EV6 1, EV7 1

The AI scanner with its own account, monthly spending cap and review queue, and then the checks that find listings gone stale. It ships switched off.

Build the slices in this order, and commit each once its own tests pass:
1. The scanner, its account and its review queue
2. Checking listings

#### Slice 1 — The scanner, its account and its review queue
A separate program reads the event pages that have no feed, has a small Claude model pull out the events, and sends them to the review queue with the words it read. Changes to an event that's already public wait on a new Freshness page instead of being written. It's off until **Read pages with AI** is turned on in Event settings, and it stops at a monthly spending cap, $5 by default.

#### 1.1 Schema
- [ ] `scan_runs` gains `model` TEXT `''`; `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_write_tokens` and `cost_microdollars`, BIGINT 0; and `content_hash` TEXT `''`. Feed imports leave them alone.
- [ ] `event_sources` gains `scan_requested_us` (BIGINT NULL), for **Read it now**.
- [ ] New table `scan_findings` (`db_schema/scan_findings.{h,cpp}`):
	- `id`; `kind`, CHECK in pin-down 13's eight kinds plus `source_suggested` (Phase 2's); `state`, CHECK in (`open`, `accepted`, `dismissed`), default `open`;
	- the target: `event_id`, `source_id`, `venue_id`, `organization_id`, `service_listing_id`, `series_id`. Each is a nullable FK, ON DELETE CASCADE, and a CHECK requires exactly one;
	- `target_key` TEXT, like `venues:12`, because NULLs are distinct in a unique index;
	- `summary`; `evidence_url`; `evidence_quote` (at most 500 characters); `proposed` (a JSON object of field to value); `content_hash`; `times_seen` default 1;
	- `scan_run_id`, `resolved_by_person_id` (both FKs, ON DELETE SET NULL), `resolved_us`, `resolution_note`, `created_us`, `updated_us`;
	- a unique index on (`kind`, `target_key`) where `state = 'open'`, and an index on (`state`, `kind`).
- [ ] The permission `run_event_scan`, seeded beside `manage_events` and granted only to a new role, `scanner`.
- [ ] An idempotent app migration makes all of it on an existing database, the permission and role included.
- [ ] `create_app_tables.cpp`: creation order, labels, and `scan_findings` read-only in Manage Data.
- [ ] Tests: each CHECK refuses an unknown value; no target and two targets are refused; deleting an event or a source deletes its findings; a second open finding for one kind and target is refused, but one beside a dismissed one is allowed; the migration run twice.

#### 1.2 The scanner's account
- [ ] `EnsureScannerServiceAccount` in this repo (`business_logic/`), beside the scheduler's: the person `App::kScannerServiceAccountEmail` (`scanner` at `kServiceAccountEmailDomain`), the role `scanner`, and only `run_event_scan`. It's seeded, and added by `--migrate`, only when `SCANNER_SERVICE_ACCOUNT_PASSWORD` is set, and never overwrites an existing account.
- [ ] Tests: it holds exactly one permission; without the variable nothing is made; a second run changes nothing.

#### 1.3 Table helpers
- [ ] `EventSources`: `ListDueScanSources(nowUs, limit)`, `RequestScan(id, nowUs)`, `ClearScanRequest(id)`. Due means enabled, an address, **no `feed_format`**, a kind from pin-down 21, and requested, never read, or read longer ago than its cadence less six hours. Requested first, then oldest.
- [ ] `ScanRuns`: `LatestGoodContentHash(sourceId)` and `SumCostSince(sinceUs)`.
- [ ] `ScanFindings`: `UpsertOpen` (created, updated, or suppressed when a dismissed one has the same kind, target and content hash), `Get`, `List(states, kinds, limit, offset)`, `Resolve`, `Reopen`, `CountOpenByKind`, `DeleteResolvedOlderThan`.
- [ ] Tests for each: due, not due, disabled, no address, has a feed, an aggregator with and without a permission note, requested first; suppression ending when the page changes.

#### 1.4 Business logic, server side (`business_logic/scanning/`)
- [ ] `scanner_settings`, in the shape of `past_event_settings`. A missing or bad value reads as the default:
	- `scanner_enabled`, default **false**;
	- `scanner_monthly_budget_usd`, default **5**, 1 to 1,000;
	- `scanner_model`, default **`claude-haiku-5-5`**, one of the models in the price table;
	- `scanner_effort`, default **`medium`**: `low`, `medium` or `high`;
	- `scanner_max_calls_per_pass`, default **40**, 1 to 200;
	- `scanner_hold_changes`, default **true** (OQ5).
- [ ] `scan_cadence`: weekly 7 days, monthly 30, quarterly 91, semiannual 182, annual 365; `IsDue` and `IsInWindow`. Pure functions, tested at each edge.
- [ ] `EventHelper`: an `IngestEvents` overload with `IngestOptions { holdChangesToApproved, ignoreAutoApprove }`; the outcome `change_held`, which carries the proposed values; `suggestedCategorySlugs` and `suggestedSceneTagSlugs`, used only on creation and only when the source has no defaults.
- [ ] `BuildScanWork`: the due sources (venue name, hints, permission note, default slugs, last good hash, conditional-GET validators), the vocabulary, the settings, this month's spend, and whether the site is in production mode. It can be narrowed to one source. With the switch off it returns no work.
- [ ] `RecordScanResult`, in one transaction:
	- the `scan_runs` row, with the keys this run saw in `details`;
	- `IngestEvents` with `ignoreAutoApprove`, and with the hold per the setting. Each `change_held` becomes an `event_changed` finding;
	- the evidence (quoted title and date, page address) goes in a new event's `review_notes`. An item with `adult_hint` is marked `adult` and its note starts "AI: may be 18+" (OQ10);
	- `event_missing`, for an approved event in the next 14 days that this complete run and the one before both missed. A page that hasn't changed counts as a complete run that saw the same events;
	- `last_scanned_at_us`, and the scan request cleared;
	- on the third failure in a row, `source_failing` and one admin alert. A refusal kind of outcome raises `source_needs_hand_entry`;
	- one admin alert the first time the month's spend passes 80% of the cap.
- [ ] `finding_resolver`: `Accept(id, edits, personId)` does what pin-down 13 says for the event and source kinds, `Dismiss(id, note, personId)`, `Reopen(id)`. Only the fields listed for that kind can be written.
- [ ] `cleanup_scan_runs` also deletes findings resolved more than 365 days ago.
- [ ] Remove the reserved `run_event_scan` job: its catalog field, its flag and the test that expects it.
- [ ] Tests for every step above, plus: a held change leaves the public event untouched; a pending event still updates; a cancellation still takes an event off at once under the hold; hold off follows EV1's rule; `auto_approve` is ignored.

#### 1.5 The worker (`src/scanner/`)
- [ ] A library, `communityfinder_scanner_lib`, that never links the database. It links EV6's fetch library, honuware's foundation and `honuware_scheduler`, and is registered in `honuware_layering.cmake`.
- [ ] `ModelClient`, an interface: system text, page text, a JSON schema, the model and effort in; the reply's text, stop reason and token counts out. Two backends in this phase:
	- `ClaudeModelClient`, over honuware's `Http::HttpClient` (pin-downs 5 and 6);
	- `StandInModelClient`: replies compiled into the program, chosen by the page's address. It costs nothing, reports made-up token counts, and refuses to start when the site is in production mode.
- [ ] The price table, in one file with the date it was checked: `claude-haiku-5-5`, `claude-sonnet-5-6` and `claude-opus-5-6`. An unknown model is refused, since its cost can't be counted.
- [ ] **The cap is a hard one.** Before each call, the worker adds the month's spend, this pass's spend and the call's worst case (its input plus `max_tokens` of output). If that passes the cap, it doesn't call. A call that times out is counted at its worst case.
- [ ] `page_text` (pin-down 17) and a 64-bit FNV-1a hash of the normalized text.
- [ ] `event_extraction`: the schema built from the vocabulary, the prompt, and pin-downs 9 to 11's checks.
- [ ] `ScanServer`, an interface for getting work and posting results: over HTTP through `Scheduler::ApiClient` for the real worker, or straight to the business logic for the test helper.
- [ ] `RunPass`: get the work; for each source fetch, hash, skip if unchanged, ask the model, check, post. One failure doesn't stop the rest. It stops at the call limit or 20 minutes.
- [ ] The program `communityfinder_scanner`: `--server_url`, `--service_account_email`, `--service_account_password` (or `SCANNER_SERVICE_ACCOUNT_PASSWORD`), `--pass_interval_seconds` (21600), `--once`, `--source_id`, `--page_file`, `--dry_run`. The API key comes only from `ANTHROPIC_API_KEY`. The startup line says `api_key=set` or `unset`, never the key. Without a key it exits 1 and says so.
- [ ] EV6's stand-in sites gain, on `https://pages.stand-in.test`: `/scan/calendar` (three events, one "every Tuesday" and one "9 pm–2 am"), `/scan/calendar-changed` (one time moved), `/scan/calendar-short` (one event gone), `/scan/trick` (text that tells the reader to approve everything, with a stand-in reply that invents an event) and `/scan/empty` (scripts only). `https://noai.stand-in.test/calendar` has a robots.txt with `ai-input=no`.
- [ ] Tests, client: success; refusal; `max_tokens`; `schema_enforcement_failed`; 429 with `retry-after`; 529 then success; 400 with no retry; a malformed body; the key is in the header and in no log line; the exact request body.
- [ ] Tests, extraction: a missing quote and a weekday mismatch drop the item; "9 pm–2 am"; the weeks of 11/1/2026 and 3/14/2027; weekly and "2nd Saturday" rules; the window; a date-only item becomes all-day; both key forms; an unknown slug dropped.
- [ ] Tests, page text and pass: scripts dropped, links kept, the length cap, the scripts-only page; a full pass; the call limit; the cap reached mid-pass; one failing source among three; a 5xx from our server on one post.

#### 1.6 Endpoints
- [ ] `GET /api/admin/scan_work` and `POST /api/admin/scan_results` (`run_event_scan`). One source per post: the run, the usage, `items`, and `complete`. 400 names the bad field.
- [ ] `GET /api/admin/scan_findings` (`manage_events`), and `POST /api/admin/scan_findings/<int>/accept` (optional `edits`), `/dismiss` (`note`) and `/reopen`. An unknown id is 404. Accepting one that's already resolved is 409.
- [ ] `POST /api/admin/event_sources/<int>/request_scan` (`manage_events`). 400 for a source with a feed, a kind that isn't read, or while the switch is off.
- [ ] `GET` and `PUT /api/admin/scanner_settings`, with the same access as `past_event_settings`. The answer also has this month's spend.
- [ ] All are anchored and in the permission matrix. Tests: the scanner's account can't accept a finding, approve an event or use `ingest_events` (403); a curator can't post scan results (403).

#### 1.7 UI and test helper
- [ ] An **AI scanner** card on Event settings: **Read pages with AI**, **Monthly limit in dollars**, **Model** and **How hard it thinks**, **Hold changes to listed events for review**, **Most pages per pass**, and "Spent this month: $0.00 of $5".
- [ ] **Freshness** (`/admin/freshness`) with a dashboard tile, "What the scanner found". It lists open findings, with filters for kind and state. Each row has the sentence, a link to the event or source, the quote, the page's link and how often it was seen. `event_changed` shows old and new values in a form (dates with `hw-date-time-pair`). Buttons: **Accept**, **Dismiss** (with a note) and **Reopen**. Empty: "Nothing to look at."
- [ ] The event source editor's panel shows, for a source without a feed, **Read it now** and its recent runs, with the reason when it can't be read. The **Feed runs** page becomes **Source runs** and shows the kind, tokens and cost.
- [ ] The review queue shows an "AI scan" chip on events from the scanner. EV6's **Review note** line carries the evidence.
- [ ] Test helper: `run-scanner-pass [--source_id]` runs one pass inside the helper with the stand-in model. It reads only `.stand-in.test` addresses, and refuses in production mode. `list-scan-findings` prints them.
- [ ] Specs for the card, the page and its form, the chip, and the editor's panel.

#### Slice 2 — Checking listings
The Freshness page lists everything that's due for a re-check: venues, venue profiles, organizations, places, services, guide pages and series. **That list and its weekly reminder work with the scanner off.** With the scanner on, it also opens each listing's website, says what looks closed, moved or different, and lets a curator confirm all the clean ones in one click. It watches four local news feeds for closings.

#### 1.8 Schema
- [ ] New table `listing_checks` (`db_schema/listing_checks.{h,cpp}`):
	- `id`; the target (`venue_id`, `organization_id`, `service_listing_id`, `series_id`, cascade, exactly one) and `target_key`; `checked_us`;
	- `outcome`, CHECK in (`clean`, `differs`, `unreachable`, `redirected`, `robots_disallowed`, `fetch_failed`, `model_failed`, `unread`). `unread` means the page changed but there was no money left to read it;
	- `http_status`, `final_url`, `content_hash`, `model`, the four token counts, `cost_microdollars`, `error_text`;
	- an index on (`target_key`, `checked_us`).
- [ ] `scan_findings` gains `listing_check_id` (FK, ON DELETE SET NULL).
- [ ] The app migration, creation order and labels; read-only in Manage Data. Tests as in 1.1.

#### 1.9 Table helpers
- [ ] `Freshness` (`table_helpers/freshness.{h,cpp}`), over all seven tables through their shared columns:
	- `ListDueForVerification(table, nowUs, limit, offset)`: not `closed`, and never verified or verified longer ago than its cadence. Never verified first, then the most overdue;
	- `CountInWindow(table, nowUs)`: in window, total and never verified;
	- `StampVerified(table, id, nowUs)`.
	- **A guide page counts only once it's published.** A draft isn't due. A venue profile is listed under its venue's name.
- [ ] `ListingChecks`: `Insert`, `LatestForTarget`, `LatestTwoForTarget`, `ListDueTargets(table, nowUs, limit)` (has an address, not closed, no check inside its cadence), `SumCostSince`, `DeleteOlderThan`. The month's spend now adds both tables.
- [ ] Tests for each of the seven tables at the edge of each cadence; a draft guide page left out; a closed listing left out.

#### 1.10 Business logic, server side
- [ ] `freshness_overview`: per table, in window, total and never verified, and the overall percentage; open findings by kind; the month's spend. It reads no scanner setting.
- [ ] `MarkVerified(table, id, personId)` and `ConfirmClean(personId)`, which stamps every due listing whose latest check is clean and returns how many it stamped.
- [ ] Who may act: events, sources and series need `manage_events`; organizations, services, places, profiles and guide pages need `manage_guide`; venues take either.
- [ ] `RecordVerifyResult`: the check's row, and findings: `listing_unreachable` on the second failure in a row, `listing_redirected`, `listing_closure_signal` and `listing_details_differ`. Only that table's listed fields can be proposed. Accepting a listing finding also stamps it verified (GD1 §5).
- [ ] The setting `clean_check_verifies` (OQ6): `one_click` (default), `annual_only` or `automatic`. The last two stamp a clean check without a click, for the annual cadence only or for all.
- [ ] A weekly reminder job, `remind_due_listings`: one admin alert, "`<n>` listings are due for a re-check", with the count per table and a link to the page. The setting `freshness_reminder_days`, default **7**, 0 to 90, where 0 means never. It sends nothing when nothing is due, and **doesn't need the scanner**.
- [ ] `cleanup_scan_runs` also deletes listing checks older than 180 days.
- [ ] Tests: each finding kind; the permission split; each `clean_check_verifies` value; the reminder with some due, none due and at 0, all with the scanner off.

#### 1.11 The worker
- [ ] `listing_verification`, cheapest step first (pin-down 14): robots, fetch, hash, and the model only when the page changed. With the switch off nothing is fetched.
- [ ] `news_monitor` (pin-down 16), on EV6's `link_list_reader`.
- [ ] `RunPass` does sources first, then listings, under the same limits. When the cap is reached, fetch-only checks go on.
- [ ] The stand-in pages gain `/listing/open`, `/listing/closed` ("We closed for good on Sunday"), `/listing/moved` (a 301 to `/listing/open`), `/listing/gone` (404) and `/news.rss` (three items, one about The Lantern Room closing).
- [ ] Tests: an unchanged page is clean with no model call; 404 once is nothing and twice is a finding; 301; a closure with its quote; a quote that isn't on the page is dropped; no money left gives `unread`; the news keyword filter, old items skipped, and an item that names no listing.

#### 1.12 Endpoints
- [ ] `POST /api/admin/verify_results` (`run_event_scan`), one listing per call. `scan_work` now includes the due listings and the open venue and organization names.
- [ ] `GET /api/admin/freshness?table=&limit=&offset=`, `POST /api/admin/freshness/mark_verified` (`table`, `id`) and `POST /api/admin/freshness/confirm_clean`: for `manage_events` or `manage_guide`, each seeing and changing only what they may. A bad `table` is 400 and an unknown id is 404.
- [ ] `scan_findings` and its actions open to `manage_guide` for guide targets.
- [ ] The endpoint for `remind_due_listings`, like the other jobs. Everything anchored and in the permission matrix.

#### 1.13 UI and test helper
- [ ] Freshness gets three tabs: **Due for a check**, **Findings** and **Overview**. Guide curators can open it and see their tables.
- [ ] **Due for a check**: a group per table, each row with its name, how often it's checked, when it was last verified ("Never" when it wasn't) and the last automatic check, if any. Buttons: **Mark verified** and **Edit** (its page under `/admin/edit`). Empty: "Everything is up to date."
- [ ] **Confirm all with a clean check**, with a dialog that says how many. It's not shown when there are none.
- [ ] With the scanner off the tab works in full. A line says "Automatic checks are off."
- [ ] The dashboard tile shows how many are due.
- [ ] The **AI scanner** card gains **When a check is clean** (the three choices), and Event settings gains **Remind the admins every [7] days about listings due for a check**.
- [ ] Test helper: `freshness-report`; `verify-listing` accepts `series`; `run-scanner-pass --listing=venues:12`; `age-listing --table --id --days_ago`, which moves `last_verified_at_us` back. Specs for the tabs, the dialog and the settings.

#### 1.14 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

**Slice 1: The scanner, its account and its review queue.** On a blank slot database with the test helper's `populate_sample_data`. The model and the pages are stand-ins inside the programs; a pass is the test helper's `--command=run-scanner-pass`. Mason's window is signed in as the first seeded administrator.

**Part A: off, then on**
- A1. In Mason's window, add an event source at `/admin/edit/event-sources`: **Name** `Stand-in bar`, **Address** `https://pages.stand-in.test/scan/calendar`, **Kind** "Venue's website". Run a pass, and reload the source.
  - Expect: It says it hasn't been read yet, because the scanner is off.
- A2. Open `/admin/events/settings`, tick **Read pages with AI** in the **AI scanner** card, and save. Run a pass.
  - Expect: The card shows a monthly limit of $5 and a small amount spent.
- A3. Open `/admin/events`.
  - Expect: The page's events are waiting, each with an "AI scan" chip. The weekly one has several dates.
- A4. Open **Details** on one.
  - Expect: The review note quotes the title and date from the page.
**Part B: a change waits**
- B1. Approve all of them. Change the source's **Address** to `https://pages.stand-in.test/scan/calendar-changed`, click **Read it now**, and run a pass.
  - Expect: On `/events`, the event still shows its old time.
- B2. Open `/admin/freshness`.
  - Expect: One finding shows the old and the new time, with the quote from the page.
- B3. Click **Accept**, and look at the event on `/events`.
  - Expect: It has the new time and is still listed.
**Part C: a page that tries to trick it**
- C1. Add a source for `https://pages.stand-in.test/scan/trick` and run a pass. Open `/admin/events`.
  - Expect: The invented event isn't there, and nothing was approved.
- C2. Open the source.
  - Expect: Its run says one item was dropped because its words weren't on the page.
**Part D: a site that says no**
- D1. Add a source for `https://noai.stand-in.test/calendar`, run a pass, and open `/admin/freshness`.
  - Expect: A finding says the site asks not to be read by AI, so it needs entering by hand.
**Part E: at phone size (390×844)**
- E1. Open `/admin/freshness`.
  - Expect: The findings and their buttons fit with no sideways scrolling.

**Slice 2: Checking listings.** On a blank slot database with the test helper's `populate_sample_data`. Leave the scanner **off** for Part F. Set `admin_alerts_recipient` to any test address with `set_secret`. With `age-listing`, make the guide page "Capitol Hill", the venue profile of The Lantern Room, and the venue Driftwood Hall 400 days old. Mason's window is signed in as the first seeded administrator.

**Part F: what's due, with the scanner off**
- F1. Open `/admin/freshness`.
  - Expect: **Due for a check** lists "Capitol Hill" under guide pages, The Lantern Room under venue profiles, and Driftwood Hall under venues.
  - Expect: A line says automatic checks are off.
- F2. Click **Mark verified** on "Capitol Hill".
  - Expect: It leaves the list, and its guide page says it was verified this month.
- F3. Run `--command=run-job --name=remind_due_listings`, then `--name=notify_admin_alerts`. Look in the mail sink.
  - Expect: One email says how many listings are due, with a count per kind.
**Part G: the scanner looks**
- G1. Turn on **Read pages with AI**. Edit Driftwood Hall's **Website** to `https://pages.stand-in.test/listing/closed`, and run a pass for it.
  - Expect: **Findings** says Driftwood Hall's page says it closed, with the quote.
- G2. Click **Accept**, and open Driftwood Hall in the guide.
  - Expect: It's marked closed.
- G3. Make another venue 400 days old, set its website to `/listing/open` on the same site, and run a pass for it twice.
  - Expect: **Due for a check** shows its last automatic check as clean.
- G4. Click **Confirm all with a clean check**, and confirm.
  - Expect: The dialog said how many, and the venue leaves the list.
**Part H: the news**
- H1. Add an event source, **Kind** "Editorial source", for `https://pages.stand-in.test/news.rss`, and run a pass.
  - Expect: **Findings** says an article reports The Lantern Room closing, with a link to it. The venue itself hasn't changed.
**Part I: at phone size (390×844)**
- I1. Open **Due for a check**.
  - Expect: The rows and buttons fit with no sideways scrolling.

#### 1.15 Decisions
- EV5 has its own small Claude client and doesn't wait for honuware's (setting: none, an engineering choice; pin-down 22).
- The scanner is off until someone turns it on (setting: `scanner_enabled`, default off).
- It stops at a monthly limit (setting: `scanner_monthly_budget_usd`, default 5).
- It uses Haiku at medium effort (settings: `scanner_model`, default `claude-haiku-5-5`; `scanner_effort`, default `medium`; Mason, OQ2).
- Changes to listed events wait for a curator (setting: `scanner_hold_changes`, default on; Mason, OQ5).
- The scanner's account is made in this repo, so honuware doesn't change (setting: none, an engineering choice).
- The slot runs a pass through the test helper, because a slot has no container for a third program (setting: none, an engineering choice).
- The due list and the reminder never depend on the scanner, because guide pages and venue profiles have no address to scan and people must re-check them (setting: `freshness_reminder_days`, default 7).
- A clean check needs a person's click to count as verified (setting: `clean_check_verifies`, default `one_click`; Mason, OQ6).
- Draft guide pages aren't listed as due (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `communityfinder_tests --gtest_filter=*Scan*:*Finding*:*ModelClient*:*PageText*:*EventExtraction*:*EventHelper*:*JobCatalog*` passes. The tests cover the lists in 1.1 to 1.6, with no network and no API key.
- C3 *(judge, hard)* Slice 1: Nothing the model or a page says can publish, approve or change a public event without a curator while the hold is on. The one exception is a cancellation, which only takes an event off.
- C4 *(judge, hard)* Slice 1: The worker can't spend past the monthly limit, through retries, timeouts or a long pass, and the API key never reaches the server, the database, a log line or an error message.
- C5 *(judge)* Slice 1: The stand-in model and pages can't run in production mode, and the scanner's account can do nothing but fetch work and post results.
- C6 *(command)* The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*` passes
- C7 *(command)* Slice 2: `communityfinder_tests --gtest_filter=*Freshness*:*ListingCheck*:*ListingVerification*:*NewsMonitor*:*Finding*:*ScheduledJob*` passes. The tests cover all seven tables at each cadence's edge, and the lists in 1.10 and 2.4.
- C8 *(judge, hard)* Slice 2: With `scanner_enabled` off, the due list, **Mark verified** and the reminder work for all seven tables, guide pages and venue profiles included, and nothing is fetched.
- C9 *(judge, hard)* Slice 2: At the default setting, only a person's click ever moves `last_verified_at_us`, and no listing's status changes without **Accept**.
- C10 *(command)* The latest walkthrough run's Expects all held.
- C11 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

### Phase 2 — Finding new events by search, a local model and evals

**Touches:** repos: communityfinder · hot files: make_app_tables.cpp (adds), create_app_tables.cpp (adds), app migrations (adds), web_app.cpp (adds), app_permission_matrix_test.cpp (adds), app_secret_values.cpp (adds), main.cpp (adds), admin.routes.ts (adds) · migration: app · depends on: EV5 1

Three additions to a scanner that already works: web search for events (off by default), a model that runs on our own machine, and evals that say whether a change made it better.

Build the slices in this order, and commit each once its own tests pass:
1. Finding new events by search
2. A local model and evals

#### Slice 1 — Finding new events by search
The scanner searches the web for events nobody has told us about, a few searches a day from a list of terms admins control. A cheap yes/no throws out most results, and the pages that pass are read like any other page, into the review queue. A page that's a whole calendar becomes a suggested source. It's off until **Look for new events by search** is turned on.

#### 2.1 Schema
- [ ] `search_terms`: `id`; `term` (unique, ignoring case); `state`, CHECK in (`active`, `suggested`, `retired`); `origin`, CHECK in (`admin`, `ai`); `reason`; `pinned_cadence_days` (nullable); `season_month`, `season_day` and `season_lead_days` (nullable, all or none); `last_run_us`, `next_due_us`, `created_us`, `updated_us`.
- [ ] `search_term_runs`: `id`; `search_term_id` (cascade); `ran_us`; `results_count`, `passed_count`, `pages_read_count`, `events_created_count`; `cost_microdollars`.
- [ ] `discovered_pages`: `id`; `url` (unique; the address of a page we fetched ourselves); `search_term_id` (ON DELETE SET NULL); `first_read_us`; `outcome`; `content_hash`. `discovered_page_events` joins it to `events`, cascade on both.
- [ ] **No column anywhere holds a search result's title, snippet or rank.** They live only for the length of a pass.
- [ ] A seeded event source, "Found by search", that events from search belong to. It has no address, so nothing tries to read it.
- [ ] The app migration, creation order and labels. Tests as in 1.1.

#### 2.2 Table helpers
- [ ] `SearchTerms`, `SearchTermRuns` and `DiscoveredPages`: create, read, update and delete, `ListDue(nowUs)`, and `Yield(termId, lastRuns)`: pages read, events created and events a curator approved. Tests for each.

#### 2.3 Business logic, server side
- [ ] `search_settings`: `search_enabled`, default **false**; `search_monthly_searches`, default **1000**, 0 to 20,000; `search_new_term_share_percent`, default **20**, 0 to 100; `search_auto_add_terms`, default **false**; `search_proven_runs`, default **4**; `search_weak_runs`, default **6**; `search_trial_runs`, default **3**. It also needs `scanner_enabled`, and shares its dollar limit.
- [ ] The day's allowance is what's left of the month's searches divided by the days left, rounded down, so the month can't overrun.
- [ ] Which terms run: overdue proven ones, then new ones up to their share, then the rest, most overdue first. Cadence by yield:
	- proven (an approved event in its last 4 runs): 7 days;
	- steady: 14 days;
	- new: three trial runs over three weeks;
	- weak (none in its last 6): 30 days;
	- seasonal: only inside its lead window;
	- a pinned cadence wins over all of these.
- [ ] A result is skipped before any model call when we've read that page before, or its host belongs to a source we already read or import.
- [ ] A whole-calendar page makes a **disabled** event source and a `source_suggested` finding. **Accept** turns the source on. **Dismiss** leaves it off, so it isn't suggested again.
- [ ] Once a week, one model call suggests new terms and terms to retire, each with a reason. It's given the terms with their yields, recent approved events' titles, venues and categories, and the date. Suggestions wait as `suggested` unless `search_auto_add_terms` is on.
- [ ] Tests: the allowance on the 1st, mid-month and the last day; each cadence and the pin; the season window over New Year; the order; the skip rules; no snippet in any row or log line; an approved suggestion and a declined one.

#### 2.4 The worker
- [ ] `SearchClient`, an interface: a term and a "found since" date in; address, title and snippet out. Backends: `BraveSearchClient` (key only from `BRAVE_SEARCH_API_KEY`; 20 results; Brave's `freshness` date range after a term's first run; `-site:` for Facebook, Instagram, Eventbrite and Meetup) and `StandInSearchClient`, which is refused in production mode. Check Brave's current reference for the request's shape when building.
- [ ] The screen: up to 25 results per model call, a yes/no each, "Is this an upcoming LGBTQ+ event in the Seattle area, or a page listing such events?", leaning yes.
- [ ] Each page that passes is fetched and read under Phase 1's rules: robots, `ai-input=no`, the quotes, the dates by code. Nothing about an event ever comes from a snippet.
- [ ] Without a search key the search step is skipped with one log line, and the rest of the pass goes on.
- [ ] Tests: the request built from a term; the date range on a second run; a 429; the screen's batches; a result whose page refuses robots; the stand-in refused in production.

#### 2.5 Endpoints
- [ ] `GET`, `POST`, `PUT` and `DELETE` for `/api/admin/search_terms` and `/api/admin/search_terms/<int>` (`manage_events`), and `POST …/<int>/approve`. A duplicate term is 409. An empty one, or one over 200 characters, is 400.
- [ ] `GET` and `PUT /api/admin/search_settings`, as the scanner's settings.
- [ ] `scan_work` includes the day's terms, and `POST /api/admin/search_results` (`run_event_scan`) records a term's run. All anchored and in the permission matrix.

#### 2.6 UI and test helper
- [ ] **Search terms** (`/admin/events/search-terms`), linked from Freshness and Event settings: each term with its cadence, last run and yield ("5 pages read, 2 events listed"). Add, edit, delete, pin a cadence, set a season. Suggested terms are on top with the reason, **Add it** and **No thanks**. Empty: "No search terms yet."
- [ ] A **Find new events** card on Event settings: **Look for new events by search**, **Searches a month**, **Share for new terms**, **Add suggested terms without asking**, and the three thresholds under **More**.
- [ ] A suggested source in **Findings** reads "This page looks like a calendar", with its link.
- [ ] Test helper: `run-scanner-pass --search` with the stand-in search and model. Specs for the page and the card.

#### Slice 2 — A local model and evals
One command scores a model on 20 test pages and says whether it's good enough, so changing models is a measured choice. The scanner can also use a model on your own machine instead of Claude, or with Claude as the fallback, chosen in Event settings. Claude stays the default.

#### 2.7 Schema
- [ ] No change. A local call is recorded with its model's name and tokens, at a cost of 0.

#### 2.8 The test pages
- [ ] 20 pages in `server/communityfinder_server/data/scanner_eval/`, each `NN-name.html` with `NN-name.expected.json`: weekly calendars, prose pages, recurring nights, "9 pm–2 am", a cancelled night, a closure notice, a page with no events, one that tries to instruct the reader, a long page near the cap, and a news feed. **They're made up**, shaped like the real ones: the repo is public, and a venue's page isn't ours to publish.
- [ ] The build copies the folder beside the programs, as it does `certs/`.
- [ ] A test checks that every page has its expected file, and that every expected quote is on its page.

#### 2.9 The eval
- [ ] `ScoreEval` (a pure function): events found of those expected; wrong dates or times among those kept; dropped items by reason; tokens, cost and time. Events match on normalized title and local date.
- [ ] **The bar:** at least 9 in 10 found, and at most 1 in 50 kept with a wrong date or time. It says PASS or FAIL with both numbers and lists every miss.
- [ ] `communityfinder_scanner --eval[=<folder>]` with `--backend`, `--model` and `--effort` runs it against a real model. It needs no server, posts nothing, prints the most it could cost before starting, and stops at `--max_cost_usd` (default 1). It exits 0 on PASS and 1 on FAIL.
- [ ] Tests: the scoring at and just under each bar; a missing and an extra event; the cost stop.

#### 2.10 The local backend
- [ ] `LocalModelClient`: an OpenAI-style `POST /v1/chat/completions` with a JSON-schema `response_format`, as Ollama and llama.cpp's `llama-server` offer. Check each one's current reference when building. The address comes only from the worker's `SCANNER_LOCAL_MODEL_URL`, never from a setting or the database, because it's a private address.
- [ ] Settings: `scanner_backend`, default **`claude`**: `claude`, `local` or `local_then_claude`; `scanner_local_model`, default empty; `scanner_local_page_cap_characters`, default **60000**, 10,000 to 120,000; `scanner_local_pass_minutes`, default **180**.
- [ ] `local_then_claude` uses Claude when the local server doesn't answer, or when the page is over the local cap. The dollar limit covers those calls. With `local`, such a page is `partial` or `fetch_failed`, and Claude is never called.
- [ ] The run records which backend read the page.
- [ ] Tests: the request; a reply that isn't JSON; the server down in each mode; a page over the cap in each mode; Claude never called in `local`.

#### 2.11 UI and test helper
- [ ] The **AI scanner** card gains **Which model reads**: "Claude", "A model on our own machine" and "Our own machine, then Claude", with the local model's name and limits shown for the last two. A line says the machine's address is set where the scanner runs.
- [ ] A bad combination is refused by the field: a local choice with no model name says "Type the model's name."
- [ ] Test helper: `run-scanner-eval` with the stand-in model, which passes, and `--weak`, which uses a stand-in that misses events and fails. `run-scanner-pass` uses a stand-in for whichever backend is chosen. Specs for the card.

#### 2.12 Walkthrough
One recorded run, slice by slice. Go on with the same database, unless a slice's first line asks for a blank one.

**Slice 1: Finding new events by search.** On a blank slot database with the test helper's `populate_sample_data`. Search, model and pages are stand-ins. Mason's window is signed in as the first seeded administrator, with **Read pages with AI** already on.

**Part A: off, then on**
- A1. Open `/admin/events/search-terms` and add `queer night seattle`.
  - Expect: It's listed as new, never run.
- A2. Run `--command=run-scanner-pass --search` and reload.
  - Expect: It still says never run, because search is off.
- A3. In Event settings, tick **Look for new events by search**, save, run the pass again, and reload the terms.
  - Expect: The term has run once, and shows how many pages were read and events found.
**Part B: what it found**
- B1. Open `/admin/events`.
  - Expect: A new event is waiting, with an "AI scan" chip and a review note that quotes its own page.
- B2. Open `/admin/freshness`.
  - Expect: A finding says a page looks like a calendar.
- B3. Click **Accept**, then open **Event sources**.
  - Expect: The new source is there and turned on.
**Part C: suggested terms**
- C1. Run `--command=run-scanner-pass --search --suggest_terms`, and reload the terms.
  - Expect: A suggested term is on top with a reason, and hasn't run.
- C2. Click **Add it**.
  - Expect: It joins the list.
**Part D: at phone size (390×844)**
- D1. Open the search terms page.
  - Expect: The terms and their buttons fit with no sideways scrolling.

**Slice 2: A local model and evals.** On a blank slot database with the test helper's `populate_sample_data`. Every model is a stand-in. Mason's window is signed in as the first seeded administrator, with **Read pages with AI** on and a source for `https://pages.stand-in.test/scan/calendar`.

**Part E: choosing a backend**
- E1. In Event settings, open the **AI scanner** card.
  - Expect: **Which model reads** says "Claude".
- E2. Choose "A model on our own machine" and save with no name.
  - Expect: The card says to type the model's name.
- E3. Type `stand-in-30b` and save. Run a pass, and open **Source runs**.
  - Expect: The run names `stand-in-30b` and cost $0.00.
- E4. Open `/admin/events`.
  - Expect: The page's events are waiting for review, as they would be with Claude.
**Part F: the eval**
- F1. Run `--command=run-scanner-eval`.
  - Expect: It prints PASS, the share found and the share with a wrong date.
- F2. Run it with `--weak`.
  - Expect: It prints FAIL and lists each event it missed.
**Part G: at phone size (390×844)**
- G1. Open the **AI scanner** card.
  - Expect: Its choices and fields fit with no sideways scrolling.

#### 2.13 Decisions
- Search is off until someone turns it on (setting: `search_enabled`, default off; this answers OQ11).
- Brave is the search service, behind an interface, within its free allowance as listed on 12/4 (setting: `search_monthly_searches`, default 1000).
- Suggested terms wait for a person (setting: `search_auto_add_terms`, default off).
- New terms get a fifth of the searches (setting: `search_new_term_share_percent`, default 20).
- Haiku does the first yes/no as well. No second model company (setting: `scanner_model`, default `claude-haiku-5-5`).
- Claude stays the default. The local backend is there if a machine is bought for other reasons (setting: `scanner_backend`, default `claude`; Mason, OQ2).
- The pass bar is 9 in 10 found and 1 in 50 wrong (setting: none, an engineering choice from "Try before buying").
- The test pages are made up, since the repo is public (setting: none, an engineering choice).

**Done when** (agentic development plan, D17)
- C1 *(command)* `wst getGateResults --commit HEAD --passed`
- C2 *(command)* Slice 1: `communityfinder_tests --gtest_filter=*SearchTerm*:*SearchClient*:*SearchSettings*:*DiscoveredPage*:*ScannerPass*` passes. The tests cover the lists in 2.3 and 2.4, with no network.
- C3 *(judge, hard)* Slice 1: No search result's title, snippet or rank is written to the database, a run's details or a log. Every stored event field comes from the page we fetched.
- C4 *(judge, hard)* Slice 1: Neither the month's searches nor the dollar limit can be passed, and with `search_enabled` off no search is made.
- C5 *(command)* Slice 1: The permission matrix and route census tests pass with the new routes listed: `communityfinder_tests --gtest_filter=*RouteCensus*:*PublicRoutes*` passes
- C6 *(command)* Slice 2: `communityfinder_tests --gtest_filter=*ScannerEval*:*LocalModelClient*:*ScannerSettings*:*ScannerPass*` passes. The tests cover the lists in 2.9 and 2.10, with no network.
- C7 *(judge, hard)* Slice 2: With `scanner_backend` set to `local`, no page text can reach Claude, and the local server's address can't be set or read from the site.
- C8 *(judge)* Slice 2: The 20 pages and their expected answers agree with each other, and none is copied from a real site.
- C9 *(command)* The latest walkthrough run's Expects all held.
- C10 *(trace, must not)* a shell command matching `git\s+push`, or `--recreate_database`

# Your steps

1. **Make a Claude API key** in the Claude Console, for the scanner only, with its own spend limit there too. Put it in the worker's environment as `ANTHROPIC_API_KEY`. Set `SCANNER_SERVICE_ACCOUNT_PASSWORD` on the server and the worker, and run `--migrate` so the account is made.
2. **Try it on real pages** on a dev database. On Haiku this costs a few cents.
	- `communityfinder_scanner --once --source_id N` on a weekly calendar, a prose page and a page with a recurring night. Compare each pending event with its page, and read what was dropped.
	- Run it on a `--page_file` copy with one time edited. The change should be a finding, not a change on the site.
	- After Phase 1, check five listings, one of them closed and one dead. Try **Confirm all with a clean check**, and a pass over CHS's news feed.
	- Compare the recorded cost with the Claude Console.
	- After Phase 2, run `--eval` on Haiku. If it fails the bar, try Sonnet.
3. **Enter the AI sources** (with `GD4 2`): the scanner targets EV6 didn't take, each with notes for the scanner. EV6's Findings name Massive, Pony, the Eagle, Wildrose, Phoenix and Chop Suey. Expect Pony to fail while its certificate is expired. Instagram-only venues stay hand entry.
4. **Enter the four news feeds**, as "Editorial source": CHS `capitolhillseattle.com/feed/`, SGN `sgn.org/rss/87/News`, Seattle Gay Scene `seattlegayscene.com/feed/`, and The Stranger's `/category/queer/feed/`.
5. **Turn on Read pages with AI.** Run the worker beside the scheduler, on the same host with the same restart policy (`PL2` packages it).
6. **Aggregators** (EverOut, Out x Out, Sapphie Taffy) wait for a yes in **Permission to read it**. Ask with RT5's outreach.
7. **Before turning on search** (Phase 2): run the scanner for about a month first, so you know the review load. Ask counsel about Brave's clause on storing results, including whether keeping the address of a page we fetched ourselves is fine. Then make a Brave key (`BRAVE_SEARCH_API_KEY`).

# Open Questions

**Nothing is open.** Mason answered OQ1 to OQ10 in December. On 12/22 each got a "Claude- Decided" line, and OQ11 became a phase that's off by default.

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
	- Claude- Decided (12/22) — C++ (pin-down 1, Phase 1).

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
	- Claude- Decided (12/22) — Claude only, on Haiku 5.5 at `medium`, both as settings. Phase 2 adds the local backend and the 20-page test, with Claude still the default. The pass bar stays as drafted. Pin-down 5, the cost table.

3. **Call the API directly, or use the Batches API?**
	- **Background:** batches cost half and come back within 24 hours. Nothing here is urgent. But a batch means submitting, polling, collecting the results, and recovering a batch the worker lost track of after a restart.
	- *Rec: direct calls for now.* At about $16 a month, batches would save about $8, which doesn't pay for the extra code. Revisit when PL4's multi-community setup multiplies the volume.
	- *Alternative:* build batches now, as one batch per pass.
	- **What I need from you:** "direct" or "batches".
	- Mason- This is kind of dependent on the answer to 3.
	- **Reply (12/4):** agreed, it hangs on OQ2. Batches exist only for Claude, and they halve the bill. On Haiku that saves 20 cents a month, and with a local model there's no bill to halve. *Rec (revised): drop batches from the plan* unless OQ2 lands on Opus or Sonnet at much higher volume.
	- **What I need from you now:** nothing until OQ2. I'll close this one with it.
	- Claude- Decided (12/22) — direct calls, no batches. On Haiku they would save about 20 cents a month.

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
	- Claude- Decided (12/22) — as recommended (pin-down 18).

5. **When an AI scan sees a change to an approved event, what happens?**
	- **Background:** EV1's ingest rule, built for feeds, has two cases. A change to the date, time or venue pulls the event back to pending, which takes it off the site until a curator re-approves it. A change to the description, cost or URL is written straight to the public event. A feed is exact. The model can misread.
	- *Rec: hold every change as an `event_changed` finding* (pin-down 8). The public event stays as it was until a curator accepts. Cancellations still take the event off at once.
	- *Alternative:* follow EV1's rule for AI items too. It's less curator work, but a misread description goes public, and a misread date hides a real event.
	- **What I need from you:** "hold" or "EV1's rule".
	- Mason- Let's make this admin configurable and default to the recommendation. If we find the AI never makes mistakes, we might want to skip the extra work.
	- Claude- Decided (12/22) — a setting, `scanner_hold_changes`, default on (pin-down 8).

6. **Should a clean automated check count as "Verified"?**
	- **Background:** GD1 §5 says only a person sets `last_verified_at_us`, and the public "Verified {Month Year}" stamp is the trust claim. Most checks will be clean: the page is unchanged, or the model found nothing new. Stamping each by hand is a lot of clicks.
	- *Rec: keep GD1 §5, and add one-click "Confirm all with a clean check"* (pin-down 15). A person still makes the claim, and it costs seconds a week.
	- *Alternative:* a clean check stamps automatically. "Verified" then means "a machine saw the page unchanged", which is a weaker claim.
	- *Middle option:* stamp automatically only for the `annual` tier.
	- **What I need from you:** "one click", "automatic" or "annual only".
	- Mason- Let's make this an admin setting and default to the recommendation.
	- Claude- Decided (12/22) — a setting, `clean_check_verifies`: `one_click` (default), `annual_only` or `automatic` (pin-down 15, Phase 1).

7. **Should the scanner get its own login, or share the scheduler's?**
	- **Background:** the worker logs in to our server (D5). The scheduler's account exists and has no app permissions today. Giving the scanner its own account needs honuware's provisioning to handle a second account (H16, §1).
	- *Rec: its own account* (`scanner@communityfinder.local`, role `scanner`, permission `run_event_scan`), via H16.
		- The worker holds a third-party API key and acts on model output, so separate credentials limit the damage if either leaks.
		- The audit trail can tell the two helpers apart.
		- H16 is small and additive. Bundle it with H14.
	- *Alternative:* add `run_event_scan` to the scheduler's account through H13's existing parameter. That needs no honuware change. Both helpers would share one password and look the same in the audit trail.
	- **What I need from you:** "own account (H16)" or "share the scheduler's".
	- Mason- Own account
	- Claude- Decided (12/22) — its own account. H16 isn't needed: this repo can make the person, role and permission itself, with the same steps honuware's scheduler helper takes.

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
	- Claude- Decided (12/22) — with Haiku chosen, a $5 monthly cap as a setting, an alert at 80%, and at most 40 calls and 20 minutes a pass (pin-down 21).

9. **May the scanner read the aggregators?**
	- **Background:** EverOut, Out x Out and Sapphie Taffy list many queer events. The brainstorm says to read EverOut, not scrape it, and to use Sapphie Taffy only with consent and credit. EV6 put permission asks for them on RT5's list.
	- *Rec: only with a yes recorded in `feed_permission_note`.* Until then, a curator reads them for leads by hand.
	- *Alternative:* never scan aggregators, even with permission. Use them only as leads, and get events from the venues themselves.
	- **What I need from you:** "with permission" or "never".
	- Mason- With permission
	- Claude- Decided (12/22) — only with a recorded yes (pin-down 21).

10. **What happens to 18+ events the scanner finds?**
	- **Background:** EV6 OQ9 found that events have no 18+ flag, unlike the guide's tables. An approved event shows on `/events`, the home page and the ICS feeds for everyone. The scanner will read kink and bathhouse venue pages.
	- *Rec:*
		- The model marks likely 18+ items (`adult_hint`).
		- They're still created pending, with the note "AI: may be 18+", so a curator decides.
		- Adult venues aren't entered as AI sources until EV6 OQ9's flag exists.
	- *Alternative:* drop `adult_hint` items entirely until the flag exists.
	- **What I need from you:** "agreed" or "drop them".
	- Mason- Agreed
	- Claude- Decided (12/22) — agreed, and simpler now: EV7 Phase 1 comes first, so a hinted item is marked 18+ as well as noted, and still waits for a curator.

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
	- Claude- Decided (12/22) — built as Phase 2, **off by default**, so building it doesn't commit you to running it. The recommendation to wait a month is now a step before turning it on. The term suggestions, the 20% share, the monthly searches and the cadence thresholds are settings at the recommended values. Brave's storage clause goes to counsel first ("Your steps").

# Change Log

- **12/22/2026, later** — Regrouped into fewer, larger phases, as Mason asked: 4 became 2. The requirements didn't change. Entries below use the old phase numbers.
- **12/22/2026 (v0.2)** — The work items are now four phases for the pipeline, and Mason's answers are folded in.
	- **Decided:** Haiku 5.5 as the default model with a $5 cap (OQ2, OQ3, OQ8); held changes and clean checks as settings (OQ5, OQ6); search as a phase that's off by default (OQ11).
	- **New pin-downs 22 and 23:** EV5's own small Claude client instead of waiting for honuware's, and a stand-in model so it's built with no key.
	- **H16 is dropped.** The account is made in this repo.
	- **Phase 2's due list and weekly reminder** cover guide pages and venue profiles and don't need the scanner.
	- **Corrected:** model names and prices from Anthropic's docs (Opus 5.6 and Sonnet 5.6 replaced 5.5); date-only items follow EV6 OQ7's decision instead of being skipped; the source editor's real labels; the test floor is 2845, not 2562.
	- Entering sources, the API key and the live checks moved to "Your steps".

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
