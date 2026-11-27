# Diabetes Screening Model

A logistic regression screening tool that ranks community health check participants by diabetes risk, so that a clinic with a limited testing budget can decide who to refer for confirmatory testing first.

## Overview

A wellness clinic runs free community health checks and provides the HbA1c test, the gold standard for diabetes diagnosis, free of charge. The test costs money and clinic time, so only a limited number of participants can be sent for it. At present nurses decide by eye.

This model replaces that judgement with a risk score built from six inputs that can be collected at a registration table in under a minute. Participants scoring at or above a data derived threshold are referred for blood glucose and HbA1c testing. Everyone else is still counselled on prevention.

The model does not diagnose. It triages, so that limited testing capacity reaches the people most likely to benefit from it.

## Dataset

The CDC Diabetes Health Indicators dataset from the UCI Machine Learning Repository, derived from the Behavioral Risk Factor Surveillance System. 253,680 survey responses across 22 columns.

The target is imbalanced at 13.93 per cent positive, which sets a no skill baseline accuracy of 86.07 per cent. That imbalance drives three decisions in the notebook: the choice of recall over accuracy as the scoring metric, the stratified train and test split, and the balanced class weighting on the model.

## Features

Six inputs, chosen because a clinic can collect all of them at registration:

| Feature | Source | Weight |
| --- | --- | --- |
| BMI | calculated from measured height and weight | +0.5900 |
| High blood pressure | previously diagnosed, self reported | +0.5554 |
| Age band | converted from stated age | +0.5325 |
| Smoker | self reported | +0.1159 |
| Physical activity | self reported, past 30 days | -0.1552 |
| Heavy alcohol consumption | self reported | -0.2044 |

Five of the six are modifiable, which makes the tool useful for prevention rather than only detection. Blood glucose is deliberately excluded as an input, since deciding who receives that test is the model's entire purpose.

## Results

Evaluated on a held out test set of 50,736 participants:

| Metric | Value |
| --- | --- |
| Recall | 0.7468 |
| Precision | 0.2733 |
| ROC AUC | 0.7768 |
| Accuracy | 0.6881 (baseline 0.8607) |

Accuracy sits below the baseline by design. Balanced class weighting trades accuracy away to catch cases, and without it the model flags almost nobody. Recall and the confusion matrix are the figures that matter here.

The referral threshold is set from the data rather than chosen. Taking the mean of each feature across diabetic respondents in the training set produces an average diabetic profile, which the model scores at 0.6388. That score becomes the threshold, giving a rule a clinician can state plainly: refer anyone who looks at least as risky as the average person who already has the condition.

At that threshold the clinic refers 22.8 per cent of attendees, catches 53.3 per cent of real cases, and 32.6 per cent of referrals return positive. The threshold is a dial, and lowering it brings more people in as testing capacity allows.

## Techniques Covered

**Class imbalance.** Baseline establishment, stratified splitting, balanced class weighting, and metric selection appropriate to a rare positive class.

**Duplicate analysis.** 24,206 exact duplicate rows were retained after checking that the diabetic rate inside them (1.35 per cent) differed sharply from the unique rows (15.99 per cent), meaning removal would have reshaped the problem rather than tidied it.

**Feature scaling in a pipeline.** `StandardScaler` chained to the model so scaling parameters are learned from the training split alone.

**Hyperparameter tuning.** `GridSearchCV` across eight combinations with five fold cross validation, scored on recall.

**Evaluation.** Confusion matrix, classification report, ROC AUC, and interpretation of coefficient weights on scaled features.

**Threshold setting.** A profile based method for deriving an operating threshold from the data rather than defaulting to 0.50.

**Model persistence.** The complete pipeline saved with `joblib` and verified by reloading and scoring.

## Repository Structure

```
.
├── Diabetes Screening Machine Learning Model.ipynb                                          # the full workflow, ten steps
├── diabetes_screening_model_v1.joblib                                                       # the saved pipeline, scaler and model
├── Diabetes Screening Machine Learning Model by Egwuogu Ibukun Documentation.docx           # technical write up of each decision
└── README.md
```

## Running the Notebook

```bash
pip install pandas numpy scikit-learn joblib jupyter
jupyter notebook "Diabetes Screening Machine Learning Model.ipynb"
```

Download the dataset from the UCI repository and set the path near the top of the notebook before running. It is not included here because of its size.

## A Note on One Coefficient

Heavy alcohol consumption carries a negative weight, meaning it lowers predicted risk. This was investigated rather than removed. Age accounts for roughly a tenth of it. The more likely explanations are reverse causation, since a new diagnosis usually prompts people to cut down and this survey records both at the same moment, and the high bar the survey sets for heavy drinking, which people already in poor health may not meet.

The column was retained because it genuinely improves ranking performance. It is a predictive weight, not a causal effect, and should not be read as health advice.

## References

1. CDC Diabetes Health Indicators, UCI Machine Learning Repository, dataset 891. https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators

## Author

**Ibukun Egwuogu**

Data analyst and Power BI developer working in Python, SQL and Power BI.
