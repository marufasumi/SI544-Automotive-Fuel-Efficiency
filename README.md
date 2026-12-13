
# Automotive Fuel Efficiency Analysis

A statistical analysis of automotive fuel efficiency using Python and multiple linear regression to evaluate the relationships between vehicle weight, horsepower, model year, and miles per gallon (MPG).

## Project Objectives

- Identify key predictors of fuel efficiency.
- Quantify relationships using multiple linear regression.
- Evaluate statistical significance and model assumptions.
- Verify results through manual calculations and error audits.

## Dataset

- **Source:** UCI Auto MPG Dataset
- **Original records:** 398
- **Cleaned records:** 392
- **Model years:** 1970–1982
- **Target variable:** MPG
- **Predictors:** Weight, horsepower, and model year

## Analytical Workflow

```mermaid
flowchart TD
    A[Auto MPG Dataset] --> B[Data Cleaning]
    B --> C[Exploratory Data Analysis]
    C --> D[Multiple Linear Regression]
    D --> E[Model Diagnostics]
    E --> F[HC3 Robust Inference]
    F --> G[Verification and Error Audit]
    G --> H[Results and Interpretation]

    classDef default fill:#FAF7F0,stroke:#B84B13,color:#263B40
    classDef highlight fill:#B84B13,stroke:#B84B13,color:#FFFFFF
    class A,D,H highlight
```

## Key Findings

The regression model explained **80.83% of the observed variation in MPG (R² = 0.8083).**

| Predictor | Estimated MPG Change | p-value |
|---|---:|---:|
| Weight (+1,000 lbs) | -6.45 | < 0.001 |
| Horsepower (+100 HP) | -0.50 | 0.628 |
| Model year (+1 year) | +0.75 | < 0.001 |

- Weight and model year were statistically significant predictors.
- Horsepower was not statistically significant after controlling for the other predictors.
- HC3 robust standard errors were used to address heteroscedasticity in statistical inference.

## Model Verification

- Manual verification using ten observations.
- Regression coefficient rounding discrepancy identified and resolved.
- Error audit covering missing data, multicollinearity, and statistical interpretation.

## Technologies

`Python` `Pandas` `NumPy` `Matplotlib` `Statsmodels` `Google Colab` `GitHub` `LaTeX`

## Project Deliverables

- [Dataset](data/auto-mpg.csv)
- [Final Report](SI_544_Final_Report_updated.pdf)
- [Watch Presentation Video](SI544_Final_Presentation.mp4)

## Limitations

The dataset contains historical vehicles, and the model shows possible nonlinearity. The findings represent statistical associations rather than causal relationships.

## Author

**Marufa Sultana Sumi**

University of Michigan | School of Information

[GitHub Profile](https://github.com/marufasumi)
