# Supplementary material (S1 and S2)

These are the supplementary materials submitted with the revised manuscript
(ROB-2026-0584, R1). S1 is attached to the [`r1`
release](https://github.com/xiongaoxin0202/aircraft-upper-surface-ccp/releases/tag/r1); S2 is this
repository, provided in extracted form at the repository root.

## S1 — Revision experiments

[`ROB-2026-0584_Supplementary_S1_Revision_Experiments.zip`](https://github.com/xiongaoxin0202/aircraft-upper-surface-ccp/releases/download/r1/ROB-2026-0584_Supplementary_S1_Revision_Experiments.zip)
(233 entries). Restore it to this directory from the repository root with
`python tools/fetch_release_assets.py`.

| Folder | Content |
|---|---|
| `bircher_baseline/` | Re-implementation of the Bircher et al. iterative viewpoint resampling baseline (Method D), the unified Z-buffer variant, sweep and ten-run timing data, logs and evaluation scripts |
| `sensitivity/` | Ten sensitivity configurations of the final revision: per-configuration `MAIN_viewpoint.m` / `MAIN_path_one.m`, run logs, summaries, executed paths and `sens_summary.csv` |
| `timing_reexecution/` | End-to-end re-execution of the proposed pipeline on A350-900, A340 and B757 at τ = 95 % |
| `statistics/` | Confidence intervals and effect sizes used in the statistical analysis, plus figure-source files |
| `three_algorithms/` | MCTS baseline implementations (including the 382-candidate / 6-nearest-neighbour / 20,000-iteration protocol), SCP distribution runs and their result tables |
| `generalization/` | A340 and B757 summary outputs |

The **final ten-seed MCTS baseline data** used in Tables 7–9 of the revised manuscript are:

```
three_algorithms/results_paper/fair_mcts_382vox_95_70k_seeds.csv
three_algorithms/results_paper/sel_mcts6_95.csv
three_algorithms/results_paper/path_mcts6_95.csv
three_algorithms/results_paper/mcts_95_summary.txt
```

The run script is `three_algorithms/matlab_paper/run_fair_mcts_382vox_95.m`.

## S2 — Code and data

Supplementary S2 is the archive of this repository at the R1 revision: `src/`, `experiments/`,
`data/`, `results/`, `analysis_comprehensive_results/`, `coverage_threshold_results/`, the
data-provenance README and the MIT license. The repository root is the extracted, browsable version
of S2; the contents are identical to the submitted supplementary archive.

## Note on table numbering

The README files inside the submitted S1/S2 archives were written before the final renumbering of
the manuscript. In the R1 manuscript the relevant tables are:

| Topic | R1 table |
|---|---|
| Threshold sweep of the proposed method | Table 6 |
| Benchmark comparison at τ = 95 % | Tables 7–8 |
| Statistical comparisons | Table 9 |
| Ablation | Table 10 |
| Cross-aircraft generalization | Table 11 |
| Sensitivity study | Table 12 |

See [`../results/final_r1/`](../results/final_r1/) for machine-readable versions of Tables 7–9.
