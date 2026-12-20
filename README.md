# Souparneya Chakrabarti

I graduated from the University of Illinois Chicago with a BS in Mathematics, a BA in Economics and a minor in Finance. Most of what I build is either a statistical model or the system that feeds one. The projects below range from World Cup forecasts to timing how long a market data message takes to reach an order book.

## Selected projects

### [Low-Latency Market Data System](https://github.com/SouparneyaC/kalshi-orderbook-dashboard)

An async Python service that keeps Kalshi order books in memory from the WebSocket feed. When a sequence number skips, it pulls a fresh snapshot rather than keep updating a book that may be wrong. Over a 48-hour run it averaged 5,852 messages per second across all feeds, and the median time from receipt to book update was 0.01 ms.

### [JTC FIFA World Cup Forecasting](https://github.com/SouparneyaC/jtc-world-cup-forecasting)

My entry in Jump Trading's Probability Cup during the 2026 World Cup. Match outcomes come from pre-match Elo ratings, an ordered logit and a Dixon–Coles goal model. Event counts use Poisson and Skellam distributions. I scored the match model against bookmaker odds with the Brier score, and my submitted probabilities against the crowd.

### [Transportation Mode Classification from Smartphone Sensors](https://github.com/SouparneyaC/transportation-mode-detection)

I classified five transportation modes (walking, still, bus, car and train) from 36 smartphone sensor features in R. Boruta kept all 36 features, while recursive feature elimination peaked at 14, and dropping to those 14 cost tuned XGBoost 1.5 points of test accuracy (95.76% against 97.29%). Almost every error was bus, car and train being confused with each other.

### [Adaptive Pairs Trading](https://github.com/SouparneyaC/quant-research-studies/tree/main/studies/adaptive-pairs-trading)

Australian and Canadian equity ETFs drifted apart in 2024. I let their hedge ratio move over time with a Kalman filter, then tested whether a random forest on the VIX and oil and copper trends did better than a plain spread threshold.

### [Intra-Firm Hedging Research](https://github.com/SouparneyaC/quant-research-studies/tree/main/studies/pod-divergence)

A firm's 13F total can hide submanagers moving the same stock in opposite directions. For each stock, I measured the gap between the largest and smallest quarterly percentage changes across D. E. Shaw's submanagers.

## Technical interests

Lately I've been reading about probability calibration and market microstructure, and about how data structures and queueing choices show up as latency in real-time systems.

[Personal website](https://souparneyac.github.io/)
