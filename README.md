# AI Trading Desk

**An LLM research desk held to audit-grade controls, scored on calibration rather than P&L.**

The story behind it: **[jaredcarollo.com/projects/trading-desk](https://jaredcarollo.com/projects/trading-desk)**. The same repo
also runs the [AI Bubble Monitor](https://jaredcarollo.com/projects/ai-bubble) (`reporting/bubble_monitor.py`).

> **Paper trading only. This is an experiment, not investment advice.**

## The question

Can an LLM-driven research process produce *well-calibrated* investment judgments and beat naive controls? Answering that
honestly needs the controls most AI demos skip: provenance, no look-ahead, reproducibility, and a human on every order.
"It doesn't beat a momentum baseline, but it's a well-calibrated research assistant" counts as a **successful** outcome.
The goal is honest measurement, not a good-looking P&L.

The desk researches secular macro themes, breaks each into a causal chain with falsifiable probabilistic forecasts, proposes
equity baskets, paper-trades them through an internal deterministic simulator, and reports. Brier scores and control
benchmarks (momentum among them) measure whether the research is any good.

## The rule everything else follows

**LLMs never produce a number that gets acted on.** Every signal, price, weight, size, fill, risk check, P&L figure and metric
comes from deterministic, tested Python. The models do four things only: extract evidence, construct theses, review theses,
and write reports. A Pydantic-validated number from a model is well-formatted, not verified.

## Invariants (the full list of 13 is in [CLAUDE.md](CLAUDE.md))

1. **Provenance on every assertion.** Each stored fact is typed: `SOURCE_FACT` (citation and timestamps), `COMPUTED`
   (function and code version), `JUDGMENT` (model opinion, never an input to a calculation) or `HUMAN` (with rationale).
2. **Point-in-time eligibility.** Nothing reads a record whose `first_eligible_decision_time` is after the simulation clock.
3. **Ledger determinism.** The same snapshot, config, code and approved orders reproduce a bit-identical ledger and NAV, proven
   by test. Research replays from stored artifacts (packets, evidence, model and prompt hashes), never by re-running a model.
4. **Immutable raw research.** Every fetched document is stored and hashed on first fetch and never changed.
5. **Analyst blinding.** Baskets are built only from measured exposure in filings (revenue share, backlog, segment profit, capex).
   Price history is barred at the evidence-collector boundary.
6. **A human approves every order,** paper ones included, with the evidence packet in view.
7. **Trade exits don't touch forecast scores.** Price stops close trades; forecasts keep scoring.
8. **Risk limits and corporate-action quarantine are Python rules a model cannot modify.**

## Layout

| Folder | What |
|---|---|
| `data/` | Ingestion adapters (SEC EDGAR, FRED, Tiingo, RSS, USAspending and others), the Postgres repository, migrations |
| `analytics/` | Pure-function analytics: exposure, valuation, momentum, volatility, sizing, metrics |
| `agents/` | The four LLM roles: evidence collector, research analyst, independent reviewer, report assembler |
| `research/` | Theme scouting and briefs: drafted by a local model, audited by Claude Sonnet before anything publishes |
| `contracts/`, `schemas/` | Typed contracts and database schemas |
| `reporting/` | Daily and weekly reports, per-theme deep dives, the AI bubble monitor |
| `ops/` | The approval CLI (`ops/approve.py`), monitors, backups, and the systemd timers that run the desk |
| `docs/` | The design spec (`trading-desk-spec-v5.md`), decision log, experiment registry, status |
| `tests/` | Unit, property-based (Hypothesis) and replay tests |

## Running it

Python with [uv](https://docs.astral.sh/uv/), PostgreSQL through Docker Compose (`compose.yaml`), and
[Ollama](https://ollama.com) for the local models. Settings and keys go in a local `.env`, which is never committed.

```
uv sync
docker compose up -d db
uv run pytest
uv run python -m ops.approve      # the human gate: themes, theses, orders
```

The unit files in `ops/` show the schedule the desk runs on. `CLAUDE.md` is the project's operating contract and
`docs/STATUS.md` its current state.

Built with Claude Code.
