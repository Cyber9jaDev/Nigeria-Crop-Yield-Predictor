# Nigeria Crop Yield Predictor

Predicting yearly maize (or cassava) yields in Nigeria from rainfall and temperature, using FAOSTAT production data and World Bank climate data, with scikit-learn.

## Question

How much of the year-to-year variation in Nigerian crop yields can climate explain?

1. Which climate variables (total rainfall, rainfall timing, temperature) are most associated with yield?
2. Can a simple model predict yield for years it has not seen?
3. Does a random forest do better than linear regression on a dataset this small?

## Data

| Dataset | Source | What it provides |
| :--- | :--- | :--- |
| Crop yields | [FAOSTAT](https://www.fao.org/faostat/), Crops and livestock products | Yearly national yield for Nigeria (hg/ha), 1961 to present |
| Climate | [World Bank Climate Change Knowledge Portal](https://climateknowledgeportal.worldbank.org/) | Yearly national precipitation and temperature for Nigeria |

Yield is reported at national level, so national climate figures are used rather than a single city. With around 60 yearly records, this is a small dataset, and the results should be read with that in mind.

## Methods

- Clean and merge the yield and climate tables by year
- Explore relationships with scatter plots and correlations
- Account for the long-term trend in yield (from better seeds and practices) so the model is not just learning "later years have higher yields"
- Train and compare:
  - Linear regression (baseline)
  - Random forest
- Evaluate with time-aware cross-validation, so the model is never trained on years after the ones it predicts
- Report MAE, RMSE and R², and explain which features matter most

## Project status

📋 Planned. Starts after the [Ibadan Rainfall Trend Explorer](https://github.com/<your-username>/ibadan-rainfall).

- [x] Repository set up
- [ ] Download yield and climate data
- [ ] Clean and merge datasets
- [ ] Exploratory analysis
- [ ] Baseline linear regression
- [ ] Random forest and comparison
- [ ] Feature importance and interpretation
- [ ] Summary of findings

## Results

To be added as the analysis progresses.

## Repository structure

```
nigeria-crop-yield-predictor/
├── data/
│   ├── raw/            # Original downloads (unchanged)
│   └── processed/      # Cleaned, merged data
├── notebooks/
│   ├── 01_exploration.ipynb
│   └── 02_modelling.ipynb
├── figures/
└── README.md
```

## How to run

```bash
git clone https://github.com/<your-username>/nigeria-crop-yield-predictor.git
cd nigeria-crop-yield-predictor
pip install pandas matplotlib scikit-learn jupyter
jupyter notebook
```

## Tools

Python, pandas, scikit-learn, matplotlib, Jupyter

## Author

Oladapo Ayodeji, Agricultural and Environmental Engineering graduate, University of Ibadan

## Data acknowledgement

Crop data: FAO, FAOSTAT database. Climate data: World Bank Group, Climate Change Knowledge Portal.
