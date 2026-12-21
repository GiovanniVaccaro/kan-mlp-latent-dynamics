# Reproducing the manuscript

Numbering follows the manuscript of 21 December 2026. [Setup and notebook links](README.md)
are in the README. A saved output is visible when opening a notebook. Recomputing it requires
the listed data or training. The package covers the main comparisons and a subset of the
secondary studies. Plots reproduce the underlying quantities where indicated. Layouts may differ.

## Tables

| Table | Notebook and setting | What the notebook reproduces |
|---|---|---|
| 1 · Wide angles | 01 · `wide_angle` | Train three direct models and measure position error. Expansion, pruning and velocity readouts are outside the package. |
| 2 · Regime transfer | — | Smooth-to-jump and jump-to-smooth experiments are outside the package. |
| 3 · Four frequencies | 03 · `four_modes` | Train with and without local loss. Report validation, test and modal threshold crossings. |
| 4 · Eight frequencies, exploratory | 03 · `historical` | Train seeds 42–44 and compute global and band errors on the original 16 test trajectories. |
| 5 · Eight frequencies, confirmation | 03 · `confirmation` | **Saved.** All three branches, seeds 45–49. Best and final validation, test mean and sample SD over seeds, rates and parameter counts. |
| 6 · Fixed-frequency ADR | 04 | **Saved fresh fits.** Five models at seed 0. See the [score comparison](#fixed-frequency-adr). Historical timings are separate. |
| 7 · Staged optimization | 05 and 06 · `full` | Training code specifies the active blocks, calibration and optimizer resets. |
| 8 · Variable-frequency ADR architectures | 05 · `full`, `architectures` | Train seed 0 with five states. Check the direct KAN stopping status before comparing budgets. |
| 9 · Variable-frequency ADR, paired test | 05 · `paired` | **Saved.** All three models at seeds 1–10. Best and final validation, both test subgroups and combined mean and sample SD. |
| 10 · Cardiac models by backend | 06 · `CASE4_TEST = True` | **Saved PyTorch rows.** Five final checkpoints at seed 0. TensorFlow experiments are outside the package. |
| 11 · Cardiac test errors | 06 · same test | **Saved.** Both reference ranges, per-trajectory summaries and trajectory 211 on the full retained grid. |
| 12 · Cardiac replication | 06 · `paired` | **Saved.** Four validation pairs including the early stop. The separate restart is outside the package. |
| 13 · Summary | 01, 03–06 | Interpretation of Tables 1, 5, 6, 9 and 10. The velocity comparison requires separate results. |
| 14 · Pendulum protocols | 01–03 | Compact and direct wide-angle fits, prescribed frequencies, pilot and confirmation. Excludes regime transfer, masking and the learning-rate search. |
| 15 · LDNet protocols | 04–06 | PyTorch schedules including reduced models in 05. Excludes the fixed-time and TensorFlow controls. |
| 16 · Missing observations | — | Random masks, contiguous gaps and mixed forcing are outside the package. |

## Figures

| Figure | Notebook and setting | Coverage |
|---|---|---|
| 1 · Benchmarks | 00, 02–06 | Dataset examples. The overview figure is separate. |
| 2 · Pendulum architectures | 01–03 | Direct and residual models in code. The replacement cascade and typeset diagrams are separate. |
| 3 · LDNet architectures | 04–06 | Model families in code. The manuscript contains the diagrams. |
| 4 · Jump forcing | — | The first jump trajectory and its prediction are outside the package. |
| 5 · Latent geometry | — | The smooth-input confirmation set and velocity readouts are outside the package. |
| 6 · Modal correction | 03 · `historical` | Modal errors. The isolated frozen MLP and squared-error decomposition are separate. |
| 7 · Pilot refinement | 02 or 03 · `matched` | Pilot fits at seed 42. The original elapsed-time traces are separate. |
| 8 · Long rollouts and CPU cost | 02, then 08 | **Saved (a).** Eight validation windows. The CPU benchmark in (b) is separate. |
| 9 · ADR learning curves | 05 · `full`, `architectures` | The fits record validation histories. The paper's curve plot is separate. |
| 10 · Cardiac test errors | 06 · `CASE4_TEST = True` | **Saved.** Test errors by trajectory and time on 2,694 spatial nodes. |
| 11 · Cardiac trajectory 211 | 06 · same test | **Saved.** Excitation maps after the second stimulus. |
| 12 · Paired differences | 03 and 05, then 07 | **Saved.** Individual seeds, means and 95% paired bootstrap intervals for both panels. |
| 13 · Pendulum frontiers | 08 | Partial. The parameter plots use available models. The historical sweep, extra rate trials and timings are outside the package. |
| 14 · LDNet frontiers | 05 and 06, then 08 | (a) Historical timing is separate. (b) Run 05 with `full`, `architectures` for the seed-0 model set. (c) **Saved** full-grid PyTorch test frontier from 06. |

## Eight-mode pendulum

The pilot at seed 42 used 0.005 for both corrections. The confirmation used the rates selected
on pilot validation. At each seed from 45 to 49, all three branches start from one MLP selected
on validation during 5,000 Adam updates. Continuation retains Adam's state at 0.000625.
Both corrections freeze the MLP and start new Adam optimizers, at 0.0025 for the MLP
and 0.005 for the KAN. Each branch runs for 1,000 updates. Update zero is eligible for selection.

Notebook 03 evaluates the selected and final weights on validation, then generates 32 new
pairs of opposite-sign test inputs. The test uses only the selected weights. Mean relative
test errors across seeds are 5.6118% for continuation, 5.1803% for the MLP residual and
3.5136% for the KAN residual. The pilot and confirmation have separate output folders.

## Fixed-frequency ADR

Table 6 reports the historical fits. They resumed from saved BFGS states after 50 Adam
updates and 150 BFGS iterations. Notebook 04 starts from initialization and preserves
the BFGS state across the same boundary. Both compare validation scores during the
300-iteration continuation. The paper's timings cover only that continuation.

| Model | Table 6 validation NRMSE (%) | Saved 04 validation NRMSE (%) |
|---|---:|---:|
| LDNet | 1.0769 | 1.0713 |
| LDNet, reduced Adam rate | 0.9667 | 0.9670 |
| LDNet, standardized inputs | 0.9283 | 0.9284 |
| Compact spline cascade | 0.8701 | 0.8725 |
| Compact spline residual | 1.0441 | 1.0463 |

All five scores agree at the end of Adam. Small differences emerge during BFGS.
The largest gap between selected scores is 0.00562 percentage points, computed
before rounding. The ranking is unchanged. The original weights are unavailable,
so the exact cause remains unresolved.

## Variable-frequency ADR

Notebook 05 uses a five-state PyTorch model with wrapped phase and field MSE.
The original TensorFlow tutorial uses four states and weight regularization.
Rows 0–99 train the models and rows 100–199 select the checkpoints. Rows 200–299
were inspected earlier and are excluded. All ten seeds share the same 700 test
trajectories, rows 300–999. Both validation and test NRMSE use the training range.

| Model | Test 1–3 (%) | Test 4–10 (%) | Test 1–10, mean ± sample SD (%) |
|---|---:|---:|---:|
| LDNet | 0.4852 | 0.4718 | 0.4758 ± 0.0628 |
| MLP cascade | 0.3925 | 0.3972 | 0.3958 ± 0.0251 |
| Chebyshev cascade | 0.3739 | 0.3926 | 0.3870 ± 0.0369 |

## Cardiac waves

The default run of 06 evaluates four validation-selected pairs on 20 trajectories,
with 50 spatial samples per frame. The seed 4 cascade stopped at 603 of 4,000 BFGS
iterations. Notebook 07 retains that pair. Notebook 08 excludes incomplete fits
from full-budget frontiers and skips comparisons with only one eligible model.

The optional test uses the five final PyTorch checkpoints from seed 0 on trajectories
201–275, with 180 times and 2,694 nodes. In checkpoint mode, enabling the test
also loads the historical models when the paired campaign is selected. In full
mode, choose `historical` to test freshly trained models. Validation uses the training
range. Table 10 uses the test range for test scores and Table 11 reports both ranges.

The wide cascade beat LDNet on 72 of 75 trajectories. The other three (202, 211 and
213) accounted for 97.28% of its squared error. The learned-scale model was chosen
for further analysis after inspecting the test scores. Its comparison is retrospective.

## Saved outputs and fresh runs

- The saved cells in 01 and 02 use completed compact and pilot fits. These weights are
  outside the release. A fresh run trains the models. Notebook 04 retains its own training outputs.
- The [manifest](artifacts/manifest.json) identifies the files used for checkpoint evaluation
  in 03, 05 and 06. The notebooks recompute errors from model predictions. The supplied
  weights do not contain optimizer states. Run `full` to train and save local optimizer journals.
- Under `REPRO_OUTPUT` (default `outputs/`), training writes `metrics/`, checkpoint evaluation
  writes `checkpoint_metrics/` and analyses write `exports/<SCORE_SOURCE>/`. The saved
  displays in 07 and 08 cover 136 score records across seven studies. The individual JSON
  files are generated locally. A new run shows only studies present in that output directory.
- `SCORE_SOURCE = "auto"` selects one directory per study, in order of precedence
  `checkpoint_metrics/`, `metrics/`, then the older `checkpoint_reports/metrics/`.
  It never merges missing seeds from a second directory. Select `checkpoint` or `training`
  to restrict the source. Use an empty output directory to isolate a new reproduction.
- Notebook 07 resamples seeds and independent test inputs with replacement in 10,000
  paired draws. It keeps both members of each pendulum pair together. It writes
  `paired_scores.csv`, `paired_intervals.csv` and `paired_test_differences.png` when
  the required records are available. The intervals condition on the training dataset.
- Notebook 08 writes `results.csv`, individual frontiers and mean test frontiers for
  complete Tables 5 and 9. Pendulum residual plots count parameters updated in each branch.
  Both residuals also retain 200 frozen parameters. Other plots count active model parameters.
