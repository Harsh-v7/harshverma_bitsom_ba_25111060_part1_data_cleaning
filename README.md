# Part 1: Business Data Cleaning, Validation & Excel Reporting

**Student:** Harsh Verma | **ID:** bitsom_ba_25111060 | **Module:** 6

---

## Problem Summary
The objective of this project was to clean, validate, and standardize retail order data collected from multiple internal systems. The cleaned dataset was then used to generate business reports and summaries suitable for analysis and decision-making.

## Dataset Description
- **File:** raw_orders.xlsx
- **Rows:** 932 | **Columns:** 21
- **Key columns:** order_id, customer_name, segment, region, category, sub_category, ship_mode, payment_status, order_status, order_date, ship_date, quantity, unit_price, cost, discount, sales, profit

## Tools Used
Python (pandas, openpyxl, matplotlib), Excel, Claude AI

## Cleaning Steps Performed
1. Text standardisation — stripped whitespace, normalised casing
2. Multi-format date parsing — handled 4 date formats
3. Discount cleaning — converted %-strings to decimals, clipped invalid values
4. Deduplication — removed 20 exact duplicates
5. Missing value handling — filled region/ship_mode with 'Unknown'
6. Created calculated columns: cleaned_discount, calculated_sales, calculated_profit, profit_margin, shipping_delay_days, order_month, order_year, data_quality_flag

## Business Rules Applied
- Missing values in region and ship_mode were replaced with Unknown.
- Discounts exceeding 50% were identified as invalid and adjusted in cleaned_discount.
- Orders with ship dates earlier than order dates were flagged as invalid.
- Cancelled and failed transactions were excluded from analytical summaries.

## Data Quality Summary
| Metric | Count |
|--------|-------|
| Raw records | 932 |
| After cleaning | 912 |
| Clean records | 876 |
| Warning records | 15 |
| Invalid records | 21 |
| Exact duplicates removed | 20 |
| Missing order_date | 0 |
| Ship date before order date | 22 |

## Pivot Reports Summary
1. **Sales by Region** — Total sales and profit across 5 regions, sorted descending
2. **Category Breakdown** — Sales and profit by category and sub-category
3. **Ship Mode Orders** — Order count per shipping mode
4. **Profit Margin by Segment** — Consumer, Corporate, Home Office, Small Business
5. **Returns & Cancellations** — By region and order status
6. **Monthly Sales Trend** — Month-by-month sales progression

## Key Business Insights
- High-performing regions can be prioritized for inventory allocation and operational planning.
- The presence of invalid records highlights opportunities to improve upstream data collection processes.
- Standardizing discount values revealed several formatting inconsistencies in the original dataset.

## Assumptions
- Discount values greater than 1 are interpreted as percentages (for example, 70 is considered 70%).
- Records with missing dates are retained for auditing purposes but excluded from analytical summaries.
- Small Business is considered a valid customer segment alongside Consumer, Corporate, and Home Office.

## Limitations
- Ambiguous date formats may occasionally lead to incorrect interpretation during standardization.
- Calculated sales values may differ slightly from the original sales figures because cleaned discount values were used.

## Screenshots
- `screenshots/raw_data_preview.png` — Raw dataset before cleaning
- `screenshots/cleaned_data_preview.png` — Cleaned dataset with calculated columns
- `screenshots/pivot_summary_1.png` — Sales by Region pivot
- `screenshots/pivot_summary_2.png` — Monthly Sales Trend pivot
