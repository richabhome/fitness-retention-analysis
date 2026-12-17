# Fitness Member Retention & Engagement Analytics

**Python analytics portfolio | Richa Bhome | December 2026**

[Open the executed Jupyter notebook](Fitness_Member_Retention_Analysis.ipynb)

## Overview

Exploratory and statistical analysis of historical fitness facility membership data, examining how member utilization, activity participation, enrollment cohort and membership duration relate to recorded attrition.

The analysis uses 14,942 anonymized customer records and 47 original variables from a sports facility in Lisbon, Portugal (2014–2019). It is an independent educational project focused on reproducible analysis and statistical interpretation.

## Key findings

| Metric | Result |
| --- | ---: |
| Customer records | 14,942 |
| Original variables | 47 |
| Historical cumulative attrition | 80.1% |
| Median observed duration | 282 days |
| Median Kaplan–Meier estimated time to dropout | 314 days |
| Utilization and dropout association (Cramér's V) | 0.319 |

### Utilization and recorded attrition

The recorded dropout rate was 92.1% in the zero-utilization band versus 44.1% in the highest utilization band (over 75% through 100%). A chi-square test of independence yielded χ² = 1,519.33, df = 4, p < 0.001; Cramér's V measured association strength at 0.319.

![Historical attrition by utilization](attrition_by_utilization.png)

### Member segmentation

| Activity participation | Members | Median observed duration | Recorded dropout |
| --- | ---: | ---: | ---: |
| 1 activity | 13,636 | 9 months | 80.93% |
| 2 activities | 1,195 | 20 months | 71.80% |
| 3+ activities | 111 | 35 months | 66.67% |

Members with broader activity participation had longer observed memberships, although longer memberships also allow more opportunity to enroll in activities.

### Cohort retention

Retention is compared at fixed 90-, 180- and 365-day horizons, restricting each comparison to members with sufficient potential follow-up. The unavailable 2019 one-year result is not treated as zero retention.

![Cohort retention heatmap](cohort_retention.png)

### Membership survival

A Kaplan–Meier estimator accounts for active members whose observation period ended before recorded dropout. Estimated median time to dropout was 314 days, under the assumption of non-informative censoring.

![Kaplan–Meier survival curve](membership_survival.png)

## Methodology

1. Audit missing values, duplicate records, unique IDs and data types.
2. Convert enrollment dates and engineer duration and cohort features.
3. Explore distributions and descriptive statistics.
4. Aggregate dropout by utilization band and perform chi-square testing and effect-size estimation.
5. Segment customers by number of activities.
6. Compare fixed-horizon retention by enrollment cohort.
7. Estimate time-to-dropout with Kaplan–Meier survival analysis.

[View the distribution charts](membership_distributions.png).

## Tools and skills

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy · Google Colab · Jupyter Notebook

Data validation, feature engineering, exploratory analysis, statistical testing, effect size, categorical segmentation, cohort analysis, survival analysis, and data visualization.

## Reproduce the analysis

The executed notebook includes outputs and charts for direct viewing on GitHub.

1. Download the original [Sport Services Dataset](https://doi.org/10.17632/yprk4jdgnv.1).
2. Extract `DadosV3.csv` and place it beside the notebook.
3. For Google Colab, open the notebook and upload the CSV into the runtime Files panel before running every cell in order.
4. For local use, install dependencies in Python 3.12 and open the notebook with a Jupyter-compatible editor:

   ```bash
   python -m pip install -r requirements.txt
   python -m pip install jupyterlab
   python -m jupyter lab
   ```

The Python analysis was executed in Google Colab and checked by running its cells in sequence against the original CSV using Python 3.12. The dataset is not redistributed in this repository.

## Limitations

- The data represent one facility and a historical observation window, not current fitness industry performance.
- Utilization was measured in the final recorded period; the results do not establish causation or prospective predictive accuracy.
- Cumulative attrition is not an annual churn rate.
- Enrollment cohorts may differ in composition, seasonality, and eligible follow-up.
- Kaplan–Meier estimates assume non-informative censoring; fewer members may remain at risk late in the curve.

## Data source and attribution

Pinheiro, P., & Cavique, L. (2020). *Sport Services Dataset (Version 1).* Mendeley Data. [Dataset DOI](https://doi.org/10.17632/yprk4jdgnv.1) · [Research article](https://doi.org/10.1016/j.dib.2021.107054) · [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/).

The same public dataset was used in a separate [AI transformation strategy case study](https://github.com/richabhome/lets-stay-growing). This project extends the exploratory analysis with statistical inference, cohort analysis and survival methods. The notebook was developed through an AI-assisted learning workflow.
