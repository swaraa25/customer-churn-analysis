# Customer Retention & Churn Analysis - Key Findings

## Business Objective

Analyze customer churn patterns, identify key drivers of customer attrition, quantify revenue impact, and provide recommendations to improve retention.

## Key Findings

# Customer Retention & Churn Analysis — Key Insights

## 1. Overall Churn

* The dataset contains **7,043 customers**, of whom **1,869 have churned**.
* The overall customer churn rate is **26.52%**.
* Churn represents a significant recurring-revenue risk for the business.

## 2. Contract Type

Contract type shows one of the strongest differences in customer retention.

| Contract Type  | Churn Rate |
| -------------- | ---------: |
| Month-to-month |     42.71% |
| One year       |     11.27% |
| Two year       |      2.83% |

* Month-to-month customers have a substantially higher churn rate than customers on longer-term contracts.
* The churn rate falls from **42.71%** for month-to-month customers to only **2.83%** for two-year customers.

## 3. Customer Tenure

| Tenure Group | Churn Rate |
| ------------ | ---------: |
| 0–12 Months  |     47.68% |
| 13–24 Months |     28.71% |
| 25–48 Months |     20.39% |
| 49+ Months   |      9.51% |

* Customers within their first 12 months have the highest churn rate at **47.68%**.
* Churn decreases consistently as customer tenure increases.
* This suggests that the early customer lifecycle is a particularly important period for retention efforts.

## 4. Payment Method

| Payment Method            | Churn Rate |
| ------------------------- | ---------: |
| Electronic check          |     45.29% |
| Mailed check              |     19.11% |
| Bank transfer (automatic) |     16.71% |
| Credit card (automatic)   |     15.24% |

* Electronic-check customers have the highest churn rate at **45.29%**.
* Customers using automatic payment methods show substantially lower churn rates.
* Payment method may therefore be a useful factor for identifying customers who could benefit from targeted retention efforts.

## 5. Internet Service

| Internet Service    | Churn Rate |
| ------------------- | ---------: |
| Fiber optic         |     41.89% |
| DSL                 |     18.96% |
| No internet service |      7.40% |

* Fiber-optic customers have a considerably higher churn rate than DSL customers.
* The difference warrants further investigation into factors such as pricing, service quality, customer expectations, and competitive offerings.
* The analysis identifies an association, not a causal relationship.

## 6. Technical Support

| Technical Support   | Churn Rate |
| ------------------- | ---------: |
| No                  |     41.64% |
| Yes                 |     15.17% |
| No internet service |      7.40% |

* Customers without technical support have a **41.64%** churn rate compared with **15.17%** among customers with technical support.
* This is one of the strongest differences observed in the analysis.
* Increasing awareness or adoption of technical support services could be investigated as a potential retention strategy.

## 7. Customer Lifetime Value

Average CLTV varies considerably across customer segments:

| CLTV Segment | Average CLTV |
| ------------ | -----------: |
| Low Value    |    $2,743.63 |
| Medium Value |    $4,079.81 |
| High Value   |    $4,959.76 |
| Premium      |    $5,819.81 |

Churn rates by segment were:

| CLTV Segment | Churn Rate |
| ------------ | ---------: |
| Low Value    |     34.43% |
| Medium Value |     26.83% |
| High Value   |     24.15% |
| Premium      |     20.73% |

* Lower-value customers showed higher churn rates than higher-value customers.
* Premium customers had the lowest churn rate at **20.73%**, while low-value customers had the highest at **34.43%**.
* Retention strategies could consider both churn risk and customer value when prioritizing customers.

## 8. Revenue Impact

* Estimated monthly revenue associated with churned customers is approximately **$139,130.85**.

Revenue loss by contract type:

| Contract Type  | Monthly Revenue Lost |
| -------------- | -------------------: |
| Month-to-month |          $120,847.10 |
| One year       |           $14,118.45 |
| Two year       |            $4,165.30 |

* Month-to-month customers account for approximately **86.9%** of the identified monthly revenue loss.
* This makes month-to-month customers a particularly important segment for retention initiatives.

## 9. Reasons for Churn

The most frequently reported churn reasons were:

| Churn Reason                              | Customers |
| ----------------------------------------- | --------: |
| Attitude of support person                |       192 |
| Competitor offered higher download speeds |       189 |
| Competitor offered more data              |       162 |
| Don't know                                |       154 |
| Competitor made better offer              |       140 |
| Attitude of service provider              |       135 |
| Competitor had better devices             |       130 |
| Network reliability                       |       103 |
| Product dissatisfaction                   |       102 |
| Price too high                            |        98 |

* Customer support experience is the most frequently reported churn reason.
* Several of the leading reasons are related to competitive offerings, including download speeds, data allowances, devices, and competitor pricing/offers.
* These findings suggest that both customer experience and competitive positioning deserve further investigation.

## 10. Geographic Analysis

The dataset contains geographic information at the city level.

Some cities show a 100% churn rate, but several of these cities contain only **four customers**.

Therefore:

* City-level churn rates should be interpreted cautiously.
* Small customer counts can produce misleadingly extreme percentages.
* Geographic churn should not be used as a strategic conclusion without additional data or a minimum customer-count threshold.

## Key Business Takeaways

1. **Month-to-month customers represent the highest retention and revenue opportunity.**
2. **The first 12 months are the highest-risk period for customer churn.**
3. **Technical support is strongly associated with lower churn.**
4. **Electronic-check customers show substantially higher churn than automatic-payment customers.**
5. **Fiber-optic customers have elevated churn and warrant further investigation.**
6. **Customer support experience and competitive offerings are prominent reported reasons for churn.**
7. **Retention strategies should consider both churn probability and customer lifetime value.**

## Recommended Actions

* Develop targeted retention campaigns for month-to-month customers.
* Introduce incentives for customers to transition to longer-term contracts.
* Strengthen onboarding and engagement programs during the first 12 months.
* Increase awareness and adoption of technical support services.
* Encourage customers to adopt automatic payment methods.
* Investigate the elevated churn among fiber-optic customers.
* Review customer support experiences and address recurring service complaints.
* Segment retention efforts using both customer churn risk and CLTV.

> **Note:** This analysis identifies patterns and associations in the available customer data. It does not establish that any individual factor directly causes customer churn.

## Business Impact

The analysis identified multiple actionable opportunities to improve customer retention, reduce recurring revenue loss, and strengthen long-term customer value through data-driven decision making.
