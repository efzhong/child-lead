# Predicting Child Blood Lead Levels in Philadelphia

A predictive model of child blood lead levels by census tract, built for the MUSA 5080 final challenge (Fall 2026).

**Team:** Abishek, Chloe, Ellis, Evelyn

## Executive Summary
Our team has built a model to help the city identify areas where elevated child blood lead levels are going unfound. Even though Philadelphia already has a Lead and Healthy Homes Program, we have identified some major blindspots in its approach. Where the city is focusing its testing, does not necessarily align with where those elevated blood levels are located. 1 out of every 7 children with elevated blood lead levels went untested. 

By investing in our model, the city can identify tracts where children with elevated blood lead levels are more likely to go undetected. To respond to these needs, the Department of Public Health can reevaluate their outreach strategy and organization. Tracts are ranked based on the estimated number of cases missed: these rankings could help the Department reprioritize testing.

Lead poisoning can have serious cognitive and behavioral impacts on youth. Our model could be part of the solution, working towards a healthier Philadelphia.


## What it does

The city only finds elevated blood lead in children who get tested. This project predicts how many children in each tract have blood lead at or above 5 µg/dL, then compares that with how many children were actually screened. Tracts with a high predicted rate and low screening are where the model says cases are being missed, so they are the first places to send outreach.

- **Unit of analysis:** census tract (2010 boundaries), Philadelphia County
- **Outcome:** number of screened children with blood lead ≥ 5 µg/dL, 2013–2015
- **Model:** Poisson regression with `log(children screened)` as an offset, so the model predicts a rate and not a raw count
- **Validation:** leave-one-planning-district-out cross-validation, scored with MAE
- **Product:** an estimate of missed cases per tract (predicted rate × children under 5 not screened) and a top-20 list of tracts for outreach

## Results

| Model | Cross-validated MAE (children per tract) |
|---|---|
| m0: housing age only (baseline) | 6.5 |
| m4: + vacancy, poverty, unsafe-building violations | 5.6 |
| m6 (final): + share Black, share Hispanic | 4.8 |

- **Accuracy:** the final model is off by 4.8 children per tract on districts it never saw, 25% less error than the housing-age baseline.
- **Strongest predictors** (change in the high-lead rate per one standard deviation): share Black +51%, homes built before 1940 +23%, share Hispanic +18%, poverty +8%, vacancy +6%. Unsafe-building violations add little once the others are included (+1%, confidence interval includes no effect).
- **Ranking:** the model's top 20 tracts hold 16.6% of found cases, versus 14.5% for housing age alone and 5.4% for 20 random tracts.
- **Errors still cluster in space:** Moran's I on the cross-validated residuals is about 0.40, so we use the model to rank tracts, not to predict exact counts.

*Numbers are from our latest render. If you re-run the model, update this section from the `cv_results`, rate-ratio, top-20, and `moran.test` outputs.*

## Data sources

| Data | Source | Used for |
|---|---|---|
| Child blood lead levels by census tract, 2013–2015 | OpenDataPhilly, Carto table `child_blood_lead_levels_by_ct` | Outcome and number screened |
| Housing age, renters, vacancy, poverty, race and ethnicity, children under 5 | ACS 5-year 2015 via `tidycensus` | Predictors and error analysis |
| Children under 5 | 2010 Census SF1 via `tidycensus` | Denominator for the screening-gap estimate |
| Demolitions, 2007–2015 | Carto table `demolitions` | Computed per 100 housing units, not in the final models |
| L&I code violations, 2007–2012 | Carto table `violations` | Housing condition predictor (unsafe or imminently dangerous cases); limited to years before the outcome window |
| Residential property conditions | Carto table `opa_properties_public` | Checked as a candidate predictor, not in the final models |
| Planning districts | City of Philadelphia ArcGIS feature service | Cross-validation folds |
| ZIP code boundaries | City of Philadelphia ArcGIS feature service (`Zipcodes_Poly`) | Presentation map of the first 11 ZIP codes under the 2019 rental lead certification law |

Every download is cached to `data/` as `.rds` on the first run, so later renders read from disk. Delete a file in `data/` to refresh it.

## How to run it

1. Install the R packages: `sf`, `tidyverse`, `tidycensus`, `spdep`, `tigris`.
2. Get a free [Census API key](https://api.census.gov/data/key_signup.html) and set it once in the R console (not in the document):
   ```r
   census_api_key("YOUR_KEY", install = TRUE)
   ```
3. Render the Quarto file (`index.qmd`). The first render downloads the data and takes a few minutes. After that it uses the cache.

The rendered report hides the data-loading and cleaning code and keeps the analysis code under "Show code". The ZIP code map for the presentation is hidden from the report but still runs, so its figure is available in RStudio.

## Data notes and cleaning decisions

- **Small counts are hidden.** The city redacts tract counts of 1–5 elevated cases. We keep those tracts and set the count to 3 (the midpoint). The file also carries low (1) and high (5) versions for sensitivity checks. Redacted tracts are outlined in white on the outcome map and shown in grey on the observed vs. predicted maps.
- **Tracts with no screening data** (no children screened) are dropped. The maps show them in grey.
- **Tract IDs from L&I violations and property records** come in several formats, so they are converted to 11-digit tract IDs before joining. The code reports the share of records that matched a Philadelphia tract (nearly all violations; about 69% of residential parcels, which is one reason property records are not in the final models).
- **Violations are limited to 2007–2012,** so the housing-condition feature is dated before the 2013–2015 outcome window.
- **Screening is uneven.** A map of children screened per child under 5 shows how much testing happened where, which matters because the outcome only counts children who were tested.
- **Housing units of zero** are set to missing so per-unit rates don't divide by zero.

## Models

| Model | Predictors |
|---|---|
| m0 (baseline) | Share of housing built before 1940 |
| m4 | m0 + vacancy, poverty, and unsafe-building violations per 100 units |
| m6 (final) | m4 + share Black and share Hispanic |

Race and ethnicity are in the final model to correct under-prediction in majority-Black neighborhoods. They are also used in the error analysis. We report errors by tract group (majority Black, majority Latino, other), Moran's I on the cross-validated residuals, and a check of overdispersion.

## Limitations

- Lead data covers 2013–2015, so the model describes that period and is not current. The ACS 5-year estimates (2011–2015) overlap the outcome window.
- We validate across space, not across time, because the outcome is limited to one window.
- The outcome counts tested children, not all children, and who gets tested is not random. Tracts where little testing happened can look low-risk when they are not.
- Redacted tracts use an imputed count of 3, so predictions near that value are less certain.
- Errors are still clustered in space (Moran's I about 0.40), so the model is best used to rank tracts, not to predict exact counts.
- The model predicts; it does not show that any predictor causes lead exposure.
- Including race and ethnicity improves fairness of errors but is a policy choice that should be discussed before any deployment.

## Repository layout

```
README.md
index.qmd        # full analysis
data/            # cached downloads (.rds), created on first run
```