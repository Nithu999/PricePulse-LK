# PricePulse LK

A simple machine learning project about food prices in Colombo, Sri
Lanka.

This project uses past retail food prices to try three things:

1.  Predict the next recorded price of selected food items.
2.  Classify whether a price is increasing, stable, or decreasing.
3.  Group food items with similar price behaviour.

## What I used

-   Python
-   Pandas and NumPy
-   Matplotlib
-   Scikit-learn
-   Linear Regression and Decision Tree Regression
-   Logistic Regression and Decision Tree Classification
-   K-Means clustering

## Project files

``` text
PricePulse-LK/
├── README.md
├── pricepulse_sri_lanka.csv
├── notebooks/
│   └── 01_PricePulse_Data_Inspection.ipynb
├── results/
└── requirements.txt
```

## Dataset

The dataset contains Colombo retail food prices.

-   File: `pricepulse_sri_lanka.csv`
-   Period: 2019-12-28 to 2026-11-28
-   Source: Macro Lab compilation of data attributed to the Department
    of Census and Statistics (DCS)

**Note:** These are Colombo prices, not prices for the whole of Sri
Lanka. Macro Lab says its dataset is not an official DCS publication.

Sources: - [Macro Lab -- Retail Weekly
Prices](https://macrolab.lk/data/prices-and-inflation/retail-weekly/) -
[Department of Census and Statistics -- Retail
Prices](https://www.statistics.gov.lk/InflationAndPrices/StaticalInformation/RetailPrices)

## How to run

### Google Colab

1.  Open the notebook in `notebooks/`.
2.  Upload `pricepulse_sri_lanka.csv` if it is not available in the
    session.
3.  Run the notebook cells from top to bottom.

### On your computer

Install the required packages:

``` bash
python -m pip install -r requirements.txt
```

Then start Jupyter:

``` bash
jupyter notebook
```

Open the notebook in the `notebooks` folder and run the cells.

## Results so far

-   Linear Regression was slightly better than the simple baseline for
    price prediction, but the improvement was small.
-   Price-movement classification was tested using Anamalu prices. The
    results were low.
-   K-Means grouped the 10 selected food items into two groups.

These are early results. They do not mean that the project can
accurately predict future market prices.

## Limitations

-   The dataset covers Colombo only.
-   The data comes from a Macro Lab compilation, not a direct DCS
    download.
-   The dates are not always exactly seven days apart.
-   Classification was tested on one food item only.
-   More testing is needed to improve and check the results.

## Project status

This is a small educational project that I am developing to learn and
practise machine learning. It is not a real-world price prediction
system.
