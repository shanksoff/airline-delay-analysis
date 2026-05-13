# U.S. Airline Delay Analysis (2019–2024)

**Course:** QM 640 — Data Analytics Capstone · Walsh College · Winter 2026  
**Dataset:** U.S. Bureau of Transportation Statistics (BTS) — On-Time Performance  
**Scale:** 10.7 million flights · 8 airlines · 6 years

---

## Overview

This capstone project quantitatively evaluates the operational efficiency of the top 8 U.S. domestic airlines across a period that includes pre-pandemic operations, the COVID-19 disruption, and the post-pandemic recovery. The analysis spans January 2019 through December 2024 and covers American, Delta, United, Alaska, Southwest, JetBlue, Spirit, and Frontier.

The study is structured around five research questions answered using a progressive statistical methodology — from descriptive statistics through multivariate predictive modeling.

---

## Research Questions

1. Is there a statistically significant difference in mean arrival delay between **Legacy** carriers (Delta, United, American, Alaska) and **Budget** carriers (Southwest, JetBlue, Spirit, Frontier)?
2. Did post-pandemic delays (2023–2024) return to pre-pandemic (2019) baseline levels?
3. Does delay volatility and average delay differ significantly across **travel seasons**, and which season carries the greatest risk of disruption?
4. Did the proportion of delays attributed to **National Aviation System (NAS)** factors shift significantly between 2022 and 2023?
5. Can a logistic regression and Random Forest model predict the probability of a **15+ minute delay** from operational features alone?

---

## Methodology

| Technique | Applied To |
|---|---|
| Welch's Independent t-test | Legacy vs. Budget mean arrival delay |
| Two-Way ANOVA + Tukey HSD | Business model × airport hub type interaction |
| Two-Way ANOVA + Tukey HSD | Business model × pandemic period interaction |
| Levene's Test | Seasonal variance equality |
| One-Way ANOVA + Tukey HSD | Delay mean differences across all 5 seasons |
| Proportions Z-test | Shift in NAS delay burden: 2022 vs. 2023 |
| Logistic Regression | Probability of 15+ minute delay |
| Random Forest Classifier | Feature importance for delay prediction |

---

## Key Findings

- **Legacy carriers outperform Budget on average** — mean arrival delay of 4.42 min vs. 6.31 min (p < 0.0001). However, when controlling for airport hub type (apples-to-apples comparison), the gap narrows but remains significant.
- **Delays have not recovered to pre-pandemic levels.** Post-pandemic Budget carriers average 2.17 min more delay than their 2019 baseline; Legacy carriers show a smaller but still significant increase.
- **Summer is the most disruptive season** (avg. 11.84 min delay, std. dev. 56.11 min). Fall is the most reliable (avg. 0.72 min). All seasonal differences are statistically significant.
- **Carrier rankings (best → worst):** Delta (1.77 min) → Alaska (1.97) → Southwest (4.05) → United (5.01) → American (7.37) → Spirit (8.01) → Frontier (11.76) → JetBlue (13.30 min).
- **NAS delays decreased** between 2022 and 2023 (p < 0.0001), while carrier-caused delays fell most sharply — suggesting airlines improved internal operations during stabilization.
- **Logistic regression:** Summer flying increases delay odds by 1.84×; Legacy carriers have 0.80× the delay odds of Budget carriers. Model pseudo R² = 0.009 — statistically meaningful at this scale but limited for individual flight prediction.

---

## Repository Structure

```
Aviation data analysis/
├── data_consolidation.ipynb   # Loads 30 BTS CSVs → 16.3M rows → filters to 8 airlines → parquet
├── data_cleaning.ipynb        # Feature engineering, outlier capping, final dataset → 10.7M rows
├── data_analysis.ipynb        # All 5 research questions, statistical tests, visualizations
└── README.md
```

> **Data files not included.** Raw CSVs are sourced from the [BTS On-Time Performance database](https://www.transtats.bts.gov/DL_SelectFields.aspx?gnoyr_VQ=FGJ). Place monthly CSVs in a `data/` folder before running `data_consolidation.ipynb`.

---

## Tools & Libraries

`Python` · `pandas` · `numpy` · `scipy` · `statsmodels` · `scikit-learn` · `seaborn` · `matplotlib`
