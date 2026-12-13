# Automotive Fuel Efficiency: A Multiple Linear Regression Analysis

**Author:** Marufa Sultana Sumi

## Project Overview

This project investigates how vehicle characteristics are associated with automotive fuel efficiency using multiple linear regression. The analysis focuses on vehicle weight, horsepower, and model year as predictors of miles per gallon (MPG).

Understanding these relationships is important for automotive design, transportation costs, and environmental sustainability.

## Research Question

How are vehicle weight, horsepower, and model year associated with fuel efficiency when controlling for the other predictors?

### Research Hypothesis

- Heavier vehicles are associated with lower MPG.
- Vehicles with higher horsepower are associated with lower MPG.
- Vehicles from later model years are associated with higher MPG.

## Dataset

The analysis uses the publicly available Auto MPG dataset from the UCI Machine Learning Repository.

| Dataset characteristic | Description |
|---|---|
| Original observations | 398 |
| Cleaned observations | 392 |
| Excluded observations | 6 |
| Data retention | 98.49% |
| Model years | 1970–1982 |
| Dependent variable | MPG |
| Independent variables | Weight, horsepower, model year |

Six observations were excluded because of missing horsepower values.

**Dataset:** [auto-mpg.csv](data/auto-mpg.csv)

## Methodology

The analysis follows a structured statistical workflow:

1. Data loading and cleaning
2. Descriptive statistics
3. Exploratory data analysis and visualization
4. Correlation analysis
5. Multiple linear regression
6. Regression assumption checks
7. HC3 robust statistical inference
8. Multicollinearity assessment
9. Manual verification and error audit
10. Interpretation of results

## Key Findings

The multiple linear regression model explained approximately **80.83% of the observed variation in fuel efficiency**.

| Predictor | Estimated change in MPG | 95% Confidence Interval | p-value |
|---|---:|---:|---:|
| Weight (+1,000 lbs) | −6.45 | [−7.29, −5.61] | < 0.001 |
| Horsepower (+100 HP) | −0.50 | [−2.53, 1.53] | 0.628 |
| Model year (+1 year) | +0.75 | [0.65, 0.85] | < 0.001 |

All estimated relationships control for the other predictors in the model. Confidence intervals and p-values are based on HC3 robust standard errors.

### Interpretation

- Vehicle weight was negatively and significantly associated with fuel efficiency.
- Model year was positively and significantly associated with fuel efficiency.
- Horsepower was not statistically significant after controlling for weight and model year.
- Weight and horsepower were strongly correlated, which may help explain the change in the horsepower coefficient after adjustment.

The original research hypothesis was partially supported.

## Model Diagnostics

The following methods were used to evaluate regression assumptions:

- Residual-versus-fitted plot
- Normal Q–Q plot
- Breusch–Pagan test
- Variance Inflation Factor (VIF)

The Breusch–Pagan test indicated heteroscedasticity. HC3 robust standard errors were used to improve statistical inference.

The residual plots also suggested possible nonlinearity, which remains a limitation of the model.

## Verification and Reproducibility

Two verification approaches were implemented to assess the reliability of the analysis.

### Hand-Scale Trace

The first ten cleaned observations were used to manually verify the sample mean, regression predictions, and residuals.

A discrepancy between manual calculations and Python predictions was identified. The difference resulted from rounding the regression coefficients and was resolved by using full-precision coefficients.

### Error Audit

The analysis was reviewed for potential errors involving:

- Sample size and denominators
- Missing values and excluded observations
- Confounding and multicollinearity
- Statistical interpretation
- Causal language

## Practical Significance

An additional 1,000 pounds of vehicle weight was associated with approximately 6.45 fewer MPG, holding horsepower and model year constant.

This estimated difference represents approximately 27.5% of the average MPG in the dataset, indicating a practically meaningful association.

## Limitations and Future Work

- The dataset contains historical vehicles from 1970 to 1982.
- The findings may not generalize to modern vehicles.
- Possible nonlinearity remains in the regression model.
- Additional predictors, such as engine displacement and cylinder count, could improve the analysis or change the estimated relationships.
- The observational nature of the dataset limits causal interpretation.

Future work could explore nonlinear regression models, additional vehicle characteristics, and more recent automotive datasets.

## Technologies and Tools

| Category | Tools |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib |
| Statistical Modeling | Statsmodels |
| Development Environment | Google Colab, Jupyter Notebook |
| Version Control | Git, GitHub |
| Technical Documentation | LaTeX, Overleaf |

## Project Deliverables

| Deliverable | Description |
|---|---|
| Python Notebook | Complete statistical analysis, visualizations, and verification |
| [Dataset](data/auto-mpg.csv) | Original Auto MPG dataset |
| [Final Report](Automotive_Fuel_Efficiency_Report.pdf) | Research report and verification appendix |
| [Presentation Video](Automotive_Fuel_Efficiency_Presentation.mp4) | Summary of methodology, findings, and limitations |

## How to Reproduce the Analysis

1. Clone this repository or download the project files.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Install the required Python libraries if necessary.
4. Run all notebook cells sequentially.
5. Review the generated statistical results, visualizations, and verification checks.

## Data Source

[UCI Machine Learning Repository — Auto MPG Dataset](https://archive.ics.uci.edu/dataset/9/auto+mpg)

## Author

**Marufa Sultana Sumi**

Master of Science in Information  
University of Michigan – School of Information

[GitHub Profile](https://github.com/marufasumi)
