# ApexPlanet Task 3 — Sales Deep-Dive & Dashboard

## Objective
Define core KPIs, analyze business performance and build an interactive dashboard from the supplied `Sales_Dataset`.

## Key results
| KPI | Result |
|---|---:|
| Recorded revenue | ₹139,399,439.65 |
| Distinct Order_IDs | 992 |
| Unique customers | 947 |
| Units sold | 5,435 |
| Average value per distinct Order_ID | ₹140,523.63 |
| Repeat-customer proxy | 52 (5.5%) |

## Findings
- Leading category: **Electronics** (36.4% revenue share).
- Leading product: **Laptop**.
- Leading city: **Patna**.
- Highest monthly revenue: **2025-03**.
- Data quality: 20 missing Age, 13 missing City, 8 extra rows with repeated Order_IDs; no exact duplicate rows.

## Files
- `Task_3_Deep_Dive_Analysis_Report.pdf` — full analysis.
- `interactive_sales_dashboard.html` — interactive Month, Category, City and Gender filters.
- `cleaned_sales_dataset.csv` — cleaned data with Month and Age_Group.
- PNG charts — supporting visuals.

## Run
Download/clone this repository and open `interactive_sales_dashboard.html` in a modern browser. Internet is required for Chart.js CDN.

## KPI formulas
- Revenue = SUM(Total_Sales)
- Distinct orders = DISTINCTCOUNT(Order_ID)
- Unique customers = DISTINCTCOUNT(Customer_ID)
- Average order value = Revenue / distinct orders
- Repeat-customer proxy = customers with 2+ distinct Order_IDs / unique customers

## Data caveat
There are 1,000 rows but only 992 distinct Order_IDs. Revenue includes every row; distinct order count uses unique IDs. Confirm whether repeated IDs are valid multi-line orders or duplicates before treating order counts as audited. January 2026 has only 5 records.
