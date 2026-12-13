
# Automotive Fuel Efficiency Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-4051B5?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

[![Report](https://img.shields.io/badge/Read_Report-B84B13?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](SI_544_Final_Report_updated.pdf)
[![Video](https://img.shields.io/badge/Watch_Presentation-263B40?style=for-the-badge&logo=youtube&logoColor=white)](SI544_Final_Presentation.mp4)
[![Dataset](https://img.shields.io/badge/View_Dataset-52796F?style=for-the-badge&logo=databricks&logoColor=white)](data/auto-mpg.csv)

A statistical analysis of automotive fuel efficiency using multiple linear regression to evaluate the relationships between vehicle weight, horsepower, model year, and miles per gallon (MPG).

## Project Overview

| Project Objectives | Dataset |
|---|---|
| Identify key predictors of fuel efficiency | Source: UCI Auto MPG |
| Quantify relationships using regression | Original records: 398 |
| Evaluate statistical significance | Cleaned records: 392 |
| Check model assumptions | Model years: 1970–1982 |
| Verify analytical results | Target: MPG |
| Interpret practical significance | Predictors: Weight, horsepower, model year |

## Analytical Workflow

```mermaid
flowchart LR
    A[Dataset] --> B[Data Cleaning]
    B --> C[EDA]
    C --> D[Regression]
    D --> E[Diagnostics]
    E --> F[Robust Inference]
    F --> G[Verification]
    G --> H[Results]

    classDef default fill:#FAF7F0,stroke:#B84B13,color:#263B40
    classDef highlight fill:#B84B13,stroke:#B84B13,color:#FFFFFF
    class A,D,H highlight
```

## Key Findings

![R Squared](https://img.shields.io/badge/R²-0.8083-B84B13?style=flat-square)
![Observations](https://img.shields.io/badge/Observations-392-263B40?style=flat-square)
![Data Retention](https://img.shields.io/badge/Data_Retention-98.49%25-52796F?style=flat-square)

The regression model explained **80.83% of the observed variation in MPG.**

| Predictor | MPG Change | 95% CI | p-value |
|---|---:|---:|---:|
| Weight (+1,000 lbs) | -6.45 | [-7.29, -5.61] | < 0.001 |
| Horsepower (+100 HP) | -0.50 | [-2.53, 1.53] | 0.628 |
| Model year (+1 year) | +0.75 | [0.65, 0.85] | < 0.001 |

Estimates control for the other predictors and use HC3 robust standard errors.

| Statistical Findings | Practical Interpretation |
|---|---|
| Weight is statistically significant | Heavier vehicles are associated with lower MPG |
| Model year is statistically significant | Later model years are associated with higher MPG |
| Horsepower is not significant after adjustment | Its independent association remains uncertain |

## Diagnostics and Verification

| Model Diagnostics | Verification |
|---|---|
| Residual-versus-fitted plot | Manual verification of 10 observations |
| Normal Q-Q plot | Prediction and residual validation |
| Breusch–Pagan test | Coefficient rounding discrepancy resolved |
| Variance Inflation Factor (VIF) | Missing data and confounding audit |
| HC3 robust standard errors | Statistical interpretation audit |

## Technologies

| Data Analysis | Development and Documentation |
|---|---|
| Python, Pandas, NumPy | Google Colab, Jupyter Notebook |
| Matplotlib, Statsmodels | GitHub, LaTeX, Overleaf |

## Project Deliverables

| Resource | Access |
|---|---|
| Auto MPG Dataset | [View Dataset](data/auto-mpg.csv) |
| Research Report | [Read Full Report](SI_544_Final_Report_updated.pdf) |
| Presentation Video | [Watch Presentation](SI544_Final_Presentation.mp4) |
| Python Notebook | Available in this repository |

## Limitations and Future Work

| Limitations | Future Work |
|---|---|
| Historical vehicle data | Analyze modern automotive datasets |
| Possible nonlinearity | Explore nonlinear regression |
| Limited predictors | Include displacement and cylinder count |
| Observational associations | Investigate potential confounding factors |

## Data Source

[UCI Machine Learning Repository — Auto MPG](https://archive.ics.uci.edu/dataset/9/auto+mpg)

---

**Marufa Sultana Sumi**  
University of Michigan | School of Information

[![GitHub](https://img.shields.io/badge/GitHub-marufasumi-181717?style=flat-square&logo=github)](https://github.com/marufasumi)
