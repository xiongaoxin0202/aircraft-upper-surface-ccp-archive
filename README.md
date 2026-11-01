# Structure-Aware Coverage Path Planning for Autonomous Inspection of Aircraft Upper Surfaces

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![MATLAB](https://img.shields.io/badge/MATLAB-R2024a%2B-orange.svg)](https://www.mathworks.com/products/matlab.html)

Official code and data accompanying the manuscript:

> **Structure-Aware Coverage Path Planning for Autonomous Inspection of Aircraft Upper Surfaces**
> Wei Zhang and Aoxin Xiong, *Robotica* (2026).
> Manuscript ID **ROB-2026-0584** — revised manuscript R1, under review.

This repository is the maintained release of **Supplementary Material S1 and S2**. It provides the
complete, runnable pipeline and the data used in the paper for multi-stage coverage path planning
(CPP) of autonomous UAV inspection over aircraft upper surfaces:

1. **Structure-aware point cloud processing** — ACNS-based segmentation of the aircraft into
   functional regions, region-wise normal reorientation (eliminating the 47.96 % normal-flip
   ambiguity of raw PCA), upper-surface extraction and voxel downsampling;
2. **Viewpoint generation** — normal-offset sampling at a 3.5 m standoff distance, with FOV-frustum
   (75° × 65°) and Z-buffer occlusion culling;
3. **Coverage path planning** — greedy set-cover viewpoint selection with coverage-threshold
   truncation (Proposition 1 in the paper), nearest-neighbour TSP sequencing over a symmetric
   Euclidean distance matrix;
4. **Trajectory generation** — cubic spline interpolation with moving-average smoothing, curvature
   constraints and iterative safety correction;
5. **Validation** — benchmark comparison (SCP+MMAS, MCTS, ASSCPP, Bircher et al.), statistical
   tests, five-module ablation, cross-aircraft generalization (A340, B757) and voxel-resolution /
   visibility sensitivity analysis.

## Manuscript and submission files

| Item | Files |
|---|---|
| Clean revised manuscript (R1) | [PDF](https://github.com/xiongaoxin0202/aircraft-upper-surface-ccp/releases/download/r1/Manuscript-Clean_Revised_R1.pdf) |
| Response to reviewers | [PDF](manuscript/ROB-2026-0584_Response_to_Reviewers_R1.pdf) |
| Cover letter | [PDF](manuscript/Cover_Letter_Robotica_Resubmission.pdf) |
| Supplementary S1 — revision experiments | [ZIP](https://github.com/xiongaoxin0202/aircraft-upper-surface-ccp/releases/download/r1/ROB-2026-0584_Supplementary_S1_Revision_Experiments.zip) |
| Supplementary S2 — code and data | this repository (see structure below) |

The editable DOCX sources and the marked (highlighted) manuscript are part of the journal
submission package and are available from the authors on request. Supplementary S2 is the archive
of this repository; its contents are provided here in extracted, browsable form.

## Large files (release assets)

Five binaries are attached to the [`r1` release](https://github.com/xiongaoxin0202/aircraft-upper-surface-ccp/releases/tag/r1)
rather than committed to the Git tree:

| Path | File |
|---|---|
| `data/B757.ply` | B757 generalization model |
| `data/A340_segmented/zong.ply` | Auxiliary combined A340 segmented cloud |
| `data/B757_segmented/zong.ply` | Auxiliary combined B757 segmented cloud |
| `manuscript/Manuscript-Clean Revised R1.pdf` | Clean revised manuscript |
| `supplementary/ROB-2026-0584_Supplementary_S1_Revision_Experiments.zip` | Supplementary S1 |

After cloning, restore them to their canonical paths with:

```bash
python tools/fetch_release_assets.py
```

The script verifies the SHA-256 digest and size of every file (see
[`release_assets.json`](release_assets.json)).

## Revision note (R1, 15 October 2026)

The MCTS baseline (**Method B**) was re-evaluated at τ = 95 % with **ten seeds on the 382-candidate
UP-AIR viewpoint set** (6-nearest-neighbour visibility, 20,000 iterations). The final values reported
in the revised manuscript are:

| Metric | Method B (MCTS, τ = 95 %) | Method E (proposed) |
|---|---|---|
| Viewpoints | 141.2 ± 7.4 | 29 |
| Path length | 519.65 ± 38.70 m | 202.30 m |
| Turning angle | 7965 ± 607° | 1140.90° |
| Viewpoint-set coverage | 95.28 ± 0.30 % | 95.75 % |
| Path coverage | 99.31 ± 0.81 % | 99.00 % |
| Planning time | 143.82 ± 2.33 s | 21.10 s |

The ten-seed raw data, the selection/path tables and the run scripts are in **S1**
(`fair_mcts_382vox_95_70k_seeds.csv`, `sel_mcts6_95.csv`, `path_mcts6_95.csv`,
`mcts_95_summary.txt`). The complete benchmark and statistical tables of the revised manuscript are
transcribed in [`results/final_r1/`](results/final_r1/). The CSV files directly under `results/`
are the outputs of the original deterministic pipeline run (2026-09-04) and therefore retain the
pre-revision MCTS row; all other geometric and coverage metrics are unchanged.

## Repository structure

```
aircraft-upper-surface-ccp/
├── src/                        # Main pipeline programs (paper data generator)
│   ├── MAIN_UP.m               # Segmentation, upper-surface extraction, viewpoint sampling
│   ├── MAIN_viewpoint.m        # FOV + Z-buffer coverage matrix, greedy set-cover, truncation
│   ├── MAIN_path_one.m         # NN-TSP sequencing, cubic spline smoothing, safety correction
│   └── PATH_TJ.m               # Analysis and figure generation (Fig. E01–E19)
├── experiments/                # Supplementary experiment scripts
│   ├── collect_baseline_data.m # Baseline confirmation
│   ├── statistical_tests.m     # Statistical comparisons (manuscript Table 9)
│   ├── ablation_study.m        # Five-module ablation (manuscript Table 10)
│   ├── generalization_experiments.m  # Cross-aircraft experiments (Table 11)
│   ├── resolution_sensitivity.m      # Voxel-resolution / visibility sensitivity (Table 12)
│   └── generate_boxplots.py    # Boxplot of the five metrics (supporting Table 9)
├── data/
│   ├── A350_segmented/         # Segmented A350-900 regions and upper-surface cloud
│   │   ├── 1.pcd … 7.pcd       # Seven functional regions (ACNS output)
│   │   ├── UP-AIR.pcd          # Upper-surface target point cloud (70,018 pts)
│   │   └── view-normals.ply    # Candidate viewpoints with outward normals
│   ├── A350_full_model_downsampled.ply   # Full A350 model (downsampled, ablation A1)
│   ├── A340.pcd                # Generalization model
│   ├── B757.ply                # Generalization model (release asset)
│   ├── A340_segmented/         # Auxiliary region-level segmentation of A340
│   │   └── zong.ply            # Combined cloud (release asset)
│   └── B757_segmented/         # Auxiliary region-level segmentation of B757
│       └── zong.ply            # Combined cloud (release asset)
├── results/
│   ├── analysis_data.csv       # Aggregated per-threshold metrics (manuscript Table 6 source)
│   ├── statistical_test_results.csv     # Statistical comparisons (original run)
│   ├── welch_anova_baselines.csv        # Welch ANOVA over the baselines
│   ├── ablation_results.csv             # Ablation metrics (Table 10 source)
│   ├── generalization_results.csv       # Cross-aircraft metrics (Table 11 source)
│   ├── resolution_sensitivity_results.csv  # Sensitivity metrics (Table 12 source)
│   ├── baseline_summary.csv             # Baseline confirmation output
│   ├── boxplot_data.csv                 # Samples for the five-metric boxplot
│   ├── figures/
│   │   └── statistical_significance_boxplots.png
│   └── final_r1/               # Tables transcribed from the revised manuscript (R1)
│       ├── table7_benchmark_at_95pct.csv
│       ├── table8_benchmark_at_95pct_mean_sd.csv
│       └── table9_statistical_comparisons.csv
├── analysis_comprehensive_results/
│   ├── Data/                   # Aggregated analysis output
│   └── Fig_Chinese/ Fig_English/  # MATLAB .fig files (Fig. E01–E19)
├── coverage_threshold_results/ # Per-threshold runs, τ = 0.80–1.00 (Table 6 source)
├── manuscript/                 # Response and cover letter PDFs; manuscript PDF is a release asset
├── supplementary/              # Supplementary notes; S1 ZIP is a release asset
├── tools/
│   └── fetch_release_assets.py # Restore and verify the five release assets
├── release_assets.json         # Release asset manifest (paths, sizes, SHA-256)
├── data/README.md              # Data provenance and licensing
├── CITATION.cff
├── LICENSE                     # MIT License
└── README.md
```

## Requirements

- MATLAB R2024a or newer (developed and verified on R2026a)
  - Statistics and Machine Learning Toolbox (`KDTreeSearcher`, `pcnormals`, `boxplot`)
  - Curve Fitting Toolbox (`smooth`, used by the path script)
- Python ≥ 3.8 with numpy and matplotlib (only for `generate_boxplots.py`)
- (Optional) Parallel Computing Toolbox — the released code runs without it

## Quick start

After a fresh clone, first restore the large files from the release:

```bash
python tools/fetch_release_assets.py
```

The MATLAB scripts expect to run from a working directory that contains `seg_all/` (segmented
regions and upper-surface cloud), `coverage_threshold_results/` and
`analysis_comprehensive_results/` (all generated automatically). The published data under
`data/A350_segmented/` already contains the segmentation output, so you can start from the
viewpoint-selection stage directly:

```cmd
:: Windows
mkdir work && cd work
mkdir seg_all
copy ..\data\A350_segmented\* seg_all\          :: 1.pcd-7.pcd, UP-AIR.pcd, view-normals.ply
copy ..\src\*.m .
:: Linux/macOS
:: mkdir -p work/seg_all && cp data/A350_segmented/* work/seg_all/ && cp src/*.m work/
```

```matlab
% In MATLAB, cd to the work folder, then:

MAIN_viewpoint      % Stage I-II: FOV+Z-buffer visibility matrix, greedy set-cover with
                    %             tau-truncation -> coverage_threshold_results/  (Table 6 source)
MAIN_path_one       % Stage II: NN-TSP + cubic spline + safety correction -> per-threshold paths
PATH_TJ             % Aggregates per-threshold metrics -> analysis_comprehensive_results/
```

To re-run segmentation from scratch, start earlier with `MAIN_UP` (it reads `seg_all/1.pcd … 7.pcd`
and regenerates `UP-AIR.pcd`/`view-normals.ply`).

Reproduction of each table of the revised manuscript:

| Paper table | Command | Output |
|---|---|---|
| Table 6 (threshold sweep, proposed) | `MAIN_viewpoint` + `MAIN_path_one` + `PATH_TJ` | `results/analysis_data.csv` (copy from `analysis_comprehensive_results/Data/`) |
| Tables 7–8 (benchmark at 95 %) | Deterministic pipeline for E; A/C/D from the baseline runs; B from the ten-seed MCTS run in S1 | `results/final_r1/table7_*.csv`, `table8_*.csv` |
| Table 9 (statistical comparisons) | `experiments/statistical_tests.m` (run in `work/`); MCTS row refreshed from S1 | `results/statistical_test_results.csv`, `results/final_r1/table9_*.csv` |
| Table 10 (ablation) | `experiments/ablation_study.m` (run in `work/`) | `results/ablation_results.csv` |
| Table 11 (generalization) | `experiments/generalization_experiments.m` (run in `work/`, needs `../data/A340.pcd` and `B757.ply` copied to `work/3D_dataset/`) | `results/generalization_results.csv` |
| Table 12 (sensitivity) | `experiments/resolution_sensitivity.m` (run in `work/`) | `results/resolution_sensitivity_results.csv` |
| Five-metric boxplot | `python generate_boxplots.py` (run in `work/` after the export above) | `results/figures/statistical_significance_boxplots.png` |
| Baseline confirmation | `experiments/collect_baseline_data.m` (run in `work/`) | `results/baseline_vs_manuscript.csv` |

The ablation (A1) full-model flip-ratio experiment additionally needs
`data/A350_full_model_downsampled.ply` placed in the working directory as `model.ply`.

For a headless/CI run use: `matlab -softwareopengl -batch "MAIN_viewpoint"` (the `-softwareopengl`
flag avoids graphics-driver crashes on some Windows setups).

## Key parameters

All parameters are identical to those reported in the manuscript (Section 5.1.3 and Algorithm
captions):

| Parameter | Value | Notes |
|---|---|---|
| Horizontal / vertical FOV | 75° / 65° | Camera frustum definition |
| Near / far plane | 0.5 m / 5.46 m | Depth-of-field interval |
| Standoff distance d_safe | 3.5 m | Derived from GSD bound (§3.2.2) |
| Coverage threshold τ | 0.80–1.00 | Truncation of greedy set-cover |
| Occlusion culling | Z-buffer | Adaptive angular grid (100–800 × 67–600) |
| TSP solver | Nearest-neighbour | Deterministic, no random restarts |
| Smoothing | Cubic spline + moving average | max_path_points = 100 |

## Data provenance and licensing

See [`data/README.md`](data/README.md) for full provenance details. The full-resolution A350-900
laser scan and the full-resolution source models are proprietary; the repository distributes
**downsampled releases** at the exact voxel grids used in the paper, so all reported results remain
reproducible from the released files.

The code is released under the **MIT License** (see [`LICENSE`](LICENSE)). The point-cloud data are
released for research reproduction only; commercial use requires written permission from the
authors (Civil Aviation University of China).

## Citation

If you use this code or data in your research, please cite the manuscript:

```bibtex
@article{zhang2026structureaware,
  title   = {Structure-Aware Coverage Path Planning for Autonomous Inspection of Aircraft Upper Surfaces},
  author  = {Zhang, Wei and Xiong, Aoxin},
  journal = {Robotica},
  year    = {2026},
  note    = {Manuscript ROB-2026-0584, revised manuscript R1, under review}
}
```

A [`CITATION.cff`](CITATION.cff) file is also provided.

## Contact

Wei Zhang (weizhang@cauc.edu.cn), Civil Aviation University of China.
