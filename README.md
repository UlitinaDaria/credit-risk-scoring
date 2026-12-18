# Behavioral Credit Risk Scoring and Default Prediction

## Project overview

A behavioral scoring model for predicting the first episode of delinquency lasting at least 90 days within a 365-day horizon. The objective is to balance approval rates with credit risk using monthly customer observations.

## Data

Eight anonymized tables, covering customer characteristics, transactions, credit history and macroeconomic indicators. The final modeling table contains 334,696 observations.

## Methodology

- Exploratory analysis and temporal joins across eight data sources.
- Target construction using a complete 365-day observation horizon.
- Feature engineering, preprocessing pipelines and class weighting.
- Logistic regression and Random Forest baselines with grouped temporal cross-validation.
- Optuna hyperparameter optimization, isotonic probability calibration and business-driven threshold selection.
- Feature importance analysis and model serialization.

Training and validation cover 2013–2016, calibration covers 2017, and the out-of-time test covers 2018.

## Results

The final model is a calibrated Random Forest with a classification threshold of 0.073. Brier score decreased from 0.100622 to 0.064842 on calibration evaluation.

| Business metric | Target | Calibration validation | Test |
| --- | ---: | ---: | ---: |
| Approval rate | ≥65% | 65.91% | 69.75% |
| Default rate among approvals | ≤2% | 0.86% | 1.27% |
| Missed defaults rate | ≤4% | 5.70% | 7.97% |

Two of three business targets were met. Test accuracy was 0.79, with default-class precision 0.34, recall 0.92 and F1-score 0.49.

## Limitations

This is not a deployed lending system. The missed-defaults target was not met. The historical delinquency feature includes the scoring date, which warrants checking feature availability and potential temporal leakage before operational use. Segment-level performance also requires further evaluation.

## Usage

Install dependencies with `pip install -r requirements.txt` and open `credit_risk_scoring.ipynb` in Jupyter. The notebook is in Russian. Reproduction requires authorized access to the original data.
