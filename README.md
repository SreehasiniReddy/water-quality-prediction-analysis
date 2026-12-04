# Water Quality Prediction and Analysis

**VOIS AICTE Batch 2 (2026–2027) — Major Project**

## Project overview
This project explores water-quality measurements and trains supervised classification models to predict the dataset's `Potability` label (0 = non-potable, 1 = potable). It is an educational screening exercise, not a drinking-water safety certification.

## Dataset
- Samples: 3,276
- Columns: 10 (9 input features + 1 target)
- Target distribution: 1,998 non-potable and 1,278 potable
- Missing values: pH = 491, Sulfate = 781, Trihalomethanes = 162
- Duplicate rows: 0

## Workflow
1. Load and inspect the CSV.
2. Explore missing values, duplicates and target balance.
3. Perform exploratory data analysis and visualizations.
4. Split data into training and testing sets (80:20, stratified, random_state=42).
5. Train Logistic Regression, Decision Tree and Random Forest pipelines.
6. Evaluate with accuracy, precision, recall, F1-score and confusion matrices.
7. Inspect Random Forest feature importance.
8. Test an illustrative sample and save the trained model pipelines.

## Recorded test results
The metrics below are from the notebook's 80:20 stratified split. Precision, recall and F1-score are calculated for the positive (potable) class.

| Model               |   Accuracy |   Precision |   Recall |   F1-Score |
|:--------------------|-----------:|------------:|---------:|-----------:|
| Decision Tree       |     0.5960 |      0.4813 |   0.4531 |     0.4668 |
| Random Forest       |     0.6677 |      0.6484 |   0.3242 |     0.4323 |
| Logistic Regression |     0.6098 |      0.0000 |   0.0000 |     0.0000 |

Decision Tree has the highest potable-class F1-score in this run (0.4668); Random Forest has the highest accuracy (0.6677). Choose a model based on the evaluation objective, not accuracy alone.

## Run in Google Colab
1. Open the `.ipynb` file in Google Colab.
2. Run the cells from top to bottom.
3. When prompted, upload `data/water_potability.csv` (or the provided CSV file).
4. Run the prediction and model-export cells near the end.

## Repository structure
```text
.
├── Water_Quality_Prediction_Analysis.ipynb
├── data/
│   └── water_potability.csv
├── models/
│   ├── logistic_regression.pkl
│   ├── decision_tree.pkl
│   └── random_forest.pkl
├── results/
│   ├── model_metrics.csv
│   ├── feature_importance.csv
│   └── visualization PNG files
├── README.md
├── requirements.txt
└── .gitignore
```

## Limitations and responsible use
- The dataset has missing values and unequal class counts.
- The models are evaluated on one train/test split; further cross-validation and tuning may change results.
- Feature importance is model-specific and does not establish causation.
- A prediction from this project cannot certify drinking-water safety. Actual laboratory testing and relevant regulatory standards are essential.

## Student details
- Student name: [Enter your name]
- College: [Enter your college]
- AICTE Student ID: [Enter the ID from your offer letter]
- Course: Introduction to Machine Learning
