# Foreign exchange risk management for an oil producer

Financial risk management project at Tunis Business School (December 2023), done with
Anis Cherbel, Omar Ghorbel and Okba Nairi. We worked with Amilcar Petroleum Operations (APO),
a Shell and ETAP joint venture that imports and exports in USD, EUR and GBP. We measured its
currency risk from its real transactions (2016 to 2023), with its consent, and designed a hedging
program for the next quarter.

## Files

- `report/fx_risk_report.docx`: the full report, with every step and formula.
- `model/fx_risk_model.xlsx`: the Excel model. Sheets for imports and exports, mid-market rates,
  FX exposure, VaR, correlations, the Monte Carlo simulation, forwards and options.
- `dashboard/fx_risk_dashboard.pbix`: the Power BI dashboard (open with Power BI Desktop).
  `fx_risk_dashboard_static.pdf` is a static copy.
  The [online version](https://app.powerbi.com/links/dKQH3Ht9DC?ctid=dbd6664d-4eb9-46eb-99d8-5c43ba153c61&pbi_source=linkShare)
  needs a Microsoft sign-in with access to the report.
- `slides/apo_hedging_proposal.pptx`: the presentation to the company.

## Dashboard

The Power BI report has seven pages. These are static images of it.

![Overview of imports, exports, gains and losses, and net exposure](dashboard/pages/1_overview.png)

<details>
<summary>The other six pages</summary>

**Transactions**
![Transactions](dashboard/pages/2_transactions.png)

**Mid-market rates**
![Mid-market rates](dashboard/pages/3_mid_market_rates.png)

**FX exposure by quarter**
![FX exposure](dashboard/pages/4_fx_exposure.png)

**Risk measures**
![Risk measures](dashboard/pages/5_risk_measures.png)

**Correlation analysis**
![Correlation analysis](dashboard/pages/6_correlation.png)

**Hedging**
![Hedging](dashboard/pages/7_hedging.png)

</details>

## Method

1. **Exposure.** Daily net exposure per currency (inflows minus outflows), converted to TND,
   and the historical gain or loss from the gap between forward and mid-market rates.
2. **Risk measures.** Historical VaR and expected shortfall at 1% and 5%, volatility, skewness,
   kurtosis and a parametric portfolio VaR using currency weights and the correlation matrix.
3. **Dynamic VaR (R).** ADF and Jarque-Bera tests, GARCH(1,1) volatility for EUR and USD and
   EWMA for GBP. The portfolio VaR was backtested against historical returns.
4. **Cash flow forecast.** A seasonal ARIMA in R for next quarter's cash flows, with currencies
   assigned using their historical weights (Python).
5. **Correlations.** Full-sample and one-year rolling correlations between USD/TND, EUR/TND and
   GBP/TND. Because the GBP outflow partly offsets the USD and EUR inflows, we hedged USD fully,
   hedged EUR net of the GBP offset and left GBP unhedged.
6. **Simulation.** 1,000 correlated Monte Carlo paths (Cholesky decomposition) of the three
   rates over 63 trading days.
7. **Hedging strategies**, each tested on the simulated paths:
   - short forwards on EUR and USD, with delivery rates of 3.3425 EUR/TND and 3.0948 USD/TND
   - in-the-money long puts, priced with Garman-Kohlhagen (about TND 600,000 in premiums)
   - a zero-cost collar (long put and short call)

## Main result

In the final presentation, the zero-cost collar came out best: no upfront cost, the lowest expected loss
(TND 26,021) and the highest probability of a gain (33%) across the simulated scenarios.

## Note

The R and Python code is shown in the report as screenshots. Most of the calculations
live in the Excel model.
