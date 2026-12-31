# Periodontal host-memory model

Code, notebooks and exported data for

> Galli C, Colangelo MT, Rossetti S, Meleti M, Calciolari E. **Inflammatory memory after periodontal therapy: a mathematical model of persistent plaque susceptibility.** Research Letter, *Journal of Periodontal Research*, under revision.

[![DOI](https://zenodo.org/badge/1427527316.svg)](https://doi.org/10.5281/zenodo.23513019)

This repository is the **archived scientific record** of the paper. The interactive teaching site, where the model can be explored in the browser, lives separately at **[periodontal-dynamics-lab](https://github.com/CarloGalliUnipr/periodontal-dynamics-lab)**. Results should be cited from this repository (by DOI and version), not from the interactive site.

Releases 2.x hold only what the Research Letter uses: the model package, Experiment 27 (Figure 1 and the numbers in the letter), Experiment 27B (Section S8 of the Supporting Information, with Tables S1 and S2; added in 2.1.0) and the experiments behind the analyses described in its Supporting Information (Experiments 14–17, with Experiment 11 as an input to 16). Releases 1.0.0 and 1.1.0, which accompanied earlier, longer versions of the manuscript, hold every experiment (01–19 and R1–R3) and the figure scripts of those versions. They remain on Zenodo unchanged (see `CHANGELOG.md`).

> **Not a clinical tool.** The model is phenomenological and uncalibrated; its variables are dimensionless and the time mapping (1 unit ≈ 1.7 days) is illustrative. It does not support choosing recall intervals or predicting patient outcomes.

## Contents

| Folder | What it holds |
|---|---|
| `src/periomemory/` | Python package: the final model (H, M, A, D), equilibria and folds, and the paper's protocols (therapy, critical challenge, periodic plaque removal, reduced map, episodic activity) |
| `tests/` | Regression tests: the package reproduces values exported by the notebooks (about 30 s) |
| `notebooks/` | The Google Colab notebooks of the experiments used by the letter, outputs stripped ([index](notebooks/README.md)) |
| `results/` | The exported data of those experiments, as produced by the notebooks ([index](results/README.md)) |
| `scripts/` | A script that writes the reference trajectories ([index](scripts/README.md)) |
| `reference/` | Reference trajectories for checking other implementations, such as the JavaScript engine of the lab |
| `examples/` | A short script: a treated and a naive site rechallenged at increasing times after therapy |

## The model

A single periodontal site with host inflammatory activity *H*, subgingival community activity *M*, adaptive response state *A* and attachment loss *D*, forced by supragingival plaque *u*:

```
dH/dt = -H + F(M + u; θ0·e^(-A))
dM/dt = r·(-M + G(H) + γ·D·(c + (1 - c)·H))
dA/dt = ε·(A*(H) - A),        A*(H) = α·H - β·H²
dD/dt = δ·[H - hD]+ · (1 - D)

F(S; θ) = Sⁿ / (Sⁿ + θⁿ),     G(H) = H^q / (H^q + K^q)
```

The letter uses the three-variable form of this model: no attachment loss (*D* = 0, γ = 0) and a linear target (*A\** = α*H*, β = 0), as written in its Supporting Information.

The **instant host** sets *A* = *A\**(*H*) at all times. It shares every equilibrium and fold with the memory host, so any difference between the two under the same forcing is an effect of memory. Reference site: n = q = 4, K = 0.9, θ0 = 0.8, r = 1, α = 1. Integration: classical RK4, step 0.1. The extensions of Experiment 17 (resolution rate ρ, pro-resolving adjunct λ, community memory B) are implemented in that notebook and reduce exactly to this model when switched off.

## Quick start

```bash
git clone https://github.com/CarloGalliUnipr/periodontal-host-memory-model.git
cd periodontal-host-memory-model
pip install -e ".[test]"
pytest                       # reproduces exported values
python examples/quickstart.py
```

```python
import numpy as np
import periomemory as pm

p = pm.REFERENCE
print(pm.folds(p))                     # (H_up, u_up, H_down, u_down)
print(pm.stage_boundaries(p))          # D_irr, D_spont under perfect plaque control

m = pm.Model(**p, eps=0.01)            # memory time 1/eps
diseased = pm.tile(pm.eq_state(p, 0.20, "high"), 1)
treated, ok, retained = pm.therapy(m, diseased)   # debridement + ~1 week of plaque control
print(ok, retained)                    # H back to health, ~97% of A retained
```

![Peak response to a 21-day challenge after therapy](docs/quickstart_rechallenge.png)

## Reproducing the letter

**Figure 1 and the numbers in the text.** Open `notebooks/Experiment_27_Letter_Figure.ipynb` in Colab (or Jupyter) and run all cells. It needs no input files, runs in about a minute, checks itself and writes `Experiment_27_EXPORT.zip`, which holds the figure, the source data of each panel and the software versions. The archived copy is in `results/`.

**Section S8, Tables S1 and S2, and the additions to Section S4.** Open `notebooks/Experiment_27B_Minor_Revision.ipynb` and run all cells. It re-analyses the simulations of Experiment 27 with the same model and parameters, needs no input files, runs in under two minutes, compares its output with the printed values and writes `Experiment_27B_EXPORT.zip`. The last cell copies the export to Google Drive in Colab and does nothing elsewhere.

**Analyses described in the Supporting Information.** Experiments 14–17 were run in Google Colab (Python 3.13; versions in each export's `software_versions.txt`). Each notebook writes its outputs to a folder named `…_EXPORT` and zips it; those zips are in `results/`, unchanged, with checksums in `results/SHA256SUMS.txt`. Experiments 15–17 install this package from the repository and build on it, and each checks itself against values exported by earlier experiments (see `all_checks.csv` in each export). Experiment 16 reads the exports of Experiments 11, 14 and 15. The package in `src/` is a cleaned copy of the model and protocol code of `Experiment_14_Revision`; `tests/` verifies that it returns the same numbers.

To rerun an experiment, open its notebook in Colab (or Jupyter, skipping any Google Drive mount cell) and run all cells. Several notebooks have a `FAST = True` switch for a smoke test.

## Citation

Please cite the article and this software (see `CITATION.cff`; GitHub shows a "Cite this repository" button). Each release is archived on Zenodo with its own DOI; the DOI above always resolves to the latest release.

## Licence

Code and notebooks: MIT (see `LICENSE`). Exported data in `results/` and `reference/`: CC BY 4.0 (see `LICENSE-DATA.md`).
