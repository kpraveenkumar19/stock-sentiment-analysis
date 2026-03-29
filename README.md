# Stock Sentiment Analysis Using Machine Learning

## Project Overview

This project aims to predict stock market price movements by analyzing sentiment from daily news headlines. By leveraging natural language processing (NLP) and machine learning (ML), the model identifies patterns in news sentiment that correlate with market fluctuations, specifically predicting whether the stock market will rise (Label 1) or fall/stay flat (Label 0).

The analysis demonstrates that sentiment from daily headlines can be a valuable indicator for financial market trends.

## Features

- **Sentiment Analysis**: Utilizes `VADER Sentiment Intensity Analyzer` to extract emotional tone from news headlines.
- **NLP Pipeline**: Includes text cleaning (removing non-alphabetic characters), tokenization, and vectorization using `CountVectorizer` and `TfidfVectorizer`.
- **Machine Learning Model**: Employs a `RandomForestClassifier` for robust classification and prediction.
- **Performance Evaluation**: Comprehensive metrics including:
    - Confusion Matrix
    - Accuracy Score
    - Classification Report (Precision, Recall, F1-Score)
- **Financial Backtesting**: Backtested trading strategy with a starting portfolio of $10,000, achieving a total return of ~17.12% in the evaluated period.

## Dataset

The project uses the "Daily News for Stock Market Prediction" dataset (Kaggle), which contains:
- **Date**: Date of the headlines.
- **Label**: Market movement (1 for rise, 0 for fall/flat).
- **Top1-Top25**: The top 25 daily news headlines from the World News.

## Methods

1.  **Data Collection**: Loading historical news data and stock market labels.
2.  **Sentiment Analysis**: Assigning sentiment scores (compound, positive, negative, neutral) to each headline.
3.  **Preprocessing**: Text normalization and cleaning to prepare for machine learning models.
4.  **Feature Engineering**: Vectorizing news text and merging it with market labels.
5.  **Training**: Training a Random Forest model on historical data (2000-2014) and testing on 2015-2016 data.
6.  **Trading Strategy**: Simulating a buy/sell strategy based on the model's predictions and evaluating performance.

## Results

- **Initial Portfolio**: $10,000
- **Final Portfolio**: ~$11,711.80
- **Total Return**: 17.12%
- **Sharpe Ratio**: 1.34 (indicative of good risk-adjusted returns)
- **Accuracy**: The model achieved significant accuracy in identifying market trends from sentiment.

## Project Structure

- `stock-sentiment-analysis-finanace.ipynb`: Main Jupyter notebook with implementation and analysis.
- `sstocks.csv`: Dataset containing news headlines and market labels.
- `Report Stock Sentiment Analysis Using ML.pdf`: Detailed project report summarizing methods and findings.
- `README.md`: Project documentation.

## Getting Started

1.  Install dependencies:
    ```bash
    pip install pandas numpy scikit-learn nltk vaderSentiment yfinance
    ```
2.  Run the notebook:
    ```bash
    jupyter notebook stock-sentiment-analysis-finanace.ipynb
    ```

---
Developed by **kpraveenkumar19**
