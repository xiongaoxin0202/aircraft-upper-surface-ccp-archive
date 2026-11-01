# Final R1 tables (transcribed from the revised manuscript)

These CSV files reproduce the benchmark and statistical tables of the revised manuscript
(R1, 15 October 2026, manuscript ID ROB-2026-0584). They are provided for direct inspection and
machine-readable reuse; the authoritative presentation is in
[`manuscript/Manuscript-Clean Revised R1.pdf`](../manuscript/Manuscript-Clean%20Revised%20R1.pdf).

| File | Manuscript table | Content |
|---|---|---|
| `table7_benchmark_at_95pct.csv` | Table 7 | Benchmark comparison of methods A–E at τ = 95 % |
| `table8_benchmark_at_95pct_mean_sd.csv` | Table 8 | Same comparison with mean ± SD over ten runs |
| `table9_statistical_comparisons.csv` | Table 9 | Pairwise statistical comparisons against the proposed method |

Notes:

- Method B (MCTS) was re-evaluated in R1 at τ = 95 % with ten seeds on the 382-candidate UP-AIR
  viewpoint set. The raw per-seed data and run scripts are in Supplementary S1
  (`fair_mcts_382vox_95_70k_seeds.csv`, `sel_mcts6_95.csv`, `path_mcts6_95.csv`,
  `mcts_95_summary.txt`).
- The CSV files in the parent `results/` directory are the outputs of the original deterministic
  pipeline run (2026-09-04) and retain the pre-revision MCTS row; all other geometric and coverage
  metrics are unchanged.
- Cells are transcribed verbatim from the manuscript, including the coverage-improvement values in
  parentheses and the `±` notation.
