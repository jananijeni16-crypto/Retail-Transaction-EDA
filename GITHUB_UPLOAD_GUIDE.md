# GitHub upload guide

1. Sign in at https://github.com and click **New repository**.
2. Name it `retail-transaction-eda`.
3. Choose **Public** for a portfolio project (or Private if required). Do not upload confidential data.
4. Create the repository.
5. Click **Add file → Upload files**.
6. Extract the project ZIP on your computer, open the extracted folder, and upload:
   - `README.md`
   - `Retail_Transaction_EDA.ipynb`
   - `requirements.txt`
   - `.gitignore`
   - `LICENSE`
   - `data/README.md`
   - `reports/Retail_Transaction_EDA_Presentation.pptx`
7. Add a commit message such as `Add retail transaction EDA project`.
8. Click **Commit changes**.

## Add the CSV dataset
The CSV was not included in the uploaded notebook. Put the authorized file at `data/retail_large_dataset.csv` on your computer. The `.gitignore` intentionally excludes CSV files in `data/` so a private or licensed dataset is not accidentally published. Only upload it if you have permission to redistribute it.

## Suggested repository description
`Exploratory data analysis of 100K retail transactions using Python, statistical analysis and visual storytelling.`

## Suggested topics
`python`, `exploratory-data-analysis`, `pandas`, `data-visualization`, `retail-analytics`, `seaborn`, `scipy`
