# Changelog

## 2.1.0 — 2026-12-31

Release accompanying the minor revision of the Research Letter, now titled "Inflammatory memory after periodontal therapy: a mathematical model of persistent plaque susceptibility". The model package is unchanged (`periomemory` 1.0.0), as are Experiment 27 and Figure 1.

- Added: `Experiment_27B_Minor_Revision.ipynb` and its export. They re-analyse the simulations of Experiment 27, with the same model and parameters, and produce Section S8 of the Supporting Information, Tables S1 and S2, and the additions to Section S4. The export was produced by running the notebook unchanged on 31 Dec 2026; all its checks against the printed values pass.
- README, notebook and results indexes, `SHA256SUMS.txt` and `CITATION.cff` updated, with the new title of the letter.

## 2.0.0 — 2026-12-11

Release accompanying the Research Letter submitted to the *Journal of Periodontal Research*, which replaces the longer manuscript of release 1.1.0. The model package is unchanged (`periomemory` 1.0.0).

- Added: `Experiment_27_Letter_Figure.ipynb` (third version, 10 Dec 2026) and its export, which produce Figure 1 and every number in the letter. The notebook is self-contained (no input files, no package import); its six internal checks pass, including the anchor against the archived model (peaks 0.036 and 0.257). The export here was produced by running the notebook unchanged on 11 Dec 2026.
- Kept: Experiments 14–17, behind the analyses described in the letter's Supporting Information, and Experiment 11, which Experiment 16 reads.
- Removed from this release: the notebooks and exports of Experiments 01–10, 12, 13, 19 and R1–R3, and the figure scripts and numbers ledger of the longer manuscript (`make_figures_JPR.py`, `make_figures_JPR_SI.py`, `make_figure_S22.py`, `style.py`, `prepare_figure_data.py`, `numbers_ledger_JPR.csv`). They are unchanged in releases 1.0.0 and 1.1.0 on Zenodo.
- `Experiment_14_Revision` can optionally read the Experiment 12 export for part 14D, which the letter does not use; that export is in release 1.1.0.
- README, notebook, results and scripts indexes, and `CITATION.cff` updated for the letter.

## 1.1.0 — 2026-11-06

Release accompanying the version of the manuscript submitted to the *Journal of Periodontal Research*. The model package is unchanged (`periomemory` 1.0.0), so every notebook and test of 1.0.0 gives the same results.

- Notebooks and exports of Experiments 15–17 and 19:
  - 15: intrinsically bistable site and the sample around it, calibrated and matched rechallenge, safe challenges and stopping rules, single versus repeated instrumentation, Weibull functions;
  - 16: sign of adaptation with the defined therapy, and panel data for the revised figures;
  - 17: resolution rate, pro-resolving adjunct, and community memory crossed with host memory;
  - 19: debridement at every recall from treated sites.
- Experiment 19 replaces the repeated-debridement analyses of Experiment 15F (part F2) and Experiment 11 (`debridement_by_sign.csv`) in Figures 5C, S7B and S8A. Those analyses started from a never-diseased site (H = M = A = 0), whereas the paper describes treated sites. Experiment 19 starts from the treated state; from the never-diseased start it reproduces the earlier tables (largest difference about 1e-14).
- `scripts/`: figure scripts for the paper (`make_figures_JPR.py`, `make_figures_JPR_SI.py`, `make_figure_S22.py`, `style.py`), `prepare_figure_data.py`, and the numbers ledger `numbers_ledger_JPR.csv`.
- `results/`: the exports of Experiments 05, 15, 16, 17 and 19 added to `SHA256SUMS.txt` (the archives of Experiments 05 and 06 were already present but not listed).
- README, notebook and results indexes, and `CITATION.cff` updated for the JPR paper.

## 1.0.0 — 2026-10-20

Release accompanying the submitted manuscript.

- Model with adaptive response state A, attachment loss D, generalized target A*(H) = αH − βH² and resolving niche (c).
- Protocols: defined therapy (debridement + 4 units of plaque control), critical challenge, periodic plaque removal with conversion / inflamed-recall / damaging-recall criteria, reduced reset-to-reset map, episodic activity with treatment on detection.
- Notebooks for Experiments 01–14 and Robustness R1–R3; exports of 06B, 07–14 and R1–R3.
- Regression tests against exported values; reference trajectories for the interactive lab.
