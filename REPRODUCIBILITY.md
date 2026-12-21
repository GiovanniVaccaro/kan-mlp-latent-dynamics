# Experiment coverage

Each training notebook can start from raw data or the supplied arrays. Notebooks 02 and 03
can reuse the same matched checkpoints. Run them sequentially if they share an output directory.

| Notebook | Full experiment | Generated output |
|---|---|---|
| [00 Quickstart](notebooks/00_quickstart.ipynb) | Physical pendulum solver | Forcing and observed trajectory |
| [01 Pendulum baselines](notebooks/01_pendulum_baselines.ipynb) | Five compact seeds or three wide-angle fits | Validation and test errors, predicted trajectories |
| [02 Long rollouts](notebooks/02_pendulum_latent_analysis.ipynb) | Shared MLP and three refinements, seed 42 | Eight validation windows and matched perturbations |
| [03 Spectra](notebooks/03_pendulum_hybrid_spectral.ipynb) | Matched refinements, historical eight-mode fits or four-mode local loss | Complex Fourier errors, slow and fast bands, four-mode threshold crossings |
| [04 ADR 1b](notebooks/04_adr_case_1b.ipynb) | Five joint fits, 50 Adam and up to 450 BFGS iterations | Validation curves and profiles, best NRMSE from update 200 onward |
| [05 ADR 1c](notebooks/05_adr_case_1c.ipynb) | Three paired seeds, reduced latent states or seed-0 architectures | Validation NRMSE and, for the paired study, test NRMSE on 700 reserved trajectories |
| [06 Cardiac waves](notebooks/06_cardiac_case_4.ipynb) | Evaluate stored weights or train four paired seeds or five historical models at seed 0 | Validation NRMSE at the best paired checkpoints or final historical checkpoints |
| [07 Paired comparisons](notebooks/07_cross_benchmark_analysis.ipynb) | Match study, seed, split and metric | Error differences in percentage points, sample spread and stop flags |
| [08 Pareto plots](notebooks/08_paper_figures.ipynb) | Compare eligible models within each group | CSV, parameter–error frontiers and optional rollout plot |

## Reading the results

- Notebook 06 verifies the data and weight hashes, restores the model and its calibration,
  and recomputes the rollout. `artifacts/case4_checkpoints.pt` contains 13 sets of model weights
  and run metadata. It contains no scores or optimizer state. Training resumes only from
  the separate journals created in `full` mode.
- The default cardiac comparison includes four LDNet–cascade pairs. The seed 4 cascade
  stopped at 603 of 4000 BFGS iterations. All four pairs enter 07, and three enter the
  full-budget frontiers in 08. Set `CASE4_CAMPAIGN = "historical"` in 06 to add seed 0
  as a separate study with final weights.
- The ADR 1c paired study uses five latent coordinates, wrapped phase and field MSE in PyTorch.
  The authors' TensorFlow tutorial uses four coordinates and weight regularization.
- Notebook 07 retains early stops in the paired summaries. Notebook 08 records them in the CSV
  and excludes them from full-budget frontiers. The matched pendulum plots count parameters
  updated in each branch. Other plots count active model parameters.
- Notebook 08 needs at least two eligible models per group. It saves every seed and displays
  the first available seed for each study, split and metric. The paper also uses historical
  timing data, a broader pendulum sweep and full-grid cardiac test scores outside this package.

Training scores go to `outputs/metrics`, checkpoint evaluations to `outputs/checkpoint_metrics`,
diagnostics to `outputs/diagnostics` and figures and CSV to `outputs/exports/<SCORE_SOURCE>`.
The comparison notebooks show the selected folder for each study. They never fill missing
seeds from a second folder. Earlier local checkpoint evaluations under `checkpoint_reports/metrics`
can supply missing studies. Archived log scores are excluded. Set `REPRO_OUTPUT` to change
the root for all notebooks.
