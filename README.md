# Moroccan Real Estate Automated Valuation Model

This academic project compares regression models for predicting sale prices on a synthetic Moroccan housing dataset. A Python generator produced 30,000 records and 23 columns in `maisons.csv`. The generator explicitly links price to features such as area, city, condition, garage and pool, so the reported scores measure recovery of simulated relationships.

## Dataset and preprocessing

The report found no missing values or duplicate records and counted 19 integer columns (including the identifier and sale-price target) and four categorical columns.

| Group | Documented fields |
| --- | --- |
| Size and layout | Living area, lot area, room, bedroom, bathroom and floor counts |
| Age and condition | Construction year, renovation year and overall condition |
| Categories | City (10), house style (5), neighborhood (5), heating category (4) |
| Location and amenities | School, shop and transit proximity, garage, garden, pool, balcony or terrace and an amenity-size field whose full header is clipped in the PDF preview |
| Identifier and target | `id` and `prix_vente` |

The initial experiments label-encoded the categorical columns, standardized numeric features with `StandardScaler`, and used an 80/20 train/test split. The improved pipeline switched to one-hot encoding and added house age and living area per bedroom.

```mermaid
flowchart LR
    Data["30,000 simulated properties"] --> Explore["Inspect quality and distributions"]
    Explore --> Split["80/20 train-test evaluation"]
    Split --> Base["Baseline: label encoding and scaling"]
    Split --> Improved["One-hot encoding, scaling and derived features"]
    Base --> Linear["OLS, Ridge and Lasso"]
    Improved --> Final["Improved Ridge and Random Forest"]
    Linear --> Results["Compare reported test metrics"]
    Final --> Results
```

## Reported results

| Model | R² | Error and settings |
| --- | ---: | --- |
| Initial OLS, Ridge and Lasso | ≈0.669 collectively | Individual scores and regularization settings are unspecified |
| Improved Ridge | 0.950 | Selected for coefficient interpretation |
| Random Forest | 0.946 | 200 trees, maximum depth 15, seed 42. MSE 4,727,549,697.64 and RMSE 68,757.18 as reported |

The report states an RMSE of about 68,757 again in the Ridge discussion without a separately labeled Ridge error table. The explicit MSE and RMSE above come from the Random Forest section.

## Feature interpretation

Figure 9 ranks selected Ridge coefficients. Living area dominates; the next bars are house style, overall condition, pool presence, and bedroom count. The accompanying prose gives a different ordering after living area, naming condition, bathrooms and lot area. The figure shows coefficient weights, and the report supplies no Random Forest feature-importance ranking.

**Source:** French project report, PDF pages 3–5 for the dataset, 9–10 for modeling and metrics, and 11–12 for interpretation (Figures 8–9).
