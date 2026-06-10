# CLAUDE.md — WedNewport Context & Operating Principles
Last updated: 2026-06-09 · Propose updates to this file when you discover new patterns, commands, or constraints.

## Project Purpose (WHY)
WedNewport is a venue-authority website for the Newport, RI wedding market.
Its moat is verified, dated, conflict-free pricing and policy data that
incumbents (The Knot, WeddingWire, Zola) structurally cannot publish because
venues are their paying customers. We never take venue money.

Phase 1 asset: an append-only observation ledger of venue pricing — historical
and current — that becomes the only longitudinal Newport venue pricing
dataset in existence. Phase 2: vendor lead-gen monetization. Success metric
for the current phase: verified observations per venue, with provenance,
across all 18 venues.

Owner: Joshua — solo operator, ~2 working days/week. Known failure mode:
over-building before shipping. If a session is expanding scope, say so and stop.

## Tech Stack & Key Components (WHAT)
- SQLite at `data/db/observations.db` — observations, harvest_runs, venues tables
- Python CLI harvest scripts in `scripts/` (built here, executed by Hermes)
- Hermes agent (separate system, Grok 4.3): RUNS scripts, never modifies them
- Canonical venue list: `venues/venues.json` (18 venues: name, aliases,
  ownership_type, current + historical domains)
- Evidence locker: `data/raw/` — saved source captures, append-only forever

## Workflow & Commands (HOW)
- Run a harvest job (always dry-run first):
  `python scripts/jobA_wayback.py --venue <slug> --dry-run`
- Dry-run output → `data/dryruns/` as JSON for human review
- Real runs write to SQLite AND log a row to `harvest_runs`
- Pilot protocol: every job runs against ONE venue, human reads every row,
  iterate until ~95% clean across two consecutive venues, then scale
- Build one job at a time. Jobs B–D do not exist until Job A passes pilot.

## Non-Negotiables & Guardrails
1. Observations are NEVER updated or deleted. Append-only. Corrections are
   new rows via `supersedes_id`.
2. No observation without `verbatim_quote` + `source_url`. Never infer,
   estimate, round, or "clean" a number into a record.
3. `effective_date` (when the price was in force) ≠ `observed_date` (when
   the source said it). Never conflate. Precision flags over guesses.
4. Idempotency: `content_hash` uniqueness on every observation; all jobs
   safe to re-run.
5. archive.org: ~1 req/sec, exponential backoff, identifying user-agent.
6. Agent-writable: `data/`, `runs/`, `scripts/`. Human-only: `brand/`,
   `business/`, `editorial/` decisions, and setting `verified=true`.
7. No secrets, PII, or financial records in agent-accessible paths.

## How to Work With This Project
- Small, tested, shippable increments. State assumptions inline.
- When uncertain about a data rule, read the spec before improvising.
- At the end of significant sessions, propose CLAUDE.md updates if new
  patterns or gotchas emerged.

## References & Progressive Disclosure (read only when relevant)
- `spec/wednewport-hermes-data-spec.md` — FULL data spec: schema, evidence
  tiers, all four harvest jobs, extraction prompt, dedup, verification gate.
  READ BEFORE touching any harvest job or schema.
- `venues/venues.json` — canonical venue table. Read before any per-venue work.
- `README.md` — folder map and boundary rules.
- `editorial/standards.md` (future) — editorial constitution; human-authored.
