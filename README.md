# Earthquakes in Türkiye and Its Surroundings: Predicting Strong Events from Recording and Measurement Features

Data mining course project (web-based data collection, end-to-end analysis).

- **Team members:** Alime KILINÇ
- **Course / instructor:** CENG 3521 Data Mining / Bekir Taner Dinçer
- **Submission date:** 08.12.2026

## 1. Research question

Can the location and the recording/measurement features of cataloged earthquakes in Türkiye and its surroundings (2015–2025) predict whether an earthquake is **strong** (magnitude ≥ 4.5)?

- **Unit of analysis:** one earthquake event (one row).
- **Target (classification):** `high_mag` = 1 if `mag` ≥ 4.5, otherwise 0 (about 29% of all events). The threshold was chosen after looking only at the distribution of magnitude: 4.5 gives 29.3% strong events, whereas 5.0 would give only 7.2% (too imbalanced).
- **Predictors (12):** 9 numeric (`latitude`, `longitude`, `depth`, `nst`, `gap`, `dmin`, `rms`, `horizontalError`, `depthError`) and 3 categorical (`magType`, `country`, `day_night`). `mag` itself is never used as a predictor.
- **Extension:** regression of the magnitude itself.

## 2. Data source, access and ethics

- **Source:** USGS Earthquake Catalog, FDSN Event Web Service (official public API, no key required): `https://earthquake.usgs.gov/fdsnws/event/1/`
- **Access date:** 2026-12-06 (UTC; see `data/raw/collection_log.json`).
- **Collection method:** API (no scraping, so no `robots.txt` check was needed). One request, HTTP status 200, 2,319 events.
- **Query:** `starttime=2015-01-01`, `endtime=2025-12-31`, `minlatitude=35.5`, `maxlatitude=42.5`, `minlongitude=25.5`, `maxlongitude=45.0`, `format=csv`, `orderby=time-asc`.
- **Request behavior:** a single bounded request with a descriptive User-Agent; the collector does not download again if the raw file already exists.
- **License:** USGS-authored data are in the U.S. public domain. Credit: *Earthquake catalog data compiled by the U.S. Geological Survey.*
- **Personal data:** none. The catalog contains only event-level geophysical data.
- **Credentials:** none are needed.
- **Note on reproducibility of the source:** the USGS catalog is revised over time, so a new download may differ slightly from ours. Use the raw file in `data/raw/` to reproduce the results exactly.

## 3. Repository structure

```
earthquake_project/
  notebooks/
    01_data_collection.ipynb
    02_cleaning_preparation.ipynb
    03_eda_inference.ipynb
    04_clustering.ipynb
    05_classification.ipynb
    06_extension_regression.ipynb
  data/
    raw/
      usgs_earthquakes_raw.csv      raw response, never edited
      collection_log.json           provenance: URL, parameters, access date, library versions
    processed/
      earthquakes_clean.csv         analysis dataset (2,319 rows)
      train.csv                     2015–2023 (1,670 rows)
      test.csv                      2024–2025 (649 rows)
      feature_lists.json            predictor and target lists used by all notebooks
      missing_log.csv               missing values per column
    data_dictionary.csv
  figures/                          all figures used in the report
  tables/                           all result tables (CSV)
  requirements.txt
  README.md
```

## 4. How to run

The notebooks were written for **Google Colab** with the project folder stored in Google Drive.

1. Upload the folder `earthquake_project` to `MyDrive` in Google Drive (or keep the same structure).
2. Open each notebook in Colab. The first code cell mounts Drive and sets `BASE = "/content/drive/MyDrive/earthquake_project"`.
3. Run the notebooks **in numerical order (01 → 06)**, running all cells from top to bottom. If Colab disconnects, run the first cells again before continuing (variables are lost, files are not).
4. To run locally, install the dependencies with `pip install -r requirements.txt`, remove the Google Drive cell and set `BASE` to the path of the project folder.

Colab allows only a few simultaneous sessions: use **Runtime → Disconnect and delete runtime** when you finish a notebook.

### What each notebook does

| Notebook | Phase | Main outputs |
|---|---|---|
| `01_data_collection` | Collection | raw CSV, collection log, data dictionary |
| `02_cleaning_preparation` | Cleaning | derived columns (`country`, `day_night`, `high_mag`), missing-value log, train/test split by time |
| `03_eda_inference` | EDA and inference | descriptive statistics, distribution and outlier analysis, Shapiro–Wilk, correlations, Mann–Whitney U test, 95% confidence interval |
| `04_clustering` | Clustering | K-means (k = 2…10), hierarchical (Ward), PCA, cluster profiles, stability analysis |
| `05_classification` | Classification | baselines, logistic regression, decision tree, random forest, tuning, test evaluation, permutation importance |
| `06_extension_regression` | Extension | regression of magnitude, residual analysis |

## 5. Reproducibility details

- **Random seed:** `42` everywhere (K-means, random forest, decision tree, bootstrap, permutation importance, PCA).
- **Library versions (Google Colab, 2026-12-06):** Python 3.13.18, numpy 2.4.6, pandas 2.2.3, scipy 1.16.3, scikit-learn 1.6.1, statsmodels 0.15.0, matplotlib 3.10.0, seaborn 0.13.2, requests 2.32.4.
- **Split strategy:** by time. Training = 2015–2023, test = 2024–2025. The test set is loaded only in the final evaluation step of notebooks 05 and 06.
- **Validation:** `GroupKFold` with 5 folds; groups are ISO year-weeks, so that related earthquakes (aftershocks) stay in the same fold. One week (2023-W06, the Kahramanmaraş earthquake and its first aftershocks) contains 386 events and cannot be split.
- **Preprocessing inside pipelines (fitted on training folds only):** median imputation with a missing-value indicator, standardization (linear models only), one-hot encoding (unknown categories ignored).
- **Imbalance:** handled with class weights, not by resampling.
- **Selection metric:** F1 of the strong class (classification) and MAE (regression). The primary models were fixed before the test set was used.
- **Key tables and figures** are saved automatically in `tables/` and `figures/` when the notebooks are run.

## 6. Main results (details in the report)

- **Classification (test set, 649 events, 25% strong):** the primary random forest reaches F1 = 0.670 (95% bootstrap interval 0.611–0.723) and ROC-AUC = 0.899 (0.868–0.924); the majority baseline has F1 = 0. Logistic regression performs similarly (F1 = 0.690).
- **Clustering:** the only robust structure is a small group of deep, uncertain events (about 6%); the grouping among shallow events is weak and sensitive to the method and the settings.
- **Regression (test set):** MAE = 0.187, RMSE = 0.252, R² = 0.487 for the random forest, against MAE = 0.253 for the mean baseline.
- **Most important variables:** `magType` and `nst`; location (`latitude`, `longitude`) and `depth` carry almost no information.

## 7. Limitations

- **Dependent observations:** aftershock sequences (for example February 2023) make rows related; p-values and intervals are probably too optimistic.
- **Recording practices changed over time:** `nst` is missing in 53% of the training rows and in none of the test rows.
- **`depth` is dominated by 10 km** (58% of the training rows), probably a default depth assigned when the real depth is unknown.
- **`magType` and `nst` describe how an event was recorded and measured:** `magType` is a near-leak (it depends on how the magnitude is computed) and `nst` is a consequence of magnitude. The models infer the strength class of a cataloged event; they do **not** forecast earthquakes, and importance values are not causal claims.
- **Geographic scope:** the bounding box also contains parts of Greece and other neighboring countries; the USGS catalog is less complete for small events.

## 8. References

- U.S. Geological Survey, Earthquake Catalog API: https://earthquake.usgs.gov/fdsnws/event/1/
- Credit: Earthquake catalog data compiled by the U.S. Geological Survey.
- scikit-learn user guide: https://scikit-learn.org/stable/user_guide.html
