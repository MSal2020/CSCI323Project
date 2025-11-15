# FER2013 Dataset Instructions

1. Download FER2013 from Kaggle: https://www.kaggle.com/datasets/msambare/fer2013 or the original ICML 2013 release.
2. Extract the archive so you have `train` and `test` directories with the seven emotion classes (`angry`, `disgust`, `fear`, `happy`, `neutral`, `sad`, `surprise`).
3. Place the folders under `fer2013_data/` at the repo root:
   ```
   fer2013_data/
     train/
       angry/
       ...
     test/
       angry/
       ...
   ```
4. The preprocessing and training notebooks assume this exact relative path. Update the `DATASET_PATH` variable inside the notebooks only if you choose a different location.
