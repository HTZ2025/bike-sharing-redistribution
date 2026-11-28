# Walking access and delivered service in urban bike-sharing redistribution

Analysis, optimization, discrete-event simulation and figure-generation software accompanying the study of New York City (NYC), Jersey City and Hoboken. The framework couples protected station-location and net-flow dock-capacity optimization (HiGHS MILP/LP) with population-wide discrete-event simulations of trip requests, station inventories, finite van dispatch, Midtown valet corrals and Bike Angels crowd-sourced rebalancing.

## Quick-start verification (portable NYC benchmark)

Tested on Python 3.10. From this repository root, create a virtual environment, install dependencies and run the portable planning and walking-limit reproduction suite:

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python planning.py
python reproduce.py --output outputs/morning.csv
```

- `planning.py` reconstructs NYC block-level walking access from the saved walking matrices and fixed asset ledgers (287 station relocations, 18,211 reassigned docks, $+3{,}614{,}939$ residents within 1 km, $+1{,}140{,}881$ within 500 m, zero baseline losses at 500 m and 1 km, $+183{,}894 / -153{,}088$ at 250 m).
- `reproduce.py` evaluates paired Baseline versus J526 counterfactual demand streams at 1 km and 500 m two-ended walking limits. Passing `--full` evaluates all 224 paired cells and verifies every 1 km request-status vector against independently recorded SHA-256 digests in `reference/status_sha256.json`.

> **Scope of standalone benchmark vs. full pipeline:** `planning.py`, `reproduce.py`, and `summarize.py` run completely standalone out of the box using the bundled `inputs/` and `reference/` archives. Re-executing the full multi-city raw-data and stress-test scripts under `experiments/` and `study/scripts/` requires first downloading and building the intermediate raw public datasets (Citi Bike, NYU archive, Census/ACS/LODES, OpenStreetMap/LION) documented in `STUDY_SOURCES.md`; all final machine-readable result tables from every experiment are already distributed directly in `data/supplementary_data.zip` (`ES001`–`ES326`).

```sh
python reproduce.py --full --output outputs/full.csv
python summarize.py outputs/full.csv outputs/summary
```

## Repository structure

| Path | Description |
| --- | --- |
| `engines/` | Core Numba-accelerated three-hour (`three_hour.py`) and 24-hour continuous (`continuous.py`) discrete-event engines |
| `planning.py`, `reproduce.py`, `summarize.py` | Self-contained NYC spatial-accounting check and paired walking-limit replay |
| `inputs/`, `reference/` | Portable NYC station-option matrices, demand streams, road distances and SHA-256 verification digests |
| `data/supplementary_data.zip` | Complete 326-file Supplementary Data archive (`ES001`–`ES326`, families `E01`–`E27`) with `Supplementary_Data_Register.csv` and SHA-256 `manifest.json` |
| `experiments/` | Complete scripts reproducing all 24 structural, behavioural, operational, calibration, frontier and unified ten-seed suites (Supplementary Table S1) |
| `figures/` | Vector figure-generation scripts for Main Figs. 1–8 (`build_fig1_unified.py`, `build_fig5_with_decay.py`, `build_fig7_equity_tradeoff.py`, `build_fig8_soft_operations.py`), Extended Data Figs. 1–8 and Supplementary Figures (`build_fig_s31.py`, `build_fig_s32_anchor_ablation.py`, `draw_si_matrices.R`, `draw_split_s30_figures.R`) |
| `source_data/` | Per-figure Source Data CSV tables and `Source_Data_Index.csv` accompanying Main Figs. 1–8 and Extended Data Figs. 1–8 |
| `study/` | Complete three-city pipeline modules (`scripts/`, `src/`, optional local scenario inspector `apps/nyc_access_simulator/`) |
| `STUDY_SOURCES.md` | Mapping of every analysis family (`E01`–`E27`), source dataset and public provenance link |
| `LICENSE`, `CITATION.cff`, `SHA256SUMS` | MIT License, citation metadata and full release file checksums |

## Complete robustness, calibration and ten-seed experiment suite (`experiments/`)

| Script | Scope | Manuscript / SI target |
| --- | --- | --- |
| `experiments/dock_tradeoff_sweep/run_dock_tradeoff_sweep.py` | Seven protected NYC outward-dock tiers (0–22.4%) & three-city comparison | Extended Data Fig. 4; Table S33 |
| `experiments/behavioral_sensitivity/run_behavioral_sensitivity.py` | 500 m redesign (`Endpoints-500`, `Failure-500`) & partial outer adoption (alpha) | Extended Data Fig. 6a–c; Table S40 |
| `experiments/behavioral_sensitivity/run_mechanism_diagnostics.py` | Causal isolation of stranded outer bikes, zero-van controls & core-tilted fleets | Extended Data Fig. 6d,e; Table S40 |
| `experiments/nested_staged_rollout/run_nested_staged_rollout.py` | Strictly nested four-stage rollout chains with zero rework | Extended Data Fig. 6f; Table S40 |
| `experiments/nested_staged_rollout/run_rollout_trajectories_and_continuity.py` | Seven adoption-curve/unequal-duration trajectories & 4-day continuous carryover cross-stage rollouts (10 seeds) | Supplementary Fig. S24c,d; Table S50 |
| `experiments/structural_robustness/run_fifo_four_borough_directional.py` | Bounded-FIFO overflow queues (15 min / 0 min), 4-borough NYC exclusion & J526 directional control | Fig. 4d; Tables S24, S41 |
| `experiments/model_boundaries/run_curbside_caps_and_van_dispatch.py` | Kerbside $\pm 5$/$\pm 10$ dock-shift caps, van distance-cap relaxation & paced dispatch | Supplementary Fig. S4; Tables S34, S63 |
| `experiments/model_boundaries/run_ebike_speed_and_10seed_nj_bayridge.py` | 60% e-bike / 20 km h$^{-1}$ turnover & 10-seed NJ / Bay Ridge Monte Carlo CI | Tables S42, S43 |
| `experiments/model_boundaries/run_walking_decay_and_add211.py` | Smooth exponential & logistic walking-willingness decay; geometric Add 211 & break-even | Fig. 5h,i; Fig. 8d; Tables S44, S64 |
| `experiments/model_boundaries/run_door_to_door_walking_clock.py` | Door-to-door walking clock (1.3 & 1.0 m s$^{-1}$), dynamic re-walking & station-pair cycling (10 seeds) | Supplementary Fig. S24a; Table S48 |
| `experiments/capital_expansion/run_matched_street_add211_add287.py` | Apples-to-apples 13,704-site street-pool net-flow Add 211 & equal-count Add 287 | Fig. 8c; Extended Data Fig. 8c; Table S65 |
| `experiments/capital_expansion/run_full_hardware_capital_bounds.py` | Reconciled NYC IBO station-only vs full-hardware (+classic/e-bike) capital boundaries & break-even | Fig. 8d; Table S65 |
| `experiments/equity_and_operations/run_delivered_service_equity.py` | Multi-radius static & 10-seed delivered-service equity (with PF/RB breakdown) across 25 universes | Fig. 7a,c; Table S19 |
| `experiments/equity_and_operations/run_anchor_protection_ablation.py` | 5-arm high-volume anchor & per-tract 250 m counterfactual ablation across 25 universes (10 seeds) | Fig. 7c,d; Supplementary Fig. S9; Table S20 |
| `experiments/equity_and_operations/run_anchor_ablation_ood2_real_replay.py` | 5-arm anchor ablation stress test under realized Manhattan demand (10-seed OOD2 + 248-window real Aug 2024 replay) | Fig. 7e; Table S20 (Part B) |
| `experiments/equity_and_operations/run_valet_and_bike_angels.py` | Conserved Midtown valet corrals (Top 20/40/100) & Bike Angels rebalancing (1,020 runs) | Fig. 8a,b; Table S45 |
| `experiments/calibration_and_controls/run_bayridge_decomp_and_66sites.py` | Bay Ridge equal-dock factorial decomposition, within-Brooklyn 66-site controls & HiGHS LP bounds | Fig. 6e; Tables S57, S61, S47 |
| `experiments/calibration_and_controls/run_demand_calibration_ood_e2e_replay.py` | Empirical demand calibration, cross-borough/observed-OD OOD streams & 248-window block-mapped 500 m station-choice replay | Table S46 |
| `experiments/ten_seed_unification/run_nyc_10seeds_and_600s_milp.py` | Unified 10-seed NYC headline regimes & 600 s J526 MILP optimality check | Table S47 |
| `experiments/ten_seed_unification/run_min_moves_and_pareto_frontier.py` | Certified minimum-relocation bracket & 7 bounded static 1 km vs 500 m trade-off layouts (10-seed DES) | Fig. 7b; Supplementary Fig. S24b; Table S49 |
| `experiments/ten_seed_unification/run_ten_seed_unification_remaining.py` | Unified 10-seed kerbside dock caps, bounded FIFO queues, 4-borough exclusion & e-bike speed sensitivity | Tables S34, S41, S42 |
| `experiments/ten_seed_unification/run_unified_10seed_main_figures.py` | Unified 10-seed evaluation ledgers for Main Figs. 4, 5 and 6 | Figs. 4–6 |
| `experiments/ten_seed_unification/run_unified_10seed_ed_part1.py` | Unified 10-seed evaluation ledgers for Extended Data Figs. 3, 4, 5 and 6 | Extended Data Figs. 3–6 |
| `experiments/ten_seed_unification/run_unified_10seed_ed_part2.py` | Unified 10-seed evaluation ledgers for Main Figs. 5h–i, 7 and 8 | Figs. 5h–i, 7, 8 |

## License

Released under the [MIT License](LICENSE). Third-party public source datasets (Citi Bike, NYU Citi Bike archive, US Census / ACS / LODES, OpenStreetMap ODbL, NYC DOT, NYC IBO, Indego, Capital Bikeshare) retain their respective terms of use; see `STUDY_SOURCES.md`.
