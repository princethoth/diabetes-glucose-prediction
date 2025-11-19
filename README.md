# Diabetes Glucose Prediction

A machine learning project that predicts blood glucose levels 4-6 hours in advance for diabetes patients using time-series clinical data.


## 📋 Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Features](#features)
- [Models](#models)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Key Learnings](#key-learnings)
- [Future Improvements](#future-improvements)
- [License](#license)

## 🎯 Overview

Predicting blood glucose levels is crucial for diabetes management. This project builds a machine learning model to forecast glucose levels 4-6 hours ahead, helping patients anticipate dangerous fluctuations.

**The Challenge:**
- Irregular measurement intervals (2-10 hours between readings)
- 80%+ missing values in lifestyle data (meals, exercise)
- Complex biological patterns unique to each patient
- Predicting across varying time horizons

## 📊 Dataset

- **Source:** Real clinical data from diabetes patients (1988-1991)
- **Patients:** 70 individuals
- **Records:** 29,330+ glucose and insulin measurements
- **Time Span:** 3.5 years of longitudinal data
- **Features:** Glucose readings, insulin doses (Regular, NPH), timestamps

### Data Processing
- Combined 70 individual patient files into unified dataset
- Handled 80%+ missing values through domain-appropriate imputation:
  - Insulin: Filled with 0 (missing = no dose taken)
  - Glucose: Forward-filled with last known values
- Filtered for consistent time intervals (2-6 hours between readings)
- Final dataset: 6,963 samples from 33 patients with sufficient consecutive measurements

## 🔧 Features

Engineered **22 time-series features** including:

### Temporal Features
- Hour of day, Day of week, Month, Weekend indicator

### Glucose History
- Lag features: Previous 1, 2, 3, 6, 12, and 24 readings
- Glucose change rate
- Rolling statistics: 3-period and 6-period mean/std
- Trend indicator (rising/falling/stable)

### Insulin Features
- Time since last insulin administration
- Insulin-to-glucose ratio
- Previous insulin dose (lag)

## 🤖 Models

Compared multiple approaches:

| Model | MAE (mg/dL) | RMSE (mg/dL) | R² |
|-------|-------------|--------------|-----|
| **Random Forest** | **49.80** | **67.31** | **0.233** |

**Winner:** Random Forest with 300 estimators, max_depth=15

## 📈 Results

### Performance Metrics
- **Mean Absolute Error (MAE):** 49.80 mg/dL
- **Root Mean Squared Error (RMSE):** 67.31 mg/dL
- **R² Score:** 0.233 (explains 23% of glucose variance)
- **Improvement over baseline:** 19.8%

### Model Insights
**Top 5 Most Important Features:**
1. Rolling Mean (6-period) - 19.4%
2. Glucose Lag (3hrs-reading) - 10.3%
3. Current Glucose - 9.4%
4. Glucose Lag (6hrs-reading) - 4.8%
5. Glucose Lag (24hrs-reading) - 4.6%

### Clinical Context
- Normal glucose range: 70-180 mg/dL
- Prediction error of ~50 mg/dL for 4-6 hour forecast is meaningful
- Can help identify potential hypoglycemic/hyperglycemic events

## 🚀 Installation
```bash
# Clone the repository
git clone https://github.com/princethoth/diabetes-glucose-prediction.git
cd diabetes-glucose-prediction

# Install dependencies
pip install -r requirements.txt
```

### Requirements
```
pandas>=1.3.0
numpy>=1.21.0
scikit-learn>=1.0.0
randomforest>=1.5.0
matplotlib>=3.4.0
seaborn>=0.11.0
```

## 💻 Usage

### 1. Data Preparation
```python
# Load and process raw data
python src/data_preprocessing.py
```

### 2. Feature Engineering
```python
# Create time-series features
python src/feature_engineering.py
```

### 3. Train Model
```python
# Train Random Forest model
python src/train_model.py
```

### 4. Make Predictions
```python
from src.predict import predict_glucose

# Predict glucose for new data
predictions = predict_glucose(patient_data)
```

## 💡 Key Learnings

1. **Data Quality > Algorithm Complexity:** Consistent time intervals between measurements matter more than sophisticated models

2. **Domain Knowledge is Critical:** Understanding diabetes physiology informed feature engineering (e.g., time since insulin, meal timing)

3. **Feature Engineering Drives Performance:** Time-series features (lags, rolling statistics) were more predictive than raw values

4. **Real Healthcare Data is Messy:** 
   - 80%+ missing lifestyle data
   - Irregular measurement intervals
   - Required careful imputation strategies

5. **Proper Validation Matters:** Split by patient (not random) to ensure model generalizes to new individuals

## 🔮 Future Improvements

- [ ] Incorporate meal and exercise data when available
- [ ] Implement LSTM/GRU for better sequential modeling
- [ ] Add confidence intervals to predictions
- [ ] Deploy as real-time prediction API
- [ ] Expand to multi-horizon forecasting (1hr, 2hr, 4hr, 6hr)
- [ ] Include more recent datasets with continuous glucose monitors (CGM)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Dataset: Michael Kahn, MD, PhD, Washington University, St. Louis
- Original use: 1994 AI in Medicine Symposium
- UCI Machine Learning Repository

## 📧 Contact

Your Name - chidex.po@gmail.com

Project Link: [https://github.com/yourusername/diabetes-glucose-prediction](https://github.com/princethoth/diabetes-glucose-prediction)

---

⭐ If you found this project helpful, please consider giving it a star!
