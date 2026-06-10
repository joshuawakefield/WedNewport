# WedNewport Pricing Observation Ledger — Hermes Specification

**Purpose:** Build the deepest time series of Newport wedding venue pricing in existence by harvesting current and legacy data into an append-only observation ledger. The time series is never stored — it is computed from observations.

---

## 1. Core Principles (non-negotiable)

1. **Append-only.** Observations are never updated, edited, or deleted. New evidence = new row. Corrections = new row referencing the old one (`supersedes_id`).
2. **Observations, not facts.** Each row records: *on this date, this source said this price applied at this time.* Conflicting observations coexist. Reconciliation happens at read time, never at write time.
3. **Bitemporal dating.** Every row carries both an `effective_date` (when the price was in force) and an `observed_date` (when the source stated it). A 2024 post about a 2021 wedding is effective 2021, observed 2024.
4. **No quote, no row.** Every observation requires a verbatim quote and source URL. Numbers may never be inferred, rounded, estimated, or "cleaned" at capture time.
5. **Archive everything.** At capture, save the source page via archive.org (Save Page Now) and record the archived URL. Evidence must survive link rot.
6. **Unknown is a valid value.** A price of unknown type is kept and flagged, not discarded and not guessed.
7. **Human gate.** No observation is `verified` until a human reviews it. Hermes harvests; Joshua verifies.

---

## 1.5 Operational Configuration (build before any harvest job)

1. **Idempotency.** Every observation gets a `content_hash` = hash(source_url + verbatim_quote + amount_low + amount_high). Uniqueness constraint on this field. Re-running any job must silently skip already-captured observations. All jobs must be safe to run twice.
2. **Run ledger.** Table `harvest_runs`: `run_id`, job name, parameters (venue, domain, date range), start/end time, pages fetched, observations emitted, observations skipped (dedup), errors, status. Every observation carries its `run_id`.
3. **Rate limiting & politeness.** Wayback/CDX and Save Page Now: ~1 request/sec, exponential backoff on 429/5xx, identifying user-agent. Getting throttled by archive.org kills the highest-yield source.
4. **Dry-run mode.** Every job supports `--dry-run`: emit observations to a JSON file for inspection instead of writing to the DB.
5. **Hard caps.** Per-run maximums: pages fetched, observations emitted, LLM spend. A job that hits a cap stops and reports rather than continuing.
6. **Pilot protocol.** Every job is first run against ONE venue end-to-end. Human reads every emitted row. Iterate on the script/prompt until output is clean. Only then scale to all venues.

---

## 2. Observation Schema

| Field | Type | Notes |
|---|---|---|
| `observation_id` | uuid | Primary key |
| `venue_id` | fk | Canonical venue table (see §3) |
| `venue_name_raw` | text | Name exactly as it appeared in source |
| `effective_date` | date | When the price was in force (wedding date, snapshot date, rate-card year) |
| `effective_date_precision` | enum | `exact` / `month` / `year` / `range` / `unknown` |
| `effective_date_range_end` | date, nullable | Only if precision = `range` |
| `observed_date` | date | When the source published/stated it |
| `captured_date` | datetime | When Hermes harvested it |
| `price_type` | enum | `site_fee` / `fb_minimum` / `per_person` / `package` / `all_in` / `tent_rental` / `ceremony_fee` / `other` / `unknown` |
| `amount_low` | numeric | Lower bound (equal to high if a single figure) |
| `amount_high` | numeric | Upper bound |
| `currency` | text | Default USD |
| `guest_count` | int, nullable | If stated |
| `season` | enum, nullable | `peak` / `shoulder` / `off` / `unknown` — derive only if explicitly stated or exact date known |
| `day_of_week` | enum, nullable | Only if stated or derivable from exact date |
| `source_type` | enum | `wayback` / `venue_site_current` / `reddit` / `forum` / `blog_planner` / `blog_photographer` / `form_990` / `public_record` / `contract` / `news` / `other` |
| `source_url` | text | Required |
| `archived_url` | text | archive.org capture of source, required when technically possible |
| `verbatim_quote` | text | Required. Exact sentence(s) containing the figure |
| `evidence_tier` | enum | `documented` / `triangulation_candidate` / `estimated` (see §4) |
| `extraction_method` | enum | `script_wayback` / `script_990` / `llm_sweep` / `manual` |
| `ambiguity_flags` | text[] | e.g. `type_unclear`, `date_unclear`, `may_include_vendors`, `secondhand_report` |
| `dedup_cluster_id` | uuid, nullable | Groups observations suspected to describe the same underlying wedding/rate card |
| `supersedes_id` | uuid, nullable | If correcting a prior row |
| `verified` | bool | Default false. Set true only by human review |
| `verified_date` | date, nullable | |
| `notes` | text | Free text from extractor |
| `content_hash` | text | hash(source_url + verbatim_quote + amounts); UNIQUE constraint — idempotency key |
| `run_id` | fk | Links to `harvest_runs` ledger |

---

## 3. Canonical Venue Table

One row per venue: `venue_id`, canonical name, known aliases (e.g., "Belle Mer" / "Belle Mer by Longwood" / "Newport Experience"), domain(s) including historical domains, ownership type (`private` / `nonprofit` / `municipal` / `state`), and EIN if nonprofit. Aliases and historical domains are critical — venues rebrand, and Wayback harvests need every domain the venue ever used.

---

## 4. Evidence Tiers

- **documented** — public record, government rate card, Wayback capture of the venue's own published pricing, or an actual contract. Publishable as-is with citation.
- **triangulation_candidate** — a single third-party report (Reddit post, blog mention). Not publishable alone; becomes publishable as a *triangulated* figure when ≥2 independent observations agree within tolerance for the same venue/year/price-type.
- **estimated** — derived figures: 990 revenue ÷ event count, escalated historical prices. Publishable only with derivation shown.

Tier assignment at capture follows source type mechanically; promotion to "triangulated" happens at read/analysis time, never by editing rows.

---

## 5. Harvest Jobs

### Job A — Wayback CDX Harvest (highest yield; build first)
For each venue domain (including historical domains):
1. Query the CDX API: `http://web.archive.org/cdx/search/cdx?url=DOMAIN/*&output=json&filter=statuscode:200&collapse=digest` — list all snapshots.
2. Filter to likely pricing pages (URL contains: wedding, event, pricing, rates, packages, rentals, faq) plus the homepage.
3. Fetch each unique snapshot version; extract any dollar figures with surrounding sentence context.
4. For each figure found, emit one observation: `effective_date` = snapshot date (precision `exact`), `observed_date` = snapshot date, `source_type` = `wayback`, `evidence_tier` = `documented`, verbatim quote = surrounding text, source/archived URL = the snapshot URL.
5. Diff consecutive snapshots; only emit when figures change or first appear (avoid thousands of duplicate rows from unchanged pages).

### Job B — Form 990 Pull (nonprofit venues)
For each nonprofit venue (Preservation Society etc.):
1. Query ProPublica Nonprofit Explorer API by EIN; pull all available filing years.
2. Extract special events / rental revenue lines per year.
3. Emit one observation per year per line: `price_type` = `other`, `evidence_tier` = `estimated`, notes = which 990 line, quote = the line item text/figure. (These become per-event averages only at analysis time, paired with event-count estimates.)

### Job C — Web Sweep Extraction (legacy + current third-party mentions)
Input: per-venue lead sheets (from deep-research sweeps or targeted searches: `site:reddit.com [venue] cost`, weddingwire/knot forums, planner and photographer blogs).
For each source page:
1. Archive the page (Save Page Now), record archived URL.
2. Run the Extraction Prompt (§6) against the page text.
3. Emit zero or more observations per page. Zero is a fine answer.

### Job D — Ongoing Monitor (the recency layer)
Monthly:
1. Re-fetch each venue's current pricing-relevant pages; diff against last capture; emit observations on change (`source_type` = `venue_site_current`).
2. Search for new Reddit/forum mentions per venue since last run; route hits through Job C.
3. Output a digest for human review: new observations awaiting verification, detected changes, broken sources.

---

## 6. Extraction Prompt Template (for Job C / LLM passes)

```
You are extracting pricing observations about Newport, RI wedding venues
from the source text below. Output JSON array of observations matching
the provided schema. HARD RULES:

1. Record ONLY figures explicitly stated in the text. Never infer,
   estimate, average, or round a number. If no pricing figure appears,
   return [].
2. Every observation MUST include verbatim_quote: the exact sentence(s)
   containing the figure, copied character-for-character.
3. effective_date is when the price WAS IN FORCE (the wedding date or
   stated rate year), NOT the post date. If the text says "we got
   married in 2019," effective_date = 2019, precision = "year". If the
   wedding date is not determinable, set precision = "unknown" and
   explain in notes. observed_date = the post/publication date.
4. Classify price_type only if the text supports it. "Venue fee" =
   site_fee. "Minimum spend on food and drinks" = fb_minimum. "$X per
   person" = per_person. "Our whole wedding cost" = all_in. When
   unclear, use "unknown" and add ambiguity_flag "type_unclear".
5. If a figure may include vendors beyond the venue, flag
   "may_include_vendors". If the report is secondhand ("my friend
   paid..."), flag "secondhand_report".
6. One observation per distinct figure. A post stating a site fee AND
   a per-person price = two observations.
7. Set evidence_tier = "triangulation_candidate" for all third-party
   reports. Do not assign "documented" to anything in this job.
8. When uncertain about ANY field, prefer null/unknown + a note over a
   guess. Your job is capture, not judgment.
```

---

## 7. Dedup & Verification Gate

- **Dedup:** observations sharing venue + effective year + price_type + amount within 5% are candidate duplicates; same author/thread = near-certain. Assign a shared `dedup_cluster_id`; never delete either row. At analysis time, a cluster counts as ONE independent source for triangulation.
- **Verification queue:** Hermes surfaces unverified observations in batches (asynchronous, batchable — designed for split-shift review). Human action per row: verify / correct (new row + supersedes) / reject (verified = false stays, add note). Target: every published figure traces to ≥1 verified documented observation, or ≥2 verified independent triangulation candidates.

---

## 8. Build Order

1. Canonical venue table (incl. aliases + historical domains) — one sitting.
2. Observation table + `harvest_runs` ledger + content_hash constraint (§1.5) in the proprietary DB.
3. Job A (Wayback) — single Claude Code session — **piloted on ONE venue, dry-run first**, every row human-read, then scaled.
4. Job B (990s) — small script, one session, same pilot discipline.
5. Job C — wire the extraction prompt into Hermes; feed it lead sheets.
6. Job D — schedule monthly once A–C are stable.

The time series itself is a read-time view: for each venue × year × price_type, the verified documented observations first, triangulated second, estimated brackets last — each point carrying its evidence tier and source count.
