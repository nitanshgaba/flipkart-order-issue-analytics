# Flipkart Order Issue Resolution & Customer Support Analytics

*Course capstone project · Python · Pandas · Google Colab*
*(Synthetic training data; not affiliated with Flipkart.)*

## Problem
Order data (CSV), refund records (Excel) and customer complaints (JSON) were kept in separate, messy files. Support teams could not easily see which orders had delivery, refund or complaint problems, or which customers to contact first.

## What I built
- Loaded and validated 3 data sources (CSV, Excel, JSON)
- Cleaned duplicates, inconsistent status labels, text dates and missing delivery dates
- Analysed delivery delays by city, pending/failed refunds and repeat complaints
- Combined everything into **one row per order** (summarise-then-left-join, no row explosion)
- Built a rule-based **High / Medium / Low support priority**
- Exported a detailed CSV report and an Excel summary
- Added a Colab search/filter tool (ipywidgets) and 13 automated correctness tests

## Key results
| Metric | Value |
|---|---|
| Orders analysed | 1,600 |
| Measurable deliveries that were late | 651 of 1,113 (58.5%) |
| City with most delays | Jaipur (64) |
| Pending / failed refunds | 642 (~Rs 73.7 lakh) |
| Unresolved complaints | 881 of 1,500 (58.7%) |
| High-priority orders | 234 (14.6%) |

## Files
- `*.ipynb`: complete Colab notebook with code, outputs and findings
- `flipkart_order_issue_report.csv`: order-level report sorted High → Medium → Low
- `flipkart_issue_summary.xlsx`: support-priority summary

## Run it
Open the notebook in Google Colab, upload `orders.csv`, `refunds.xlsx` and `customer_complaints.json` when asked, then choose **Runtime → Run all**.

**Colab notebook:** https://colab.research.google.com/drive/1JmzSICdO-EQe2qQCXsFqbPaWZQl4H0_B?usp=sharing
