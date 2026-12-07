# Exploratory Data Analysis of India's Avifauna: State of India's Birds (SoIB 2023)

**Author:** Krishna Joshi

## Project Overview

This repository contains a comprehensive, 26-cell Python Exploratory Data Analysis (EDA) of the **State of India's Birds 2023 (SoIB 2023)** national dataset (`02_SoIB_2023_main.xlsx`, sheet `India`). Synthesized from over **30 million eBird records** and **1.49 million complete checklists**, the dataset covers **1,357 Indian bird species** across **51 taxonomic, ecological, quantitative, and conservation-policy variables**.

The analysis focuses on:

* **Data Integrity & Schema Auditing** (exact duplicates vs. taxonomic merge keys)

* **Structured Missingness (MNAR) & Imputation Bias Diagnostics**

* **Univariate Skewness & IQR Outlier Auditing**

* **Parametric vs. Non-Parametric Correlation Testing** (Pearson $r$, Spearman $\rho$, Kendall $\tau$ with exact $p$-values)

* **Multivariate Separation & Target Leakage Detection for Machine Learning Readiness**

## Dataset Summary

| Metric | Value | 
| ----- | ----- | 
| **Total Species (Rows)** | 1,357 | 
| **Total Variables (Columns)** | 51 (27 string, 17 float64, 7 bool) | 
| **Formally Assessed (SoIB 2023)** | 942 species (178 High, 323 Moderate, 441 Low Priority) | 
| **Unassessed (Vagrants / Nocturnal)** | 415 species | 
| **Conclusive Long-Term Declines** | 204 of 338 species (60%) | 
| **Exact Duplicate Rows** | 0 (`eBird Scientific Name 2022` has all 1,357 unique keys) | 

## Key Analytical Findings

1. **Taxonomic Merge-Key Catch:** While `df.duplicated().sum()` returned `0`, `English Name` and `Scientific Name` have 1,356 unique values (*Bean Goose* / *Anser fabalis* appears twice). `eBird Scientific Name 2022` (1,357 unique keys) is the required primary key for external bioinformatics merges (e.g., AVONET).

2. **MNAR Missingness & Imputation Bias:** Long-term Trend (61.46% missing) and Current Annual Trend (52.62% missing) are Missing Not At Random due to eBird checklist thresholds. Isolating median/mode imputation in `df_clean` and plotting unimputed `df.dropna()` prevented artificial median bulges (−1.0%) and revealed authentic declines in Grassland (−4.2% median CAT) and Wetland (−2.9% median CAT) specialists.

3. **Skewness & Biologically Valid Outliers:** `Distribution Range Size Mean` is severely right-skewed (Mean: 371,875 km² vs. Median: 109,760 km²). IQR auditing on `Grid Coverage Mean` (bounds `[5.5, 17.5]`) flagged 123 outliers, and extreme trends (e.g., Grey-crowned Prinia `+60.2%/yr`, White-rumped Vulture `−97.5%` LTT) represent valid ecological signals that must be retained.

4. **Non-Parametric Correlations (Unimputed `df`):**

   * `Long-term Trend Mean` vs. `Current Annual Trend Mean`: Spearman $\rho = +0.581$ ($p = 1.78 \times 10^{-48}$, $n = 523$)

   * `Number of Grids` vs. `Grid Coverage CI`: Spearman $\rho = -0.915$ vs. Pearson $r = -0.427$ ($n = 1,178$), demonstrating a strong non-linear inverse relationship.

   * `Ordinal IUCN Severity` vs. `Long-term Trend Mean`: Spearman $\rho = -0.123$ ($p = 5.13 \times 10^{-3}$, $n = 517$), confirming that global IUCN status misses many regional Indian declines (51% of India's High Priority birds are globally Least Concern).

5. **Trophic & Migratory Gradients:** Vertebrate & Carrion feeders (`−44.2%` median LTT) and Invertebrate feeders (`−32.7%`) decline steeply, while Fruit & Nectar feeders average `+6.1%`. Winter Migrants (`−57.5%` median LTT) decline over 4× faster than Resident species (`−13.4%`).

6. **ML Target Leakage Alert:** `SoIB 2023 Priority Status` is deterministically assigned via threshold rules on LTT, CAT, Range Size, and IUCN status. Downstream ML classifiers must exclude all trend/range-score columns and predict priority strictly from independent biological traits using Stratified K-Fold CV.

## Tech Stack & Requirements

* **Python 3.10+**

* `pandas`

* `numpy`

* `matplotlib`

* `seaborn`

* `scipy`

* `openpyxl` (for reading `.xlsx` files)

### Installation & Usage

```
pip install pandas numpy matplotlib seaborn scipy openpyxl
jupyter notebook EDA_bird_dataset_25PG00049.ipynb

```

Ensure `02_SoIB_2023_main.xlsx` is placed in your working directory (or update the file path in Cell 2 of the notebook).

## Downstream AI / ML Roadmap

* **Feature Engineering:** Log-transform skewed `Distribution Range Size Mean` and `Number of Grids`; engineer `CI_Width = UCI - LCI`; drop collinear LCI/UCI twins.

* **Leakage-Free Modeling:** Predict `SoIB 2023 Priority Status` strictly from `Diet Guild`, `Habitat Specialization`, `Migratory Status within India`, `Endemicity`, and `Order`/`Family`.

* **Imbalance Handling:** Apply Stratified K-Fold Cross-Validation and class-weighted Random Forest / Gradient Boosting / Neural Network classifiers.

* **Bioinformatics Extension:** Join with the AVONET avian morphometric dataset using `eBird Scientific Name 2022`.