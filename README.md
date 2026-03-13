# JJ RunScore Monitor

A lightweight Binance USDⓈ-M futures monitor for tracking 5-minute market structure across selected perpetual pairs.

## Live Demo

[View Site](https://s411379067-lab.github.io/JJ-RunScore-Monitor/)

## Features

- Monitor 5 selected Binance USDⓈ-M perpetual symbols
- Custom symbol selection with dropdown menus
- Display latest 5-minute closing price
- Calculate and display:
  - BarScore
  - RunScore
  - HH20[-1]
  - Close vs HH20
  - LL20[-1]
  - Close vs LL20
- Toast notification when any symbol's RunScore is greater than 10
- Lightweight single-file frontend, deployable on GitHub Pages

## Data Source

This project uses public Binance USDⓈ-M Futures market data endpoints:

- `fapi/v1/exchangeInfo`
- `fapi/v1/klines`

No API key is required.

## Default Symbols

- BTCUSDT
- ETHUSDT
- SOLUSDT
- XRPUSDT
- DOGEUSDT

## Metrics

### BarScore
A single-bar score derived from candle body strength, close location, push strength, and overlap structure.

### RunScore
A cumulative score that only adds consecutive bars in the same direction.  
It resets when direction changes or when a doji appears.

### HH20[-1]
Previous-bar-visible 20-bar rolling high.

### LL20[-1]
Previous-bar-visible 20-bar rolling low.

## Alert Rule

A toast notification appears when:

- `RunScore > 10`

To reduce repeated alerts, each symbol has a cooldown period.

## Deployment

This project is built as a static HTML page and can be deployed directly to GitHub Pages.

## Notes

- The page refreshes data every 15 seconds
- Changing any dropdown currently reloads all 5 selected symbols
- This is a frontend-only version with no backend or database

## Roadmap

- WebSocket live updates
- Per-row refresh instead of full table reload
- Sort and filter functions
- Custom RunScore alert threshold
- More structure and breakout-related indicators

## License

For personal research and educational use.
