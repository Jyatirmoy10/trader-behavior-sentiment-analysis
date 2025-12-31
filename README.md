# Trader Behavior Analysis Using Market Sentiment (Fear vs Greed)
## Project Overview

This project focuses on analyzing how market sentiment (Fear vs Greed) affects trader behavior
and trading performance in the cryptocurrency market.

Using historical trader data from Hyperliquid and the Bitcoin Fear & Greed Index,
the objective is to understand whether traders perform differently under different
market emotions and how sentiment influences risk-taking, trade frequency, and profitability.

The analysis aims to uncover behavioral patterns that can help design smarter
and more disciplined trading strategies.

## Datasets Used

Two primary datasets were used in this project:

### 1. Historical Trader Data (Hyperliquid)
This dataset contains trade-level execution data for multiple traders, including
information such as trade size, execution price, side (buy/sell), timestamps,
and closed profit or loss (PnL).

It helps analyze individual trader behavior, performance, and risk-taking patterns.

### 2. Bitcoin Fear & Greed Index
This dataset provides a daily classification of market sentiment as either
Fear or Greed.

It is used to understand the overall market emotion on each trading day and
to study how trader behavior changes under different sentiment conditions.

## Methodology

The project was carried out in a step-by-step manner to ensure clean data handling
and meaningful analysis.

1. The trader dataset was first cleaned by handling missing values and converting
   timestamps into a readable date format.

2. Key features were created such as trade size, daily activity, and a profitability
   indicator to better measure trader performance.

3. The Fear & Greed Index data was processed and aligned by date with the trader data.

4. Both datasets were merged so that each trade could be associated with the
   corresponding market sentiment on that day.

5. Performance and behavior metrics such as average PnL, win rate, trade count,
   and average trade size were compared across Fear and Greed market conditions.

6. Visualizations were created to clearly highlight differences in trader behavior
   under different sentiment regimes.

## Key Insights

- Traders tend to place more trades and use larger position sizes during periods of
  market Greed, indicating increased risk-taking behavior.

- Despite higher trading activity during Greed, the overall win rate often declines,
  suggesting that overconfidence may lead to less disciplined decision-making.

- During Fear periods, traders generally trade less frequently but show better
  discipline, resulting in relatively higher win rates.

- The analysis indicates that controlled risk-taking during uncertain market conditions
  can outperform aggressive strategies during highly optimistic market phases.

## Conclusion

This project demonstrates that market sentiment plays an important role in shaping
trader behavior and trading performance.

Periods of Greed are associated with higher trading activity and increased risk-taking,
while periods of Fear encourage more cautious and disciplined trading behavior.

Understanding these behavioral patterns can help traders and trading platforms
make better decisions, manage risk more effectively, and improve long-term performance.

## Future Work

- Analyze trader behavior by grouping traders based on profitability or experience level.
- Study sentiment impact separately for different cryptocurrencies.
- Include additional market indicators such as volatility, volume, or funding rates.
- Extend the analysis to build predictive models for trader performance based on sentiment.
