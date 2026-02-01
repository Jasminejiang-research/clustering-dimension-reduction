# Clustering & Dimensionality Reduction (Airbnb Listings)

This project performs **exploratory analysis (EDA)**, **clustering**, and **dimensionality reduction** on Airbnb listings data. A major component is the **cleaning, canonicalization, and multi-hot encoding of `amenities`**, followed by **SVD/NMF-based topic-style decomposition** and **cluster profiling**.

The default data entry point in the code is `df.csv` (loaded via `pandas`). 

---

## Features

### 1) EDA & preprocessing
- Missing-data checks
- Feature screening (e.g., near-zero variance)
- Multicollinearity diagnostics (VIF table)
- Reusable plotting utilities for numeric/categorical/time series views

(Implemented across `src.data_processing` and `src.plot` modules.) 

### 2) Clustering workflow
- **Hopkins statistic** to assess whether the dataset has cluster tendency
- **K selection** using:
  - Elbow curve
  - Silhouette analysis
- **KMeans** clustering
- Cluster quality evaluation via common metrics (e.g., Silhouette / CH / DB)
- Visualization of clusters (incl. PCA projection)

(Implemented in your analysis flow and supported by plotting/helpers.) 

### 3) Amenities canonicalization & multi-hot encoding
- Parse raw `amenities` representations
- Normalize/clean tokens
- Map to **canonical tags** using rule/regex-style logic
- Generate audit-style summaries (coverage, unmatched items, top frequency tags)
- Expand canonical tags into a **multi-hot feature matrix**



### 4) Dimensionality reduction / topic-style decomposition
- **Truncated SVD** on amenities multi-hot matrix
  - Explained-variance diagnostics and “how many components for X% variance” reporting
- **NMF** as an alternative decomposition
- Interpret components via top-loading amenities
- Use component scores for **cluster profiling**



---

## Recommended Repository Layout

Adjust to match your repo if needed.

```text
.
├── src/
│   ├── data_display.py        # DataFrame display helpers (df_display)
│   ├── data_processing.py     # preprocessing utilities (missing data, NZV, VIF, etc.)
│   └── plot.py                # plotting utilities (categorical/numeric/time series/etc.)
├── df.csv                     # dataset (default read path in example code)
├── notebooks/                 # (optional) Jupyter notebooks for the main workflow
└── README.md
