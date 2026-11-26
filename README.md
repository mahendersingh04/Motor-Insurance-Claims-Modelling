# 🚗 Motor Insurance Claims Modelling

> Statistical analysis of motor insurance claim severity and daily claim frequency using probability distributions.

## 🎯 Objective

The objective of this practical is to analyse motor insurance claims by studying claim severity and daily claim frequency. Different probability distributions are fitted and compared to understand claim patterns, extreme claims and insurance reserve risks.

## 📊 Practical Overview

This project covers two major aspects of motor insurance:

- **Claim Severity:** Analysis of individual insurance claim amounts.
- **Claim Frequency:** Analysis of the number of claims received per day.

The analysis uses simulated datasets generated with NumPy and statistical modelling techniques from SciPy.

## 📁 Project Structure

```text
Motor-Insurance-Claims-Modelling/
├── README.md
├── Motor_Insurance_Claims_Report.pdf
├── Motor_Insurance_Claims_Analysis.ipynb
├── motor_insurance_analysis.py
├── claim_amount.csv
├── daily_claims.csv
├── distribution_fit_comparison.csv
└── claim_99th_percentiles.csv
```

## 📂 Dataset

Two datasets were generated using NumPy with a fixed random seed of 11.

| Dataset | Description | Records |
|---|---|---:|
| claim_amount.csv | Individual motor insurance claim amounts | 2,000 |
| daily_claims.csv | Daily insurance claim counts | 365 |

### Data Generation

- Random seed: `11`
- Claim severity: Lognormal distribution
- Claim frequency: Negative Binomial distribution

## 📈 Analysis Performed

### 1. Summary Statistics
- Mean
- Median
- Standard deviation
- Skewness
- Excess kurtosis

### 2. Claim Severity Distribution Fitting

Four continuous probability distributions were fitted:

- Normal Distribution
- Gamma Distribution
- Lognormal Distribution
- Weibull Distribution

Model performance was compared using:
- Log-likelihood
- Akaike Information Criterion (AIC)
- Kolmogorov–Smirnov (KS) statistic

### 3. Data Visualisation
- Histogram with logarithmic X-axis
- Q-Q plots for the two best-fitting distributions
- Observed and fitted daily claim frequency plots

### 4. 99th Percentile Analysis

Compared the observed 99th percentile with the fitted percentiles of the four distributions to understand extreme claim amounts.

### 5. Claim Frequency Modelling

- Compared daily claim mean and variance.
- Calculated the variance-to-mean ratio.
- Fitted Poisson and Negative Binomial distributions.
- Compared observed frequencies with fitted probability mass functions (PMFs).

## 📊 Key Findings

| Analysis | Result |
|---|---:|
| Total claim observations | 2,000 |
| Mean claim amount | ₹109,825.07 |
| Median claim amount | ₹61,448.34 |
| Claim amount skewness | 6.5085 |
| Best-fitting distribution by AIC | Lognormal |
| Observed 99th percentile | ₹829,364.46 |
| Daily claim mean | 18.3452 |
| Daily claim variance | 79.0234 |
| Variance-to-mean ratio | 4.3076 |

### Important Observations

- Claim amounts showed strong positive skewness and heavy tails.
- The Lognormal distribution achieved the lowest AIC among the four fitted distributions.
- The Normal distribution was unsuitable for claim severity because it assigned probability to negative claim amounts.
- The variance-to-mean ratio was greater than 1, indicating overdispersion in daily claim counts.
- The Negative Binomial distribution provided an alternative to the Poisson model for handling overdispersion.

## 🛠️ Technologies Used

- Python
- JupyterLab
- NumPy
- Pandas
- Matplotlib
- SciPy
- SciPy Optimize

## 💻 Implementation

The practical was implemented using Python in JupyterLab.

NumPy was used for dataset generation, Pandas for data handling, Matplotlib for visualisation, and SciPy for statistical calculations and probability distribution fitting.

## 📌 Conclusion

This practical demonstrates how probability distributions can be applied to motor insurance claim severity and frequency analysis. The results highlight the importance of selecting appropriate statistical models to understand extreme claims, overdispersion and insurance reserve risks.
