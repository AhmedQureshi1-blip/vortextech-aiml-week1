# vortextech-aiml-week1# vortextech-aiml-week1

Week 1 submission — Vortex Tech AI & ML Internship Track: **Data Cleaning and Exploratory Analysis**.

## What this is

A Jupyter notebook (`week1_data_cleaning_eda.ipynb`) that takes the Titanic passenger dataset
(891 rows, 15 columns — the standard "Titanic" dataset also available on Kaggle) and:

- Identifies missing values, duplicate rows, and incorrect/inefficient data types
- Cleans the data with a written justification for each decision (median-fill for skewed
  numerical data, mode-fill for near-complete categorical columns, `"Unknown"` for a column too
  sparse to impute, dropping true duplicates, converting text columns to `category` dtype)
- Produces summary statistics (`.describe()`, group-level medians, survival rate, value counts)
- Produces two visualizations: a histogram of passenger age and a bar chart of survival rate by
  class
- Explains each step in markdown cells alongside the code

The cleaned dataset is exported as `titanic_cleaned.csv`.

## How to run it

1. Clone this repo.
2. Install dependencies:
   ```
   pip install pandas matplotlib seaborn jupyter
   ```
3. Launch Jupyter and open the notebook:
   ```
   jupyter notebook week1_data_cleaning_eda.ipynb
   ```
4. Run all cells top to bottom (`Cell -> Run All`). The notebook downloads/reads `titanic.csv`
   from this repo, so no external download is needed.

## Files

- `week1_data_cleaning_eda.ipynb` — the main deliverable
- `titanic.csv` — the raw dataset
- `titanic_cleaned.csv` — the cleaned dataset produced by the notebook
- `README.md` — this file
