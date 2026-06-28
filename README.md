# Real Estate Market – Housing Price Prediction

A regression project that predicts **house prices** from the *Housing Prices* dataset, comparing several linear models (Linear Regression, Ridge, Lasso, Elastic Net) and analyzing their residuals.

## Dataset

- **Housing Prices** dataset (from Kaggle: `yasserh/housing-prices-dataset`).
- **545 observations**, **12 features**, no missing values.
- Target variable: `price`.

## Workflow

| Step | Description |
|------|-------------|
| **Data loading** | Dataset downloaded from Kaggle via the API, unzipped and read with pandas. |
| **Preprocessing** | Binary mapping (`yes`/`no` → `1`/`0`), manual label encoding of `furnishingstatus` (`unfurnished`=0, `semi-furnished`=1, `furnished`=2), correlation analysis, train/test split (70/30) and `MinMaxScaler` normalization of the numeric features. |
| **Modeling** | Linear Regression (baseline), Ridge, Lasso and Elastic Net. |
| **Evaluation** | MAE, MSE, RMSE and R² on train and test sets; comparison of non-zero coefficients; residual analysis plots. |

## Key findings

- All models show **very similar performance** (MSE, R²): regularization adds no significant value here.
- **No overfitting**: the model generalizes well on the test set.
- **No zero coefficients** in any model (all features remain active).
- Residual plots confirm **homoscedasticity** and **linearity**, validating the linear-regression assumptions.
- **Conclusion:** plain **Linear Regression** is the simplest and most effective choice for this dataset.

## Project structure

```
Project-Modello_Mercato_Immobiliare/
├── RealEstateMarket.ipynb       # Full notebook: data prep, modeling, evaluation
├── Housing.csv                  # Dataset (extracted from the Kaggle zip)
├── housing-prices-dataset.zip   # Downloaded dataset archive
└── README.md
```

## Requirements

- Python 3.8+
- `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `kaggle`

```bash
pip install pandas numpy matplotlib seaborn scikit-learn kaggle
```

## Kaggle credentials (important)

The notebook downloads the dataset from Kaggle, so it needs valid API credentials.
**Do not hardcode your API key in the notebook.** Use one of these safe methods instead:

**Option A — `kaggle.json` (recommended):**
Place your token at `~/.kaggle/kaggle.json` (Windows: `C:\Users\<user>\.kaggle\kaggle.json`):
```json
{ "username": "your_username", "key": "your_api_key" }
```

**Option B — environment variables (set outside the notebook):**
```powershell
$env:KAGGLE_USERNAME = "your_username"
$env:KAGGLE_KEY = "your_api_key"
```

> ⚠️ If an API key has ever been committed/exposed, revoke it from **Kaggle → Account → API → Expire API Token** and generate a new one.

## Usage

```bash
jupyter notebook RealEstateMarket.ipynb
```

Then run all cells in order.

## License

Released for educational purposes.

