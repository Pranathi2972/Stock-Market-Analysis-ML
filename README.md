# TCS Stock Market Analysis & Price Prediction

## Overview
This project focuses on analyzing historical stock price data of Tata Consultancy Services (TCS) to understand market trends and price movements over time. In addition to exploratory data analysis, machine learning models were applied to predict stock prices and compare traditional regression methods with deep learning approaches.

---

## Objective
The main objectives of this project are:
- To analyze historical stock price trends of TCS  
- To study price movement, volume, and volatility patterns  
- To apply machine learning models for stock price prediction  
- To compare the performance of different prediction techniques  

---

## Dataset
- **Source:** Historical TCS stock price data  
- **Records:** 4,000+ daily stock entries  
- **Key Columns:**
  - Date  
  - Open Price  
  - High Price  
  - Low Price  
  - Close Price  
  - Volume  
  - Dividends  
  - Stock Splits  

The dataset represents time-series financial data and required preprocessing before analysis and modeling.

---

## Approach
The project was carried out in the following steps:
1. Loaded and inspected the stock price dataset  
2. Converted date columns and sorted data chronologically  
3. Performed exploratory data analysis using visualizations  
4. Calculated moving averages and daily returns  
5. Built regression and time-series models for price prediction  
6. Evaluated and compared model performance  

---

## Models Used
- Linear Regression  
- Random Forest Regressor  
- LSTM (Long Short-Term Memory) Neural Network  
- Ensemble approach combining multiple models  

---

## Analysis & Insights
- Stock prices show long-term trends with short-term volatility  
- Moving averages help smooth price fluctuations  
- Traditional models provide strong baselines for prediction  
- LSTM models are effective in capturing time-series dependencies  
- Stock price prediction is challenging due to market uncertainty  

---

## How to Run
```bash
pip install -r requirements.txt
python TCS_analysis.py
