# Souparneya Chakrabarti

I graduated from the University of Illinois Chicago with a BS in Mathematics, a BA in Economics and a minor in Finance. My work combines statistical modeling and systems engineering, from forecasting match outcomes to measuring how quickly market data reaches an order book.

## Selected projects

### [Low-Latency Market Data System](https://github.com/SouparneyaC/kalshi-orderbook-dashboard)

I built an asynchronous Python service that maintains Kalshi order books in memory and requests fresh snapshots when it detects gaps in the WebSocket sequence. Over a 48-hour run, the service averaged 5,852 messages per second across all feeds, with a median of 0.01 ms from receipt to book update.

### [JTC FIFA World Cup Forecasting](https://github.com/SouparneyaC/jtc-world-cup-forecasting)

I used pre-match Elo ratings, ordered logistic regression and a Dixon–Coles goal model to forecast match outcomes, with Poisson and Skellam distributions for event counts and differences. I compared match forecasts with bookmaker odds using Brier scores and evaluated submitted probabilities against the crowd.

### [Transportation Mode Classification from Smartphone Sensors](https://github.com/SouparneyaC/transportation-mode-detection)

I classified five transportation modes (walking, still, bus, car and train) from 36 smartphone sensor features in R. Boruta kept all 36 features, while recursive feature elimination peaked at 14, and dropping to those 14 cost tuned XGBoost 1.5 points of test accuracy (95.76% against 97.29%). Almost every error was bus, car and train being confused with each other.

### [Adaptive Pairs Trading](https://github.com/SouparneyaC/quant-research-studies/tree/main/studies/adaptive-pairs-trading)

Can a changing hedge ratio account for the 2024 divergence between Australian and Canadian equity ETFs? I used a Kalman filter to estimate the ratio and tested whether a random forest using the VIX and oil and copper trends improved on a spread threshold alone.

### [Intra-Firm Hedging Research](https://github.com/SouparneyaC/quant-research-studies/tree/main/studies/pod-divergence)

I examined how firm-level 13F totals can obscure opposing changes in reported holdings. For each stock, I measured the gap between the largest and smallest quarterly percentage changes across D. E. Shaw submanagers.

## Technical interests

I’m interested in probability calibration, market microstructure and how data structures and queueing decisions affect latency in real-time systems.

[Personal website](https://souparneyac.github.io/)
