# NFL Receptions Phase E1-A — Feature Availability Audit

**Phase:** E1-A only (repository and data capability audit)  
**Date:** 2026-08-29  
**Repository audited:** `github.com/sracinski98/mlb-betting-analyzer`  
**Git HEAD at audit start:** `e16ba41` on `main`  
**Scope:** Local repository inspection only. No external ingest. No candidate features built. No model fit. No 2024→2025 validation.

This document is research-only. It does not recommend bets, selections, odds, ROI, units, or a live system.

Companion table: `data/processed/nfl_props/nfl_receptions_phase_e1_feature_availability_audit.csv`  
Draft registry (not final JSON): `docs/nfl_receptions_phase_e1_feature_registry_draft.md`

---

## 1. Audit objective

Inspect existing Phase A / B / C / D1 / D2 / D3 artifacts and scripts, then report whether potential pregame-safe feature families can be constructed from **local** data for a future receptions structural forecast-mean candidate.

Requested families:

1. Player opportunity history: targets, target share, receptions, prior-game counts.
2. Team passing opportunity: pass attempts, completions, plays, pass rate.
3. Opponent prior-game pass / receiving-volume context.
4. Snap share, route participation, active/inactive status, injury/availability — **only if already present locally**.

---

## 2. What was inspected

Search covered tracked and untracked files under `/workspace`, excluding vendored trees (`node_modules`, `freelance_bot/venv`, site-packages) for semantic review.

| Search | Result |
|---|---|
| Paths matching `*nfl*`, `*reception*`, `*negbin*`, `*platt*`, `*phase_e1*` | None |
| `data/`, `data/processed/`, `data/processed/nfl_props/` | Directories did not exist before this audit |
| `docs/` | Directory did not exist before this audit |
| CSV / Parquet / pickle / joblib research tables | None |
| Text matches for `baseline_negbin_v1`, `candidate_platt_v1`, `4.4488`, `nfl_receptions`, `target_share` | None |
| Phase A / B / C / D1 / D2 / D3 artifact filenames | None |
| 2023 / 2024 / 2025 NFL player-game or team-game panels | None |

Existing repository content is an MLB betting web app plus empty or placeholder Python modules:

- Frontend: `app.js`, `index.html`, `mlb-analytics.js`, Netlify functions.
- MLB analyzer package: `mlb_analyzer/` (several source files are empty stubs).
- Placeholder packages: `src/data_ingestion`, `src/metrics`, `src/ranking`, `src/ui` (job-listing helpers, not sports panels).
- No `docs/` research notes and no processed NFL props artifacts.

Filenames that mention odds exist (`odds_analysis.py`, `debug_odds.py`, MLB odds providers). Per E1-A rules those files were **not read or analyzed** for sportsbook odds, no-vig fields, selection labels, ROI, returns, or player-specific results.

---

## 3. Phase A / B / C / D confirmations

| Claim | Local verification | Policy recorded for this phase |
|---|---|---|
| Phase C baseline is `baseline_negbin_v1` | **Not verified.** Artifact path not found. | Treat user-stated identity as the immutable baseline name. Do not refit. |
| Dispersion `r = 4.4488` | **Not verified.** No local artifact, script, or log contains this value. | Do not re-estimate `r`. Do not write a replacement baseline. |
| Frozen D1 `candidate_platt_v1` artifact / hash exists | **Not verified.** Artifact and hash file not found. | Will not be refit. Hash cannot be recorded until the artifact is present locally. |
| 2023 is excluded | **Confirmed as unused.** No 2023 NFL table is present; nothing from 2023 was read. | Keep 2023 excluded. |
| No Phase A / B / C / D1 / D2 / D3 artifact will be modified | **Confirmed.** None of those artifacts exist in this checkout, and none were created or edited. | Continue to leave any later-provided A–D artifacts untouched. |
| Research-only flags remain intact | **Confirmed for this deliverable.** Only E1-A audit files and a draft registry note were added. | No candidate features, no model, no 2024→2025 validation, no recommendation / selection / odds / ROI / unit / live-system logic. |

**Immutable baseline (policy, not locally re-derived):** `baseline_negbin_v1`, `r = 4.4488`.  
**Frozen D1 calibration (policy, not locally re-derived):** `candidate_platt_v1` — do not refit.

Because the artifacts are missing, E1-B must not invent a substitute baseline or a substitute Platt artifact.

---

## 4. Feature-family findings

### 4.1 Player opportunity history

| Logical field | Source path | Actual column | Grain | Seasons | Pregame-safe? | Allowed for a future candidate? |
|---|---|---|---|---|---|---|
| targets | `NOT_FOUND` | `NOT_FOUND` | intended player-game | none | unknown until a source exists; would require lag | **no** — source absent |
| target_share | `NOT_FOUND` | `NOT_FOUND` | intended player-game | none | unknown; needs lagged player and team targets | **no** — source absent |
| receptions | `NOT_FOUND` | `NOT_FOUND` | intended player-game | none | same-game receptions are the outcome; only prior-game lags could be considered | **no** — source absent |
| prior-game counts | `NOT_FOUND` | `NOT_FOUND` | intended player-game | none | unknown; count must exclude the current game | **no** — source absent |

**2024 / 2025 coverage:** 0 rows. Missingness is 100% because the source tables are absent, not because values are null inside a panel.

**Required construction if a source is later approved:** sort by player and game date / week; `shift(1)` all opportunity fields; rolling windows over prior games only; do not use current-game targets or receptions.

**Leakage risks if constructed incorrectly:** same-game targets, same-game target share, and especially same-game receptions.

### 4.2 Team passing opportunity

| Logical field | Source path | Actual column | Grain | Seasons | Pregame-safe? | Allowed for a future candidate? |
|---|---|---|---|---|---|---|
| pass_attempts | `NOT_FOUND` | `NOT_FOUND` | intended team-game | none | only as lagged / rolling prior games | **no** — source absent |
| completions | `NOT_FOUND` | `NOT_FOUND` | intended team-game | none | only as lagged / rolling prior games | **no** — source absent |
| plays | `NOT_FOUND` | `NOT_FOUND` | intended team-game | none | only as lagged / rolling prior games | **no** — source absent |
| pass_rate | `NOT_FOUND` | `NOT_FOUND` | intended team-game | none | lagged attempts / lagged plays only | **no** — source absent |

**2024 / 2025 coverage:** 0 rows / 100% source-absent missingness.

**Leakage risks:** same-game pass attempts, completions, plays, or pass rate leak current game script.

### 4.3 Opponent prior-game pass / receiving-volume context

| Logical field | Source path | Actual column | Grain | Seasons | Pregame-safe? | Allowed for a future candidate? |
|---|---|---|---|---|---|---|
| opponent prior pass attempts | `NOT_FOUND` | `NOT_FOUND` | intended opponent-game | none | only after opponent join + prior-game roll | **no** — source absent |
| opponent prior completions | `NOT_FOUND` | `NOT_FOUND` | intended opponent-game | none | only after opponent join + prior-game roll | **no** — source absent |
| opponent prior receiving volume | `NOT_FOUND` | `NOT_FOUND` | intended opponent-game | none | only prior targets or receptions allowed | **no** — source absent |

No schedule table, opponent id join, or defense-facing volume table is present.

**Leakage risks:** joining the current game’s realized opponent volume, or using same-week box scores that include the game being forecast.

### 4.4 Snap share, routes, active/inactive, injury

Inspected only because the user allowed these families **if already present locally**.

| Logical field | Local presence | Allowed for a future candidate? |
|---|---|---|
| snap_share | absent | **no** — not present locally; do not ingest |
| route_participation | absent | **no** — not present locally; do not ingest |
| active / inactive status | absent | **no** — not present locally; do not ingest |
| injury / availability | absent | **no** — not present locally; do not ingest |

These families are out of scope for any later candidate until a local source is added **and** explicitly approved.

---

## 5. Provenance and leakage summary

- **Source provenance for every requested field:** not present in this local repository. No nflverse, Next Gen Stats, injury-report, or processed player-game extract was found.
- **Pregame-safe construction:** cannot be demonstrated. The required raw columns do not exist, so lag / rolling code was not written.
- **Known leakage classes recorded for later work:** same-game box score fields, unlagged shares, current-game receptions (outcome), same-week opponent volume, postgame injury status, and any odds / no-vig / selection / ROI field.
- **Forbidden fields:** sportsbook odds, no-vig, selection labels, ROI, returns, and player-specific results were not read.

---

## 6. Capability conclusion

This checkout cannot support E1-B feature construction.

The attached repository is an MLB betting frontend. It does not contain the Phase A–D receptions research tree, the frozen baseline, the frozen D1 Platt artifact, or any NFL player/team game panel for 2024 or 2025.

E1-A therefore records a **complete local-data gap** for all requested feature families. No candidate field is allowed for a future model from this checkout as it stands.

---

## 7. Files created by E1-A

Only these files were added:

1. `data/processed/nfl_props/nfl_receptions_phase_e1_feature_availability_audit.csv`
2. `data/processed/nfl_props/nfl_receptions_phase_e1_feature_availability_audit.md`
3. `docs/nfl_receptions_phase_e1_feature_registry_draft.md`

Not created: final feature registry JSON, candidate feature tables, fitted models, validation reports, or live-system logic.
