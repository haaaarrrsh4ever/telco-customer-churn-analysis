# Telco Customer Churn Analysis

Exploratory analysis of customer churn by **contract type, payment method, tenure, internet service and age group**, with an executive report and retention recommendations.

---

## Overview

Customer churn removes recurring revenue and raises acquisition costs. This project finds where churn is concentrated and turns those findings into practical retention actions. The analysis is descriptive: it compares churn rates across customer segments.

## Objective

- Identify which customer characteristics are most strongly linked to churn
- Show how churn changes with contract type, payment method and tenure
- Recommend retention actions for the highest-risk segments

## Key Findings

| Factor | Segment | Churn Rate |
|---|---|---|
| Contract Type | Month-to-month | 42% |
| Contract Type | One-year | 11% |
| Contract Type | Two-year | 3% |
| Payment Method | Electronic check | 45% |
| Payment Method | Credit card, bank transfer, mailed check | 15-18% |
| Tenure | Less than 1 year | 50% |
| Tenure | 1-3 years | 35% |
| Tenure | More than 3 years | 15% |
| Internet Service | Fiber optic | 30% |
| Internet Service | DSL | 20% |
| Age Group | Senior citizens (65+) | 41% |
| Age Group | Non-senior citizens | 26% |

**In short:** churn is highest among short-contract, electronic-check, first-year customers, and lowest among long-contract, long-tenure customers.

## Recommendations

| No. | Recommendation | Action |
|---|---|---|
| 1 | Promote long-term contracts | Offer discounts or benefits for one-year and two-year plans |
| 2 | Address payment method concerns | Encourage a switch from electronic check to card, bank transfer or auto-pay |
| 3 | Strengthen early-tenure engagement | Improve onboarding and check-ins during the first year |
| 4 | Create senior citizen retention programs | Provide personalised offers and dedicated support |
| 5 | Review fiber optic satisfaction | Survey fiber customers on speed, reliability and value |

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Project Structure

```
telco-customer-churn-analysis/
|-- churn_analysis.ipynb                      # Analysis notebook
|-- Telco_Customer_Churn_Analysis_Report.pdf  # 7-page executive report
|-- README.md
```

## How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/haaaarrrsh4ever/telco-customer-churn-analysis.git
   cd telco-customer-churn-analysis
   ```
2. Install the required libraries
   ```bash
   pip install pandas matplotlib jupyter
   ```
3. Open the notebook
   ```bash
   jupyter notebook churn_analysis.ipynb
   ```

## Limitations

This analysis shows that some segments churn more, but it does not prove that any single factor is the cause. The factors also overlap, so their effects should not be added together. A predictive model or customer surveys would be the next step.

## Author

**Harsh Yadav**, Data Analyst

- GitHub: [haaaarrrsh4ever](https://github.com/haaaarrrsh4ever)
- LinkedIn: [harsh-yadavds](https://www.linkedin.com/in/harsh-yadavds/)
- Email: harshyadav.ds1@gmail.com
