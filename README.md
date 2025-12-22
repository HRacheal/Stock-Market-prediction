# Stock Market Prediction using Time Series Analysis and Neural Networks

## Overview
This project evaluates the effectiveness of two predictive approaches—ARIMA (Autoregressive Integrated Moving Average) and Feedforward Neural Networks (FNN)—in forecasting stock prices for 20 publicly traded companies using historical market data from 2014 to 2024.

The study compares traditional statistical time series models with modern machine learning techniques to assess prediction accuracy across different market conditions.

## Problem Statement
Stock price prediction is challenging due to volatility, non-linearity, and external market influences. Investors and analysts require reliable models that can capture both historical trends and complex patterns in financial data.

## Objective
To compare the performance of ARIMA and Feedforward Neural Networks in predicting stock prices and determine which approach provides more accurate and reliable forecasts under varying market conditions.

## Dataset
- **Source:** Yahoo Finance (via `yfinance`)
- **Time Period:** 2014–2024
- **Companies:** 20 publicly traded firms
- **Features:** Date, Open, High, Low, Close, Volume

## Methodology
### 1. Data Preprocessing
- Historical stock data collected using Python
- Numerical features normalized to a [0, 1] range in MATLAB

### 2. ARIMA Modeling
- Model used: **ARIMA(1,1,1)**
- Differencing applied to ensure stationarity
- Model fitted using MATLAB’s `estimate` function

### 3. Neural Network Modeling
- Architecture: Feedforward Neural Network
- Hidden Layer: 40 nodes with ReLU activation
- Output Layer: Sigmoid activation
- Optimization: Adam optimizer
- Training: 1000 epochs using Backpropagation
- Data split: 75% training, 25% testing

## Evaluation Metrics
Models were evaluated using:
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Mean Absolute Percentage Error (MAPE)

## Results Summary

| Model | Strengths | Limitations |
|------|----------|------------|
| ARIMA | Effective for stocks with stable historical trends (e.g., BHP Group, Tencent) | Performs poorly with high volatility and sudden market shocks |
| FNN | High predictive accuracy across most stocks; strong long-term performance | May underfit when applied to highly volatile stocks over extended periods |

### Neural Network Performance Highlights
- **Most Accurate:** HSBC Holdings (MSE: 0.000289)
- **Least Accurate:** Toyota Motor Corporation (MSE: 0.1561)

## Tools & Technologies
- **Python:** Data acquisition (`yfinance`)
- **MATLAB:** Data preprocessing, ARIMA modeling, neural network training
- **Machine Learning:** Time Series Analysis, Feedforward Neural Networks

## How to Run the Project
1. Use Python to fetch historical stock data using the provided script.
2. Import the CSV files into MATLAB.
3. Normalize numerical features.
4. Train ARIMA and FNN models.
5. Evaluate predictions using MSE, MAE, and MAPE.

## Key Learnings
- ARIMA models are effective for trend-following stocks but struggle with volatility.
- Neural networks better capture non-linear patterns in financial data.
- Proper normalization significantly improves model performance.
- Combining statistical and machine learning approaches provides deeper forecasting insights.

## Conclusion
The study demonstrates that while ARIMA remains useful for stable, trend-driven stocks, Feedforward Neural Networks consistently deliver more accurate predictions in real-world financial markets, making them better suited for identifying long-term investment opportunities.
