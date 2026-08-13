# Commodity volatility outlook

A quantitative research project that investigates volatility persistence, spillover transmission and six-month scenario forecasting for the main agricultural and energy commodities affecting the global food industry.

## Research question

Which commodity is the main transmitter of volatility to the food commodity complex, and what is the most likely scenario for the next six months?

## Methodology

* GARCH(1,1) for conditional volatility estimation
* VAR for dynamic relationships
* Forecast error variance decomposition (FEVD)
* Diebold-Yilmaz spillover analysis
* Monte Carlo simulation (10,000 scenarios)
* Automated research report generation in Markdown

## Commodities analyzed

* Brent crude oil
* Soybeans
* Corn
* Wheat
* Sugar

## Main outputs

* Volatility persistence ranking
* Spillover heatmap
* Net volatility transmission ranking
* Fan charts for six-month projections
* Automated executive summary with statistical evidence

## Repository structure

* `analise_commodities.ipynb`: historical volatility and spillover analysis
* `commodities_forecast.ipynb`: probabilistic six-month outlook
* `reports/`: exported research reports
* `images/`: figures used in the reports

## Disclaimer

This project is intended for research and educational purposes only and does not constitute investment advice.
