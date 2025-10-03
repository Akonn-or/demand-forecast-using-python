

# Demand Forecasting using Non-Parametric Technique

This project builds a **demand forecasting model** using a supervised machine learning approach. The time series forecasting problem is framed as a **regression task**, and a **LightGBM** model is employed to predict sales for the next **3 months**, based on **5 years of historical sales data** from multiple stores and items.

---

## Project Workflow

1. **Data Preparation**

   * Loaded and validated data quality.
   * Checked for randomness using lag plots.
   * Visualized the entire time series to understand trends and seasonality.

2. **Exploratory Data Analysis (EDA) & Feature Engineering**

   * Created time-based features.
   * Explored store-level and item-level demand patterns.
   * Identified seasonality and demand fluctuations.

3. **Modeling**

   * Split the dataset into train and test sets.
   * Configured LightGBM parameters for regression.
   * Trained and tuned the model for optimal performance.

4. **Forecasting**

   * Generated demand forecasts for the next 3 months.
   * Covered 50 items across 10 different stores.
   * Saved the trained model in serialized form for future use and deployment.

---

## Key Features

* Converts a time series problem into a regression framework.
* Uses LightGBM for efficient and scalable learning.
* Incorporates EDA and feature engineering to improve model accuracy.
* Provides multi-store, multi-item demand forecasts.
* Supports model reusability with serialization.

---

## File Structure

```
├── data/
│   ├── train.csv
│   ├── test.csv
├── notebooks/
│   ├── demand_forecasting.ipynb
├── output/
│   ├── lgbm_model.pkl
├── README.md
└── requirements.txt
```

---

## How to Run

1. Clone the repository

   ```bash
   git clone https://github.com/.../demand-forecasting.git
   cd demand-forecasting
   ```

2. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

3. Open and run the notebook

   ```bash
   jupyter notebook notebooks/demand_forecasting.ipynb
   ```

4. The trained model will be saved as `output/lgbm_model.pkl`.

---

## Tech Stack

* Python (Pandas, NumPy, Matplotlib, Seaborn)
* LightGBM
* Scikit-learn
* Jupyter Notebook

---

## Insights

This project demonstrates how non-parametric ML models like LightGBM can be applied to time series forecasting, especially in retail demand prediction where seasonality and store-item interactions play a critical role.

---

Do you also want me to prepare a **short one-line GitHub description** for this project (like the tagline under the repo title)?
