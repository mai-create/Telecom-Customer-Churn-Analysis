# Telecom Customer Churn Analysis

A Power BI project that explores why telecom customers leave, which customers are most likely to churn, and how much revenue is tied to them.

## Objectives

- Measure the overall churn rate and the number of lost customers
- Identify the customer, contract and service attributes associated with churn
- Estimate the revenue associated with churned customers
- Segment customers to support retention decisions

## Project Files

| File | Description |
|---|---|
| `WA_Fn-UseC_-Telco-Customer-Churn.csv` | Source dataset (IBM Telco Customer Churn sample) |
| `ChurnVisualization.pbix` | Power BI data model and dashboard |
| `Telecom_Churn_Project.docx` | Data quality and cleaning notes |

## Dataset

- **Rows:** 7,043 (one per customer)
- **Columns:** 21
- **Duplicate customer IDs:** none
- **Missing values:** 11 blank `TotalCharges` values, all for customers with 0 months of tenure
- **Target column:** `Churn` (Yes / No)

| Group | Columns |
|---|---|
| Demographics | `gender`, `SeniorCitizen`, `Partner`, `Dependents` |
| Services | `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` |
| Account | `customerID`, `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges` |
| Outcome | `Churn` |

## Data Preparation

### Power Query columns

| Column | Logic |
|---|---|
| `AgeGroup` | `Senior` if `SeniorCitizen` = 1, otherwise `Adult` |
| `FamilyType` | `Single`, `Couple`, `Family` or `Single Parent`, based on `Partner` and `Dependents` |
| `ServiceCount` | Number of service columns equal to `Yes` |
| `ServiceGroup` | `One Service`, `2–4 Services` or `More than 4 Services` |
| `CustomerSegment` | `Lost` if churned; otherwise `At Risk` if tenure < 12 months, else `Loyal` |

### DAX calculated columns

| Column | Bands |
|---|---|
| `Tenure Group` (months) | New (≤ 3), Early Stage (4–12), Mid-Term (13–24), Long-Term (25–48), Loyal (> 48) |
| `Monthly Charges (Buckets)` | Low (≤ 45), Medium (> 45 to 85), High (> 85) |
| `Customer Value Segment` (`TotalCharges`) | Low (≤ 3,000), Medium (> 3,000 to 6,500), High (> 6,500) |

## Main Measures

| Measure | Definition |
|---|---|
| Total Customers | Count of rows |
| Churn Rate | Churned customers ÷ total customers |
| Lost Customers | Total Customers × Churn Rate |
| Average Tenure | Average `tenure` ÷ 12 (years) |
| Total Revenue | Sum of `TotalCharges` |
| Churned Revenue | Total Revenue for churned customers |
| Revenue Loss % | Churned Revenue ÷ Total Revenue |
| ARPU | Total Revenue ÷ Total Customers (cumulative, not monthly) |
| Average CLV | Average `TotalCharges` (historical value, not a forecast) |

## Dashboard Pages

1. **Customer & Churn:** headline KPIs; churn by contract, family type and age group; customers by tenure group
2. **Churn Drivers:** churn by service group, internet service, tenure and monthly charges; service group × contract matrix
3. **Financial Analysis:** total and churned revenue, revenue loss %, ARPU, CLV; revenue by tenure and contract
4. **Customer Segmentation:** customer segments, CLV by segment, value segment matrix and churn by value segment

## Key Findings

| KPI | Value |
|---|---|
| Total customers | 7,043 |
| Churned customers | 1,869 |
| Churn rate | 26.5% |
| Average tenure | 2.7 years |
| Total revenue | 16.06M |
| Churned revenue | 2.86M (17.8%) |

Revenue figures use the dataset's currency units.

- **Contract type:** month-to-month customers churn at 42.7%, compared with 11.3% for one-year and 2.8% for two-year contracts.
- **Tenure:** churn is 47.4% in the first 12 months and 9.5% after 48 months.
- **Internet service:** fiber optic customers churn at 41.9%, DSL at 19.0%, and customers without internet at 7.4%.
- **Payment method:** electronic check users churn at 45.3%; the other methods range from 15% to 19%.
- **Support and security:** among internet customers, churn is about 42% without tech support or online security, and about 15% with them.
- **Demographics:** senior customers churn more (41.7% vs 23.6%). Gender makes little difference (26.9% female, 26.2% male).

These are associations in the data and do not by themselves show cause.

## Suggested Actions

- Offer incentives to move month-to-month customers to longer contracts.
- Strengthen onboarding and follow-up during the first year.
- Investigate pricing and service quality for fiber optic customers.
- Encourage automatic payment methods.
- Test bundling tech support and online security, and measure the effect on churn.

## How to Run

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop).
2. Open `ChurnVisualization.pbix`.
3. To refresh the data, go to **Transform data → Data source settings → Change Source** and select your local copy of the CSV. The saved path points to the original author's machine.

## Known Issues

- `ServiceGroup` places the 80 customers with a `ServiceCount` of 0 under `More than 4 Services`.
- `ServiceCount` does not count internet service, because `InternetService` holds `DSL`, `Fiber optic` or `No` rather than `Yes`.

## Tools

Power BI Desktop, Power Query (M), DAX
