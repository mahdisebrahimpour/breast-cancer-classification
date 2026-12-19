# Breast Cancer Classification

Binary classification project on the Wisconsin Breast Cancer dataset (`cancer.csv`) to predict whether a tumor is **Malignant (1)** or **Benign (0)** using scikit-learn pipelines.

## Dataset Overview
- **Samples:** 569 rows
- **Features:** 30 numeric features after dropping `id` and `Unnamed: 32`
- **Target (`diagnosis`):** Mapped from `M` / `B` to `1` (Malignant) and `0` (Benign)

## Key Improvements Over Draft
- Removed non-feature columns (`id`, `Unnamed: 32`) and fixed label mapping.
- Replaced the broken manual Min-Max expression with proper scaling inside `Pipeline`.
- Used `train_test_split` with `test_size=0.15` and `stratify=y` to preserve class balance.
- Added **Confusion Matrix**, **Precision**, **Recall**, and **F1-score** alongside accuracy (prioritizing Malignant recall).
- Added a baseline comparison between **Logistic Regression** and **Random Forest**.

## Project Structure
breast-cancer-classification/
├── cancer.ipynb
├── requirements.txt
├── README.md
└── LICENSE

## Run Locally
pip install -r requirements.txt
jupyter notebook cancer.ipynb

## Notes & Limitations
- This notebook is an educational/portfolio ML demonstration and **not** a clinical diagnostic tool.
- Include `cancer.csv` only if its redistribution license permits; otherwise link the official dataset source here.
