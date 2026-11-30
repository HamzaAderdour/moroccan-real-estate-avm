# Moroccan Real Estate Automated Valuation Model

## Overview

This academic case study applies regression to automated property valuation in Morocco. The project used over 30,000 property records and compared regularized linear models with a Random Forest.

## Conceptual modeling workflow

```mermaid
flowchart LR
    Data["30,000+ property records"] --> Features["Prepare modeling features"]
    Features --> Ridge["Ridge regression"]
    Features --> Lasso["Lasso regression"]
    Features --> Forest["Random Forest"]
    Ridge --> Compare["Compare model performance"]
    Lasso --> Compare
    Forest --> Compare
```

## Reported result

The Random Forest achieved a reported R² of 0.95. Ridge and Lasso provided regularized linear comparisons. The evaluation split, hyperparameters, and dataset are undocumented here, so the reported score cannot be reproduced from this case study alone.
