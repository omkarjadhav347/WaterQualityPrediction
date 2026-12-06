# Water Quality Prediction and Analysis

**VOIS AICTE Batch 2 (2026–2027) – Major Project**

A machine learning project that predicts whether a water sample is potable (safe to drink according to the dataset label) from nine chemical and physical measurements. It covers the full workflow: data inspection, cleaning, visualization, model training, evaluation, feature importance, a sample prediction and saved model files.

> **Disclaimer:** This is a learning project. The models are statistical experiments and **cannot replace official laboratory water testing**. Never use them to decide whether water is safe to drink.

---

## Dataset

- File: `water_potability.csv` (3,276 samples, 10 columns)
- **Features (9):** `ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, `Turbidity`
- **Target:** `Potability` (0 = non-potable, 1 = potable)
- Class balance: 1,998 non-potable (61.0%) and 1,278 potable (39.0%)
- Missing values: `Sulfate` 781 (23.84%), `ph` 491 (14.99%), `Trihalomethanes` 162 (4.95%)
- No duplicate rows, no negative values, and all pH values within 0–14

## Project structure

```
.
├── Water_Quality_Prediction.ipynb   # main notebook (run this)
├── water_potability.csv             # dataset (add this file yourself)
├── saved_models/                    # created when the notebook runs
│   ├── logistic_regression.joblib
│   ├── decision_tree.joblib
│   ├── random_forest.joblib
│   ├── random_forest_tuned.joblib   # from Section 11
│   └── gradient_boosting.joblib     # from Section 11
└── README.md
```

## Setup

Requires Python 3.9+ and Jupyter (or VS Code with the Jupyter extension).

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

Inside a notebook cell, use `%pip install ...` so the packages go into the same environment the notebook uses.

## How to run

1. Put `water_potability.csv` in the same folder as the notebook, or change `DATA_PATH` in the first code cell.
2. Open `Water_Quality_Prediction.ipynb` and run all cells from top to bottom.
3. Models are saved to `saved_models/`. Section 11 includes a grid search and takes a minute or two.

## Notebook outline

| Section | What it does |
|---|---|
| 1. Load and inspect | Shape, types, summary statistics |
| 2. Clean | Missing values, duplicates, class counts, sanity checks |
| 3. Visualize | Class balance, distributions, correlation heatmap, boxplots by potability |
| 4. Split and pipelines | Stratified 80/20 split; pipelines with median imputation (and scaling for Logistic Regression) |
| 5. Train | Logistic Regression, Decision Tree, Random Forest |
| 6. Evaluate | Accuracy, precision, recall, F1, confusion matrices, majority-class baseline |
| 7. Feature importance | Decision Tree and Random Forest |
| 8. Sample prediction | Test a single water reading |
| 9. Save models | Models saved with `joblib` |
| 10. Observations and limitations | Findings and honest caveats |


## Method notes

- **No data leakage:** missing values are filled with the median *inside* each pipeline, so medians are learned from the training data only.
- **Class imbalance:** a stratified split keeps the same class ratio in train and test, and `class_weight="balanced"` is used. Because always predicting "non-potable" already gives about 61% accuracy, models are compared on precision, recall and F1, not accuracy alone.
- **Test set discipline (Section 11):** tuning and threshold choice use cross-validation on the training set only.

## Results (test set, 656 samples)

| Model | Accuracy | Precision | Recall | F1-score |
|---|---|---|---|---|
| Random Forest | 0.652 | 0.567 | 0.461 | 0.509 |
| Logistic Regression | 0.524 | 0.415 | 0.531 | 0.466 |
| Decision Tree | 0.627 | 0.552 | 0.227 | 0.321 |

Majority-class baseline accuracy: 0.610.

- **Best model by F1-score: Random Forest.** Its accuracy is only about 4 points above the baseline.
- **Top features:** Random Forest ranks `ph`, `Sulfate`, `Hardness`, `Chloramines` and `Solids` highest, with importances close together. The Decision Tree relies mostly on `ph` (0.350) and `Sulfate` (0.309).

## Limitations

- Water measurements alone are weak predictors of the potability label, so scores are modest and may not hold on new data.
- About 24% of `Sulfate` and 15% of `ph` values are missing; median imputation is a simple choice.
- The dataset does not document where, when or how samples were collected, or how labels were assigned.
- It excludes biological contaminants, heavy metals and pesticides, which matter for real drinking-water safety.
- Wrongly calling unsafe water "potable" is the dangerous error. Even the Random Forest does this for 90 of 400 non-potable test samples.

## Tech stack

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn, joblib, Jupyter.
