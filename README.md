# Interpretable phishing email detection

Classifies emails as phishing or legitimate using hand-built features, so each prediction can be explained.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nodexxplorer/machine-learning/blob/main/fortune_research_(1).ipynb)

## Data

[Phishing Email Dataset](https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset) on Kaggle. 82,078 emails were used after cleaning (42,845 phishing, 39,233 legitimate).

## Method

1. Extract 56 candidate features (URL, content, header and others).
2. Drop low-variance features, then apply recursive feature elimination. Nine remain.
3. Tune XGBoost, Random Forest, Decision Tree and Logistic Regression with 5-fold cross-validation.
4. Compare them on a held-out test set, with McNemar's test.

## Test results

| Model | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|---|
| Random Forest | 81.7% | 83.3% | 81.2% | 82.2% | 0.904 |
| XGBoost | 81.1% | 82.8% | 80.7% | 81.7% | 0.899 |
| Decision Tree | 78.3% | 79.9% | 78.2% | 79.0% | 0.863 |
| Logistic Regression | 64.4% | 61.7% | 83.6% | 71.0% | 0.690 |

## Limitation

The nine selected features are all text features. No URL or header feature survived selection. The file used here holds pre-processed text in a single column, which likely removes the structure those features depend on. Testing them needs a source with raw emails.

## Run it

Open the notebook in Colab and run all cells. Hyperparameter search takes close to an hour.
