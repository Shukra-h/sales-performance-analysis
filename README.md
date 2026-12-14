# Sales Performance & Business Intelligence Analytics

## Project Overview

This project analyses a sample sales dataset containing 90 records from January to March 2026.

The objective was to transform raw sales data into meaningful business insights using Microsoft Excel, Google Sheets, Power Query, and Power BI.

The analysis addresses five business questions covering overall sales performance, sales channels, product performance, pending orders, and refunds.

## Tools & Technologies

- Microsoft Excel
- Google Sheets
- Power Query
- Power BI
- DAX

## Dashboard Preview

### Business Overview

![Business Overview Dashboard](screenshots/business-overview.png)

### Product & Operations

![Product and Operations Dashboard](screenshots/product-operations.png)

## Key Findings

| Metric | Result |
|---|---:|
| Total Paid Order Value | ₦1,610,000 |
| Paid Orders | 55 |
| Average Paid Order Value | ₦29,272.73 |
| Pending Order Value | ₦346,500 |
| Overall Snapshot Refund Rate | 19.12% |

### Additional Insights

- Website contributed the largest share of Paid Order Value at 35.81%.
- Mouse (P002) recorded the highest paid sales volume with 33 units.
- Headset (P003) generated the highest Paid Order Value at ₦472,000.
- Marketplace accounted for the largest pending order value at ₦195,000.
- WhatsApp recorded the highest snapshot refund rate at 25%.

## Business Questions

The project investigates five stakeholder questions:

1. What is the total and monthly Paid Order Value?
2. Which sales channel contributes the most Paid Order Value?
3. Which products lead in paid units and sales value?
4. How much order value remains pending, and where is it concentrated?
5. Which channel has the highest snapshot refund rate?

See [Business Questions](documentation/business-questions.md).

## Project Structure

```text
sales-performance-analysis/
│
├── README.md
├── data/
│   ├── raw/
│   │   └── sample_sales_data.csv
│   └── cleaned/
│       └── clean_orders.csv
│
├── excel-analysis/
│   └── sales_analysis.xlsx
│
├── power-bi/
│   └── sales_dashboard.pbix
│
├── screenshots/
│   ├── business-overview.png
│   └── product-operations.png
│
└── documentation/
    ├── business-questions.md
    ├── data-dictionary.md
    └── key-findings.md
```

## Project Documentation

- [Business Questions](documentation/business-questions.md)
- [Data Dictionary](documentation/data-dictionary.md)
- [Key Findings](documentation/key-findings.md)

## Methodology

The project followed these stages:

1. **Data Preparation:** Inspected, cleaned, and standardised the original sales dataset using spreadsheet tools.
2. **Data Analysis:** Used spreadsheet functions, formulas, and PivotTables to investigate the business questions.
3. **Data Transformation:** Used Power Query to prepare the data for Power BI.
4. **Data Modelling:** Created DAX measures for Paid Order Value, Paid Orders, Average Paid Order Value, Pending Order Value, Paid Units, Channel Contribution, and Snapshot Refund Rate.
5. **Visualisation:** Developed a two-page interactive Power BI dashboard with KPI cards, charts, tables, and synchronised slicers.
6. **Validation:** Compared Power BI results against spreadsheet calculations.

## Metric Definitions

- **Paid Order Value:** Sum of order values for Paid orders only.
- **Average Paid Order Value:** Paid Order Value divided by the number of Paid Orders.
- **Pending Order Value:** Sum of order values for Pending orders only.
- **Paid Units:** Total quantity from Paid orders only.
- **Channel Contribution:** Channel Paid Order Value divided by total Paid Order Value.
- **Snapshot Refund Rate:** Refunded Orders divided by the sum of Paid Orders and Refunded Orders.

## Limitations

This is a sample analytics project. The dataset is relatively small, and the refund analysis should be interpreted cautiously. The findings are illustrative and should not be treated as audited financial results or definitive evidence of business performance.

## Author

**Shukrah Abdulraheem**

Data Analysis | Business Intelligence | Data Visualisation

- [GitHub Profile](https://github.com/Shukra-h)
- [Portfolio](https://my-portfolio-shukrahs-projects.vercel.app/)
