# RAMF: Reliability Aware Multimodal Fusion for Domain Generalizable Human Action Recognition

This repository contains the code of the paper submitted to IEEE Access.

## Contents

| File | Purpose |
|---|---|
| `RAMF.ipynb` | Complete pipeline: data preparation, frozen feature extraction, RAMF training, all baselines, robustness tests, tables and figures |
| `RAMF_control_experiments.ipynb` | Same code as `RAMF.ipynb` with two control plans: the fixed prior weight and in domain reliability targets on EPIC-Kitchens, and RAMF without the style word "a cartoon" on HAC |
| `requirements.txt` | Python packages used |

## Datasets

* **HAC** (human, animal, cartoon): downloaded automatically from the Hugging Face dataset `hdong51/Human-Animal-Cartoon` when Internet is on, or read from a Kaggle input folder.
* **EPIC-Kitchens** (D1, D2, D3, eight verbs, MM-SADA splits): the RGB, flow and audio clips and the `D*_train.pkl` / `D*_test.pkl` split files, from the same Hugging Face repository or a Kaggle input folder.

The notebook looks for the data under `/kaggle/input` first and prints the folder it uses.

## How to run

1. Open `RAMF.ipynb` on Kaggle with a GPU (two T4 GPUs were used) and Internet on.
2. Add the HAC and EPIC-Kitchens folders as inputs, or let the notebook download them.
3. Run all cells. The run trains every method with three seeds on both datasets and takes about 10 hours.
4. Results, tables (CSV and LaTeX) and figures (PNG and PDF) are written to `ramf_runs/` in the working folder.

`RAMF_control_experiments.ipynb` runs the same way. It needs about 3 to 4 hours and reuses the RAMF results of an earlier run when that output is added as an input. Its last cell prints the control tables with a one sided Wilcoxon test over the nine paired runs.

A local run works too: the notebook writes to `./ramf_work` when it is not on Kaggle.

## Main settings

Frozen encoders: CLIP ViT-B/16 for RGB and flow, AST (AudioSet) for audio. Training: AdamW, learning rate 3e-4, weight decay 0.05, 30 epochs, batch size 32, three seeds (0, 1, 2). All other settings are in the `Config` class of the notebook.

## License

MIT, see `LICENSE`.
