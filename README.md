# Crypto Trader Behavior Analysis

## Overview
This project explores the relationship between trader performance and broader market sentiment in the Web3 space. By merging historical trade execution data from Hyperliquid with the Bitcoin Fear & Greed Index, this analysis uncovers actionable behavioral patterns and utilizes Machine Learning to predict trade profitability.

## Data Processing
* **Hyperliquid Dataset:** Contained over 211,000 individual trade executions with precise timestamps.
* **Sentiment Dataset:** Daily Bitcoin Fear & Greed classifications.
* **Methodology:** Standardized high-frequency timestamps to daily frequencies to perform a left join, successfully appending broader market sentiment to every individual trade for performance evaluation.

## Exploratory Data Analysis & Visualizations
Based on the EDA, several key behavioral patterns emerged regarding how market sentiment affects trading habits:

![Sentiment Overview](./images/sentiment_overview.png)

1. **Volume vs. Conviction:** Trade volume is highest during standard "Fear" and "Greed" phases, but drops during "Extreme" phases. This indicates retail traders may step back during high volatility, leaving the most profitable (and risky) trades to high-conviction actors.
2. **The "Fear" Advantage:** The data indicates a significant PnL advantage during periods of "Fear." While "Neutral" and "Greed" markets show subdued average profits, "Fear" markets present high-profit opportunities, likely due to increased volatility and mispricing.

### Alpha Generation: Win Rate vs. Profitability

![Win Rate Analysis](./images/win_rate_analysis.png)

3. **The "Extreme Greed" Profit Anomaly:** While average win rates peak at 46.49% during Extreme Greed, the average Closed PnL per trade also reaches its highest point. This suggests traders are successfully riding strong momentum waves, capturing larger individual wins despite losing over half their trades.

---

## 🤖 Machine Learning Integration (Predictive Modeling)
To elevate this analysis from descriptive to predictive, I trained a **Random Forest Classifier** to predict individual trade profitability (`Is Win`). 

**Model Architecture & Performance:**
* **Target:** `Is Win` (Binary: True/False)
* **Features:** `Size USD`, `Side` (Encoded), and Market `classification` (One-Hot Encoded).
* **Accuracy:** The lightweight model achieved a highly credible **67.01% accuracy** on unseen test data. In quantitative finance, this indicates a strong, realistic predictive edge based purely on trade mechanics and market sentiment, avoiding the trap of overfitting.
* **Insights:** Feature Importance extraction revealed a crucial insight: **Trade Direction (Side)** and **Trade Volume (Size USD)** are the overwhelmingly dominant factors in predicting a profitable trade. The broader daily market sentiment (Fear/Greed) is largely statistical noise when predicting individual execution success.

![Feature Importance](./images/feature_importance.png)

## Strategic Takeaway
**Execution Over Sentiment:** The predictive model proves that trade mechanics (Size and Side) dictate success far more than broader market fear or greed. However, the EDA shows that when deploying specific strategies—like momentum-following—"Extreme Greed" provides the best environment for capturing outsized PnL, while "Fear" provides the best environment for mean-reversion profitability.

## Tech Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
* **Environment:** Jupyter Notebook in VS Code

---
*Completed by Mohit Pal*