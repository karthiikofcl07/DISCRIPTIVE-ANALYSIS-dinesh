# Descriptive Analysis — Restaurant Dataset

## Project Overview

This project performs a comprehensive **Descriptive Statistical Analysis** on a restaurant dataset containing **9,551 records** across **21 features**, covering restaurants from **15 countries**, **141 cities**, and **145 unique cuisine types**.

The analysis is structured into three core objectives:

1. **Numerical Summary Statistics** — Mean, median, standard deviation, variance, skewness, kurtosis, IQR, and percentiles for all quantitative columns.
2. **Categorical Variable Distribution** — Frequency and percentage breakdown of `Country Code`, `City`, and `Cuisines`.
3. **Top Cuisines & Cities** — Ranked identification of the most represented cuisines and cities by restaurant count.

---

## Project Structure

```
descriptive_analysis/
│
├── data/
│   └── Dataset_.csv                   ← Source dataset (9,551 rows × 21 columns)
│
├── notebooks/
│   └── descriptive_analysis.ipynb     ← Jupyter Notebook with full reproducible analysis
│
├── outputs/
│   ├── numerical_statistics.csv       ← Extended stats table (14 metrics × 4 columns)
│   ├── country_code_distribution.csv  ← Country-wise restaurant counts & share
│   ├── city_distribution.csv          ← City-wise restaurant counts & share
│   ├── cuisine_distribution.csv       ← Cuisine-wise counts & share (exploded)
│   ├── rating_distribution.csv        ← Rating category breakdown
│   │
│   ├── numerical_distributions.png    ← Histogram grid for 4 numerical features
│   ├── boxplots_numerical.png         ← Box plot grid for outlier detection
│   ├── country_code_distribution.png  ← Bar chart + pie chart for country codes
│   ├── top20_cities.png               ← Horizontal bar — top 20 cities
│   ├── top20_cuisines.png             ← Horizontal bar — top 20 cuisines
│   ├── correlation_matrix.png         ← Pearson correlation heatmap
│   ├── rating_distribution.png        ← Rating category bar + pie chart
│   └── rating_vs_votes.png            ← Scatter: rating vs. votes (price-range coloured)
│
├── README.md                          ← This file
└── TASK_EXPLANATION.txt               ← Plain-language explanation of the analysis
```

---

## Dataset Description

| Column                | Type        | Description                                      |
|-----------------------|-------------|--------------------------------------------------|
| Restaurant ID         | Integer     | Unique identifier for each restaurant            |
| Restaurant Name       | String      | Name of the restaurant                           |
| Country Code          | Integer     | Numeric country code                             |
| City                  | String      | City where the restaurant is located             |
| Address               | String      | Full street address                              |
| Locality              | String      | Neighbourhood / locality name                    |
| Longitude / Latitude  | Float       | Geographic coordinates                           |
| Cuisines              | String      | Comma-separated list of cuisine types served     |
| Average Cost for two  | Integer     | Estimated dining cost for two persons            |
| Currency              | String      | Local currency                                   |
| Has Table booking     | String      | Whether table booking is available (Yes/No)      |
| Has Online delivery   | String      | Whether online delivery is available (Yes/No)    |
| Price range           | Integer     | Price range category (1–4)                       |
| Aggregate rating      | Float       | Overall rating (0–5 scale)                       |
| Rating text           | String      | Textual rating label (Excellent, Good, etc.)     |
| Votes                 | Integer     | Total number of user votes/reviews               |

---

## Key Findings

### Numerical Statistics
| Metric              | Avg Cost for Two | Price Range | Aggregate Rating | Votes |
|---------------------|-----------------|-------------|-----------------|-------|
| Mean                | 1,199.21        | 1.804       | 2.666           | 156.9 |
| Median              | 400             | 2.0         | 0.0             | 31    |
| Std Deviation       | 16,121.18       | 0.905       | 1.516           | 430.2 |
| Skewness            | High (+ve)      | Moderate    | Low (-ve)       | High  |

> **Note:** The high mean vs. median gap in `Average Cost for two` indicates significant right-skew driven by luxury outliers.

### Top 5 Cities by Restaurant Count
| Rank | City       | Count  |
|------|------------|--------|
| 1    | New Delhi  | 5,473  |
| 2    | Gurgaon    | 1,118  |
| 3    | Noida      | 1,080  |
| 4    | Faridabad  | 251    |
| 5    | Ghaziabad  | 25     |

### Top 5 Cuisines by Count
| Rank | Cuisine       | Count  |
|------|---------------|--------|
| 1    | North Indian  | 3,960  |
| 2    | Chinese       | 2,735  |
| 3    | Fast Food     | 1,986  |
| 4    | Mughlai       | 995    |
| 5    | Italian       | 764    |

---

## How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Execute Notebook
```bash
cd descriptive_analysis/notebooks
jupyter notebook descriptive_analysis.ipynb
```

Or run all cells at once:
```bash
jupyter nbconvert --to notebook --execute descriptive_analysis.ipynb
```

---

## Output Visuals Summary

| File                             | Chart Type              | Purpose                                      |
|----------------------------------|-------------------------|----------------------------------------------|
| numerical_distributions.png      | Histogram (2×2 grid)    | Shape and spread of numeric features         |
| boxplots_numerical.png           | Box plot (1×4 grid)     | Outlier detection and quartile ranges        |
| country_code_distribution.png    | Bar chart + Pie chart   | Restaurant distribution by country           |
| top20_cities.png                 | Horizontal bar          | Cities ranked by restaurant count            |
| top20_cuisines.png               | Horizontal bar          | Cuisines ranked by frequency                 |
| correlation_matrix.png           | Heatmap                 | Linear relationships between numeric cols    |
| rating_distribution.png          | Bar chart + Pie chart   | Distribution of rating categories            |
| rating_vs_votes.png              | Scatter plot            | Rating–votes relationship by price range     |

---

*Analysis performed using Python 3 · pandas · NumPy · Matplotlib · Seaborn*
