# Tesla and GameStop Stock Analysis

Extracting share-price data with an API and revenue data with web scraping, then combining them into interactive dashboards for Tesla (TSLA) and GameStop (GME).

This was the final project of IBM's *Python Project for Data Science* course on Coursera, part of the IBM Data Science Professional Certificate.

<img src="images/tesla-price-and-revenue.png" width="520" alt="Tesla historical share price and revenue">

## What it does

1. **Share prices:** downloads full daily price history for TSLA and GME with the `yfinance` API.
2. **Revenue:** scrapes Tesla's and GameStop's revenue tables from HTML pages with `requests` and BeautifulSoup, then cleans them (removes `$` and `,`, drops empty rows).
3. **Dashboards:** plots share price and revenue together in two-panel Plotly charts, with a range slider for zooming.

## What the data shows

- **Tesla:** revenue grew slowly until about 2016, then climbed steeply. The share price stayed flat for years before rising sharply in 2020.
- **GameStop:** revenue rose quickly to a peak of about $9.5B around 2012, stayed flat until 2016, then declined.

<img src="images/gamestop-revenue.png" width="520" alt="GameStop historical revenue">

## Files

| File | Description |
|---|---|
| [`tesla-gamestop-stock-analysis.ipynb`](tesla-gamestop-stock-analysis.ipynb) | The full notebook: data extraction, scraping, cleaning and dashboards |
| `images/` | Charts exported from the notebook (GitHub doesn't display interactive Plotly charts) |

## Tools used

Python · pandas · yfinance · requests · BeautifulSoup · Plotly

## How to run

```bash
pip install -r requirements.txt
jupyter notebook tesla-gamestop-stock-analysis.ipynb
```

The notebook downloads live data, so the results depend on when you run it.
