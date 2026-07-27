# Financial Inclusion in Africa — ML Lifecycle Reference Project

## What this is
A portfolio-grade, end-to-end machine learning project for the Zindi
"Financial Inclusion in Africa" competition. Binary classification:
predict whether an individual has a bank account, from survey data
(Kenya, Rwanda, Tanzania, Uganda). This repo is a TEACHING REFERENCE —
documentation quality matters as much as model score.

## The problem
- Task: binary classification, target = `bank_account` (yes/no)
- Unit of prediction: one surveyed individual per row
- Submission ID format: `uniqueid x country`
- Metric: competition scores on ERROR RATE (fraction predicted wrong),
  i.e. `1 - accuracy`. Lower is better.

## Non-negotiable standards
- Use a scikit-learn `Pipeline` + `ColumnTransformer`, fit ONLY on
  training data. NEVER fit encoders/scalers on the test set — this
  prevents data leakage. (The popular Zindi tutorial gets this wrong;
  we do it right on purpose.)
- Always compute a majority-class baseline BEFORE any model. No model
  score is reported without the baseline next to it.
- Every code cell is preceded by a markdown cell explaining WHAT and WHY.

## Repo structure
- `financial_inclusion.ipynb` — the single showcase notebook
- `data/` — Train.csv, Test.csv, SampleSubmission.csv, VariableDefinition.csv
- `README.md`, `requirements.txt`, `.gitignore`

## Notebook section order (markdown headers)
Problem Framing → Data Loading → EDA → Preprocessing & Feature
Engineering → Modeling → Evaluation → Submission