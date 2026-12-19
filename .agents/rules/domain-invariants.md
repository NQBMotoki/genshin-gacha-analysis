---
description: Core domain, math, caching, and dual-track engine invariants for genshin-gacha-analysis (gga).
---

# Domain & Algorithmic Invariants (`gga`)

Apply these invariants whenever designing or modifying `sync/`, `core/`, `box/`, or `report/` modules.

## 1. Generic Analyzer vs. Calibration Benchmarks

- Never hardcode character names, team rosters, or reaction-specific hacks into `optimizer.py`, `pareto.py`, `gcsim_runner.py`, or `cli.py`.
- All team definitions live in data-driven YAML templates (`data/teams/benchmarks/` or `data/teams/custom/`), including conditional `rotation_variants` for constellation/ER breakpoints.
- The 4 initial frontier teams (月感电, 月结晶, 星超导, 星扩散) are regression/calibration suites used to verify engine generality (multi-core crit reactions, geo-construct triggers, stacking zone buffs, multi-target swirl detonations).

## 2. Dual-Track Engine Routing & Automatic Upgrade

- Route every simulation request through `data/capabilities.json`:
  - **`Verified` track**: All 4 characters, weapons, artifact sets, and core reactions are supported by the local `gcsim` binary -> run `gcsim` CLI Monte Carlo simulation.
  - **`Analytical` track**: From M5, when gcsim lacks support and the surrogate has passed calibration for the required mechanics, run `surrogate.py` using `AnimeGameData` curves/multipliers + KQM/reaction rules.
- Before M5 or outside calibrated coverage, report missing capabilities and skip unsupported configurations. Never rank estimates alongside simulations. Every simulation result and report entry MUST clearly carry its `engine_mode` (`Verified` vs `Analytical`) and confidence interval or analytical caveat.
- When `gga sync` detects a team transitioning from `Analytical` to `Verified`, invalidate only the affected cache entries so subsequent runs seamlessly upgrade to `gcsim`.

## 3. Simulation Cache Key Contract

- Content-hash cache keys MUST include at least:
  `(team_hash, config_hash, gcsim_version, data_schema_version, engine_mode)`
- Include hashes of actual entity dependencies, simulation parameters, seed, rules and engine build. Cache invalidation on `gga sync` must be incremental: untouched teams with unchanged entity data and engine versions retain 100% cache hit reuse.

## 4. Cost Model Semantics

- **Discrete Gold (`G`)**:
  - Limited 5★ character: C0 = 1 gold, Cn = n + 1 gold.
  - Limited 5★ weapon: R1 = 1 gold, Rr = r gold.
  - Standard 5★ weight `gamma_std` is configurable (default `0`, optional `0.5`).
  - 4★ characters and 4★/event weapons default to `0` gold (with configurable constellation caps such as C0/C2/C6).
- **Exact Expected Pulls (`P`)**:
  - Validate and version the following assumptions before release. Compute exact distributions via Markov chain (not rough linear approximations):
    - Character banner: 74 soft pity, 90 hard pity, 50/50 + Capturing Radiance (捕获明光).
    - Weapon banner: 63 soft pity, 80 hard pity, 1 Fate Point (1 定轨).
  - Always expose both expected pulls `E[Pulls]` and conservative 90th percentile `Q0.9[Pulls]`.
- **Personal Box Incremental Cost (`Delta C`)**:
  - Already-owned constellations and weapon refinements from `GOOD` JSON cost `0` incremental gold/pulls.

## 5. Pareto Frontier, Non-Concave Search & Sweet-Spot Detection

- Do not use 1-step greedy search for investment paths; constellations are frequently non-concave (e.g., weak C1 followed by major C2 spike). Use exhaustive enumeration for M1 and retain it as the small-case reference. At M3 benchmark **Lookahead Beam Search (2–3 gold lookahead)** with two-stage fidelity (coarse screening -> high-iteration `gcsim` refinement on frontier & top neighbors). Require a measured speedup and the plan accuracy gate before default adoption. Record replacements in an ADR.
- Compute both the **Pareto non-dominated frontier** and the **2D Upper Convex Hull** for marginal analysis. Use the full non-dominated frontier for hard budgets and threshold queries.
- Sweet-spot detection combines:
  1. Normalized **Kneedle** knee distance on `[0, 1]^2`.
  2. **Marginal gain cliff** (1-step gain + 2-step amortized lookahead gain).
  3. Optional user-specified **DPS threshold** line.

## 6. KQMS Validation & Real Artifact Optimization (`GOOD`)

- Enforce KQMS substat rules and sanity checks (ER rotation sufficiency, crit-rate > 100% overflow warnings, buff uptime sanity) in `kqms_validator.py`.
- In `artifact_optimizer.py`, retain an unpruned exhaustive test oracle and enforce unique item assignment across the full team:
  1. Filter by allowed set combinations (4pc / 2+2) and minimum ER constraints.
  2. Per-slot Pareto dominance pruning within the same set only when safe for joint allocation.
  3. Optimize with capped 100% crit rate and rescore multiple feasible team loadouts via the configured engine route.
- Reports with `--good --real-artifacts` must render the **Real Artifacts** curve alongside the **KQMS Baseline** curve for direct gap diagnosis.

## 7. Entity Registry & Sync Robustness

- Maintain a single canonical `Entity Registry` mapping Chinese names, English names, `gcsim` keys, `GOOD` keys, and game IDs so importers (`GOOD`, `gcsim.app`, YAML) never drift on naming.
- `AnimeGameData` sync must use sparse fetching of core `ExcelBinOutput` tables only — never clone the full multi-GB raw repository.
- Respect user proxy/mirror settings in `config.toml` / `config.local.toml` for GitHub Releases and npm access.
