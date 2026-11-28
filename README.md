# Customer Churn Analysis

An interactive Tableau dashboard that analyzes customer churn for a subscription-based streaming service, identifying high-risk customer segments, behavioral patterns, and retention opportunities.

**[View the live dashboard on Tableau Public](https://public.tableau.com/app/profile/muhammad.umam1959/viz/CustomerChurnAnalysis_17956833053610/Dashboard1?publish=yes)**

![Customer Churn Analysis Dashboard](images/dashboard.png)

## Overview

Churn is expensive: every lost subscriber is lost recurring revenue. This project explores a dataset of 5,000 customers to answer:

- How large is the churn problem, and how much revenue does it cost?
- Which customer segments (subscription type, region, payment method) churn the most?
- Which behaviors (inactivity, watch hours) signal that a customer is about to leave?

## Dataset

- **Source:** [https://www.kaggle.com/datasets/zeyadmohamed26/netflix-customer-churn-and-engagement-analytics]
- **Records:** 5,000 customers
- **File:** [`data/customer_churn.xlsx`](data/customer_churn.xlsx)
- **Fields:** last login days, watch hours, subscription type, payment method, region, churn status

## Key Metrics

| Metric | Value |
|---|---|
| Total Customers | 5,000 |
| Total Churn | 2,515 |
| Churn Rate | 50.30% |
| Revenue Lost | $33,010 |

## Key Findings

1. **Churn jumps after ~30 days of inactivity.** Churn rises gradually from near 0% for recently active customers to around 40% at day 30, then jumps above 65% and stays around 70-85% afterwards.
2. **Basic subscribers churn the most.** Basic plan churn is about 62%, versus roughly 45% for Standard and 44% for Premium.
3. **Low engagement is the strongest warning sign.** Customers with the lowest watch hours churn at about 84%. The rate falls steeply as watch hours increase and is close to 0% beyond roughly 25 hours.
4. **Payment method matters.** Crypto (about 60%) and Gift Card (about 58%) show the highest churn, followed by PayPal (about 47%). Debit Card and Credit Card are the lowest (about 44%).
5. **Churn varies by region.** Based on the map, Europe and South America show the highest churn rates, while Africa shows the lowest.

## Recommendations

- **Trigger re-engagement before day 30.** Send win-back campaigns (reminders, personalized content, offers) when a customer has been inactive for 14-21 days, before the churn spike.
- **Prioritize the Basic plan.** Test upgrade incentives and onboarding improvements for Basic subscribers, the highest-risk plan.
- **Monitor low-engagement users.** Flag customers with very low watch hours early in their lifecycle and push content recommendations.
- **Encourage recurring payment methods.** Promote card-based or recurring payments over Crypto and Gift Card, which show weaker retention.
- **Investigate high-churn regions.** Review pricing, content catalog, and support quality in the regions with the highest churn.

## Dashboard Contents

**KPIs:** Total Customers, Total Churn, Churn Rate, Revenue Lost

**Charts:**
- Churn Rate by Inactivity (last login days)
- Churn Rate by Region (map)
- Churn Rate by Subscription Type
- Churn Rate by Watch Hours
- Churn Rate by Payment Method

## Tools

- Tableau (Tableau Public)
- Exploratory Data Analysis
- Customer Segmentation
- Business Analysis

## Repository Structure

## Repository Structure

```
customer-churn-analysis/
├── data/
│   └── customer_churn.xlsx
├── images/
│   └── dashboard.png
├── .gitignore
└── README.md
```

## Author

**Mohamad Khotibul Umam**
GitHub: [@iamumam](https://github.com/iamumam)
