# PricePulse LK

PricePulse LK is a small machine learning project that explores historical retail food prices in Colombo, Sri Lanka.

The project uses the available dataset to explore three tasks:

1. Predict the next recorded price of selected food items.
2. Classify whether a price is increasing, stable or decreasing.
3. Group food items with similar price behaviour.

This is a learning project. It is not a real-world market forecasting service.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Machine Learning Methods Explored

| Task | Methods |
|---|---|
| Price prediction | Linear Regression, Decision Tree Regression |
| Price movement classification | Logistic Regression, Decision Tree Classification |
| Grouping food items | K-Means Clustering |

## Project Structure

```text
PricePulse-LK/
├── README.md
├── pricepulse_sri_lanka.csv
├── notebooks/
│   └── 01_PricePulse_Data_Inspection.ipynb
├── results/
└── requirements.txt
```

## Dataset

- **File:** `pricepulse_sri_lanka.csv`
- **Coverage:** Colombo retail food prices
- **Period in the current dataset:** 2019-12-28 to 2026-11-28
- **Source:** Macro Lab compilation of data attributed to the Department of Census and Statistics (DCS).

**Important:** The dataset represents Colombo prices, not prices across all of Sri Lanka. Macro Lab states that its dataset is not an official DCS publication.

Sources:

- [Macro Lab — Retail Weekly Prices](https://macrolab.lk/data/prices-and-inflation/retail-weekly/)
- [Department of Census and Statistics — Retail Prices](https://www.statistics.gov.lk/InflationAndPrices/StaticalInformation/RetailPrices)

## How to Run

### Option 1: Google Colab

1. Open the notebook in the `notebooks/` folder.
2. Upload `pricepulse_sri_lanka.csv` if it is not already available in the Colab session.
3. Run the notebook cells from top to bottom.

### Option 2: Run on Your Computer

Make sure Python is installed.

Install the required packages:

```bash
python -m pip install -r requirements.txt
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `notebooks/01_PricePulse_Data_Inspection.ipynb` and run the cells.

## Results So Far

- Linear Regression performed slightly better than the simple baseline for price prediction, but the improvement was small.
- Price-movement classification was tested using Anamalu prices. The results were low.
- K-Means grouped the ten selected food items into two groups.

These are early experimental results. They do not show that the project can accurately predict future market prices.

## Limitations

- The dataset covers Colombo only.
- The data comes from a Macro Lab compilation, not a direct DCS download.
- The dates are not always exactly seven days apart.
- Classification was tested on one food item only.
- More testing and evaluation are needed.

## My Learning and Development

I used this project to practise data inspection, data handling, visualisation and basic machine learning methods with Python.

I used AI tools, including ChatGPT, to help with parts of the implementation. I am continuing to review the notebook and improve my understanding of the data preparation, model training and evaluation steps.

**Project status:** Personal learning project — experimental and under development.

## Author

Nitharsan

GitHub: [Nithu999](https://github.com/Nithu999)
