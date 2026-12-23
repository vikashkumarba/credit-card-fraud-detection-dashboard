# Credit Card Fraud Detection Dashboard

**Microsoft Excel · Vikash Kumar**

Which hours and transaction amounts deserve closer review? This dashboard compares flagged transactions with overall card activity and highlights the largest flagged amounts.

![Excel dashboard showing hourly trends, amount bands and the ten largest flagged transactions](dashboard.jpg)

## Download the Complete Excel Workbook

**[Download Final Excel Workbook (.xlsx, 212 MB)](https://drive.google.com/uc?export=download&id=1x8xfZwAnoZQRwIgoahSYqcRMqMEFO4DW)**

[Open file in Google Drive](https://drive.google.com/file/d/1x8xfZwAnoZQRwIgoahSYqcRMqMEFO4DW/view)

The workbook contains the dashboard and underlying data for interactive analysis. Because the file exceeds Google Sheets' online opening limit, download it and open it in Microsoft Excel desktop to explore the PivotTables, charts and slicers. Google Drive may display a large-file virus-scan warning.

## Dataset and tools

[ULB credit card fraud dataset on Kaggle](https://www.kaggle.com/mlg-ulb/creditcardfraud) · European cardholders, September 2013. The source dataset contains 492 fraud records among 284,807 transactions (0.173%). This is the dataset-wide rate quoted in the footer. The time field measures elapsed seconds, so hour 9 cannot be interpreted as 9 AM.

The project uses Excel tables, PivotTables, PivotCharts, helper columns and slicers for descriptive analysis.

## KPI Calculation Logic
| KPI | Calculation |
|---|---|
| Total Transactions | Count of transaction records |
| Fraud Transactions | Sum of Class (0/1) |
| Fraud Rate | Fraud Transactions / Total Transactions |
| Total Fraud Amount | Sum of Amount where Class = 1 |
| Average Fraud Amount | Average of Amount where Class = 1 |

## What the charts show

- **Frequency** — The $0–10 band has the most flagged transactions in the amount chart, with 7 of 15. The $10–50 band follows with 4. Comparing fraud rates across bands also requires the total transaction count for each band.
- **Timing** — The hourly fraud chart peaks at 20 cases around hour 9. Compare that spike with transaction volume for the same hour before drawing conclusions about risk.
- **Exposure** — The largest transaction in the top-ten chart is $318.50. Ranking by value helps reviewers prioritize potential losses alongside frequency.

## Reading the fraud rate

The donut chart shows 1 flagged and 1,256 unflagged transactions. Dividing 1 by 1,257 gives **0.080%** after rounding, matching the rate card.

With one flagged transaction worth $60.60, the fraud-only average would be $60.60 for that selection. The displayed $0.048 is consistent with dividing $60.60 by all 1,257 transactions. Check the workbook formula before using this metric.

The total card shows 90,781 transactions and the footer reports 0.173%. The screenshot does not establish that these figures share the same filters. Each observation above refers to its own chart.

## Exploring the Excel dashboard

1. Clear both slicers to establish a baseline.
2. Select an hour under **Time (Hour)** and compare the fraud trend with overall activity.
3. Choose an **Amount Range** and check which charts respond. Verify that the numerator and denominator use the same filters before comparing rates.

## Repository files

- `README.md` — dashboard guide
- `dashboard.jpg` — JPG preview
- `Project_Documentation.txt` — data preparation and validation notes

- Final Excel workbook — available through the download link above.
