# INF 321 Final Project 2: "Why Are They Leaving?" Bank Customer Churn

Group project for INF 321 Machine Learning (SDU): supervised learning, customer segmentation and hypothesis testing on the *Churn Modelling* dataset (10,000 bank customers).

## Files

| File | What it is |
|---|---|
| `final_project_bank_churn.ipynb` | Main notebook, Parts A–G, with outputs |
| `final_project_slides.pdf` | Presentation slides |
| `predictions.csv` | Test-set predictions (`id`, `prediction` = probability that `Exited = 1`) |
| `data/Churn_Modelling.csv` | Public copy of the dataset (Hugging Face `An24/Churn_Modelling`) |
| `data/churn_train.csv`, `data/churn_test_features.csv` | Stratified 80/20 split of the public copy |

## Results

- Best model: XGBoost, ROC-AUC 0.865 (10-fold CV) and 0.864 (validation).
- Calling the top 10% by risk: 128 of 160 called customers really left (lift 3.9).
- Churn in Germany is about twice that in France and Spain, even after matching balance, activity and age.
- Customers with 3–4 products churn at 86%, against 18% for 1–2 products.

## Running

Python with pandas, numpy, matplotlib, scipy, scikit-learn and xgboost. Open the notebook from this folder and run all cells (about 35 seconds).
