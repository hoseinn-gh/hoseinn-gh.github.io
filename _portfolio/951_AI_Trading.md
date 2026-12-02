---
title: "AI-Based Trading (Research)"
excerpt: "Research project testing whether technical indicators and price-cycle structure can beat a fee-adjusted Buy & Hold, with a focus on honest validation."
collection: portfolio
---

A research project testing whether technical indicators and the cyclical structure of price can predict short-term moves in a single stock well enough to beat a fee-adjusted Buy & Hold. It was carried out remotely (France) in Summer 2025, using TotalEnergies as the test asset.

Background
======

Technical indicators summarize the trend, momentum, volume and volatility of a price series, and many trading rules are built on them. Testing such rules is harder than it looks, because results depend on the period tested, on trading fees, and on accidentally using information that would not have been available at the time.

The project used daily data from 2000 to 2025, plus minute, hourly and weekly series, so strategies could be tested across very different market conditions.

Goal
======

The goal was to build strategies of increasing complexity, from simple rule-based ones to an LSTM model, and to judge each one honestly. Fee-adjusted Buy & Hold set the floor, and trading every high and low perfectly with hindsight set the ceiling.

Approach
======

The data side was an incremental update pipeline for four timeframes, with backups and validation checks, and a library of 20+ trend, momentum, volume and volatility indicators. An exploratory study covered seasonality over 25 years, outlier filtering, and the length and amplitude of price cycles.

The models used the slope of smoothed prices, the MACD, and cycle-based prediction of turning points, with several smoothing filters compared. They were made realistic with filters that use only past data, stop-loss, take-profit and time-stop rules, and exchange fees, and every strategy was scored with Sharpe ratio, maximum drawdown and win rate. Parameters were tuned by random search, scoring each set across ten random 180-day windows and splitting results by market regime. Finally, a two-layer LSTM was trained to forecast the price 1, 3 and 5 days ahead.

Everything was written in Python, using pandas, NumPy, SciPy, scikit-learn and TensorFlow/Keras.

Findings
======

Smoothing filters that look at the whole series made the early strategies look excellent, but they use future prices. Rewriting every filter to use only past data removed much of that edge.

The strategies could make money, but not reliably enough. Across mixed market windows the typical parameter set earned about +1.4% per 180-day window, and 63% of sets were profitable, a steady profit far below what the early results suggested. In flat and falling markets most settings lost money, and predicting turning points added little on average and hurt in downtrends. This was the wall the project hit and could not push past. The main limit appeared to be unpredictable events such as daily news and sudden market changes, which indicators built from past prices cannot see.

The LSTM forecasts one day ahead from its own inputs, but for longer horizons each prediction is fed back as the next input, so errors accumulate and the 3- and 5-day forecasts are weaker.

Takeaways
======

The hardest part was validation, not modeling. Avoiding look-ahead, testing across many periods, including fees, and comparing against clear benchmarks mattered more than adding model complexity. Even with careful validation, price-only signals reached a ceiling set by information they cannot contain.
