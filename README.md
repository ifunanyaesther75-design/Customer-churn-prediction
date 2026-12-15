# Customer Churn Prediction

**Okpulor Ifunanyachukwu Esther** · [GitHub: ifunanyaesther75-design](https://github.com/ifunanyaesther75-design)  
Tech4Youth Advanced ICT Skills Training Programme | AI & Machine Learning Track | TechQuest STEM Academy

## 1. Project overview

Identify telecom customers at risk of leaving so retention teams can prioritize outreach. Compare two classifiers and evaluate how many actual churners are correctly detected.

**Business use case:** Binary churn prediction and estimated probability.

## 2. Dataset

[Telco Customer Churn — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) · 7,043 rows × 21 columns.

Download the Kaggle archive, extract `WA_Fn-UseC_-Telco-Customer-Churn.csv` and place it under `data/`.

**Model inputs:** tenure (months), Contract, MonthlyCharges (USD/month)

## 3. Methodology

The combined notebook contains an explanation before every code cell, in the style of the course sample.

1. **Import libraries:** Use pandas for exploration, sklearn for reproducible preprocessing and two classifiers, and joblib for deployment.
2. **Load and inspect data:** Use the exact Kaggle CSV. Inspect schema, shape, dtypes, missing values and duplicate rows before making changes.
3. **Explore churn and charges:** Class imbalance makes accuracy alone insufficient. Plot churn counts and inspect monthly charges by contract.
4. **Clean TotalCharges and define inputs:** Convert text TotalCharges to numeric; audit blanks and duplicates. TotalCharges is deliberately excluded from the deployed three-feature model, so no imputation of this unused field is needed. The model imputes selected inputs using training-fold statistics.
5. **Build preprocessing and classifiers:** Numeric median imputation and scaling plus categorical imputation and one-hot encoding are fitted within each fold. Balanced class weights help prioritize minority churners.
6. **Compare models using training-only cross-validation:** Use five stratified folds and select the best mean churn recall, breaking ties by precision. The held-out test set does not select the model.
7. **Evaluate and interpret:** Report recall, accuracy, precision and F1; inspect false positives and missed churners in the matrix.
8. **Save model and verify inference:** Save preprocessing and classifier together. Verify the loaded object returns identical output for a realistic app input.

## 4. Results and interpretation

Churn recall and accuracy (required), plus precision, F1 and confusion matrix. The winner is chosen on training-only CV recall, not test performance.

After running the notebook, inspect `artifacts/model_comparison.csv`, `artifacts/metrics.json` and the exported figures. The notebook prints plain-language explanations of the observed metrics. Update this section with the measured values and link to the actual chart files before submitting. Do not report estimates as measured results.

## 5. Repository structure

```text
Customer-Churn-Prediction/
├── training_and_analysis.ipynb   # All training, analysis and interpretation
├── streamlit_app.py              # Inference-only interactive app
├── requirements.txt              # Deployment dependencies
├── requirements-dev.txt          # Notebook/test dependencies
├── data/README.md                # Official dataset instructions
├── artifacts/README.md           # Model and evaluation output instructions
├── .gitignore
└── README.md
```

The notebook generates `artifacts/model.joblib`, `metrics.json`, `model_comparison.csv` and diagnostic charts. Commit the generated artifacts after successful execution. Never load an untrusted joblib file.

## 6. Reproduce locally

Use Python 3.12 or 3.13. From this project's root directory:

```bash
python -m venv .venv
```

Activate on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

On macOS/Linux: `source .venv/bin/activate`.

```bash
python -m pip install -r requirements-dev.txt
python -m ipykernel install --user --name tech4youth-capstone --display-name "Tech4Youth capstone"
jupyter nbconvert --to notebook --execute --inplace training_and_analysis.ipynb --ExecutePreprocessor.timeout=600 --ExecutePreprocessor.kernel_name=tech4youth-capstone
py -m streamlit run streamlit_app.py
```

Alternatively open the notebook in Jupyter or VS Code using the virtual environment, then select Restart Kernel and Run All.

## 7. Streamlit application

Inputs: tenure (months), Contract, MonthlyCharges (USD/month)  
Output: Binary churn prediction and estimated probability.

The app loads the model from `artifacts/model.joblib` using `st.cache_resource`. It does not retrain on app startup. Test at least two valid cases and one boundary case locally.

## 8. Deployment and submission

1. Run all notebook cells with the official dataset and verify the saved-model reload check.
2. Push the entire repository, including generated model and metrics, to a public GitHub repository under `mrbenzeal`.
3. Open [Streamlit Community Cloud](https://share.streamlit.io/), create an app using that repository and choose `streamlit_app.py` as the entrypoint. Use Python 3.12 or 3.13 if offered.
4. Test the deployed app in a signed-out browser, including all inputs and prediction output.
5. Add the verified `.streamlit.app` URL to this README and submit it together with the verified public GitHub URL.

- Repository target: `https://github.com/ifunanyaesther75-design/Customer-churn-prediction` 
- Live app: pending deployment.

## 9. Application demonstration

[Open Streamlit application](https://customer-churn-prediction-by-mrbenzeal.streamlit.app). Enter tenure, contract type and monthly charges, then submit the form to review the churn estimate.

The URL is listed in the original repository; I checked public access before sharing.

## 10. Limitations and future improvements

The three-input model intentionally omits service and demographic variables to match the app. Recall-first selection may increase false positives; model probabilities are not calibrated guarantees. Data is historical and not evidence of causality. Validate on fresh independent data before operational use.

## 11. Acknowledgements

- Tech4Youth Advanced ICT Skills Training Programme, One Hope TechHub; capstone reference prepared by Ugwuaba Sunday Vincent, AI and Machine Learning Tutor.
- Course notebooks: Sessions 1, 3, 4 and 10: cleaning, classification, class imbalance and evaluation; the supplied combined churn notebook.
- Dataset provider: [Telco Customer Churn — Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) · 7,043 rows × 21 columns.

This educational project is intended to demonstrate reproducible machine learning, practical model evaluation and user-facing deployment.
