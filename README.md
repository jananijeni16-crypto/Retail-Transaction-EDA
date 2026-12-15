# Retail Transaction Exploratory Data Analysis (EDA)

A Python-based exploratory analysis of retail transactions, covering data quality, customer and product patterns, pricing, returns, delivery, statistical testing and business insights.

## Project snapshot

- **Dataset size:** 100,000 transactions (as documented in the notebook)
- **Original schema:** 18 columns
- **Period:** 1 January 2023 – 30 December 2025
- **Notebook:** `Retail_Transaction_EDA.ipynb`
- **Presentation:** `reports/Retail_Transaction_EDA_Presentation.pptx`

## Analysis included

1. Data loading, inspection and quality checks
2. Feature engineering (return flag, order year/month, age, discount and delivery bands)
3. Numerical and categorical univariate analysis
4. Outlier detection with IQR and Z-score
5. Pearson and Spearman correlation
6. Bivariate and multivariate analysis
7. ANOVA, Kruskal–Wallis, chi-square and Welch's t-tests
8. Variance Inflation Factor (VIF)
9. Skewness, kurtosis and revenue concentration
10. Business insights and recommendations

## Repository structure

```text
retail-transaction-eda/
├── Retail_Transaction_EDA.ipynb
├── reports/
│   └── Retail_Transaction_EDA_Presentation.pptx
├── data/
│   └── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Dataset setup

The CSV dataset was referenced by the original notebook but was **not included in the uploaded files**. Obtain the dataset from its authorized source and save it locally as:

`data/retail_large_dataset.csv`

The notebook's data-loading cell expects this relative path. Do not upload confidential or licensed data to a public repository. If the dataset cannot be shared, keep it local and follow the instructions in `data/README.md`.

## Run locally

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook Retail_Transaction_EDA.ipynb
```

Then run the notebook cells from top to bottom.

## Key findings documented in the notebook

- The dataset contains 100,000 records and 18 original columns, with no missing values reported.
- The recorded date range is 1 January 2023 to 30 December 2025.
- Approximately 85.19% of transactions were not returned and 14.81% were returned.
- Final Price is positively skewed (skewness 0.935); its mean is ₹64,165.72 and median is ₹49,752.39.
- The IQR method flagged 1,335 Final Price observations (1.335%); the Z-score method flagged 503 (0.503%).
- Product Price and Final Price have a strong positive relationship (Pearson r = 0.731); Quantity and Final Price have a moderate positive relationship (r = 0.575).
- The reported hypothesis tests did not find statistically significant differences/associations at the 5% level.
- The notebook reports VIF values of 1.000 for the selected numeric predictors.

These are descriptive/associational findings, not causal claims. Refer to the notebook for methodology and detailed interpretations.

## Limitations and reproducibility notes

- The raw CSV was not part of the upload; analysis cannot be rerun until it is supplied.
- The notebook includes a few summary values in markdown interpretations; rerun the notebook against the intended dataset before publishing results as independently verified.
- The monthly revenue and revenue concentration calculations are included in the notebook; their numerical outputs were not saved in the uploaded notebook.
- Potential outliers are flagged for investigation, not automatically removed.

## Developed By
**Janani B**

Data Science Intern

Nexthikes IT Solutions

Submission Date: 15 December 2026
