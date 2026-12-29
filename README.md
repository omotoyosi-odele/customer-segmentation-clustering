# Retail customer segmentation

**Should a retailer remove customers flagged as outliers before planning a campaign?** In this analysis, DBSCAN flagged 64 of 4,338 customers as noise. Those customers accounted for **30.77% of gross purchase spend**. Removing them would exclude many of the retailer’s most active buyers.

[View the executed notebook](customer_segmentation.ipynb) · [Get the UCI dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

## From invoice lines to customer profiles

After excluding cancellations, missing customer IDs and nonpositive quantities or prices, 397,884 invoice lines remained. Each customer has three features — days since the last purchase, number of distinct invoices and total gross spend (RFM). Both models use the same three features after a log1p transformation and standardization.

## Why test three K-Means segments?

![K-Means selection from two to ten clusters. Inertia declines throughout, while silhouette and Calinski–Harabasz peak at two. Dashed lines mark three clusters.](figures/model-selection.png)

**Two clusters** gave the strongest separation by silhouette (0.433) and Calinski–Harabasz (4,370.5). The elbow plot shows diminishing reductions in inertia as more clusters are added.

**Three clusters** (dashed lines) scored lower on silhouette (0.337) but identified a middle audience of 1,696 customers. The two-cluster solution split these shoppers almost evenly between its groups (799 and 897). A separate repeat-purchase campaign for them is worth testing.

## How K-Means and DBSCAN group the same customers

![Side-by-side PCA projections of three K-Means spending segments and DBSCAN groups with orange noise points at radius 0.5.](figures/cluster-comparison.png)

Each dot represents the same customer at the same position in both panels. The two principal components capture 93.9% of the variance. PCA is used only for display. **Orange means low spend on the left and noise on the right.** Many customers on the high-spend side of the plot fall outside DBSCAN’s dense groups.

With six samples required for a dense neighbourhood, a small change in radius substantially changes the result.

| Radius | Assigned group sizes | Unassigned | Coverage | Silhouette on assigned points |
|---|---|---:|---:|---:|
| 0.5 | 2,788 / 1,484 / 2 | 64 | 98.52% | 0.217 |
| 0.6 | 4,297 | 41 | 99.05% | Undefined with one group |

At radius 0.5, **45 of 64** unassigned customers fall in the high-spend K-Means segment. Review their order patterns before excluding them. A noise label alone cannot identify a wholesaler or a data error.

## Three audiences to test

![The high-spend segment represents 17.8% of customers and 68.3% of spending](figures/segment-shares.png)

The high-spend segment accounts for **17.8% of customers and 68.3% of gross spend**. The table shows averages per customer. Gross spend excludes cancellations and returns, so it cannot establish profitability or lifetime value.

| Segment | Customers | Days since purchase | Invoices | Gross spend per customer | Campaign hypothesis |
|---|---:|---:|---:|---:|---|
| High spend | 770 | 17.06 | 13.34 | £7,905.44 | Test loyalty benefits |
| Mid spend | 1,696 | 44.21 | 3.38 | £1,265.06 | Test a repeat-purchase prompt |
| Low spend | 1,872 | 167.36 | 1.35 | £362.54 | Test low-cost reactivation |

Use a randomized holdout within each audience to estimate incremental margin. These groups describe historical purchasing behaviour. No campaign outcomes were observed.

## Reproduce the analysis

1. Download and unzip [Online Retail](https://archive.ics.uci.edu/static/public/352/online+retail.zip). Place the workbook at `data/Online Retail.xlsx`.
2. With Python 3.12, run `python -m pip install -r requirements.txt` and then `python -m jupyter lab customer_segmentation.ipynb`.
3. Run all cells from the repository root. The workbook should yield 541,909 invoice lines, 397,884 retained purchase lines and 4,338 customers. The notebook recreates all three figures inline and reports aggregate statistics.

K-Means uses seed 42 and ten initializations. The original workbook and customer identifiers are excluded from this repository.

## Data attribution

Daqing Chen, [Online Retail](https://doi.org/10.24432/C5BW33), UCI Machine Learning Repository. The dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The analysis filters purchases, aggregates them by customer and derives segment summaries.
