# GA4 E-Commerce Funnel Audit & Retention Analytics

An end-to-end analytics and data-quality audit built on Google Analytics 4 (GA4) e-commerce data covering a **92-day reporting window (`2020-11-01` to `2021-01-31`)**. The project validates raw exports with Python, reconciles revenue and buyer counts in Excel, and surfaces executive funnel, channel attribution, and repeat-buyer retention insights in a 2-page Power BI report.

---

## Key Metrics & Audit Highlights

| Metric | Value | Notes |
| --- | --- | --- |
| **Total Revenue (Tied Out)** | **$362,165** | `$0` variance across funnel, channel, and repeat-buyer tables |
| **View-to-Purchase Rate** | **6.61%** | End-to-end conversion (`viewed_item_users` → `purchased_users`) |
| **Repeat Revenue Share** | **35.35%** | Share of revenue from repeat buyers (excl. `one time buyer`) |
| **Buyer Count Scope Variance** | **337** | `4,756` channel buyers vs. `4,419` repeat-segment buyers (multi-channel deduplication) |
| **Data Integrity Audit** | **0 Nulls** | Verified schema alignment and completeness via `scripts_audit.py` |

> **Data Note:** GA4 thresholding applies to `(data deleted)` and `<Other>` channel buckets in the attribution view. Reporting tables are intentionally kept disconnected in the Power BI model to prevent double-counting buyer totals across different grains.

---

## Power BI Dashboard

### Page 1: Executive Funnel & Attribution
*KPI cards (`Total Revenue`, `Channel Buyers`, `View to Purchase Rate`), stage-by-stage purchase funnel filterable by `device_category`, and revenue attribution by `source / medium`.*

![Executive Funnel & Attribution](page1_executive_funnel.png)

### Page 2: Retention & QA Audit
*KPI cards (`Repeat Segment Buyers`, `Buyer Count Variance`, `Repeat Revenue Share`), buyer-segment revenue chart, volume/revenue/ARPU breakdown table, Excel reconciliation tie-out, and QA summary.*

![Retention & QA Audit](page2_retention_qa.png)

---

## Repository Structure

```text
├── 01_funnel_by_device.csv
├── 02_channel_revenue.csv
├── 03_repeat_buyers.csv
├── qa_reconciliation.xlsx
├── scripts_audit.py
├── ga4_funnel_audit.pbix
├── page1_executive_funnel.png
├── page2_retention_qa.png
└── README.md
