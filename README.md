# kan-mlp-latent-dynamics

The nine notebooks include saved outputs. Open [03](notebooks/03_pendulum_hybrid_spectral.ipynb)
for the pendulum comparison, [05](notebooks/05_adr_case_1c.ipynb) for variable-frequency
advection–diffusion–reaction (ADR), or [06](notebooks/06_cardiac_case_4.ipynb) for cardiac waves.
The [reproduction guide](REPRODUCIBILITY.md) maps each manuscript table and figure to the available experiments.

## Setup

Keep the notebooks and `artifacts/` together. From the repository root on Linux, use Python 3.12.

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/jupyter lab
```

## Recompute the main comparisons

Use **Run All** in a fresh kernel for each notebook. These steps require no training.

1. Run **03** with the defaults for Table 5. It generates 64 held-out trajectories and evaluates the three branches at each of five seeds.
2. Run **05** with the defaults for Table 9. It evaluates three models at each of ten seeds on the same 700 held-out trajectories.
3. Run **06** for the four validation pairs in Table 12. To include the historical PyTorch test in Tables 10–11, set `CASE4_TEST = True` or provide `CASE4_TEST_DIR` before starting Jupyter. The saved output includes this optional test.
4. Run [07](notebooks/07_cross_benchmark_analysis.ipynb) for paired differences and Figure 12, then [08](notebooks/08_paper_figures.ipynb) for parameter–error frontiers. Either can run first. They read scores written locally by the experiment notebooks. Opening a notebook without running it does not create these files.

## Other experiments and training

| Notebook | Default action on a fresh checkout | Other settings |
|---|---|---|
| [00 · Quickstart](notebooks/00_quickstart.ipynb) | Simulate one pendulum trajectory | No training |
| [01 · Pendulum baselines](notebooks/01_pendulum_baselines.ipynb) | Train the compact models at five seeds | `PENDULUM_STUDY = "wide_angle"` |
| [02 · Latent analysis](notebooks/02_pendulum_latent_analysis.ipynb) | Train the pilot models at seed 42, then extend and perturb the rollout | Can resume the pilot from 03 |
| [03 · Pendulum spectra](notebooks/03_pendulum_hybrid_spectral.ipynb) | Evaluate the confirmation weights | `CONFIRMATION_MODE = "full"` to train. Other `CAMPAIGN` choices train the `matched` pilot, `historical` fits or `four_modes` study |
| [04 · Fixed-frequency ADR](notebooks/04_adr_case_1b.ipynb) | Train five models at seed 0 | See the [numerical differences](REPRODUCIBILITY.md#fixed-frequency-adr) from Table 6 |
| [05 · Variable-frequency ADR](notebooks/05_adr_case_1c.ipynb) | Evaluate all ten paired seeds | `ADR_MODE = "full"` to train. Choose `ADR_CAMPAIGN` from `paired`, `reduced` or `architectures` |
| [06 · Cardiac waves](notebooks/06_cardiac_case_4.ipynb) | Evaluate paired validation weights | `CASE4_MODE = "full"` to train. Use `CASE4_CAMPAIGN = "historical"` for seed 0 |

## Data and outputs

- The [manifest](artifacts/manifest.json) lists the bundled weights, pendulum arrays, sampled cardiac data and cardiac test index. The weights support inference. Training resumes from separate local optimizer journals.
- For 04 and 05, point `ADR1B_DATA` and `ADR1C_DATA` to the original `data_1b.npy` and `data_1c_fmax1.0.npy` files, respectively, or let each notebook retrieve its array from the [LDNet archive](https://doi.org/10.5281/zenodo.10436489).
- The optional cardiac test retrieves about 815 MB. For offline use, set `CASE4_TEST_DIR` to the folder containing `sample_201.mat` through `sample_275.mat`. The external loaders verify file hashes. If the server ignores byte ranges, extract the files from the original archive and set the corresponding paths.
- Set `REPRO_ASSETS` to change the artifact directory and `REPRO_OUTPUT` to change the default `outputs/` directory. Use absolute paths. For new training results in 07 and 08, set `SCORE_SOURCE = "training"`. Run 02 and the `matched` campaign of 03 sequentially when sharing an output directory.
