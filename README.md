# Groww Fintech Analytics | Power BI

A three-page Power BI portfolio project exploring how customers join an investment platform, where they hold their investments, and how trading activity translates into brokerage. The report brings customer onboarding, holdings, mutual fund transactions, systematic investment plans (SIPs), orders, and payments into one data model.

[Download the Power BI report](./project%281%29.pbix)

## Findings from the dataset

| Question | Result across the full dataset |
| --- | --- |
| How often did orders execute? | 227,451 of 250,000 orders executed (90.98%). |
| How much brokerage did executed orders generate? | ₹2,29,183.30 on ₹78.59 crore of executed order value, equivalent to approximately ₹0.29 per ₹1,000 traded. |
| How reliable were payments? | Across 25,000 attempts, 23,736 succeeded (94.94%), 1,006 failed, and 258 were pending. |

These figures describe the data embedded in this portfolio project. Brokerage measures fees on executed orders. Calculating platform profit would also require cost data.

## Explore the report

| Report page | What you can explore | Slicers |
| --- | --- | --- |
| **Executive Overview** | Compare annual signups and cumulative customer growth. Explore acquisition channels, age groups, risk profiles, KYC verification, demat activation, and monthly order counts. | Date range, branch region, customer risk profile, acquisition channel |
| **Investment & Portfolio Analysis** | Compare invested value with current holdings value and unrealized profit or loss. Explore portfolio concentration by sector and instrument, monthly mutual fund transaction amounts, and SIP status and frequency. | Date range, sector/category, instrument risk level, instrument type |
| **Trading & Payment Analysis** | Compare order volume, average executed order value, and brokerage. Inspect the five instruments with the most orders and explore payment attempts by status and payment mode. | Date range, order status, instrument type, payment mode |

## Open the project

1. Download `project(1).pbix` and open it in **Power BI Desktop**. The saved report includes its imported data.
2. Open **Trading & Payment Analysis** and clear the slicers to see the full-period totals above. Select a **Payment Mode** to explore payment outcomes, or an **Order Status** to explore the order mix.
3. To refresh the data, obtain the eight source CSVs and update their local file paths under **Transform data**. The report’s Power Query imports point to the original author’s machine.

## Model and metric definitions

The model uses **four dimensions** for customers, branches, instruments, and dates, and **five fact tables** for orders, payments, holdings, SIPs, and mutual fund transactions. Power Query prepares the imported data, including age bands and investment status. The model contains **48 DAX measures**.

| Metric | Definition used in the report |
| --- | --- |
| Gross Order Value | Sum of order value for executed orders. |
| Average Order Value | Gross Order Value divided by the number of executed orders. |
| Total Brokerage | Sum of brokerage charged on executed orders. |
| Payment Success Rate | Successful payment rows divided by all payment rows in the current filter context. |
| Total Unrealized P&L | Current portfolio value minus invested portfolio value. |

## Reading the results

- **Customer dates.** The reporting calendar ends on 19 August 2026. There are 1,004 customer signup dates beyond that cutoff, and 13,050 orders predate the corresponding customer’s recorded signup. Date-based customer growth therefore needs reconciliation with the source records.
- **Holdings.** All 75,000 holdings share the snapshot date of 19 August 2026. The holdings cards and rankings on the portfolio page show that snapshot across date selections. For SIPs, the selected period refers to the plan start date.
- **Chart definitions.** The mutual fund trend sums recorded transaction amounts across types and statuses. The “Top 5 Most Traded Instruments” chart ranks by order count across all order statuses. Use these charts to discuss transaction activity and order demand, respectively.
