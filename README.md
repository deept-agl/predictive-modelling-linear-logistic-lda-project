# Linear Regression, Logistic Regression and LDA in Python: gem price prediction and holiday package classification

**Two predictive modelling case studies. Part 1 predicts the price of 26,967 cubic zirconia stones with linear regression (test R² 0.91) and finds what drives price. Part 2 predicts which of 872 employees will buy a holiday package with logistic regression and Linear Discriminant Analysis (LDA), including choosing a better probability cut-off.**

---

## What this project does

| Part | Data | Goal | Method |
|---|---|---|---|
| 1 | `cubic_zirconia.csv`: 26,967 stones × 10 (carat, cut, colour, clarity, depth, table, x, y, z, price) | Predict price and rank the top 5 drivers | Missing-value imputation, fix zero dimensions, ordinal encoding, VIF, OLS linear regression (statsmodels and scikit-learn) |
| 2 | `Holiday_Package.csv`: 872 employees × 7 (salary, age, education, young and older children, foreigner) | Predict `Holliday_Package` (yes/no) | Encoding, Logistic Regression (with GridSearchCV), LDA, ROC/AUC, cut-off tuning |

## Workflow

```mermaid
flowchart LR
    subgraph P1["Part 1 · Regression"]
        Z[cubic_zirconia.csv] --> C1["Impute depth · fix x,y,z = 0<br/>encode cut / colour / clarity"] --> V[VIF] --> OLS["Linear regression<br/>R² · RMSE · coefficients"]
    end
    subgraph P2["Part 2 · Classification"]
        H[Holiday_Package.csv] --> C2["Encode · 70/30 split"] --> LR["Logistic Regression<br/>+ GridSearchCV"] & LDA
        LR & LDA --> CO["ROC/AUC<br/>cut-off 0.4"]
    end
```

## Prerequisites

- Python 3.9+ and Jupyter
- `pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn`, `matplotlib`, `seaborn`

## Setup and run

```bash
git clone https://github.com/deept-agl/predictive-modelling-linear-logistic-lda-project.git
cd predictive-modelling-linear-logistic-lda-project
pip install pandas numpy scipy statsmodels scikit-learn matplotlib seaborn jupyter
jupyter notebook Deepti_Agrawal_Predictive_Modelling_Project.ipynb
```

Both CSVs are in the repo. The written report is `PM_ProjectReport_DeeptiAgrawal.docx`.

## Results

**Part 1: cubic zirconia price**
- Train R² 0.9075, test R² 0.9103, test RMSE about 1,207.
- Carat is by far the strongest driver, then clarity, colour and cut. Carat, x, y and z are highly collinear.
- Recommendation: favour better clarity and Ideal or Premium cuts. Colour J prices behave oddly and are worth a closer look.

**Part 2: holiday package**

| Metric | Logistic Regression | LDA |
|---|---|---|
| Train accuracy | 67% | 66% |
| Test accuracy | 65% | 64% |
| Test AUC | 0.735 | 0.714 |
| Best cut-off | 0.4 | 0.4 |

Logistic regression is the final model. Employees earning over 150k rarely buy, and the 30 to 40 age group buys most. With only 7 attributes, recall on buyers stays limited.

## Troubleshooting

| Problem | Fix |
|---|---|
| Different R² or accuracy | Make sure `random_state` is set in the split. Small changes in encoding also shift results slightly. |
| statsmodels singular-matrix error | Drop one of the collinear dimension columns (x, y, z) or use the VIF-reduced feature set. |

## What you'll learn

- Cleaning and encoding for linear regression, and reading coefficients and p-values
- Multicollinearity with VIF
- Logistic regression vs LDA, and tuning the classification cut-off with ROC curves
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
