# Internal Control Weaknesses, Financial Restatements, and Reporting Quality

**Evidence from earnings management, analyst forecasts and market reactions**

ACCT3112 Accounting Data Management and Analytics, HKU Business School · Final Project (Group 67), December 2026
Team: Au Ho Lam, Ng Cheuk Hang, Seto Kam Cheung

**[Read the full report](https://ivanau-1.github.io/internal-control-weaknesses-restatements/)**

## Question

A material weakness in internal control warns that a firm's financial statements could be misstated. A restatement confirms that earlier statements actually were misstated. Do these two signals affect reporting quality in different ways? We ask three questions about U.S. firms from 2012 to 2022:

1. **RQ1:** Do firms with material weaknesses or restatements show more signs of earnings management?
2. **RQ2:** Do analysts find it harder to forecast these firms' earnings?
3. **RQ3:** How do stock prices react to Form 8-K Item 4.02 non-reliance filings, in which a firm announces that its past financial statements should no longer be relied on?

## Data

All data came from Wharton Research Data Services (WRDS) under the university's licence. It is not included in this repository.

- **Audit Analytics:** SOX 404 internal control opinions and financial restatement records.
- **Compustat North America:** annual financial statements and company information.
- **I/B/E/S:** analyst consensus EPS forecasts, forecast dispersion and actual EPS.
- **CRSP:** monthly and daily stock returns, the value-weighted market index and the stock names history. Compustat and CRSP are matched through the CRSP/Compustat link table.

The sample excludes financial firms and utilities, and covers U.S.-incorporated firms only.

## Methods

- **RQ1:**
  - Estimated normal accruals with a separate model for each industry-year.
  - Computed absolute discretionary accruals.
  - Regressed them on material weakness and restatement indicators, with controls for size, leverage, sales growth, losses and ROA, plus industry and year fixed effects.
  - Sample: 17,480 firm-years from 3,130 firms.
- **RQ2:**
  - Ran fixed-effects regressions of analyst forecast error and forecast dispersion, with firm and analyst controls.
  - Sample: 21,246 firm-years.
- **RQ3:**
  - Event study of 734 Item 4.02 filings using daily returns.
  - The main specification uses market-adjusted returns. A market-model version is a robustness check.
  - Cumulative abnormal returns over several windows, tested with t-tests and sign tests.
  - A cross-sectional regression tests the effects of fraud or SEC involvement, a prior material weakness and SPAC status.
- **Inference:** a firm-cluster bootstrap (300 resamples) accounts for the same firms appearing in many years. Continuous variables are capped at the 1st and 99th percentiles.

## Main findings

- **Earnings quality:** firms with a material weakness have absolute discretionary accruals about 19% above the sample average, with a bootstrap 95% interval of 8.7% to 29.1%. The restatement effect is smaller, at about 7%, and is not reliable once material weaknesses are controlled for.
- **Analyst forecasts:** material weaknesses are associated with larger forecast errors in every specification, including with firm fixed effects. Restatements lose significance within firms. Forecast dispersion is not significantly higher for either signal.
- **Market reaction:** the average three-day reaction to a non-reliance filing is **−2.84%** (t = −6.90). The median is −1.23%, and 63.5% of reactions are negative. There is no reliable drift after the filing. The 2021 surge in filings was largely driven by SPAC warrant restatements.
- **Overall:** material weaknesses are a more persistent warning sign than restatements. They are linked to weaker earnings quality and harder-to-forecast earnings.

## Limitations

- **Sample coverage:** firms need auditor opinions, analyst coverage and CRSP listings, so small firms are underrepresented.
- **Causality:** the results show associations, not causal effects.
- **Event dates:** news about a restatement may reach the market before the 8-K filing date.
- **Fraud cases:** few cases involve fraud, which limits the power of those tests.

## Files

- `analysis.Rmd`: R Markdown source with all data preparation, analysis, tables and figures. WRDS credentials are not included.
- `index.html`: the knitted report, published with GitHub Pages.
