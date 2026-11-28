# California House Prices

Project for the Machine Learning course: an end-to-end **regression** pipeline
to predict the median house value in California.

## Dataset
- **Source:** [Kaggle – House Price (shibumohapatra)](https://www.kaggle.com/datasets/shibumohapatra/house-price/data)
- **Content:** district-level census data (location, housing age, rooms,
  population, median income, proximity to the ocean).
- **Target:** `median_house_value`
- **Download:** download the CSV from the link above and save it in `data/raw/`.

## Setup
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Structure
```
notebooks/   # 01_eda, 02_preprocessing, 03_modeling, 04_evaluation
data/raw/    # original dataset
reports/     # figures for the presentation
```

## Pipeline
1. Exploratory data analysis
2. Preprocessing (missing values, scaling, encoding)
3. Modeling (≥ 2 models, CV tuning, ensemble)
4. Evaluation (MSE, RMSE, MAE, R²) and discussion
