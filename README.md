# EZNX-ATLAS-A Kaggle Training

This repository contains the Kaggle training workflow for the
EZNX-ATLAS-A Scientific Reports campaign.

Main files:
- `kaggle_notebook.ipynb`: end-to-end Kaggle notebook
- `run_experiments_v2.py`: orchestrates the campaign
- `atlas_a_v5_multiseed_v2.py`: single-run training script
- `analyze_multiseed_v2.py`: aggregate statistical analysis
- `compute_calibration.py`: calibration metrics
- `compute_subgroups.py`: subgroup analyses
- `evaluate_missingness_v2.py`: missingness stress-test
- `index_construction.py`: PTB-XL index builder

The notebook is designed to:
- detect PTB-XL 1.0.3 inside Kaggle inputs;
- clone the code automatically from GitHub;
- build `index_complete.parquet`;
- run the training campaign with auto-resume;
- package outputs for download.
