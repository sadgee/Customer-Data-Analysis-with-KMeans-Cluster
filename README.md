# Customer Segmentation — RFM Analysis & K-Means

A retail analytics notebook that transforms transaction-level purchase data into customer segments for differentiated retention, re-engagement and growth strategies.

## What the analysis delivers

- Customer-level **recency, frequency and monetary value (RFM)** features.
- Four K-Means clusters for non-outlier customers, plus three separately labeled monetary/frequency outlier groups.
- Segment profiling with 3D scatterplots, violin plots, customer counts and feature means.
- Marketing-oriented labels: **retain, re-engage, nurture, reward, pamper, upsell and delight**. These are proposed strategies, not experimentally validated campaign results.

## Workflow

| Step | Technique |
| --- | --- |
| Data preparation | Inspect invoices and stock codes; exclude invalid records and missing customer IDs |
| Feature engineering | Calculate line sales, invoice frequency, latest purchase and recency |
| Outlier handling | Separate extreme monetary and frequency observations |
| Scaling | StandardScaler: mean-zero, unit-variance features |
| Model selection | Compare inertia and silhouette score for k = 2–12 |
| Segmentation | Fit K-Means with k = 4 and profile clusters |

## Review the project

[Customer_Data_Analysis.ipynb](Customer_Data_Analysis.ipynb) includes the complete workflow and saved analysis/visualizations.

## Run locally

```bash
git clone https://github.com/sadgee/Customer-Data-Analysis-with-KMeans-Cluster.git
cd Customer-Data-Analysis-with-KMeans-Cluster
python -m pip install pandas openpyxl scikit-learn matplotlib seaborn jupyter
jupyter notebook Customer_Data_Analysis.ipynb
```

The notebook uses the first sheet of `online_retail_II.xlsx`. Obtain the original Online Retail II workbook from its authorized source and place it beside the notebook; the workbook is **not bundled** in this repository. Review its dataset terms before use.

**Skills:** customer analytics · RFM · feature engineering · unsupervised learning · K-Means · model selection · data visualization

**Limitations:** Segment labels are descriptive hypotheses. Clustering depends on feature scaling, outlier handling, observation window and the number of clusters. The notebook uses an exploratory, not production, workflow. Existing code license: [LICENSE.txt](LICENSE.txt).
