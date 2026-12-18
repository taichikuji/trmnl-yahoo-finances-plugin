# STONKS

[![TRMNL installs](https://badges.trmnl.us/badge/installs?recipe=522884)](https://trmnl.com/recipes/522884)

A TRMNL Yahoo Finances plugin to display ETFs, Stocks and even Crypto!

Yahoo Finance prices and charts for your TRMNL. Rotate stocks, ETFs, indices, forex and crypto with line, OHLC bar or candle charts and historical currency conversion. No market-data API key needed.

<a href="https://trmnl.com/recipes/522884"><img width="150" alt="Works with TRMNL" src="https://trmnl.com/images/brand/badges/light/works-with-trmnl/trmnl-badge-works-with-light.svg" /></a>

[Install on TRMNL](https://trmnl.com/recipes/522884)

![STONKS sample stock chart on TRMNL OG](TRMNL/media/preview_full.webp)

Synthetic sample prices. [All layout previews](TRMNL/README.md#previews).

## Settings

- **Symbols:** one Yahoo Finance symbol per row, such as `NTNX`, `VWCE.DE`, `%5ESTOXX50E` or `BTC-USD`. Use **Add another** to rotate through more symbols, one per data refresh.
- **Currency:** native currency, available fiat pairs, BTC or ETH. Historical prices use historical exchange rates.
- **Chart:** six date ranges, line style and width, grid, volume, return baseline, extended hours and price precision.
- **Text:** English and Spanish and adjustable heading and label sizes.

Full, half horizontal, half vertical and quadrant layouts support TRMNL OG, X and B/W/R/Y. Monochrome uses arrows and hollow/filled candles; color panels add gain/loss highlights.

For private installation and data behavior, see the [plugin guide](TRMNL/README.md#setup).

## Develop locally

Install [trmnlp](https://github.com/usetrmnl/trmnlp), then run from the repository root:

```sh
cd TRMNL
trmnlp serve
```

The local configuration uses synthetic prices without contacting Yahoo. Templates and settings live in [TRMNL/src/](TRMNL/src/); the [development guide](TRMNL/README.md#development) covers local device previews.

Data comes from Yahoo Finance's chart endpoint. Coverage and availability vary; quotes can be delayed. Failed requests retain the matching saved chart and mark it stale.

Community API references: [yahoo-finance2 chart implementation](https://github.com/gadicc/yahoo-finance2/blob/dev/src/modules/chart.ts) · [yfinance history implementation](https://github.com/ranaroussi/yfinance/blob/main/yfinance/scrapers/history.py) · [yfinance repository](https://github.com/ranaroussi/yfinance) · [yfinance documentation](https://ranaroussi.github.io/yfinance/).

[Questions or ideas?](https://github.com/taichikuji/trmnl-yahoo-finances-plugin/issues) · [License](LICENSE)
