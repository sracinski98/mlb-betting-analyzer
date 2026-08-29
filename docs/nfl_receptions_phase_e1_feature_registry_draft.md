# NFL Receptions Phase E1 — Feature Registry Draft

**Status:** draft only. This is not the final feature registry JSON.  
**Phase:** E1-A capability audit. Do not build features or fit models from this note.  
**Date:** 2026-08-29  
**Companion audit:** `data/processed/nfl_props/nfl_receptions_phase_e1_feature_availability_audit.md`

This draft is research-only. It does not define selections, odds, ROI, units, or a live system.

---

## Frozen objects (do not touch)

| Object | Stated identity | Local artifact | Action |
|---|---|---|---|
| Phase C baseline | `baseline_negbin_v1`, `r = 4.4488` | **missing** in this checkout | Immutable. Do not refit. Do not replace. |
| Phase D1 calibration | `candidate_platt_v1` | **missing**; hash unknown | Frozen. Do not refit. |
| Phase A / B / C / D1 / D2 / D3 artifacts | expected from prior phases | **none found** | Do not modify if later provided. |
| Season 2023 | excluded | unused | Do not read or train on 2023. |

---

## Draft registry (maximum three families)

All three families are **provisional**. In this repository they have no source path, no column, and no 2024/2025 rows. They are listed only as the families that may be considered in E1-B **after** local source tables exist and the decisions below are approved.

Snap share, route participation, active/inactive, and injury/availability are **not** in this draft. They are not present locally.

### Family 1 — `player_opportunity_history`

- **Purpose:** pregame-safe player usage and catch volume history for a structural receptions mean.
- **Candidate fields (logical only):** lagged targets; lagged target share; lagged receptions; prior-game count.
- **Grain:** player-game, after a source table exists.
- **Pregame rule:** `shift(1)` then rolling statistics over prior games only. Same-game receptions are the outcome and are forbidden as features.
- **Local availability:** absent.
- **Allowed now:** no.

### Family 2 — `team_passing_opportunity`

- **Purpose:** pregame-safe team pass-volume context that bounds player opportunity.
- **Candidate fields (logical only):** lagged pass attempts; lagged completions; lagged plays; lagged pass rate (`lagged_attempts / lagged_plays`).
- **Grain:** team-game, joined to the player’s offense.
- **Pregame rule:** prior games only. Same-game script fields are forbidden.
- **Local availability:** absent.
- **Allowed now:** no.

### Family 3 — `opponent_prior_pass_receiving_volume`

- **Purpose:** pregame-safe opponent volume context from games before the current matchup.
- **Candidate fields (logical only):** opponent lagged pass attempts; opponent lagged completions; opponent lagged receiving volume (targets or receptions allowed), once a join key exists.
- **Grain:** opponent-game, mapped onto the current player-game row.
- **Pregame rule:** opponent history must exclude the current game and any same-week game that has not yet occurred at forecast time.
- **Local availability:** absent.
- **Allowed now:** no.

No fourth family is proposed.

---

## Draft candidate model variants (maximum two)

These names are placeholders for a later E1-B / E1-C design. **Neither variant may be built or fit in E1-A.**

### Variant 1 — `structural_mean_negbin_player_team_lags_v1`

- Baseline mean process remains `baseline_negbin_v1` (`r = 4.4488` frozen).
- Candidate mean uses only Family 1 and Family 2 lagged fields, if those families are later approved and constructed.
- Does not refit `candidate_platt_v1`.
- Does not use 2023.
- Does not use odds, no-vig, labels, ROI, or player-specific returns.

### Variant 2 — `structural_mean_negbin_player_team_opp_lags_v1`

- Same freeze rules as Variant 1.
- Adds Family 3 opponent prior-volume fields only if Family 3 is approved.
- Still no snap/route/injury family.
- Still no D1 Platt refit and no 2023.

No third variant is proposed.

---

## Construction rules (binding if E1-B is approved)

1. Use only local repository data. Do not ingest external feeds in E1-B unless a later instruction explicitly changes that rule.
2. Do not use 2023.
3. Do not read sportsbook odds, no-vig fields, selection labels, ROI, returns, or player-specific results.
4. Every numeric history field must be lagged so that the current game is excluded.
5. Do not create the final feature registry JSON until the audit sources exist and the decisions below are approved.
6. Do not modify Phase A / B / C / D1 / D2 / D3 artifacts.
7. Do not add dependencies.

---

## Decisions that require approval before E1-B

1. **Repository.** Confirm whether this `mlb-betting-analyzer` checkout is the correct home for NFL receptions research, or whether Phase A–D work lives in a different repository / local tree that must be attached.
2. **Source drop.** Approve how the missing player-game and team-game panels will be provided locally (path, grain, seasons). E1-B cannot construct features without them.
3. **Baseline artifact.** Provide or point to the immutable `baseline_negbin_v1` artifact so `r = 4.4488` can be verified, not re-estimated.
4. **D1 artifact / hash.** Provide or point to frozen `candidate_platt_v1` and its content hash. Confirm it remains unused for refit.
5. **Family set.** Approve keeping exactly the three families above, or drop Family 3 (opponent volume) before any construction.
6. **Rolling windows.** Approve the prior-game window length(s) (for example 3, 5, or season-to-date) and the minimum prior-game count required to emit a non-missing feature.
7. **Week-1 / sparse-history rows.** Approve whether those rows are dropped, zero-filled, or carry a missingness flag. Do not improvise this in E1-B.
8. **Target-share definition.** Approve the exact denominator (team targets, team pass attempts, or another local field) once a source exists.
9. **Opponent volume definition.** If Family 3 is kept, approve whether it is pass attempts faced, completions allowed, or receiving volume allowed, and the join key.
10. **Variant set.** Approve starting E1-B with both draft variants, or with Variant 1 only.
11. **Re-audit trigger.** Approve whether snap / route / injury may be reconsidered only after a local file appears, or remain excluded for the rest of E1.

Until those decisions are approved, the draft registry is not actionable and no candidate features should be built.
