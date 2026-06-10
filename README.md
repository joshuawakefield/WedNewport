# WedNewport

Venue-authority website for the Newport, RI wedding market. Publishes verified, dated, conflict-free pricing and policy data — the only longitudinal Newport venue pricing dataset in existence. Incumbents (The Knot, WeddingWire, Zola) structurally cannot publish this because venues are their paying customers. WedNewport never takes venue money.

See `CLAUDE.md` for full project purpose, tech stack, workflow, and the complete list of non-negotiables.

---

## Folder Reference

| Folder | Purpose | Write access |
|---|---|---|
| `spec/` | Data specifications, schema definitions, and harvest job specs. Read `wednewport-hermes-data-spec.md` before touching any harvest job or schema. | Human |
| `venues/` | Canonical venue table (`venues.json`) — 18 venues with slug, canonical name, aliases, ownership type, domains, and tier. Read before any per-venue work. | Human |
| `scripts/` | Python harvest and data-processing CLI scripts. Built in Claude Code sessions; executed by Hermes (which never modifies them). | Agent |
| `data/db/` | SQLite observation ledger (`observations.db`): observations, harvest_runs, venues tables. | Agent |
| `data/dryruns/` | Dry-run output JSON for human review before real harvest runs. | Agent |
| `data/raw/` | Evidence locker — saved source captures (HTML, PDFs, screenshots). Append-only forever. Git-ignored. | Agent |
| `research/` | Background research notes, competitor analysis, market context. | Agent |
| `site/` | Frontend / website build output and templates. | Agent |
| `brand/` | Brand assets, logos, visual identity. Human-only territory. | Human |
| `editorial/` | Editorial standards, content guidelines, venue narrative drafts. Human-only territory. | Human |
| `business/` | Business-layer materials: `finance/` and `legal/`. Confidential, git-ignored, human-only. | Human |
| `runs/` | Harvest run logs and metadata. | Agent |

---

## Boundary Rules

These three rules are load-bearing. They mirror non-negotiables 1, 6, and 7 in `CLAUDE.md`.

1. **Append-only ledger (Non-Negotiable #1).** Observations are NEVER updated or deleted. The ledger is append-only. Corrections are recorded as new rows that reference the prior row via `supersedes_id` — never by editing or removing an existing record.

2. **Write boundaries (Non-Negotiable #6).** Agent-writable paths are `data/`, `runs/`, and `scripts/`. Human-only territory is `brand/`, `business/`, and `editorial/` — including all decisions made within them, and setting any observation's `verified=true`. Agents may read human-only folders for context but never modify them.

3. **No sensitive data in agent paths (Non-Negotiable #7).** No secrets, PII, or financial records in agent-accessible paths. Confidential business materials live in `business/` and the evidence locker in `data/raw/`; both are git-ignored.
