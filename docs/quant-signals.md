# Quantitative signals

QUANT runs a research model for the desk. It does not place orders, and this repository does not publish backtest statistics or daily signal output.

## Origin

On 25 November 2026 the desk took a public open-source trading-strategy library (shared in a post on X) and asked JIM to have it implemented as a SET research tool. The plan, which is now in production as a daily after-close job, was:

- backtest six long-only strategies on the 83-name SET universe
- include fees and slippage
- keep a dashboard or report of the research
- run the model once a day for entry and exit *signals only*

## The six strategies

- SMA crossover
- RSI reversion
- RSI dip-buy
- Trend pullback
- Breakout
- Stop-loss

Shared research rules, at a high level: the book is long-only; a signal is taken on the close of day *t* and a fill is assumed at the open of day *t+1*; position and risk caps apply; the exercise is a historical simulation and a daily signal list, not advice and not a live book.

## Daily run

On SET business days, around 18:23 Asia/Bangkok, QUANT compares official close prices with the model and writes that session's signals. TradingView is the primary price source. Other sources, when they appear in a file, are labeled unverified and are not treated as confirmed. A name with no usable close is flagged as missing rather than filled in.

Signals are decision-support for the human and for JIM. They are not tickets to trade.

## What this page leaves out

Numeric backtest results, simulated portfolio values, and any day's signal list (including ticker names) are internal research and are not published here.
