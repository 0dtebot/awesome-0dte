# Awesome 0DTE

A curated list of resources for building, testing and safely running **0DTE (zero days to expiration) options** trading bots, mostly for SPY and SPX, in Python.

Everything here is educational. 0DTE options can lose their entire value in a single session. Nothing in this list is investment advice.

## Contents

- [Research on 0DTE options](#research-on-0dte-options)
- [Broker APIs with options trading](#broker-apis-with-options-trading)
- [Python clients for broker APIs](#python-clients-for-broker-apis)
- [Options market data](#options-market-data)
- [Backtesting and pricing libraries](#backtesting-and-pricing-libraries)
- [Market calendars, half days and the close](#market-calendars-half-days-and-the-close)
- [Honest strategy tests](#honest-strategy-tests)
- [Safety tools for 0DTE bots](#safety-tools-for-0dte-bots)

## Research on 0DTE options

- [Retail Traders Love 0DTE Options... But Should They?](https://ssrn.com/abstract=4404704) — Beckmeyer, Branger and Gayda (2023). How much retail trading moved into 0DTE S&P 500 options, and how it performed.
- [0DTEs: Trading, Gamma Risk and Volatility Propagation](https://ssrn.com/abstract=4692190) — Dim, Eraker and Vilkov (2024). Tests whether 0DTE gamma amplifies index volatility.
- [0DTE Option Pricing](https://doi.org/10.2139/ssrn.4503344) — Bandi, Fusari and Renò (2023). A pricing model built for the shape of the 0DTE implied volatility surface.
- [A Profitable Day Trading Strategy for the U.S. Equity Market](https://ssrn.com/abstract=4729284) — Zarattini, Barbon and Aziz (2024). The opening range breakout study many 0DTE traders start from (tested on stocks, not options).
- [0DTEs Decoded: Positioning, Trends, and Market Impact](https://www.cboe.com/insights/posts/0-dt-es-decoded-positioning-trends-and-market-impact) — Cboe. Exchange data on who trades 0DTE and how.

## Broker APIs with options trading

Check each broker's rules for same-day expirations before you automate: cutoff times for opening trades, auto-liquidation of expiring positions and exercise deadlines differ.

- [Alpaca](https://docs.alpaca.markets/docs/options-trading) — REST API with options. Read the [Options Expiration & 0DTE FAQ](https://docs.alpaca.markets/docs/options-expiration-0-dte-faq) for opening cutoffs and auto-liquidation times.
- [Interactive Brokers](https://www.interactivebrokers.com/en/trading/ib-api.php) — TWS API and Web API, very wide options coverage.
- [Charles Schwab Trader API](https://developer.schwab.com/) — successor of the TD Ameritrade API.
- [tastytrade Open API](https://developer.tastytrade.com/) — options-focused broker with a public API.
- [Tradier](https://documentation.tradier.com/) — brokerage API often used by options tools.
- [Webull OpenAPI](https://developer.webull.com/apis/docs) — trading API with single-leg and multi-leg options orders.

## Python clients for broker APIs

- [alpaca-py](https://github.com/alpacahq/alpaca-py) — official Alpaca SDK.
- [ib_async](https://github.com/ib-api-reloaded/ib_async) — sync/async framework for the IBKR API, successor of ib_insync.
- [schwab-py](https://github.com/alexgolec/schwab-py) — unofficial client for the Schwab Trader API.
- [tastytrade](https://github.com/tastyware/tastytrade) — unofficial Python SDK for tastytrade.

## Options market data

- [Databento](https://databento.com/) — OPRA options data, historical and live.
- [ThetaData](https://www.thetadata.net/) — historical and real-time options quotes and trades.
- [Massive (formerly Polygon.io)](https://massive.com/) — stock and options data APIs.
- [Cboe DataShop](https://datashop.cboe.com/) — historical options data from the exchange.
- [ORATS](https://orats.com/) — options analytics and historical data.

Use quotes (bid/ask), not only trade prints, when you backtest 0DTE: a strategy that looks profitable at the mid price can lose money at the prices you actually get.

## Backtesting and pricing libraries

- [QuantConnect LEAN](https://github.com/QuantConnect/Lean) — open-source algorithmic trading engine with options support.
- [Optopsy](https://github.com/goldspanlabs/optopsy) — backtesting and statistics for options strategies in Python.
- [backtrader](https://github.com/mementum/backtrader) — event-driven Python backtesting framework.
- [vectorbt](https://github.com/polakowo/vectorbt) — fast vectorized backtesting on pandas and NumPy.
- [py_vollib](https://github.com/vollib/py_vollib) — Black-Scholes prices, implied volatility and greeks.
- [QuantLib](https://www.quantlib.org/) — the standard open-source library for derivatives pricing.

## Market calendars, half days and the close

A 0DTE bot that does not know about half days or the broker's cutoff times can hold an option into expiration. These libraries know the exchange schedule:

- [exchange_calendars](https://github.com/gerrymanoim/exchange_calendars) — trading sessions, holidays and early closes for many exchanges.
- [pandas_market_calendars](https://github.com/rsheftel/pandas_market_calendars) — market calendars as pandas schedules.
- [0DTE exit time calculator](https://0dtebot.com/0dte-exit-time-calculator) — the latest safe exit time for any date, including half days and broker lead times.
- [0DTE expected move calculator](https://0dtebot.com/0dte-expected-move-calculator) — today's 1-sigma move from implied volatility or the at-the-money straddle, plus the chance of touching a level before the close.
- [0DTE position size calculator](https://0dtebot.com/0dte-position-size-calculator) — contracts that fit a risk budget, and the loss if the option expires worthless.

## Honest strategy tests

- [We tested 10 popular 0DTE strategies on real bid/ask data](https://0dtebot.com/tested-0dte-strategies) — opening range breakout, VWAP reclaim, EMA crossover, RSI(2), gaps, max pain and more, each compared with simply buying a put or a call at the same minutes. 13 of 14 variants failed.
- [Research archive](https://0dtebot.com/guides#research) — gamma flip, charm and vanna, put/call ratio, CPI and FOMC days, funding stress and other ideas, with every verdict.
- [How to backtest a 0DTE strategy without fooling yourself](https://0dtebot.com/backtest-0dte-options-strategy) — the controls a 0DTE backtest needs.

## Safety tools for 0DTE bots

- [0DTE Bot Safety Kit](https://github.com/0dtebot/0dte-bot-safety-kit) — MIT-licensed Python helpers: exit deadline from the exchange calendar, capped limit prices, stale-quote check and an exit guard that confirms the position is flat.
- [How 0DTE options really behave](https://0dtebot.com/lesson-1) — free lesson on time decay, gamma, spreads and the close, written for bot builders.

## Contributing

Suggestions are welcome. Open an issue or a pull request with the link, one line on what it is, and why it helps someone building a 0DTE bot. Paid signal services and unverifiable performance claims are not accepted.

## License

[CC0 1.0](LICENSE). Maintained by [0DTE Bot](https://0dtebot.com).
