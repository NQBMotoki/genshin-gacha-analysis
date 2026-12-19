---
description: Project-wide architecture, conventions, commands, and constraints for genshin-gacha-analysis (gga).
---

# AGENTS.md — `genshin-gacha-analysis`

## 1. Project Overview

**`genshin-gacha-analysis` (CLI: `gga`)** is a Genshin Impact team-building and gacha investment analysis tool delivering a **CLI computation core + self-contained interactive HTML reports** (embedded ECharts, offline-ready), Markdown summaries, and CSV/JSON outputs.

Use `docs/local/implementation_plan.md` as the canonical plan when present. The outer repository ignores `docs/local/`, an independent private checkout for plans, reviews and release records. On fresh clones, follow the milestone summary in [README.md](README.md).

Core capabilities:
1. **Generic Team Analysis Engine**: Analyze any 4-character Genshin team (via `gga import-gcsim`, `gga init-team`, or YAML templates). Never hardcode specific characters or teams into core logic. Four frontier teams (月感电 / 月结晶 / 星超导 / 星扩散) serve strictly as YAML calibration benchmarks.
2. **Dual-Track Simulation Routing**: Route automatically between `Verified` (`gcsim` Go CLI Monte Carlo) and `Analytical` (surrogate engine backed by `AnimeGameData` + KQM rules) using `data/capabilities.json`.
3. **Dual Cost Metrics**: Evaluate both **Community Discrete Gold** (integer cost) and **Exact Expected Pulls** (Markov chain expected pulls + 90th percentile), plus **Incremental Box Cost** when a user provides a `GOOD` JSON file.
4. **Personal Box & Real Artifact Optimization**: Parse Genshin Optimizer `GOOD` JSON and optimize real artifact loadouts per investment state alongside the standard KQMS baseline.
5. **One-Click Incremental Data Sync (`gga sync`)**: Sync `genshin-db`, sparse `AnimeGameData`, and `gcsim` releases with manifest tracking, capability probing, and fine-grained cache invalidation.

## 2. Tech Stack & Local Environment

- **OS / Shell**: Windows (PowerShell). Normalize source/config files to UTF-8 and LF (`.gitattributes`).
- **Python**: Python 3.11+. Prefer `uv` for virtual environments, dependency resolution, and running commands (`uv run ...`).
- **Core Python Libraries**: `typer`, `rich`, `pydantic` (v2), `numpy`, `scipy`, `pandas`, `pymoo`, `duckdb` (or `sqlite3`), `jinja2`, `pyyaml`.
- **Node.js ETL Bridge**: Node.js used only during `gga sync` via `scripts/export_genshin_db.mjs` to export structured metadata from `genshin-db`.
- **External Simulator**: `gcsim` official Go CLI binary invoked via subprocess pool.

## 3. Target Repository Layout

Read the current stage from the plan overview when available. Implement modules strictly according to the phased milestones outlined in README.md and detailed in the local plan when available:

```text
genshin-gacha-analysis/
├── AGENTS.md                        # Root agent instructions (this file)
├── .agents/                         # Antigravity / agent workspace rules & skills
├── docs/local/implementation_plan.md # Local living plan and milestone evidence
├── pyproject.toml                   # [M0] Package metadata & `gga` CLI entry point
├── config.toml                      # [M0–M3] Default cost rules, mirror/proxy, concurrency
├── data/
│   ├── manifest.json                # [M2] Upstream version / commit SHA snapshots
│   ├── capabilities.json            # [M0/M2] Local then probed local gcsim support matrix
│   ├── registry/                    # [M2] Unified Entity Registry (zh/en/gcsim/GOOD/id)
│   ├── raw/                         # [Gitignored] Synced raw upstream dumps
│   ├── cache/                       # [Gitignored] DuckDB / SQLite simulation cache
│   └── teams/
│       ├── benchmarks/              # [M0/M2] Stable baseline and 4 frontier calibration benchmark YAMLs
│       └── custom/                  # [M2] User-imported or custom team YAMLs
├── src/gga/
│   ├── cli.py                       # [M0+] Typer CLI (`sync`, `analyze`, `compare`, `import-gcsim`, `init-team`)
│   ├── sync/                        # [M2] `manager.py`, `genshin_db.py`, `anime_data.py`, `gcsim_updater.py`
│   ├── core/                        # [M0–M5] `cost_model.py`, `gcsim_runner.py`, `surrogate.py`, `kqms_validator.py`, `optimizer.py`, `pareto.py`
│   ├── box/                         # [M4] `good_importer.py`, `artifact_optimizer.py`
│   └── report/                      # [M1–M2] `html_builder.py`, `md_builder.py`, `templates/`
├── scripts/
│   └── export_genshin_db.mjs        # [M2] Node bridge for genshin-db export
└── tests/                           # [M0+] Unit, math calibration, and benchmark regression tests
```

## 4. Standard Commands (Once M0 Is Scaffolded)

Update this section whenever `pyproject.toml` or tooling changes:

- **Sync Python env**: `uv sync`
- **Run CLI**: `uv run gga --help`
- **Run tests**: `uv run pytest`
- **Lint & format**: `uv run ruff check .` and `uv run ruff format --check .`
- **Type check** (if configured): `uv run mypy src` or `uv run pyright`

## 5. Engineering Standards & Working Rules

1. **Follow Milestones Cleanly**: Do not introduce premature Web server/frontend frameworks (M6 is explicitly optional and deferred). Keep the CLI + single-file HTML report self-contained and offline-capable.
2. **Strong Typing & Validation**: Use full Python type annotations and Pydantic v2 schemas for all config files (`config.toml`, team YAMLs, `manifest.json`, `capabilities.json`, `GOOD` payloads, and simulation results).
3. **Deterministic & Testable Math**:
   - Pin random seeds where possible and separate pure mathematical modules (`cost_model`, `pareto`, `surrogate`, `artifact_optimizer`) from I/O and subprocess orchestration (`gcsim_runner`, `sync`).
   - Add unit tests for every mathematical invariant (Markov-chain pull distributions, Pareto dominance, upper convex hull, Kneedle knee detection, artifact Pareto pruning).
4. **Windows & Cross-Platform Safety**:
   - Use `pathlib.Path` everywhere; never hardcode path separators or POSIX-only shell assumptions.
   - Always pass explicit `encoding="utf-8"` when reading/writing JSON, YAML, HTML, or Markdown files.
   - Handle subprocess execution (`gcsim.exe`, `node`) via argument lists (no `shell=True`), with timeouts and clear error surfacing.
5. **Repo Hygiene & Privacy**:
   - Never commit `data/raw/`, `data/cache/`, downloaded `gcsim` binaries (`*.exe`), generated reports under `reports/`, local proxy/token configs (`config.local.toml`, `.env`), or real personal `GOOD` inventory files (`*.good.json`, `my_box.json`, `my_inventory.json`).
   - Synthetic test fixtures for `GOOD` JSON belong in `tests/fixtures/` using anonymized sample data.
6. **Git Discipline**:
   - Default branch is `main`.
   - Use concise Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`).
   - Keep `AGENTS.md` and `.agents/` updated whenever architecture, commands, or domain rules evolve.

## 6. Additional Agent Rules

Domain and algorithmic invariants are maintained in [`.agents/rules/domain-invariants.md`](.agents/rules/domain-invariants.md).

## 7. Plan lifecycle and definition of done

- Before development, read the local plan overview, current milestone card, applicable decisions and rules. Identify scope, dependencies, task ID and acceptance evidence. If local records are absent, use README and these rules, and flag missing evidence.
- Assess new requests for value, cost, dependencies and milestone impact. Record major choices in an ADR with alternatives, tradeoffs and review conditions. Recheck upstream changes and failed assumptions against tests and the technology radar.
- Before closing each task, compare actual code, interfaces, tests and documentation against the plan. Link tasks to implementation, commands, results and review records in both directions. Update affected sections, rules and shared summaries. When unaffected, briefly explain why in the task summary. Never claim unverified capabilities are complete.
- At milestone boundaries review the full plan, archive evidence, record lessons and detail the next stage. At release update status, limitations and next actions. Review weekly during active development, monthly for technology, and immediately for major changes.
- Preserve prior plan versions before substantive revisions. After documentation changes run `python docs/local/snapshot.py` when present for offline checks and a verified local ZIP. Use `--check` to skip backup creation.
- Keep the outer ignore rule. Never force-add internal records, add a gitlink, or publish private URLs or commit IDs in the outer repository. Before staging internal files verify that `git -C docs/local rev-parse --show-toplevel` resolves to the independent checkout. Review and commit named files there separately. Reference code commits only from internal records.
- Only the designated private GitHub repository may receive approved internal documents and backup tooling. Follow `docs/local/archive/README.md` when available. Use `python docs/local/snapshot.py --remote` for live status and `--push` only for authorized uploads. Stop on destination or visibility errors. Never store credentials, personal GOOD inventories, local configs or backup archives in either Git history.
