# DECISIONS

Decision log: tooling, environment actuals, rationale. Append-only; newest at the bottom of each section.

## 2026-07-17 — Environment actuals (verified on the machine)

| Assumption (CLAUDE.md) | Actual | Action |
|---|---|---|
| Host `framework`, Ubuntu 26.04, Tailscale SSH | Confirmed: `framework`, Ubuntu 26.04 LTS | — |
| Postgres via apt; decide system vs. Compose | System Postgres **18.4 installed and running** (apt) | **Decision: Docker Compose Postgres** for this project (human-confirmed). Pinned version, isolated from other projects' system DB, localhost-bound so no ufw rule needed. System Postgres left untouched. |
| Docker + Compose v2, user in `docker` group | Confirmed: Docker 29.1.3, Compose v2.40.3, user in group | — |
| ufw active, SSH/3389/Samba rules | Not re-verified this stage; no reachable service is created in Stage 0 (scratch Postgres binds localhost) | Re-verify at Stage 1 when services appear |
| Obsidian vault path: confirm | **`/home/jared/obsidian-brain`** (contains Economics/, synced) | Recorded; nothing is written to the vault in Stage 0 |
| Python version | **3.14.4** (system CPython; used as the uv project interpreter) | — |
| Ollama models | `qwen3:30b-a3b` and `qwen3-coder:30b` present locally | Tags pinned in EXPERIMENT_REGISTRY.md; unused in Stage 0 |
| Cloudflare R2 / restic backup | Not verified this stage; nothing to back up yet | Verify at Stage 1 when the database holds data |

## 2026-07-17 — Repo location

Kickoff sketches a `trading-desk/` directory; docs already lived in `/home/jared/projects/Agents_TradingDesk/docs`. **Decision (human-confirmed): build in-place in `Agents_TradingDesk`**, matching the machine's `Agents_*` project convention. `git init` performed here; `CLAUDE.md` moved to repo root per the kickoff layout.

## 2026-07-17 — Python tooling: uv

**Choice: uv** (installed 0.11.29). Rationale: single binary, fast, produces a true lockfile (`uv.lock`) with no extra config, and `uv run` gives a reproducible entry point — the simplest of the three options (uv/poetry/venv) that yields locked deps. Poetry adds ceremony without benefit at this scale; bare venv + pip has no first-class lock.

Stage 0 dependencies (locked in `uv.lock`): `pydantic`, `psycopg[binary]`, `pyyaml` (contracts are YAML and tests read them); dev: `pytest`.

**Deliberately not added:** SQLAlchemy. The spec keeps SQL DDL as plain `.sql` files; round-trip tests apply the DDL to a scratch Postgres via psycopg and introspect `information_schema` to compare against the Pydantic models. An ORM layer is not needed for that and would become a second source of schema truth.

## 2026-07-17 — Primary EOD price source: Stooq

**Decision (human-confirmed): Stooq** for Stage 1 daily OHLCV. Free, no API key, stable CSV endpoint, terms permit personal non-commercial use (recorded honestly in `contracts/stooq.yaml`). Alternatives considered: Tiingo (needs key, rate-limited), Alpha Vantage (25 req/day free tier — unusable for a 500-name universe), yfinance (legally murky permitted-use). Revisit only if Stage 1 reconciliation shows quality gaps.

## 2026-07-17 — Theme sourcing

Starter theme + candidates are drawn from the human's `Agents_Economics` research engine (`config/themes.yaml`, `obsidian-brain/Economics/hypotheses|concepts|research`) — human-directed. Stage 0 theme documents are *inputs* to the experiment; every factual claim in them will be re-derived with provenance by the Stage 1 evidence tooling before it can support a decision.

## 2026-07-17 — Stage 1 decisions

**Compose promotion.** `compose.scratch.yaml` → stable `compose.yaml` (named volume `pgdata`, localhost:55432, healthcheck); throwaway test DBs use the `compose.test.yaml` override (tmpfs, port 55433). Localhost-bound → no ufw rule needed.

**Price source: Stooq → Tiingo.** Stooq's CSV endpoint now serves a JavaScript proof-of-work anti-bot challenge to non-browser clients — the plain-HTTP contract assumption failed in practice, and bypassing bot protection is off the table. **Human-confirmed replacement: Tiingo free tier** (`contracts/tiingo.yaml`; `contracts/stooq.yaml` removed, history in git). Tiingo is strictly better on data semantics (explicit raw+adjusted series, splitFactor/divCash fields) ; known scaling cost: the 500-name Stage 3 universe needs the paid tier. `TIINGO_API_KEY` lives in `.env`.

**Transcripts deferred.** EDGAR carries no earnings-call transcripts (third-party/paywalled). Management-emphasis metrics are measured from filings text only (MD&A, 8-K/earnings releases) for the slice. Revisit if emphasis signals prove too sparse.

**FRED key reuse.** `FRED_API_KEY` copied from `Agents_Economics/.env` into this project's `.env` (human-confirmed). The key is passed at request time only and scrubbed from stored `query_params` (`stored_params` mechanism in `data/adapters/core.py`).

**Agents_Economics relationship (human-discussed).** The desk does NOT absorb Agents_Economics now. Economics remains the upstream hypothesis generator; promotions into the desk are tracked via `research_genealogy`. **Absorption trigger:** after the desk passes Gate B (and ideally Gate C), Economics' nightly audit duties can migrate into the desk's milestone-monitoring service (Stage 3); until then the codebases stay separate so untyped narrative assertions never enter the provenance system.

**FRED series for the grid-constraint slice:** `IPUTIL` (Industrial Production: Utilities), `CAPUTLG2211S` (Capacity Utilization: Electric Power Generation/Transmission/Distribution), `INDPRO` (Industrial Production Index). Recorded in `config/experiment.yaml` and the theme doc.

**No price_bars table.** Price observations are derived-on-read from immutably cached Tiingo JSON (`parse_bars`), not stored as rows — avoids a second source of truth for prices in Stage 1. Add a real table deliberately (migration 002 + this log) if Stage 2 analytics need indexed bars.

## 2026-07-17 — Stage 1 slice run 1 lessons

- **Unit-blind figure ratios are a real failure mode.** Run 1 produced GEV `revenue_share = 77.66` (segment revenue extracted in millions, total revenue in billions). Fix: ratios now require identical `figure_unit` on both figures plus plausibility bounds (share ≤ 1, backlog ≤ 20 years); violations raise a classified `INCONSISTENT` data_incident and skip the metric. The extractor prompt pins monetary figures to `USD_millions`. The reviewer had caught the inflation qualitatively — the deterministic layer now catches it structurally.
- **The eligibility gate visibly worked**: FRED vintages ingested at ~13:07 UTC carried `first_eligible_decision_time` = same-day 13:30 UTC session open; the 13:26 UTC run correctly saw zero macro points. Not a bug — the anti-look-ahead guarantee behaving exactly as specified.
- **Reviewer REJECT is a healthy outcome**: thesis v1 (DRAFT) → v2 (REJECTED) with specific challenges and a do-nothing case; genealogy row logged. The desk's first decision was an evidence-insufficient abstention, which the experiment design explicitly rewards.

## 2026-07-17 — Stage 2 decisions (human-confirmed at kickoff)

**Backups: R2/restic → Obsidian sync + Google Drive/rclone.** The original plan (restic → Cloudflare R2) is replaced per STAGE_2_KICKOFF: the Obsidian vault (packets, notes) is offsite-replicated by Obsidian sync; the database gets nightly `pg_dump | gzip` → local rolling dir → `rclone copy` of the sealed dump to Google Drive (API copy of a finished file, never a live-sync of the data dir). Git → private GitHub repo (human-confirmed; offsite code mirror trumps the general GitHub-migration direction for this purpose). CLAUDE.md environment section updated accordingly. Optimal backup architecture (retention, second provider, encryption-at-rest, frequency) is an explicit **deferred decision** re-opened at the pre-live gate.

**`price_bars` table: build it (migration 002).** Stage 2 is the trigger Stage 1 anticipated. Read-through cache only: every row carries `source_doc_hash` referencing the immutable Tiingo document; the rebuild rule is deterministic (per symbol, latest-ingested document wins wholesale, parsed by the same `parse_bars` function the adapter uses); a test proves `TRUNCATE` + rebuild is bit-identical. Never a second source of truth.

**Forced liquidation: `OrderStatus.FORCED_LIQUIDATION` (narrow invariant-6 exception).** The §6 quarantine timeout fallback force-liquidates without human approval by the spec's own deterministic rule. Represented as a system-generated Order in status FORCED_LIQUIDATION referencing the DataIncident (`decision_packet_doc_id` unused; `human_rationale` NULL). This is the only code path that creates an order without the human gate; the compensating control is the `contains_forced_resolution` taint flag on every affected NAV row from the forced fill onward (**taint-forward rule**).

**Ledger conventions.** Lot selection: **FIFO**; a partial close splits the lot (closed portion becomes its own row sharing `opening_trade_id`). Wash-sale *candidate* = repurchase within ±30 calendar days of a realized-loss close. Dividends credit cash on **ex-date** (Tiingo reports `divCash` on ex-date; pay-date modeling deferred). Quarantine window `quarantine_resolution_window_days` is counted in **trading sessions**, not calendar days, so timeouts land deterministically on a session.

**Engine determinism architecture.** `simulate()` is a pure function (no DB/clock/randomness inside `analytics/engine/`; a purity lint test enforces it); replay inputs are an explicit `ReplayManifest` (stored in `simulation_runs`); human quarantine resolutions are HUMAN-provenance assertions and therefore replay *inputs*. Sizing (floats/sklearn permitted) runs at proposal time, upstream of the replay boundary. `equal_weight_sp500_proxy` control uses the RSP ETF as its proxy series.

## 2026-07-17 — Stage 2 build notes

- **Backup wiring:** `ops/backup.sh` (nightly `pg_dump | gzip` → `~/backups/trading-desk/`, 14-day rolling, then `rclone copy` of the sealed file to `gdrive:Backups/Agents_TradingDesk/database`), driven by a **user systemd timer** (`ops/trading-desk-backup.{service,timer}`, 02:30 nightly, `Persistent=true`, linger enabled). `ops/restore_test.sh` restores the newest dump into an isolated throwaway Compose project (`-p tradingdesk-restore`, tmpfs, port 55433) and asserts schema/row sanity — **passed 2026-07-17** (20 tables, 5,893 price_bars, 145 typed assertions). rclone + gh installed to `~/.local/bin` (no sudo).
- **OPEN (human auth pending):** the interactive OAuth steps for the `gdrive` rclone remote and `gh auth login` were deferred by the human at Gate B close. Until then the offsite Drive leg exits 3 ("remote not configured" — loud, not silent) and no GitHub remote exists. Commands are recorded in STATUS.md; everything downstream is wired.
- **Restore-test isolation lesson:** the first restore-test run reused the default Compose project name and recreated the dev DB container (the named volume survived; no data lost). Fixed: the script uses `-p tradingdesk-restore` so backup drills can never touch the dev database.
- **Benchmark symbols:** SPY + RSP ingested via the Tiingo adapter alongside the slice symbols; all four controls run forward on real data (134 sessions) with bit-identical replay.
- **Slippage config:** conservative starter tiers — 10 bps default, 20 bps ≥ 0.40 annualized vol, 35 bps ≥ 0.60. Calibration against observed opens is Stage 3 work.

## 2026-07-17 — Stage 3 decisions (human-confirmed at kickoff)

**Alerts: ntfy.sh.** Private generated topic in `.env` (`NTFY_TOPIC`), never in git or LLM context beyond the local process. Self-hostable on the tailnet later with only a base_url config change.

**Update (same day, human-requested): ntfy is now self-hosted.** Container via `ops/compose.ntfy.yaml` (project `ntfy`, restart unless-stopped, localhost:2586) exposed tailnet-only as `https://YOUR-HOST.YOUR-TAILNET.ts.net:8444` via `tailscale serve` (443/8443 were already in use by other services). `NTFY_UPSTREAM_BASE_URL=https://ntfy.sh` keeps iOS instant push working — only a content-free poll signal transits ntfy.sh; alert content stays on the Framework. Android delivery is fully local. Reachability is gated by tailnet membership; topic name remains the second factor.

**Universe frozen at genesis (2026-07-20): 15 names / 3 themes** — grid ETN GEV HUBB PWR NVT · nuclear CEG VST ETR PEG DUK · housing DHI LEN PHM INVH AMH; `momentum_top_n=10`. Frozen because the universe sits inside `EngineConfig` → config hash → benchmark history; widening after genesis = new experiment id. Research starts grid-only; candidate themes may enter *research* rotation later (config/data, not engine change).

**Offsite backups: RENEWED DEFERRAL (human sign-off at Stage 3 kickoff).** The rclone/Drive and GitHub auth steps remain open through Stage 3; local nightly dumps + passing restore test are the operative backup. Recorded explicitly against Gate C's backup checkbox per the kickoff's deferral clause. Auth commands remain in STATUS.md.

**Live-ledger architecture: genesis replay + prefix verification + incremental persist.** Every run re-simulates EXP-001 from genesis; persisted trades must be a prefix of the replay (compared on seq/symbol/side/qty/price/slippage/tag/session/exit_type/forced); only suffix trades append; previously-persisted lots are UPDATED when later sells close them; NAV/benchmarks/snapshots upsert. Prefix breach → halt + incident + alert; resolution is a HUMAN **bar_pin** assertion (pinned old document overlays sessions ≤ through_session via `bar_pin_assertion_ids` on the manifest). **Fills are historical facts; never restated.** Upstream guards: restatement diff on raw fields before adopting a new Tiingo doc (adj_* free to rescale — dividends legitimately rescale them), completeness gate before replay, Postgres advisory lock around ingest→persist.

**Slippage calibration is report-only during EXP-001.** Tier bps enter historical fills under genesis replay; changing them mid-run rewrites history. Modeled-vs-observed comparison runs as a read-only report; an actual tier change happens only at an experiment boundary.

**CAUSAL_BREAK is staged.** The milestone monitor's LLM only *reads* whether a falsification criterion occurred; human approval of the proposed liquidation is the confirmation event that flips the thesis to INVALIDATED and resolves forecasts (`forecast_resolution_effect`). A rejected read reverts the milestone with rationale. Protects calibration from LLM misreads; quarantine timeout remains the only unapproved order path.

**Schedule:** daily monitor 23:00 ET (post-close, Tiingo composite final; backup timer 02:30 follows it), weekly research Sat 09:00 ET, human approval over the weekend, fills Monday open. Genesis Monday 2026-07-20. Quarantine window remains 5 trading sessions.

## 2026-07-22 — Consolidation: unified theme pipeline + economics absorption (human-confirmed)

The desk and Agents_Economics were consolidated into one pipeline per the
human's consolidation spec. Four decisions the human confirmed explicitly:
full absorption (not loose coupling), drop the universe freeze, decisions via
an extended `ops/approve.py`, and migrate-then-retire the economics outputs.

**Themes are first-class rows (migration 004).** `themes` /`theme_symbols` /
`thesis_daily_status` tables + `theses.theme_id`; `slug` doubles as
`strategy_tag`. Three sources (`AGENT` scout, `ECONOMICS` scout, `HUMAN`)
converge on ONE intake queue with a **DB-enforced hard cap of one accepted
theme per calendar day across all sources** (partial unique index on
`accepted_on`). **Reject is terminal** (theme CLOSED, `user_rejected`);
**UNDECIDED candidates are what roll forward** — the nightly queue roll
(migration 005 `queued_on`; `roll_theme_queue`) defers candidates the human
passed over and resurfaces them Monday, so deciding nothing never kills a
theme and only an explicit reject does. *(Corrected same day at the human's
clarification — the first cut had reject itself deferring.)* A rejected
thesis (or `dead`) likewise CLOSEs the thread; re-entry is only a fresh
proposal.

**Universe freeze RETIRED (supersedes 2026-07-17 "frozen at genesis").**
Membership is now dated, not frozen: `theme_symbols.activation_session` +
`universe_activations`/`basket_activations` in `EngineConfig`
(`data/universe.py`). A symbol enters the momentum universe/basket only from
its activation session onward, so pre-activation benchmark history never
restates — Gate B determinism holds without the freeze. EXP-001 continues
(human choice); benchmark comparability is scoped to "point-in-time expanding
universe". Backfill: all 15 genesis symbols activate 2026-07-20. The cutover
also fixed the same-basket control bug (it held all 15 names instead of the
5-name active-theme basket; the 2 pre-trade sessions of same_basket NAV
restate — daily NAV and the other three controls verified bit-identical).

**Reviewer no longer activates.** `ACTIVATE → REVIEWED`; only the human's
`thesis accept` flips ACTIVE (and builds proposals from that thesis's own
cached packet). Reviewer REJECT stays a quality pre-filter — the theme stays
ACCEPTED and retries next Friday. Reviewer also copies milestones to v2 (they
previously stranded on v1, silencing the monitor for any future ACTIVE thesis).

**Weekly cycle moved Sat 09:00 → Fri 23:45 ET; per-theme deep dives.** One
individual deep dive per accepted theme (never batched), each producing a
`reporting/deepdive/` artifact referenced from the briefing.

**Monitoring never silently quiet.** One `thesis_daily_status` row per ACTIVE
thesis per session, always — NO_CHANGE is a written verdict. The absorbed
economics hypothesis audit runs as a causal-chain integrity read
(INTACT/WEAKENING/BROKEN → NO_CHANGE/WATCH/REVERSAL_SUSPECTED) inside
`ops/milestone_monitor.py`. Post-trade REVERSAL escalates urgently and rides
the existing staged CAUSAL_BREAK path. A missing row renders as MONITOR GAP.

**`dead` is exclusively human.** `ops/approve.py dead <thesis_id>` proposes
TIME_STOP unwinds (order gate confirms; forecasts → UNRESOLVED/MANUAL —
invariant 7 intact); no positions → immediate close. The system never
auto-unwinds or auto-retires; TIME_STOP approval is the confirmation event.

**Economics absorbed (supersedes 2026-07-17 "does NOT absorb… after Gate B" —
deliberate human override).** `research/` module: `candidate_scout` (≤1
candidate/day per lens — ECONOMICS macro RSS+EDGAR trends, AGENT desk
filing-language; DB index enforces the econ cap), `theme_brief` (nightly
narrative per ACTIVE-thesis theme → vault `TradingDesk/research/themes/`),
both running in the daily monitor's new `intake` phase (after `report`, so a
research failure never costs the ledger or briefing input). **LLM stack
(human-specified): Qwen generates, claude-sonnet-5 reviews**
(`research/review_gate.py`, max 2 regenerations with critique fed back;
failures publish nothing silently — rejected briefs carry a REVIEW FAILED
banner, rejected proposals never enter the queue and alert). Anthropic spend
logs to `data/llm_usage.jsonl`; ANTHROPIC_API_KEY copied from the econ .env
(same precedent as the FRED key). Research narrative is never an assertion —
Prime Directive and invariant 5 untouched (deep dives still re-derive
everything with provenance).

**Migration + retirement.** `ops/migrate_economics.py` moved 14 in-flight
vault notes (7 concepts, 7 hypotheses/bets flagged `[in-flight bet]`) into
the queue as backfilled CANDIDATEs — they trickle through the daily accept
cap by design (human choice: no bulk exception). `fleet-economics*` timers
disabled and removed from the hermes fleet generator; Agents_Economics repo
archived with a pointer README; `Economics/` vault folder frozen as archive;
econ `market.db` stays read-only (desk has Tiingo/FRED/Postgres). The daily
briefing's Economics section was removed — the desk's daily report (now with
theme queue, thesis decisions, monitoring lines, fills) is the single feed.

## 2026-07-22 — Post-review hardening (three-agent code review of the consolidation)

A parallel review of the three first-live seams (nightly intake, mid-run
universe activation, Friday deep-dive cycle) found one blocker and several
risks; all fixed same night, 229 tests green:

- **EDGAR ingestion cut over to the DB** (the blocker): `active_theme_symbols`
  read the superseded YAML theme list, so an accepted theme's symbols (the 6
  defense names) would never get filings — Friday's dive would have run on an
  empty evidence packet with no error. Now reads `theme_symbols` like Tiingo;
  unmapped tickers skip with a warning instead of KeyError. Defense filings
  backfilled same night (6 per company cached and eligible).
- **Ingest + intake containment**: Tiingo/EDGAR ingest commit per symbol and
  contain per-symbol failures (one bad ticker no longer discards the whole
  night; failures ntfy loudly). The intake phase catches scout/brief crashes
  (Ollama down, schema-invalid output) as high-priority notifications — the
  ledger and report are already safe by then, and a FAILED daily cycle never
  auto-retries, so research failures must not cost the cycle.
- **Friday visibility**: a reviewer-REJECTED dive now still writes its
  deep-dive artifact (banner + reviewer challenges, no accept footer), the
  weekly notify always fires (including "nothing survived review" and no-op
  Fridays), and the cycle re-renders the daily note afterward so Saturday's
  06:15 briefing shows the new REVIEWED theses. Fixed the FAILED-path phase
  overwrite that wiped per-theme resume markers (duplicate dives on rerun).
- **Theme-scoped research config**: the evidence extractor's preference line
  and segment figure are no longer grid-hardcoded (`segment_revenue_theme`,
  legacy name still read); `fred.ingest_all` also pulls accepted themes'
  `research_config.fred_series`. `directed-energy-procurement` got defense
  emphasis terms + FDEFX (verified against the FRED API).
- **Known accepted risks** (not changed): a missing bar for an active universe
  symbol halts the run by design (no deactivation path — raise with the human
  if a symbol goes permanently dark); the reviewer flagged the same-basket
  restatement as a finding, but it is the documented one-time basket-bug fix
  above, not a defect. The `num_ctx` option passed via Ollama's
  OpenAI-compatible endpoint is likely ignored (server default applies) —
  revisit if long contexts truncate.

## 2026-07-23 — Unified mandatory daily scout (human-directed)

- **Two lenses collapsed into one pass**: the ECONOMICS and AGENT scout
  lenses merge into a single nightly `scout(conn)` whose context combines
  the macro RSS flow (168h), the discovery-config EDGAR terms, and the
  slice emphasis terms. New rows are tagged `AGENT` with
  `source_ref=candidate_scout/unified`; `ECONOMICS` remains as historical
  provenance on backfilled rows only, and the `one_econ_candidate_per_day`
  index is now vestigial (harmless, left in place).
- **The proposal is mandatory — zero is no longer a respectable answer**:
  the human wants exactly one candidate theme per weekday (per session) in
  the queue, regardless of how many prior themes were accepted. The scout
  prompt requires one proposal even on quiet days (stating plainly where
  evidence is thin, so the human can reject); `propose: false` is gone from
  the schema. Every no-theme outcome besides an idempotent same-day re-run
  raises (`ReviewRejected` / `ScoutError` on empty or duplicate slug) and
  notifies at high priority — a missing candidate is a visible failure,
  never a quiet outcome. The acceptance slot (invariant 9) is untouched:
  it caps decisions, never proposals.
- **Human proposals never block the scout**: the idempotency gate filters
  `source <> 'HUMAN'`, so a same-day `theme propose` doesn't consume the
  scout's daily slot.
- **Report wording**: the daily note's empty-queue line now explains that
  the report renders before intake, so the night's proposal lands in the
  next morning's briefing (the old "(no candidates today)" read as if
  generation had been skipped).

## 2026-07-23 — Deep-dive report to research-report grade (human-directed)

- **The Friday deep-dive renders like a sell-side research report, entirely
  from persisted objects**: `reporting/deepdive.py` now rehydrates the full
  dive from Postgres alone (basket JSON, reviewer audit + executive-summary
  JUDGMENT assertions, both forecast versions for the pre-/post-review
  probability diff, claims/metrics/macro assertions) and renders 13 sections
  ending in a packet-style provenance appendix. No analyst/reviewer prompt or
  schema changed — prompt_version is untouched, so this is the same
  experiment. The independent review (challenges, price-narrative check,
  do-nothing case) now renders on EVERY report, not only on rejection, and
  the quarantined momentum/volatility values appear there labeled
  reviewer-only (human-facing display only; invariant 5 governs analyst
  context and basket construction, which never see them).
- **Rehydration is manifest-first, window-closure fallback**: `run_slice`
  writes a COMPUTED `evidence_packet_manifest` assertion (claim/metric/macro
  assertion ids keyed to the surviving thesis version); pre-manifest dives
  fall back to the run-clock timestamp + first-post-packet-JUDGMENT-id
  window. Missing pieces degrade to loud placeholders, never exceptions —
  a render crash inside `research_pass` would fail the cycle after committed
  LLM work.
- **Repair render closes the crash-window gap**: the weekly `report` phase
  backfills any REVIEWED/REJECTED thesis of the week whose deep-dive file is
  missing (idempotent; file-existence check).
- **Draft renders never touch cycle artifacts**: `ops/render_deepdive.py`
  renders any thesis (SELECT-only) to `reporting/output/drafts/` with a
  DRAFT banner for layout review — never the real deepdive/ dir, vault,
  cycle_log, or documents.

## 2026-07-24 — Scout transparency in the briefing (human-directed)

The 2026-07-23 night exposed two gaps: a review-rejected scout proposal left
no trace in the next briefing (queue just read "empty"), and the rejection
alert itself crashed the run (em dash in an ntfy Title header — headers must
be ASCII; `notify()` now sends metadata as UTF-8 query params and its alert
path never raises). The human's direction: the briefing must confirm the
nightly research ran and say what happened, whatever the outcome.

- **`scout_outcomes` (migration 006)**: one row per session — PROPOSED /
  REJECTED (with the reviewer's critique) / ERROR — upserted by the intake
  phase. Operational metadata like `cycle_log`, not provenance, never a
  decision input.
- **Report renders the latest outcome** in the Theme queue section:
  "Nightly scout: ran and proposed `slug` — Title — but the review agent
  rejected it … Reviewer's reason: >…". A stale row renders with its date.
- **Report re-renders after intake.** The pre-intake render stays as the
  crash-safe floor; the final render carries tonight's scout outcome and any
  new candidate. This also fixes a latent lag: a scout-proposed candidate
  previously took TWO mornings to reach the briefing (report wrote before
  intake, so the briefing embedded yesterday's queue).

## 2026-07-25 — Decision packet demoted to DB-only evidence (human-directed)

An output review found the research-report-grade deep dive (2026-07-23) had
become a strict superset of the decision packet: every packet section renders
inside the dive, and both were written per theme, same Friday, to repo and
vault. The human's direction: delete the packet files, stop producing them,
and make the remaining interdependency obvious. The packet's irreplaceable
role was never the file — `cache_packet` already stored the full content in
an immutable `documents` row (invariant 6 order evidence, invariant 3 replay).

- **Packets are DB-only.** `reporting/packet.py` owns the whole lifecycle:
  `render` → `cache` (sha256-deduped `documents` row, `source_name
  'desk_packet'`, `retrieval_url desk://packets/decision-packet-<theme>-<date>.md`)
  → `latest_doc_id`. No packet file is written anywhere; `packet.write` and
  the vault `packets/` mirror are gone. Legacy `file://` rows still match
  `latest_doc_id`'s LIKE pattern; their dangling paths are harmless — the
  content lives in the row.
- **Caching moved into `run_slice`** (returns `(thesis, packet_doc_id)`),
  closing the crash window between a dive's commit and the packet cache that
  the weekly repair pass previously had to tolerate.
- **The deep dive is the sole per-theme human report.** It cross-links the
  evidence row ("documents #N"); the order gate cites the row id; the new
  `ops.approve packet <doc_id> [--out]` prints the exact cached evidence —
  the invariant-6 viewing path now that there is no file to open.
- **Draft renderer deleted** (`ops/render_deepdive.py` + `output/drafts/`,
  superseding the 2026-07-23 "draft renders" note): its layout-review job
  ended with the deep-dive rewrite, and it was a third code path rendering
  the same report. Recoverable from git (`ae15aa8`) if ever needed.
- Existing packet files were deleted from `reporting/output/` and the vault;
  `documents` rows were untouched (immutable, referenced by orders).

## 2026-07-25 — Deep-dive report v2: FT-style narrative + sell-side layout (human-directed)

The human read the first real W30 dives and rejected the presentation: claim
bullets + verbatim-quote sub-bullets are near-duplicates; the report must
read like an FT long read structured like a sell-side note (recommendation
first, stat block, comparison scoreboard, charts/indicators), with citations
as markdown FOOTNOTES, and carry **≥10 pages of body prose (4,500–10,000
words, tables/charts/footnotes excluded)** — thoroughness over brevity.

- **Narrative belongs to the Report Assembler (role 4)** — the constitution's
  "write reports" role. `reporter.narrate()` generates per-section (lead,
  thesis, macro, one per company, valuation, forecasts, risk, monitoring —
  ~10 local qwen calls per dive) and persists ONE JUDGMENT assertion
  `kind='report_narrative'` keyed to the surviving thesis. The renderer stays
  deterministic and LLM-free (repairs/backfills rehydrate from Postgres).
- **Containment, not trust**: `reporting/narrative_guard.py` mechanically
  validates every section — each number must trace to source objects (exact
  restatement or rounding to FEWER significant digits, via a digit-substring
  tier + a rounding-lattice tier), every `[^A###]` marker must be a real
  assertion id of the dive, tickers must be in the basket, and each section
  must clear its word floor (violations become the retry critique, including
  "expand: deepen the analysis of <uncited ids>"). The assembled whole then
  passes the Sonnet gate (invariant-13 pattern; offline = deterministic
  checks only + loud note; a REJECT regenerates only the named sections).
  Validation is containment of the narrator — the underlying facts carry
  their own provenance.
- **Experiment ruling (human)**: the Report Assembler's new prompt is NOT a
  new experiment condition — its output is JUDGMENT-only presentation and
  never feeds a forecast, basket, or order. Analyst/reviewer prompts are
  untouched. (The deferred-ideas note about *analyst*-authored narrative
  stays deferred for exactly that reason.)
- **Layout**: verdict line + StockRover-style stat table first; exposure
  scoreboard (one symbol×metric matrix with 🟢/🟡/🔴 badges and ▰ bars)
  replaces per-company mini-tables; macro table gains sparklines; Mermaid
  xychart blocks for macro series, exposure scores, and forecast revisions
  (render in Obsidian, degrade to code blocks elsewhere — accepted);
  reviewer verdict/notes as Obsidian callouts; provenance appendix is now
  footnote definitions (`[^A1454]: SOURCE_FACT — doc 938: "…"`), uncited
  evidence in a folded callout. Any missing narrative section falls back to
  the old deterministic rendering with a loud warning — the Friday cycle can
  never fail on narrative problems.
- **Backfill**: `ops/backfill_narrative.py <week>` regenerates narrative for
  past dives from rehydrated evidence and rewrites the reports in place; the
  W30 pair was backfilled on ship day.
- **Ship-day iteration findings** (five backfill rounds, each narrowing the
  failure surface — details in the commit messages `1b416a5`…`8bf88fe`):
  the guard corpus must mirror serialize_context EXACTLY (a field shown to
  the narrator but absent from the corpus rejects legitimate restatements);
  truncation counts as rounding-to-fewer-digits; qwen's compound citations
  are normalized; the Sonnet audit got its own rubric (fail only
  fabrication/mischaracterization/unsupported citation) + structured
  failing-section verdicts. **Quarantined price metrics are citable
  reviewer-domain evidence for the narrator** — they already render in the
  report (see above), the reviewer's prose quotes them, and withholding
  their ids made qwen mis-cite backlog assertions; the prompt bans them as
  ranking justification, so invariant 5 (analyst context + basket
  construction) is untouched. **--repair mode converges monotonically**:
  kept sections stay verbatim, only missing ones are generated and only new
  material audited — full re-rolls lost approved sections to fresh dice.
  Final W30 state: both reports complete, all sections Sonnet-approved,
  4,166 / 4,780 body words.

**bar_pin resolution CLI shipped + first use (2026-07-28).** Stage 3 designed
the vendor-restatement resolution (manifest overlay via `bar_pin_assertion_ids`)
but never built the human entry point. Added `ops.approve pin <symbol>
--rationale` — inserts the HUMAN assertion ({doc_hash_old, doc_hash_new,
through_session=max nav_date}), marks the symbol's OPEN REVISION incidents
RESOLVED_HUMAN, and `restatement_guard` now skips pinning when an assertion
accepts the exact candidate doc (adoption goes forward; replay history stays
on old bars ≤ through_session — fills never restate). Covered by
`test_bar_pin_assertion_unpins_and_resolves`. First use: DUK, where Tiingo
dropped the 2026-06-12 div_cash 0.3516→0.0; ledger was empty so adoption was
materially free (human decision, jared, 2026-07-28). Note: the Gate-C test
suite runs against the dev Postgres — an unresolved live restatement leaks
into `pinned_symbols` and fails the guard tests until resolved.

**Scout anti-hallucination overhaul (2026-07-29).** The nightly scout was
0-for-2 with the review gate since outcome logging began (07-27, 07-28 —
both rejected for fabricated tickers/companies/figures and a misread EDGAR
direction), because the mandatory nightly proposal demanded a 4-paragraph
per-ticker decision document while the context supplied only headline titles
and raw EDGAR hit-count JSON — the specificity gap got filled from model
memory. Shipped (plan reviewed with Jared in-session):
- **Deterministic precheck** (`research/proposal_checks.py`, migration 007):
  evidence items carry citation IDs (`[Hn]`/`[En]`) the proposal must
  reference; EDGAR trends render explicit ROSE/DECLINED/FLAT/NO DATA labels
  (a DECLINED term cited with rising language is flagged); proposed tickers
  are validated against a weekly-refreshed Tiingo `symbol_directory`
  (105k tickers, unmetered zip download, zero curation). Precheck failures
  regenerate locally without spending a Sonnet review attempt; exhaustion
  still reaches the reviewer — never a silent drop. `scout_attempts` records
  every PRECHECK/REVIEW event (the readout instrument for ~10 sessions out).
- **US-only symbol rule (human, 2026-07-29)**: scout tickers must be
  NYSE/NASDAQ/AMEX-listed stocks — no foreign listings, no OTC/ADRs. A
  foreign-only pure-play is dropped and the gap noted, never substituted.
- **Automatic identity enrichment**: the ≤6 proposed tickers get Tiingo meta
  name/description cached into the directory (~6 metered calls/night, mostly
  cache hits) and rendered into the review context as a SYMBOL DIRECTORY
  CHECK block — the reviewer audits company identity against authoritative
  data, not parametric memory (kills the ALTR-class wrong-company failure).
- **Grounding enrichment**: RSS context now carries item summaries (400-char
  cap, stdlib HTML strip), not just titles; recently-REJECTED proposals
  (14d) render into context with critiques so the scout stops re-proposing
  the same family (07-27/07-28 were near-identical rare-earth themes); the
  reviewer's scout context_cap rose 12k→40k chars so it can actually verify
  citations (it was auditing against truncated evidence).
- **Conviction + rubric rebalance (human ruling)**: proposals self-declare
  `conviction: low|medium|high`; the new `SCOUT_REVIEW_SYSTEM` makes factual
  grounding the hard bar but explicitly APPROVES an honest low-conviction
  proposal (thin evidence flagged, every claim grounded) — the human makes
  the accept/reject call at `ops.approve`. Honest-thin and fabricated-thick
  previously both rejected, which pressured the model to fabricate.
  Conviction is recorded on scout_outcomes and rendered in the briefing.
- **Experiment ruling (human, 2026-07-29)**: the scout *proposer* model is
  research-layer config, NOT an engine experiment condition (same class as
  the 2026-07-25 Report Assembler ruling — its output is JUDGMENT-only and
  never feeds a forecast, basket, or order). Model switches for the scout
  are allowed but must be tracked here with tag+digest+date.
  `stage1_slice.llm.scout_model_tag` overrides the scout's model only; the
  four engine roles keep the frozen `qwen3:30b-a3b`. **SWAPPED same day
  (2026-07-29, human direction — "no reason to wait"):** scout now runs
  `qwen3.6:35b` (Qwen3.6-35B-A3B, Apr 2026 — same 3B-active MoE class on
  this hardware, materially better instruction-following and long-tail
  knowledge than the Apr-2025 tag), **digest `07d35212591f`**, 23 GB.
  Smoke-verified on-box: valid structured JSON at num_ctx 40960 with correct
  evidence-ID citations. Attribution note: grounding fixes and the model
  swap ship together at the human's call — the `scout_attempts` PRECHECK
  rows still separate deterministic catches from review-quality effects.

**Two-stage scout idea funnel + native Ollama API (2026-07-29 evening, Jared's
design).** Same-day follow-on to the anti-hallucination overhaul after the
first live approval (`maritime-logistics-volatility`). The remaining ceiling
was evidence depth — proposals were written from 400-char RSS summaries and
EDGAR hit-counts. Shipped:
- **Idea funnel** (`research/idea_funnel.py`, migration 008): Stage 1 — one
  local generation sketches THREE distinct ideas from the summary-level
  context (breadth pressure; three different domains required). Stage 2 — a
  GENEROUS local gate (default KEEP; kills only clear duplicates,
  evidence-free, or price-based ideas; deterministic citation validation
  overrides the judge both ways) ranks survivors by evidence specificity +
  domain freshness. Stage 3 — deterministic deep dive for the winner only:
  full article text (cached feed `content:encoded` bodies first — TWZ/USNI/
  Substacks carry complete articles; link fetch with browser UA + redirects
  as fallback; summary as the floor) excerpted via `chunking.relevant_excerpt`
  (4K chars/article, ≤5 articles, 18K total), plus "companies driving this
  trend" parsed from the ALREADY-CACHED EDGAR full-text responses
  (`display_names` carry company+ticker+CIK — zero new API calls). Stage 4 —
  the existing precheck/refinement/review pipeline unchanged, on the
  enriched context (reviewer context_cap 40K→60K chars). **The funnel is
  pure enrichment: any failure degrades to the single-pass pipeline — the
  mandatory nightly proposal never depends on it.** Adds exactly two local
  generations (~5 min); IDEA/IDEA_GATE rows in `scout_attempts` instrument
  it.
- **Native Ollama API (infra ruling):** `agents/llm.py` moved from the
  OpenAI-compat `/v1/chat/completions` shim to native `/api/chat`. The shim
  silently ignored `options.num_ctx` (server ran 32768 regardless of the
  configured 40960 — confirmed via `ollama ps`); the native endpoint honors
  it (verified: CONTEXT 40960 after the switch) and adds schema-constrained
  decoding via `format`. Layer-1 transport change only — same models, same
  prompts, same prompt_version hashes — NOT an experiment condition (same
  class as the 2026-07-25 Report Assembler ruling).
- **Feed pool widened (human choice):** gcaptain (shipping), mining.com
  (materials), fiercepharma (healthcare), modernfarmer (agriculture — agweb
  403s behind a bot wall). All verified 200 + RSS 2.0 at add time; dead
  feeds parse to zero items.
- **RSS items now carry `link` + uncapped `body`** (summary keeps its
  400-char cap so the rendered scout context is unchanged);
  `fetch_and_cache` gained `follow_redirects`.
- Watch item for the first 3 nightlies: IDEA_GATE kill-rate — if the
  "generous" gate kills >1 idea/night as duplicates, loosen its prompt.
- **Human reject frees the session slot (human decision, jared, 2026-07-29):**
  after rejecting `maritime-logistics-volatility` (thin inferential evidence)
  Jared asked for a fresh run the same night. `_candidate_exists_today` now
  ignores themes with `status=CLOSED AND closed_reason=user_rejected` — the
  gate exists to make re-runs idempotent, not to waste a session on a dead
  candidate. Undecided candidates still block (one live proposal per
  session); invariant 9's acceptance cap is untouched. Note: the session's
  scout_outcome row is upserted by the fresh run; the rejected theme's own
  row + HUMAN assertion remain the durable record.

## 2026-07-29 — Momentum scan: operator-only technical vector (human-directed)

Jared asked for a technical momentum evaluation surfacing "pockets" of
momentum (sector/industry/supply-chain upticks) as a new hypothesis vector.
Four human decisions shaped it (2026-07-29):

- **New data source: Wikipedia S&P 500 constituents** (`wikipedia_sp500`,
  `contracts/wikipedia_sp500.yaml`) — weekly forward-only snapshot into
  immutable `documents`, derive-on-read `sp500_constituents` (migration 009).
  CC BY-SA; cached locally, never republished; reference data only, never a
  decision input. Explicitly NOT point-in-time constituent history (the
  anti-scope stands). Chosen over the paid Tiingo Fundamentals add-on.
- **Tiingo stays on the FREE tier** (evaluated Power $30/mo and declined for
  now): the scan universe is ~39 curated sector/industry/theme ETFs
  (`config/experiment.yaml` `scan.pockets`), not 503 single names. Budget
  accounting: requests/day ≈ 30–40 nightly + ≤45 scan ≪ 1000; unique
  symbols/month = 39 fixed ETFs + theme universe (grows ~5/accepted theme)
  + scout meta lookups, tracked against the 500 cap — changing the pocket
  list costs new uniques. The scan runs in its own clock hour (00:30 ET,
  `trading-desk-scan.timer`) for the 50-symbols/hour limit; scan 429s
  degrade gracefully (skip-and-note) while the core desk keeps halt-loudly.
- **The scan is operator-only and QUARANTINED (invariant 5).** Ingestion
  uses `source_name='tiingo_scan'`, keeping scan ETFs out of `price_bars`,
  the restatement guard, Gate B fingerprints, and every engine surface
  (guard tests in `tests/test_price_bars.py` / `tests/test_momentum_scan.py`).
  Output (repo `reporting/output/momentum-scan/` + vault mirror) never
  enters analyst/scout LLM context, `theme_symbols`, or basket construction
  — it exists for the HUMAN to form theses from, and keeping it out of the
  desk preserves the momentum-control comparison. Algorithm: 5d/21d/63d
  returns, cross-sectionally z-scored, composite = mean (pure
  `analytics/scan.py`); prior-scan deltas are RECOMPUTED from the same
  immutable documents truncated at the prior session — no stored scan state.
- **Scan narrator: local Qwen, not Sonnet (human choice).** A Report
  Assembler call (`agents/roles/scan_narrator.py`) writes the report's lead
  over the computed values, contained by `narrative_guard` number-tracing
  (retry-with-critique; guard-exhausted → section dropped, scan never
  blocks). A new, isolated LLM touchpoint with price-derived numbers —
  precedented by the reviewer's price-narrative check; output flows only
  into the operator report, never into any assertion table. Escalating the
  narrator model is a one-line config change (`scan.narrator_model`).
- Note: `config/experiment.yaml`'s file sha256 changes with the new `scan:`
  block; experiment identity (the `frozen:` block + EngineConfig manifest
  hash) is untouched — nothing under `frozen:` or `engine:` moved.
- **Layer-1 bug found & fixed while wiring the narrator (infra ruling):**
  yesterday's native `/api/chat` switch made `format` constrained decoding
  live, and llama.cpp's grammar compiler fails on string `maxLength`
  ("Failed to initialize samplers: failed to parse grammar") — every
  `SectionDraft`/narrative call 400s, which would have broken the FIRST
  Friday deep dive after the switch (2026-07-31). `agents/llm.py` now sends
  `format_schema()` — the schema minus string `maxLength` (list `maxItems`
  kept; the nightly funnel schemas prove those parse). Decoding guidance
  only: Pydantic still validates the full schema, maxLength included, on
  parse. Same class as the native-endpoint ruling — transport change, same
  models/prompts/prompt_version hashes, NOT an experiment condition.

## 2026-07-30 — Three-vendor data architecture (human-directed; plan approved in full)

Jared asked for a thorough Tiingo+Alpaca+Schwab plan covering daily activity
and deep-dive research. Approved decisions: Alpaca key created by Jared;
Schwab re-auth ritual Sunday evening (T-24h reminder Saturday); Friday
Schwab pre-fetch for same-day deep-dive fundamentals; all four phases (A:
Alpaca scan engine, B: Schwab auth+macro tape, C: fundamentals/valuation/
deep-dive market context, D: options sentiment + Friday macro synthesis).
Full plan retained in the session plan file; key rulings:

- **Vendor roles.** Tiingo stays the core desk backbone untouched (mid-Gate-C
  source swap = governance event; its raw+adjusted+splitFactor/divCash shape
  feeds reconciliation). Alpaca (`alpaca_scan`, contracts/alpaca.yaml — DATA
  ONLY, never order routing) is the scan price engine: ~503 S&P members +
  pocket ETFs, multi-symbol bars, explicit adjustment param. Schwab (Phase B+)
  is macro/sentiment/fundamentals enrichment. All new sources are report-only:
  never price_bars, never assertions, never engine/analyst/scout context.
- **EXP-001 freeze.** Engine-role inputs stay byte-identical; static import
  guards test it. EXP-002 wishlist (not built): vol regime as reviewer input,
  computed valuation in analyst context.
- **Phase A shipped 2026-07-30:** `data/adapters/alpaca.py` (deterministic
  chunking, scan_session-tagged pages, AlpacaDark degradation),
  `analytics/scan_internals.py` (pocket internals: median member composite
  z-scored across the full index, breadth, %>50-session avg, new hi/lo,
  cross-sectional dispersion), cross-vendor referee in `data/reconcile.py`
  (`compare_adjusted_closes`/`referee_universe`; Tiingo authoritative;
  classified `VENDOR_MISMATCH` incidents, migration 010) wired into the scan
  with full best-effort degradation (Alpaca dark → ETF-only scan).
- **History-window ruling (deviation from the plan's 380d/252-session
  sketch):** nightly full-window refetch at 380 days × 542 symbols ≈ 16MB/
  night of immutable documents (~5GB/yr) — too heavy. Shipped
  `alpaca.history_days: 130` (covers 63-session momentum + 50-session avg;
  ~3MB/night), `adjustment=all` nightly + `raw` weekly (Friday session), and
  63-session new-extremes for now; Phase B restores TRUE 52-week highs/lows
  from Schwab's quote 52wkHi/Lo fields (direct extract, zero extra bars).
- **Rollout:** shadow week with `scan.price_source: tiingo` (Alpaca ingests +
  referee compares in parallel); after ≥5 clean sessions flip to `alpaca`
  and stop tiingo_scan fetching (path kept as config fallback). Flip is a
  DECISIONS.md entry. GICS note: XLK pocket carries `gics_sector:
  Information Technology` (display name differs).
- **SUPERSEDED 2026-07-30 (same day, human decision): Alpaca is OUT.**
  Alpaca requires full brokerage KYC (SSN/employment) even for a
  never-funded paper account — Jared declined the personal-data price for
  what is functionally a bulk price feed. Tiingo Power ($30/mo) was offered
  and declined again; **Schwab becomes the single-name scan engine in
  Phase B** (Jared's account — zero incremental disclosure): nightly
  `/pricehistory` for ~503 names (~4.5 min at 120 req/min). Accepted
  trade-offs, eyes open: split-adjusted-only bars (slight momentum
  understatement on dividend payers — noted on the report), the whole
  enriched scan shares the 7-day-token dependency (missed Sunday login →
  internals + macro dark until re-auth, never a failed cycle), and a
  community-documented data contract. Referee survives: Schwab closes vs
  Tiingo engine truth over recent windows (where split-adjusted == raw, so
  adjustment methodology stays out of the check). `alpaca.enabled` stays
  false; the adapter/contract/tests are removed when Phase B lands the
  Schwab fetch layer (one rework of the singles phase, not two). Escape
  hatch unchanged: Tiingo Power remains an hour of rewiring if Schwab
  proves flaky or the ritual grates.

## 2026-07-31 — Human idea seeds for the nightly scout (human-directed)

Jared wants to feed his own hypotheses (trigger: today's AI-bubble theme,
drafted out-of-band via an expensive Anthropic deep-research pass he does
not want repeated) into the desk's *standard* pipeline: local Qwen drafts,
Sonnet reviews, the normal queue decides. `ops.approve theme propose`
skips drafting/review entirely, so this is a new research-layer capability
(tracked change, not a new experiment id — engine untouched).

- **Mechanism:** `idea_seeds` queue (migration 011) + `ops.approve idea
  add|list|drop`. The nightly scout consumes the oldest PENDING seed FIFO;
  the seed **replaces the organic idea funnel** that night as the forced
  winning-idea block (`_seed_idea_block`, labeled HUMAN-SEEDED with
  explicit grounding instructions — cite [Hn]/[En] from the same context;
  thin support → honest low conviction). Draft → precheck → Sonnet review
  → `propose_theme` run unchanged; one proposal, one Sonnet call per night
  preserved. Nightly-only by design (both human choices 2026-07-31); no
  on-demand run path.
- **Lifecycle:** CONSUMED on terminal outcome (PROPOSED or REJECTED —
  written just before return/raise so intake's existing commit
  choreography persists it); a crash (ERROR path) rolls the consumption
  back, so the seed stays PENDING and retries the next night — the
  rollback IS the retry mechanism. Accepted trade-off: a persistent
  review-gate infrastructure failure surfaces as a rejection and consumes
  the seed (loudly notified; recoverable with one `idea add`).
- **Provenance:** queue/cancel write HUMAN assertions (invariant 1). The
  resulting theme stays `source=AGENT` (invariant 13 — the agent authored
  the proposal; the human supplied only the hypothesis), with
  `source_ref=candidate_scout/human-seed:<id>` and `research_config`
  carrying `seeded`/`seed_id`, which also keeps `_candidate_exists_today`'s
  idempotency guard intact. `scout_attempts` grows a SEED stage; the
  briefing's scout line and ntfy alerts label seeded nights.

## 2026-08-01 — External research packets (theme amend) (human-directed)

Jared will recurringly develop a theme's thesis outside the desk with
multiple frontier LLMs (a "research packet" — e.g. a redo of a
reviewer-rejected deep dive) and wants that work injected as the theme's
go-forward frame. First instance: the AI-capex-bubble packet
(`docs/themes/theme-ai-capex-bubble.md`), which reframed thesis #1478's
rejected energy/supply-chain chain as a revenue-timing-vs-debt-service gap.

- **The injection channel is `ops.approve theme amend` and nothing else.**
  HUMAN-provenance amendment of an open theme's research layer: description,
  per-theme `emphasis_terms` / `fred_series` (each replaces the per-theme
  list), and add-only symbols (next-session activation, same rule as accept
  — point-in-time membership never restates). Guardrails: CLOSED themes and
  themes with an ACTIVE thesis are not amendable. Every amend logs a HUMAN
  assertion with before-values and rationale.
- **The packet itself NEVER enters the evidence stream.** EXP-001 freeze:
  the four LLM roles read only desk-fetched documents (EDGAR/RSS/Tiingo/
  FRED). The desk must re-derive the thesis from primary evidence; the
  packet steers *which* evidence gets collected (config) and arms the human
  at `thesis accept` (comparison frame). Amending research config of a theme
  with no surviving thesis is research-layer change (scout-model-swap
  precedent), not a new experiment id.
- **Packet home:** `docs/themes/theme-<slug>.md` with a provenance header
  (what it is, when injected, what changed, the human-only monitoring
  checklist for indicators the desk has no data source for).
- **Why the W31 dive was mis-instrumented:** the human-proposed theme's
  `research_config` held only symbols, so the dive fell back to grid-era
  slice defaults — industrial FRED series (IPUTIL/CAPUTLG2211S/INDPRO) and
  grid/electrical emphasis terms. That's why the macro backdrop discussed
  factory utilization and AVGO's emphasis-driven exposure scored 0.17.
  Amend fixed both: credit-spread series (BAMLH0A0HYM2 / BAMLC0A4CBBB /
  BAMLH0A3HYC, all verified live) + financing-vocabulary emphasis terms;
  OWL added as the off-balance-sheet-channel instrument. ARCC/OBDC stay
  (near-zero scores are informative; OBDC doubles as a private-credit
  stress gauge).
- **Term-list gotcha for future amends:** `emphasis_count` is substring
  matching — never use a bare term that embeds in a longer common word
  (`lease` matches "release"); prefer phrases (`operating lease`,
  `lease commitment`).

## 2026-08-07 — Phase B shipped: Schwab auth lifecycle, single-name engine, macro tape

Jared's Schwab developer app was created (product access approved 8/7; app
key/secret held in `.env` only — never in git or LLM context). Built per the
approved plan + the 2026-07-30 SUPERSEDED note (Schwab replaces Alpaca as
the single-name engine); the Alpaca adapter/contract/tests are REMOVED
(git history retains them).

- **Auth lifecycle** (`data/adapters/schwab_auth.py`, `ops/schwab_auth.py`):
  token file at `SCHWAB_TOKEN_PATH` (chmod 600, outside repo/vault/pg_dump/
  LLM context); access token auto-refreshes; the 7-day refresh clock is
  fixed at login and NEVER extended by refreshes. `login` = the Sunday
  ritual (~90s, paste-the-redirect flow); `status` = hours left.
  `check_freshness` runs at the top of the scan job: one deduped ntfy
  `high` inside the 24h window (cycle_log event claim keyed to the token's
  issue stamp). Missing/expired/rejected token → SchwabDark → report
  sections render "Schwab dark since …"; cycles always COMPLETE.
- **Single-name engine** (`contracts/schwab.yaml`, `data/adapters/schwab.py`):
  nightly `/pricehistory` for ~503 constituents (throttled 2/s ≈ 4.5 min,
  130-day window, scan_session-tagged immutable documents), lighting up the
  Phase A pocket-internals section. Split-adjusted-only caveat is a
  standing report footnote.
- **Referee reworked** (`data/reconcile.py`): vendor-neutral
  `referee_universe(candidate_closes=...)` comparing Tiingo RAW closes vs
  Schwab candle closes; symbols with an in-window split (price_bars.
  split_factor != 1) are EXCLUDED and reported — adjustment methodology
  can never fire a false VENDOR_MISMATCH.
- **Macro tape** (`analytics/regime.py`, scan report "Macro tape" block):
  batch quotes for $SPX/$DJI/$VIX//ES//CL//GC/EUR-USD; $VIX 10y history
  (weekly, freshness-gated) → level percentile → regime label (config
  bands); $SPX movers; risk-on/off composite = None-tolerant weighted mean
  of vix/breadth/%>50d component scores (put/call joins in Phase D).
  Narrator guard corpus extended with tape numbers + $-normalized symbols.
- All Schwab phases are best-effort: dark or failed → notes, never a
  FAILED cycle; the Tiingo ETF scan is untouched. `schwab.enabled: false`
  until the first successful login.

## 2026-08-07 — Phase C+D shipped: fundamentals/valuation layer, options sentiment, weekly macro synthesis

Phases C and D of the two-vendor plan, built the day Schwab went live.

- **Phase C.** `analytics/market_context.py` (quarantined; deliberately
  separate from analyst-permitted `valuation.py` — 52-week/positioning
  data cannot live there): ValuationSnapshot (vendor-PE cross-checked
  against price/EPS, 52wk range position, peer-PE percentile), SI
  crowding. Deep dives gain a deterministic reviewer-domain **Market
  context** section (render-time derive-on-read, zero role-prompt
  changes); theme briefs gain valuation/positioning context lines
  (research-layer tracked switch, Sonnet gate unchanged). Friday 22:45 ET
  pre-fetch timer (enabled) + Saturday full-universe fundamentals refresh.
  **Live findings:** the fundamentals endpoint IS batchable (102 symbols /
  3 documents); Schwab's `shortIntToFloat`/`shortIntDayToCover` are
  **vendor zeros** — mapped to None (absence, never fake data), crowding
  abstains with a note. Deferred idea: FINRA's free twice-monthly short
  interest files as a real SI source.
- **Phase D.** Nightly SPY option chain (strike_count 20, ≤60 DTE) +
  Friday pocket-ETF chains → put/call (volume + OI), ATM IV, IV term
  slope (pure chain math in market_context.py; vendor -999/0 IVs → None).
  Put/call percentile accumulates over nightly chains (min 20 obs) and
  joins the risk-on/off composite as the 4th component (weights
  rebalanced .4/.3/.15/.15). Scan report gains **Crowding & sentiment**.
  First live chain: 720 contracts, put/call 0.84, ATM IV 13.6, slope
  +1.5pt.
- **Weekly macro synthesis** (`research/macro_synthesis.py`, migration 011
  `'macro_synth'` cycle type): Saturday scan runs write
  `research/macro/<week>.md` from a deterministic digest of the week's
  scan reports (narrated Summaries stripped — the synthesis reads data,
  not prose); **Qwen generates, Sonnet reviews** (invariant 13), REVIEW
  FAILED banner path, failure notifies + is re-runnable by hand; kept
  entirely outside ops/weekly_cycle.py (Gate C untouched).

## 2026-08-07 — Deep-dive panels + HTML companion with ntfy delivery (human-directed)

Jared reviewed two StockRover stock reports and a sell-side research
report against the desk's weekly deep dive and approved the full
alignment build ("yes go for it all"), plus tap-to-open delivery: "I'd
like the HTML file pushed on ntfy so that I can view it like the read
along daily briefing delivery."

- **Fundamentals parse-out** (`FundamentalsSnap` +24 fields): the cached
  `schwab_fundamentals` documents always contained ~3x more than we
  parsed — margins (TTM), ROE/ROA/ROI, current/quick ratio, D/E ratios,
  book value, P/S, P/CF, rev/EPS change, full dividend schedule, shares
  out, avg volume. Pure derive-on-read: old documents light up too, zero
  new API calls. The 0-is-absent rule (shortInt precedent) extends to
  every panel field; `interestCoverage`, `divGrowthRate3Year`,
  `epsChangeYear` confirmed all-zero vendor stubs and left unparsed.
- **Market context panels** (deep dive §5, still deterministic/
  quarantined, invariant 5): Snapshot (52wk range gauges), Valuation
  (P/E percentile vs GICS sector AND vs full S&P batch via new
  `schwab.universe_fundamentals` — walks batches newest-first for ≥300-
  name coverage so the Friday theme-scoped prefetch doesn't shrink the
  peer set), Profitability, Growth, Financial strength, Dividends
  (payout ratio + next ex/pay dates), Returns & risk (1M/3M returns +
  max drawdown + annualized vol from the nightly singles window, with
  an S&P-median benchmark row), and **Warnings** — StockRover-style
  deterministic rules (declining/decelerating sales, declining EPS,
  negative EPS, stretched payout ≥90%, top-decile P/E, near 52wk low,
  days-to-cover) in `analytics.market_context.market_warnings`. Each
  panel degrades independently; sector percentiles wait for the first
  full-universe Saturday batch.
- **HTML companion** (`reporting/deepdive_html.py`, new dep
  `markdown`): the vault MD stays the artifact of record (Obsidian
  wikilinks/footnotes/mermaid); the SAME rendered markdown becomes one
  self-contained HTML page — no CDN, no JS; our own mermaid xychart
  blocks are re-parsed into inline SVG (unknown mermaid degrades to
  <pre>), Obsidian callouts become styled blocks, footnotes resolve.
  Written atomically to `reporting/output/deepdive-html/` (tailscale-
  served at `/desk-reports`), config `reporting.deepdive_html`.
- **Delivery**: `ops.alerts.notify` gains `click=`; `deepdive.write`
  publishes the companion and pushes "Deep dive ready" with tap-to-open
  (best-effort — an HTML/push failure never fails the dive or weekly
  cycle). ONE-TIME manual step (needs root): `sudo tailscale serve --bg
  --set-path=/desk-reports /home/jared/projects/Agents_TradingDesk/reporting/output/deepdive-html`.
- Not feasible from Schwab (recorded so nobody hunts): analyst
  consensus/estimates/surprises/next-earnings (no endpoint), EV/EBITDA
  & DCF (no debt/cash/EBITDA line items), 5y seasonality (history
  volume). Valuation/margin TREND tables unlock as weekly fundamentals
  snapshots accumulate (footnoted on the report).

- **Dynamic narrative word floor** (same day, Jared-directed after
  reviewing the TEST-W32 degraded-rendering banner): the render-side
  `BODY_WORDS_TARGET = 4500` was implicitly a 7-name-basket shape and
  double-counted audit drops (it re-flagged dropped sections' missing
  words as thin prose). Replaced by `_narrative_words_floor`: sum of
  `narrative_guard.SECTION_TARGETS` minimums over the sections PRESENT
  in the narrative (company floor repeats per surviving name). Render-
  side only — generation prompts, guard, and prompt_version untouched.

## 2026-08-07 — Scout scale-up: conviction loop, intraday watch, wider evidence (human-directed)

Jared's directive: make the nightly scout produce stronger, more varied,
higher-confidence ideas. Four phases, each independently shippable; all
human-confirmed 2026-08-07.

- **Phase 1 — conviction-seeking review loop** (`research/review_gate.py
  generate_with_conviction_review`, migration 012): the Sonnet gate emits
  `ConvictionVerdict{approve, conviction, critique}` — the reviewer assesses
  conviction ITSELF, never trusting Qwen's self-label. Up to **6 turns**
  seeking approved >= medium. Approved-LOW drafts bank as the fallback
  (first one wins — later turns drift speculative) while `improve_feedback`
  offers the funnel's runner-up ideas as alternatives; rejections regenerate
  with the critique as before. Exhaustion (or a gate infrastructure failure
  mid-loop) publishes the banked draft labeled `published_as_fallback` —
  one candidate per session (invariant 9) is preserved; an approved draft
  is never discarded (invariant 13 extension). Per-turn reviewer conviction
  recorded in `scout_attempts.review_conviction`; outcome carries
  `review_conviction` + `fallback` into the briefing and ntfy. Review calls
  now cache the stable evidence context (1h-TTL breakpoint; the per-turn
  symbol-identity tail lives outside the cached block) — worst-case ~6
  Sonnet calls/night ≈ $0.45 uncached, materially less with cache hits;
  expected ~$3–5/mo. `data/llm_usage.jsonl` now logs cache tokens and
  prices them (2x write for 1h TTL, 0.1x read).
- **Phase 2 — context/quality upgrades**: FRED deltas as `[Fn]` evidence,
  citation-prefix registry, coverage-balance hint, advisory evidence-
  strength precheck, RSS broadening with per-sector sampling.
- **Phase 3 — intraday Qwen watch** (migration 013, `research/
  intraday_watch.py`, `ops/intraday_scout.py`, `trading-desk-intraday.timer`
  at 07/11/15/19 ET, 7 days/week): local-only funnel batches accumulate
  scored idea sketches into `idea_sketches`; the 23:00 scout gates the
  combined slate (fresh ideas + staged best-of-day, weekend batches feed
  Monday). Zero Anthropic spend intraday; nothing publishes without the
  nightly Sonnet gate (invariant 13 intact).
- **Phase 4 — new evidence sources**: EDGAR 8-K material-event scan `[Kn]`,
  USAspending.gov contract awards `[Un]` (POST support added to
  `fetch_and_cache`, body hashed into the content address), and a
  human-gated dynamic EDGAR-term registry (migration 014, `ops.approve
  terms` CLI). ClinicalTrials/Form 4/GDELT deferred. `futures_watch` stays
  UNWIRED from the scout — price-structure signal, barred by invariant 5.

## 2026-08-07 — Scale-up review plan: revisit ~2026-08-21 (human-directed)

Jared's rulings after the scale-up shipped: **no additional evidence
sources** (ClinicalTrials/Form 4/GDELT stay deferred — "diseconomies of
scale"; the bottleneck is selection quality, not evidence supply), invariant
5 reaffirmed, and the pre-scale-up queue was cleared (all 5 outstanding
AGENT proposals terminally rejected 2026-08-07 so fresh candidates come
from the new pipeline only — note they occupy the 14-day recently-rejected
block until ~08-21).

**Two-week readout (~2026-08-21), in one sitting:**
1. **Turns-to-medium + fallback rate** (briefing instrument line; per-turn
   detail in `scout_attempts.review_conviction`). High turns + high fallback
   with the SAME theme resubmitted across turns = tune the seek-stronger
   feedback prompt, not the budget.
2. **Conviction calibration**: reviewer conviction vs Jared's accept rate
   (~10 proposals in). If low-conviction fallbacks get accepted as often as
   mediums, the conviction bar is theater — simplify back.
3. **Citation-mix readout** (build then if wanted): which evidence classes
   ([Hn]/[En]/[Kn]/[Un]/[Fn]/[Sn]) appear in accepted vs rejected themes'
   evidence_points — data already stored. Sections that never earn a cite
   in an accepted theme get PRUNED (the anti-scale lever).
4. **Intraday sketch quality**: near-duplicate sketches across the 4 daily
   batches (title-slug dedup is best-effort). Crowded/repetitive staged
   block → drop to 2 batches/day.
5. **Friday congestion**: daily monitor + weekly deep dives + a possible
   6-turn scout share the GPU 22:45-00:30; stagger before optimizing.
6. **Human-rejection bar scope** (Jared's concern, 2026-08-07; wait-and-see
   ruling — no change during the evaluation window). Mechanics today: a
   human `theme reject` hard-bars only the exact SLUG (scout errors on
   reuse); the soft bar is the theme FAMILY — "same industry exposure AND
   same causal arc" per the scout/gate/review prompts — so rejecting one
   drone proposal does NOT bar the drone domain (proof: three distinct
   shipping themes coexisted in the queue). Two soft-edge problems anyway:
   (a) ASYMMETRY — Sonnet-rejected proposals carry an explicit "unless you
   cite materially NEW evidence" escape, but human-rejected themes render
   in EXISTING THEMES under a flat "do NOT re-propose", with no escape —
   backwards, since Jared's rejects are often "not now/not this framing";
   (b) CHILLING EFFECT — CLOSED themes (22 and growing) render identically
   to live coverage with no status/date and never expire, so the scout
   probabilistically over-avoids any domain with accumulated rejections.
   **Proposed fix (~20 min, ship at/after the readout):** render closed
   themes in their own labeled subsection — "PREVIOUSLY REJECTED THEMES
   (closed <date>)" — carrying the same materially-new-evidence escape
   clause, leaving only genuinely HELD themes under the hard do-not-overlap
   instruction (`existing_coverage`/`build_context` + test updates).
   Interim escape hatch if a rejected family deserves a re-look sooner:
   `ops.approve idea add` seeds it explicitly through drafting + review.

**Next-build candidate (Jared's favorite, build first if the readout is
healthy): human decision-history feedback loop** — a scout context block
carrying Jared's own ops.approve accept/reject decisions with rationales
(the desk's densest signal; currently only SONNET's rejections feed back).
Zero new data, zero API cost, compounds with every decision. Second:
the citation-mix readout above.

## 2026-11-01 — AI-bubble exit monitor (human-directed)

Jared wants a personal "when do I de-risk?" dashboard for his AI-bubble
view (plan + indicator map: `docs/themes/monitor-ai-bubble-exit.md`),
running on the Framework and readable in the terminal. Built as an
**operator-only, quarantined** module beside the momentum scan — it is the
human's portfolio tool, not desk evidence, and nothing in it reaches a
basket, an LLM role, or the engine (invariant 5).

- **No LLM anywhere.** Signals, link statuses, and the stage are pure
  Python (`analytics/bubble_monitor.py`); thresholds are config
  (`bubble_monitor:` in experiment.yaml), marked INITIAL human-tunable
  judgments. The stage (0 WATCH / 1 TRIM / 2 DEFEND / 3 OUT) is the output
  of the plan's pre-committed rule; the decision stays human.
- **Data:** FRED (HY/IG OAS, NFCI, real/nominal 10y, USD/JPY) via the
  existing adapter; Schwab 1-year daily histories for ~20 symbols via new
  `schwab.ingest_tagged_history` / `latest_tagged_history` (`purpose`
  stored-param tag, LIMIT-1 reads — the existing `latest_index_history`
  loads every cached doc and would grow unbounded nightly). Every response
  is an immutable `documents` row (invariant 4).
- **Human half:** links with no automated feed (B capital, C capex,
  G monetization, H accounting; E partly) are scored by the human via
  `ops.bubble_monitor score` (append-only `bubble_human_scores`, HUMAN
  provenance, rationale required). Scores older than 35 days render STALE
  and stop counting; an unscored link renders UNSCORED loudly — never
  silently GREEN (same spirit as MONITOR GAP). A human GREEN never masks
  an automated RED (link = worst of both). Hard reds (`bubble_hard_reds`,
  config key list) are raised/cleared only by the human.
- **Ops:** `ops/bubble_monitor.py run` (timer Tue–Sat 01:15 ET, after the
  00:30 scan's Schwab window; ~20 extra Schwab calls) → upserts one
  `bubble_runs` row per session (idempotent) → vault note
  `TradingDesk/reports/bubble-monitor/<session>.md` → ntfy only when the
  stage moves (high when up). `show` is cache-only (no network) for the
  terminal. Dark vendor → NO_DATA + gap note, never a failed run.
- **Migration 015** (raw-SQL operator tables, outside TABLE_MODELS like
  `edgar_term_registry`).
- **Narrative half** lives in Agents_News_Trackers (4 weekly topics:
  ai-financing-credit, ai-datacenter-buildout, ai-accounting-quality,
  ai-monetization).
- **Deferred (not built):** free GPU-price feeds (Vast.ai hourly public
  feed, Azure Retail Prices API incl. reservation prices) — formats could
  not be verified from the build sandbox, so verify on the Framework
  first; weekly cited web digest of public sources (Proskauer/Fitch
  defaults, Silicon Data blog, DC-ABS deals) — an LLM collation, so it
  would follow invariant 13 (Qwen drafts / Sonnet reviews) and stay
  read-and-verify, never a scorecard input; a Daily Briefing section
  (Agents_DailyBriefing change); Census BTOS / TSMC monthly / FINRA margin
  debt feeds; extra option chains (NVDA/SMH/CRWV/ORCL).

## 2026-11-02 — AI-bubble monitor: risk score, dashboard, filing feeds (human-directed)

Jared asked for a score, action, supporting data and trends in the terminal.
Rebuilt on the Framework after the first cut (2026-11-01) had only run on
synthetic data. Supersedes that entry where they differ.

- **Tiingo replaces Schwab as the monitor's price source.** The Schwab refresh
  token expired 2026-09-28 and nobody noticed for five weeks, so a dashboard
  that needs the Sunday ritual is not a dashboard. Reuses tonight's
  daily/scan documents, fetches only what they lack, under `tiingo_scan`.
  `stale_gaps` renders any dead daily feed loudly; ≥5 gaps pushes ntfy.
- **New feeds** (`contracts/bubble_feeds.yaml`): SEC XBRL concepts, Azure
  retail prices, FINRA margin debt, Census BTOS. Links C, G and part of H are
  now automated. TSMC refuses automated requests (403); not built.
- **Vast.ai is display-only.** Its license bars "use in any index, benchmark,
  or derivative product" without a data license, so it is shown with
  attribution, never scored, never in `documents`. A test enforces this.
- **Score vs stage.** The 0-100 score is a gauge; the stage rule alone sets
  the action. Score = weighted link scores, renormalized over scored links,
  coverage always shown; hard reds floor it.
- **Trend = point-in-time replay**, not stored history: signals, stage and
  score recomputed per session from cached series and dated human rows.
  Filing-derived points are dated by FILED date. FRED uses the latest vintage
  (small, accepted look-ahead on a personal dashboard).
- **Three corrections from auditing the first live run**, which read
  "stage 2, score 70": (1) backlog "off peak" was a base effect (Oracle's 2025
  jump lapping, 204% → 89%), now graded on the growth level; (2) capex/revenue,
  capex/depreciation and margin-debt growth are build-up gauges, capped at
  YELLOW (`max_status`) so a high level cannot trigger a stage; (3) the raw
  stage flipped 26 times in 260 sessions, so the held stage requires 5 sessions
  to rise and 10 to fall (`held_stages`); hard reds apply at once. A raw reading
  above the held stage renders as PENDING.
- **Action means a recommendation.** Nothing here can place an order; Schwab
  stays data-only. `tranche_pct` is null until the human sets it.
- All thresholds and weights remain uncalibrated judgments: one cycle of real
  data does not validate them, and there is no bust in the replay window.
- Open: GPU reserved rates beyond Azure's list price, ABS/CDS levels, private
  credit default indices, link B (human-scored); weekly web digest not built.

## 2026-11-02 — AI-bubble board on the TRMNL e-ink display (human-directed)

"Published to my terminal" meant the TRMNL display, not a shell; the CLI
dashboard stays as the detail view. Same pattern as Agents_Cronometer: nightly
webhook push of merge variables to its own Private Plugin, markup in
`reporting/trmnl/bubble.liquid.html`, dormant until `BUBBLE_TRMNL_UUID` is set.
Plain-div bars, no JS or CDN chart. A failed push is a gap note, never a failed
run. The health plugin is untouched; the board needs its own plugin.

## 2026-11-03 — Link B off the board until automated (human-directed)

The board and score carry only links with automated feeds. B (Capital into
AI) had no feed and waited on a human rating, so it is dropped from
`bubble_monitor.score.weights`; the active chain is whatever that map lists.
Its human scores stay in the DB but are not read and `score B` is refused.
Re-add B with a weight once it has an automated signal.

## Deferred ideas (noted, not built)

- **Analyst-authored narrative report sections** (industry backdrop, per-name
  bull/bear cases, catalysts) — requires extending `AnalystOutput` + the
  analyst system prompt, i.e. a new prompt_version = a new experiment
  condition. Revisit deliberately, not as a report tweak. The 2026-07-25
  Report-Assembler narrative does NOT cover this: role 4 restates verified
  objects; role 2 authoring new analysis remains deferred. (2026-07-23)
