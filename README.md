# Customer Segmentation using Unsupervised Machine Learning

## Overview
This project segments customers into distinct groups based on purchasing behavior and demographic data.
It uses KMeans clustering on a real-world marketing dataset with 2,240 records and 29 features.
There are no labels. The model finds structure in the data on its own.

---

## Dataset
| Property | Detail |
|---|---|
| Records | 2,240 |
| Features | 29 |
| Missing Values | 24 (Income column) |
| Final Dataset | 2,216 rows after cleaning |
| Format | CSV |

Features include customer demographics, spending across product categories,
purchase channel counts, and marketing campaign response history.

---

## Project Workflow

| Step | Description |
|---|---|
| 1 | Environment Setup |
| 2 | Data Loading and Inspection |
| 3 | Data Cleaning |
| 4 | Feature Engineering |
| 5 | Visualization |
| 6 | Label Encoding |
| 7 | Correlation Heatmap |
| 8 | Scaling |
| 9 | Dimensionality Reduction (t-SNE) |
| 10 | Optimal Cluster Selection (Elbow Method) |
| 11 | KMeans Clustering |
| 12 | Cluster Visualization |

---

## Key Results
- Removed 24 null values from the Income column
- Engineered 3 new time features from Dt_Customer (Day, Month, Year)
- Dropped 3 irrelevant features: Z_CostContact, Z_Revenue, Dt_Customer
- Confirmed visible cluster separation using t-SNE before applying KMeans
- Elbow Method confirmed k=5 as the optimal cluster count
- Identified 5 distinct customer segments

---

## Tech Stack
- Python 3
- pandas
- NumPy
- matplotlib
- seaborn
- scikit-learn

---

## How to Run

1. Clone the repository
```bash
git clone https://github.com/lehlogonoloshika05/customer-segmentation.git
cd customer-segmentation
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

3. Place your dataset CSV in the project folder and rename it to new (1).csv

4. Run the notebook
```bash
jupyter notebook end_to_end customer_segmentation.ipynb
```

---

## Author
Lehlogonolo Shika
Honours Data Science Student | Eduvos | Johannesburg, South Africa
GitHub | LinkedIn | Portfolio
