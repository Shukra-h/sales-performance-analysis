# Data Dictionary

## Dataset Overview

The project uses a sample sales dataset containing 90 sales records covering January to March 2026.

The data is maintained in two versions:

- **Raw dataset:** Original sales records before cleaning.
- **Cleaned dataset:** Standardised and prepared records used for analysis.

## Key Fields

| Field | Description |
|---|---|
| `Order_ID` | Unique identifier assigned to an order. |
| `Order_Date` | Date the order was recorded. |
| `Payment_Status_Clean` | Standardised payment status used for analysis. |
| `Channel_CLEAN` | Standardised sales channel associated with the order. |
| `Quantity_CLEAN` | Standardised quantity of products ordered. |
| `Order_Value` | Order value after applying the order discount. |
| `Paid_Order_Value` | Order value included only when the payment status is Paid. |

## Key Calculated Metrics

| Metric | Definition |
|---|---|
| Order Value | Quantity × Unit Price − Order Discount. |
| Paid Order Value | Sum of Order Value for Paid orders only. |
| Pending Order Value | Sum of Order Value for Pending orders only. |
| Paid Orders | Count of distinct orders with Paid status. |
| Average Paid Order Value | Paid Order Value ÷ Paid Orders. |
| Paid Units | Sum of quantity for Paid orders only. |
| Channel Contribution | Channel Paid Order Value ÷ Total Paid Order Value. |
| Refunded Orders | Count of orders with Refunded status. |
| Snapshot Refund Rate | Refunded Orders ÷ (Paid Orders + Refunded Orders). |

## Payment Status Definitions

| Status | Meaning |
|---|---|
| Paid | Payment has been recorded as completed. |
| Pending | Payment is awaiting completion or confirmation. |
| Refunded | Order payment has been refunded. |
| Failed | Payment attempt was unsuccessful. |

## Analytical Notes

- Pending and Failed orders are excluded from Paid Order Value.
- Pending orders are analysed separately.
- Snapshot Refund Rate excludes Pending and Failed orders from its denominator.
- Paid Units includes only orders with Paid status.
- The dataset contains 90 records, but not all records represent completed or paid transactions.

## Data Limitations

The dataset is a sample dataset intended for analytical practice. The calculated metrics reflect the project's simplified definitions and are not formal accounting or revenue-recognition measures.
