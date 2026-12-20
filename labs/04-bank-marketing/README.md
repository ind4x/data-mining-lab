# Lab 04: Bank Marketing Binary Classification

Predictive modeling pipeline forecasting client term-deposit subscriptions from direct bank marketing campaign records.

## Contents

| Path | Description |
| :--- | :--- |
| [src/bank-marketing-analysis.ipynb](src/bank-marketing-analysis.ipynb) | Classification notebook covering EDA, preprocessing, feature scaling, and model evaluation |
| [data/bank-marketing.csv](data/bank-marketing.csv) | Semicolon-delimited bank marketing dataset (4,119 rows, 20 input features + target) |

## Modeling Pipeline

- **Preprocessing:** Missing/unknown value handling, categorical encoding, train/test split, and `StandardScaler` normalization.
- **Models Compared:** `LogisticRegression` (baseline), `DecisionTreeClassifier`, and `RandomForestClassifier` (Scikit-learn).
- **Evaluation Focus:** F1-Score (primary) and Recall (secondary) to account for class imbalance on the minority subscription class.

## Running the Notebook

```bash
cd src
jupyter notebook bank-marketing-analysis.ipynb
```
