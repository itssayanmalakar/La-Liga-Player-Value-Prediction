# ⚽ La Liga Football Player Market Value Prediction

A comprehensive machine learning project that predicts football player market values using performance statistics, team affiliations, and player characteristics from La Liga.

## 📊 Project Overview

This project analyzes La Liga player data to predict market values using advanced machine learning techniques. The model achieves an **81.13% R² score** on test data, demonstrating strong predictive capabilities for football player valuations.

## 🎯 Key Features

- **Comprehensive Data Processing**: Handles 4,658+ player records with 33+ performance metrics
- **Web Scraping Integration**: Automatically collects real-time market values from Transfermarkt
- **Advanced ML Pipeline**: Implements XGBoost with hyperparameter tuning
- **Feature Engineering**: One-hot encoding for categorical variables and KNN imputation
- **Interactive Prediction**: User-friendly interface for predicting individual player values

## 📈 Model Performance

| Metric | Training | Testing |
|--------|----------|---------|
| **R² Score** | 97.98% | 81.13% |
| **MSE** | 19,366,605M | 147,931,072M |

## 🔧 Technologies Used

- **Python 3.x**
- **Machine Learning**: XGBoost, Scikit-learn
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **Web Scraping**: BeautifulSoup, Requests
- **Model Persistence**: Pickle

## 📁 Dataset Description

### Data Sources
- **Primary Dataset**: La Liga player statistics (4,658 records)
- **Market Values**: Web-scraped from Transfermarkt (494 unique players)

### Key Features
- **Player Performance**: Goals, Assists, Minutes, Shots, Dribbles
- **Advanced Metrics**: xG (Expected Goals), xAG (Expected Assists)
- **Passing Stats**: Pass completion %, Progressive passes, Carries
- **Player Info**: Age, Position, Team, Nationality
- **Target Variable**: Market Value in Euros

## 🚀 Getting Started

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost beautifulsoup4 requests openpyxl
```

### Installation
1. Clone the repository
2. Install required dependencies
3. Run the Jupyter notebook or Python script
4. Follow the data processing and training pipeline

### Usage

#### 1. Data Loading and Processing
```python
import pandas as pd
import numpy as np

# Load the dataset
dta = pd.read_csv("la_liga.csv")
```

#### 2. Web Scraping Market Values
The project includes automated web scraping to collect current market values:
```python
# Scrape market values from Transfermarkt
# (Implemented with rate limiting and error handling)
```

#### 3. Model Training
```python
from xgboost import XGBRegressor
from sklearn.model_selection import RandomizedSearchCV

# Hyperparameter tuning with RandomizedSearchCV
# Best parameters: subsample=0.8, n_estimators=200, max_depth=7
```

#### 4. Making Predictions
```python
# Interactive prediction interface
team = input("Enter Team name: ")
nation = input("Enter Nation code: ")
position = input("Enter Position: ")
# ... additional inputs

predicted_value = model.predict(encoded_features)
print(f"Predicted Market Value: €{predicted_value:,.0f}")
```

## 📊 Feature Importance Analysis

Top 10 most important features for market value prediction:

1. **Team_Real Madrid** (20.01%) - Club affiliation significantly impacts value
2. **Nation_NOR** (6.06%) - Player nationality influence
3. **Dribble Attempts** (4.76%) - Technical skill indicator
4. **Team_Barcelona** (4.38%) - Elite club premium
5. **Nation_ENG** (3.71%) - Market demand for English players
6. **Nation_EQG** (3.60%) - Regional market factors
7. **Nation_NED** (3.29%) - Dutch football development impact
8. **Nation_SRB** (2.61%) - Balkan player market trends
9. **Team_Atlético Madrid** (2.49%) - Top-tier club influence
10. **Nation_URU** (2.09%) - South American talent premium

## 🛠️ Data Processing Pipeline

### 1. Data Cleaning
- Handled missing values using KNN imputation
- Converted age format (removed days, kept years only)
- Processed percentage values and currency conversions

### 2. Feature Engineering
- **One-Hot Encoding**: Team, Nation, Position variables
- **Outlier Handling**: Removed extreme market values (>€100M) for model stability
- **Feature Selection**: 257 total features after encoding

### 3. Model Optimization
- **Hyperparameter Tuning**: RandomizedSearchCV with 5-fold cross-validation
- **Feature Selection**: Retained 143 features with importance scores > 0
- **Model Persistence**: Saved trained model as pickle file

## 📋 Project Structure

```
football-market-prediction/
├── data/
│   ├── la_liga.csv
│   └── player_market_values.csv
├── models/
│   └── xgb_final_model.pkl
├── notebooks/
│   └── football_prediction_analysis.ipynb
├── outputs/
│   └── feature_importance.xlsx
└── README.md
```

## 🎯 Results & Insights

### Model Insights
- **Team affiliation** is the strongest predictor of market value
- **Technical skills** (dribbling, progressive carries) significantly impact valuations
- **Player nationality** creates market premiums for certain regions
- **Age** remains a crucial factor in player valuation

### Business Applications
- **Transfer Strategy**: Clubs can optimize player acquisitions
- **Contract Negotiations**: Data-driven salary negotiations
- **Scouting**: Identify undervalued players in the market
- **Investment Analysis**: Assess player value trends over time

## 🔮 Future Enhancements

- [ ] **Real-time Data Integration**: Live API connections for current season data
- [ ] **Multi-league Support**: Expand to Premier League, Bundesliga, Serie A
- [ ] **Temporal Analysis**: Track player value changes over time
- [ ] **Advanced Metrics**: Include defensive actions, set-piece statistics
- [ ] **Web Application**: Deploy as interactive web interface
- [ ] **Transfer Window Analysis**: Predict transfer likelihood and timing

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.


## 🙏 Acknowledgments

- **Data Source**: La Liga official statistics
- **Market Values**: Transfermarkt.com
- **Machine Learning Libraries**: Scikit-learn, XGBoost development teams
- **Web Scraping**: BeautifulSoup community

## 📞 Contact

For questions or collaboration opportunities, please reach out through GitHub issues or discussions.

---

**⭐ If you found this project helpful, please consider giving it a star!**