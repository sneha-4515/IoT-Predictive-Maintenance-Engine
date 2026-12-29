# FactoryGuard AI: IoT Predictive Maintenance

Predicts whether a machine will fail in the next 24 hours, using hourly sensor readings from 100 machines over one year.

**Notebook:** [FactoryGuard_AI_Week1_to_4.ipynb](Notebooks/FactoryGuard_AI_Week1_to_4.ipynb)

## Results

Tested on November and December, which the model never saw. It uses sensor readings and basic machine details only.

| Measure | Tuned XGBoost | Random guessing |
|---|---|---|
| ROC-AUC | **0.972** | 0.5 |
| PR-AUC | **0.317** | 0.019 |

At the chosen alert threshold:

- **Recall 77%, precision 26%** for hourly alerts (F1 0.39).
- **110 of 111 failures** had at least one alert in the 24 hours before.
- **The cost:** about 7 hours of false alerts per machine per week.

Models compared on validation data (September and October):

| Model | ROC-AUC | PR-AUC |
|---|---|---|
| XGBoost (tuned) | 0.977 | 0.363 |
| Random Forest | 0.977 | 0.332 |
| XGBoost | 0.976 | 0.319 |
| Logistic Regression | 0.960 | 0.270 |

## Approach

1. **Target:** each hour is marked 1 if the machine fails in the following 24 hours. The notebook checks this against a real failure.
2. **Features:** recent readings, 4-hour averages, and 24-hour averages and spread for voltage, rotation, pressure and vibration, plus machine model and age.
3. **Split:** by time, with 24-hour gaps so no period can see into the next.
4. **Tuning:** randomized search with time-ordered folds, scored on PR-AUC because only about 2% of hours come before a failure.
5. **Explanations:** SHAP shows that 24-hour averages matter most. Before failures, vibration, pressure and voltage rise while rotation drops.
6. **API:** a small Flask app returns a failure score, an alert and the main reasons.

## Limitations

- **Simulated data:** this is the Microsoft Azure Predictive Maintenance dataset, so real machines will be harder to predict.
- **Error log left out:** adding it raises PR-AUC to 0.998, but only because an error is logged exactly 24 hours before 702 of the 719 failures. That pattern would not hold in a real factory.
- **Same machines:** the test covers later dates for the same 100 machines, not machines the model has never seen.
- **Scores are not exact probabilities:** use them to rank risk.

## Run it

Open the notebook in Colab with the badge at the top and choose **Run all**. It downloads the telemetry file (80 MB) and takes a few minutes. The last section starts the API and tests it.

## Files

- `Notebooks/FactoryGuard_AI_Week1_to_4.ipynb`: the full project
- `Data/`: failures, errors, maintenance and machine details

## Tech stack

Python, pandas, scikit-learn, XGBoost, SHAP, Flask, Matplotlib

## Authors

**Sneha** · [GitHub](https://github.com/sneha-4515) · [LinkedIn](https://www.linkedin.com/in/snehagoyaljain/)

Team project with Darshit Shingala and Rudra Thumar.
