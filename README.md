# CSCI323 Facial Expression Recognition

This repository contains the Mac-ready notebooks, outputs, and instructions required to reproduce the FER experiments described in our report. It is designed so you can clone it directly to GitHub.

## Contents
- `03_Data_Preprocessing_Mac.ipynb`
- `04_VGG16_Training_Mac.ipynb`
- `05_ResNet50_Training_Mac.ipynb`
- `06_EfficientNetB0_Training_Mac.ipynb`
- `04-Results/` (saved figures, metrics, and trained weights)
- `data/` (instructions for obtaining FER2013)

## Environment Setup
1. macOS 14+ with Metal GPU acceleration recommended.
2. Python 3.11+ (tested on 3.11.7).
3. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv_metal
   source venv_metal/bin/activate
   pip install --upgrade pip
   pip install tensorflow-macos tensorflow-metal pandas numpy matplotlib seaborn scikit-learn
   ```
4. (Optional) Install JupyterLab/Notebook: `pip install jupyterlab`.

## Dataset
FER2013 is not redistributed here due to size. Download from Kaggle or the original FER2013 release, then place it under `fer2013_data/` so the folder structure matches:
```
fer2013_data/
  train/angry ...
  train/disgust ...
  ...
  test/surprise ...
```
See `data/FER2013_DOWNLOAD.md` for quick links.

## Reproducing Results
1. **Preprocessing** – run `03_Data_Preprocessing_Mac.ipynb` to compute class weights and verify dataset stats. Outputs land under `04-Results/` (e.g., `class_weights.npy`).
2. **Training notebooks** – run each of the three training notebooks. They reuse `04-Results/class_weights.npy`, write histories, metrics, confusion matrices, and save best `.keras` checkpoints to `04-Results/`.
3. **Figures & Tables** – the notebooks export training curves, confusion matrices, per-class metrics, etc. These match the report figures (see `04-Results/Figures`) and tables (`04-Results/Metrics`).

## Key Outputs
- Training curves: `04-Results/Figures/*_training_curves.png`
- Confusion matrices (count + normalized): `04-Results/Figures`
- Metrics: `04-Results/Metrics/*.csv`, `*.txt`, `*_training_summary.json`
- Best models: `04-Results/Models/*.keras`



## Model Weights
Trained `.keras` checkpoints exceed GitHub's 100 MB limit, so they are not committed. Re-run the training notebooks to regenerate them, or store them externally (e.g., release assets, cloud storage) and update this README with the download link if sharing publicly.
