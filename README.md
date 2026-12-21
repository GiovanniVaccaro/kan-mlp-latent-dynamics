# kan-mlp-latent-dynamics

Start with [one pendulum trajectory](notebooks/00_quickstart.ipynb) or go straight to an experiment.
Each notebook includes its own equations, data preparation, model and plots. Expand the folded
cells in JupyterLab to inspect details such as optimizer updates and checkpoint recovery.

## Setup

Use Python 3.12 on Linux. From this directory run

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/jupyter lab
```

## Run an experiment

Choose the setting at the top, then use **Run All** in a fresh kernel. Notebooks 01–05 train
or resume from saved state. Set `REPRO_OUTPUT` before starting Jupyter to choose a different
drive or an empty directory for a fresh run.

For a quick check, run [06](notebooks/06_cardiac_case_4.ipynb) with the defaults, then run
07 or 08 in either order. **06 reloads the supplied weights and recomputes validation errors**
on all 20 cardiac trajectories. To retrain or resume the cardiac models, set
`CASE4_MODE = "full"`. Allow at least 1 GiB for optimizer checkpoints plus temporary files.

| Experiment | Setting | Default | Alternatives |
|---|---|---|---|
| 01 · Pendulum baselines | `PENDULUM_STUDY` | `compact` | `wide_angle` |
| 02 · Long rollouts and perturbations | Fixed | Eight modes, seed 42 | — |
| 03 · Errors by frequency | `CAMPAIGN` | `matched` | `historical`, `four_modes` |
| 04 · ADR 1b | Fixed | Five models, seed 0 | — |
| 05 · ADR 1c | `ADR_CAMPAIGN` | `paired` | `reduced`, `architectures` |
| 06 · Cardiac waves | `CASE4_MODE` | `checkpoint` | `full` |
| 06 · Model selection | `CASE4_CAMPAIGN` | `paired` | `historical` |

**Data.** The [manifest](artifacts/manifest.json) identifies the bundled pendulum and cardiac
arrays. For ADR, set `ADR1B_DATA` or `ADR1C_DATA` to the original NumPy file or let the notebook
request the relevant bytes from the [official archive](https://doi.org/10.5281/zenodo.10436489).
The loader checks the SHA-256 digest. Use `REPRO_ASSETS` to change the data directory.

## Compare runs

Open [07](notebooks/07_cross_benchmark_analysis.ipynb) for paired error differences or
[08](notebooks/08_paper_figures.ipynb) for error–parameter Pareto frontiers.
Both analyze the scores available in `REPRO_OUTPUT` (default `outputs/`). Neither trains a
model. With `SCORE_SOURCE = "auto"`, each study uses a single folder in the order
`checkpoint_metrics/`, `metrics/`, then `checkpoint_reports/metrics/` if available.
Use `"checkpoint"` or `"training"` to restrict the source. A fresh run of 06 alone provides
cardiac comparisons. Other studies appear as their scores become available.
See the [coverage index](REPRODUCIBILITY.md) for the selection rules and outputs.
