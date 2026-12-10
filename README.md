# Studded Tire Checkpoint

DSP image-processing study comparing a classical HOG + stud-candidate SVM with a provided YOLO11n-cls model under simulated roadside-camera degradations.

## Data and model

The dataset and `best.pt` are supplied separately and are deliberately not committed. Place `dataset_v2_split-20261125T220825Z-1-001.zip` and `best.pt` in this project folder, or set `TIRE_DATA_ZIP` and `TIRE_MODEL` to their paths. The notebook copies/extracts images only under `data/original`; generated variants go under `data/blur`, `data/lowlight`, and `data/restored`. It never edits the supplied files.

## Run

1. Create a Python environment and install `requirements.txt`.
2. Open `studded_tire_checkpoint.ipynb` and select that environment's Jupyter kernel.
3. Run all cells from top to bottom. In Colab, upload the zip and `best.pt` to `/content`, then set the two paths in the CONFIG cell.
4. Review the generated tables, figures, validation-selected threshold and memo before submitting. Test results are produced by the notebook; no values are prefilled or invented here.

Random seed: `42`. Model weights are loaded for inference only; no training or weight modification is performed.

## Report

The notebook contains the data audit, classical toolbox and detector, validation-tuned SVM, YOLO baseline, degradation/restoration measurements, robustness metrics with bootstrap confidence intervals, precision-recall analysis, and a memo scaffold. Figures saved by the notebook are written to `figures/`; generated image variants are excluded from Git to keep the repository compact.
