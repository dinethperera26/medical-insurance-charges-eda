# Medical Insurance Charges: Exploratory Data Analysis

Exploratory data analysis of individual medical insurance charges, completed for
DS 3003 (Data Analysis Project I), Group 07.

## Question

What drives medical insurance charges, and do the customer characteristics act
independently or combine to change their effect?

## Dataset

[Medical Cost Personal Datasets](https://www.kaggle.com/datasets/mirichoi0218/insurance)
from Kaggle: 1,338 customers described by age, sex, BMI, number of children,
smoking status and region, with the medical charges billed as the response.
One duplicate row was removed, leaving 1,337 customers. See `data/README.md`
for download instructions.

## Main findings

- Smoking status is the dominant driver of charges, at every age, BMI level and family size.
- Charges rise steadily with age in both smokers and non-smokers.
- BMI matters mainly together with smoking (a smoker x BMI interaction).
- Number of children and region have little effect once smoking is taken into account.
- The extreme charges are genuine high-cost customers, mostly obese smokers, not errors.

## Method in brief

- 80/20 train-test split, stratified by smoking status. All exploration uses the training set only.
- Univariate and bivariate plots, Kruskal-Wallis and chi-square tests, Pearson and Spearman correlations.
- Outlier checks with Isolation Forest and Mahalanobis distance.

## Repository structure

    notebooks/    EDA notebook
    figures/      plots used in the report
    report/       final EDA report
    data/         dataset download instructions

## How to run

1. Download `insurance.csv` as described in `data/README.md` and place it in `data/`.
2. Install the requirements: `pip install -r requirements.txt`
3. Open `notebooks/01_eda.ipynb` and run all cells, or open it in Google Colab.

## Next steps

Predictive modelling (advanced analysis) will be added in a separate notebook.

## Author

Dineth Perera
