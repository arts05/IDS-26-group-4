# D3 — Do Wealthier Estonian Municipalities Have Better Public Services?

**Authors:** Rene Miller, Arthur Klettenberg and Oliver Proos  
**Project:** D3, Introduction to Data Science

## Project overview

We examine whether municipalities with higher residents’ work-related income also tend to have higher public service ratings. Municipalities differ in their economic circumstances, and it is often assumed that wealthier communities can provide better services. We test how strongly income is associated with service ratings, identify municipalities that differ from the income-based trend, and explore similarities in municipal service profiles.

Our analysis is descriptive. It cannot establish that higher income causes better services, and other factors, such as population size, local needs and municipal resources, may also affect service levels.

## Data

The analysis combines two datasets for 2024:

- **Public service ratings:** `Teenustasemed2024.xlsx` contains ratings across 18 service areas for 79 Estonian municipalities. Scores range from 0 to 9. The source is [Minuomavalitsus open data](https://www.minuomavalitsus.ee/avaandmed).
- **Income statistics:** `UA08_20261126-142152.csv` is the English export of Statistics Estonia’s experimental statistics table UA08. It contains municipal work-related income per person and per household. We use income per person as the main measure. See [Statistics Estonia, UA08](https://andmed.stat.ee/en/stat/eri-valdkondade-statistika__eksperimentaalstatistika__EUROMOD/UA08).

For each municipality, we calculate the unweighted mean of its available service ratings, so each service area contributes equally. One municipality has a missing rating in one service area; its mean is calculated from the available ratings. Clustering uses only municipalities with complete profiles across all 18 areas.

The map uses 2024 municipality boundaries from the [Maa- ja Ruumiamet historical administrative division dataset](https://geoportaal.maaruum.ee/est/ruumiandmed/haldus-ja-asustusjaotus/ajalooline-haldusjaotus-p827.html). The boundary shapefile and its companion files should be unpacked in `map_figures/`. The notebook joins map and analysis records by EHAK code. Some EHAK codes differ and because of that a crosswalk was implemented between them.

## Methods

We fit a simple linear regression to describe the relationship between income per person and mean public service rating. We evaluate predictions with five-fold cross-validation: municipalities are split into five groups, and each group is predicted by a model fitted to the other four. We compare this model with a baseline that predicts the training municipalities’ mean service rating. Mean absolute error (MAE) reports the typical prediction error in service-score points.

As a sensitivity check, we repeat the regression using income per household. We also use K-means clustering on the 18 service ratings to explore groups of municipalities with similar service profiles. We compare two to five clusters and use the silhouette score to assess how distinctly the groups separate.

## Main results

Income and service ratings have a moderate positive association: Pearson’s *r* is 0.431 and Spearman’s rank correlation is 0.456. The fitted line associates an additional €1,000 in annual work-related income per person with 0.108 more service points.

The income model’s out-of-fold MAE is 0.571 points, compared with 0.606 for the mean-only baseline. Income improves predictions, but only slightly. Using income per household gives a similar MAE of 0.574.

Two clusters have the highest silhouette score (0.150), indicating that the profiles overlap considerably. We therefore treat the clustering as exploratory rather than as evidence of sharply separated municipality types.

## Figures

The notebook creates:

1. A scatterplot of income per person and mean service rating, with a fitted regression line.
2. A municipality map showing the mean service rating by area.
3. A bar chart of municipalities with the largest differences between observed and income-predicted service ratings.
4. A heatmap comparing mean service profiles across the two K-means clusters.

Poster-ready figure exports are saved in `poster_figures/` when the export cells are run. Vector PDF and SVG files are suitable for resizing in poster software; PNG files can be used for previews.

## Repository contents

- `IDS2026_HW10_D3.ipynb` — data preparation, validation, analysis and figures.
- `Teenustasemed2024.xlsx` — municipal public service ratings.
- `UA08_20261126-142152.csv` — Statistics Estonia income data export.
- `map_figures/` — 2024 municipal boundary shapefile and its companion files.
- `poster_figures/` — exported poster figures.

## Reproducing the analysis

Place the Excel and CSV files next to the notebook. Unpack the municipality boundary shapefile and keep its `.shp`, `.shx`, `.dbf` and `.prj` files together in `map_figures/`.

Install the dependencies:

```bash
python -m pip install jupyter pandas numpy scipy matplotlib openpyxl geopandas
