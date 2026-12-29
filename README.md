# Retail customer segmentation

**Should a retailer remove customers flagged as outliers before planning a campaign?** In this analysis, DBSCAN flagged 64 of 4,338 customers as noise. Those customers accounted for **30.77% of gross purchase spend**. Removing them would exclude many of the retailer’s most active buyers.

[View the executed notebook](customer_segmentation.ipynb) · [Get the UCI dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

![The high-spend segment represents 17.8% of customers and 68.3% of spending](figures/segment-shares.png)

## Three audiences to test

K-Means groups customers by recency, frequency and monetary value (RFM). The table reports averages in the original units. Gross spend excludes cancellations and returns. It cannot establish profit or customer lifetime value.

| Segment | Customers | Days since purchase | Invoices | Gross spend per customer | Campaign hypothesis |
|---|---:|---:|---:|---:|---|
| High spend | 770 | 17.06 | 13.34 | £7,905.44 | Test loyalty benefits |
| Mid spend | 1,696 | 44.21 | 3.38 | £1,265.06 | Test a repeat-purchase prompt |
| Low spend | 1,872 | 167.36 | 1.35 | £362.54 | Test low-cost reactivation |

Use a randomized holdout within each audience to estimate incremental margin. These groups describe historical purchasing behaviour. No campaign outcomes were observed.

## Why keep three segments?

Among two to ten clusters, **two** achieved the highest silhouette (0.433) and Calinski–Harabasz score (4,370.5). The three-cluster alternative has a lower silhouette (0.337) but gives the marketing team a separate middle group to test. A future campaign should compare whether this additional targeting justifies its cost.

DBSCAN answers a different question. It identifies customers outside dense regions of the same standardized RFM space. The result depends strongly on the neighbourhood radius.

| Radius | Assigned group sizes | Unassigned | Coverage | Silhouette on assigned points |
|---|---|---:|---:|---:|
| 0.5 | 2,788 / 1,484 / 2 | 64 | 98.52% | 0.217 |
| 0.6 | 4,297 | 41 | 99.05% | Undefined with one group |

At radius 0.5, **45 of 64** unassigned customers fall in the high-spend K-Means segment. Review their order patterns before excluding them. A noise label alone cannot identify a wholesaler or a data error.

## Reproduce the analysis

1. Download and unzip [Online Retail](https://archive.ics.uci.edu/static/public/352/online+retail.zip). Place the workbook at `data/Online Retail.xlsx`.
2. With Python 3.12, run `python -m pip install -r requirements.txt` and then `python -m jupyter lab customer_segmentation.ipynb`.
3. Run all cells from the repository root. The workbook should yield 541,909 invoice lines, 397,884 retained purchase lines and 4,338 customers. The notebook regenerates the chart and reports aggregate statistics.

The analysis counts distinct invoices, applies log1p and standard scaling, then fits both algorithms on all three features. PCA is used only for visualization. K-Means uses seed 42 and ten initializations. The original workbook and customer identifiers are excluded from this repository.

## Data attribution

Daqing Chen, [Online Retail](https://doi.org/10.24432/C5BW33), UCI Machine Learning Repository. The dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The analysis filters purchases, aggregates them by customer and derives segment summaries.
