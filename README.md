
# FinanceForecaster: Algorithmic Market & Crypto Trend Engine

## Project Overview
FinanceForecaster is a data science project developed as part of my SkillMe Data Science Internship. It analyzes historical stock market data and explores feature engineering and machine learning techniques for next-day stock price forecasting.

The project focuses on Apple (AAPL), Microsoft (MSFT), and Tesla (TSLA).

## Technologies Used
- Python
- Google Colab
- yfinance
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Weekly Progress

### Week 1 – Stock Market Data Analysis
- Collected two years of historical stock market data.
- Analyzed AAPL, MSFT, and TSLA.
- Explored closing prices and daily returns.
- Visualized stock price trends.
- Compared stock performance and volatility.

### Week 2 – Feature Engineering
- Checked missing trading dates and values.
- Created daily returns (return_1d).
- Calculated 20-day and 50-day moving averages.
- Created lag features.
- Generated bullish and bearish signals using moving average crossovers.
- Saved engineered datasets as CSV files.

### Week 3 – Stock Price Prediction
- Created a next-day closing price target using shift(-1).
- Selected ma_20, ma_50, return_1d, and lag_1 as model features.
- Used an 80:20 chronological train-test split.
- Trained a Linear Regression model.
- Compared predictions against a naive baseline.
- Evaluated performance using MAE and RMSE.
- Visualized actual vs predicted stock prices.

## Week 3 – Model Performance

| Stock | Model MAE | Baseline MAE |
|---|---:|---:|
| AAPL | 3.6094 | 3.5354 |
| MSFT | 6.8926 | 7.0889 |
| TSLA | 8.7497 | 8.6204 |

| Stock | Model RMSE | Baseline RMSE |
|---|---:|---:|
| AAPL | 4.5970 | 4.5327 |
| MSFT | 8.9922 | 9.1381 |
| TSLA | 12.2806 | 12.2042 |

### Key Observations
- AAPL: Linear Regression did not outperform the naive baseline.
- MSFT: Linear Regression performed better than the naive baseline on both metrics.
- TSLA: Linear Regression did not outperform the naive baseline on both metrics.

The results show that predicting stock prices is challenging. A simple machine learning model does not consistently outperform the naive baseline.

## Learning Outcomes
- Working with real-world financial datasets.
- Data cleaning and preprocessing.
- Feature engineering for time-series data.
- Understanding supervised machine learning.
- Training and evaluating regression models.
- Using chronological train-test splitting.
- Comparing machine learning models with baseline predictions.

## Disclaimer
Not financial advice. This project is strictly for educational and learning purposes only. Stock market predictions are uncertain and should not be used as investment recommendations.

## Internship
Developed as part of the SkillMe Remote Data Science Internship.
## Week 4: Model Deployment and Interactive Dashboard

### Project Overview
Developed an interactive stock analysis and forecasting dashboard using Streamlit.

### Key Features
- Interactive stock selection (AAPL, MSFT, TSLA)
- Historical stock price visualization
- Machine Learning model integration
- Stock price forecasting
- Interactive date range selection
- Model performance metrics

### Technologies Used
- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- YFinance

### Project Status
Week 4 Completed.
