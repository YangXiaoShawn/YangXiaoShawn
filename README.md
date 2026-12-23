# Yang Xiao

**Applied Economics · Causal Inference · Quantitative Finance**

[![Personal Homepage](https://img.shields.io/badge/Portfolio-yangxiaoshawn.github.io-2458cc?style=flat-square)](https://yangxiaoshawn.github.io/)
[![Unified Monorepo](https://img.shields.io/badge/Monorepo-open--economic--quant-16243a?style=flat-square)](https://github.com/YangXiaoShawn/open-economic-quant)
[![October 2026 OOS Record](https://img.shields.io/badge/OOS_Record-October_2026_Archived-157366?style=flat-square)](https://yangxiaoshawn.github.io/daily-reports/)
[![Hugging Face Dataset](https://img.shields.io/badge/HF_Dataset-4,076_Files-a34f18?style=flat-square)](https://huggingface.co/datasets/ShawnChamberlain/open-economic-quant-research-data)
[![Interactive Space](https://img.shields.io/badge/HF_Space-Evidence_Observatory-7151a3?style=flat-square)](https://huggingface.co/spaces/ShawnChamberlain/open-economic-quant-research-observatory)

I study how economic incentives, public policy, and information shape market outcomes. My work connects applied econometrics with quantitative asset pricing across a unified 8-project research monorepo ([`open-economic-quant`](https://github.com/YangXiaoShawn/open-economic-quant)) powered by `oeq-core v0.2.1`, with an October 2026 out-of-sample record (archived).

- **Personal Homepage & Interactive Portfolio:** [https://yangxiaoshawn.github.io/](https://yangxiaoshawn.github.io/)
- **October 2026 Out-of-Sample Record (Archived):** [https://yangxiaoshawn.github.io/daily-reports/](https://yangxiaoshawn.github.io/daily-reports/)
- **Daily Report Archive & Updated Results:** [Daily Reports](https://yangxiaoshawn.github.io/daily-reports/) · [Updated Results](https://yangxiaoshawn.github.io/updated-results/)
- **Full Research Data & Interactive Lab:** [Hugging Face Dataset](https://huggingface.co/datasets/ShawnChamberlain/open-economic-quant-research-data) · [Hugging Face Space](https://huggingface.co/spaces/ShawnChamberlain/open-economic-quant-research-observatory)

---

## Homepage

The public site navigation has seven sections:

1. [Home](https://yangxiaoshawn.github.io/)
2. [Economics 2030](https://yangxiaoshawn.github.io/economics-2030/)
3. [Professional Courses](https://yangxiaoshawn.github.io/courses/)
4. [Research Bank](https://yangxiaoshawn.github.io/replications/)
5. [Individual Research](https://yangxiaoshawn.github.io/research/)
6. [Trove Quant](https://yangxiaoshawn.github.io/trove-quant/)
7. [Enlightenment Technologies](https://yangxiaoshawn.github.io/enlightenment/)

Project progress is live. Section totals are on the [homepage](https://yangxiaoshawn.github.io/). Project boards are on [Economics 2030](https://yangxiaoshawn.github.io/economics-2030/), [Research Bank](https://yangxiaoshawn.github.io/replications/), [Individual Research](https://yangxiaoshawn.github.io/research/#progress), [Trove Quant](https://yangxiaoshawn.github.io/trove-quant/), and [Enlightenment Technologies](https://yangxiaoshawn.github.io/enlightenment/).

---

## Unified Architecture (`open-economic-quant`)

All eight empirical systems share a centralized econometric and portfolio infrastructure (`oeq-core v0.2.1`) with automated CI verification (`verify_monorepo.py` & `sync_ecosystem.py`):

1. **Statistical & Econometric Primitives:** Empirical Bayes adaptive cross-sectional shrinkage, Ledoit-Wolf covariance regularization, Newey-West HAC inference, Politis-Romano stationary bootstrap, White Reality Check, and Deflated Sharpe Ratio (DSR).
2. **Execution & Implementation Shortfall:** Turnover-damped portfolio weights, break-even transaction cost solvers, latency-grid simulation, and Almgren-Chriss square-root market impact.
3. **Evidence Governance:** Explicit claim boundaries (`SYNTHETIC_SMOKE`, `OOS_PREDICTIVE_COMPARISON`, `BACKTEST_ASSOCIATION`, `CAUSAL_IDENTIFIED`) with automatic demotion when pre-trend or placebo gates fail.

---

## Eight Applied Economics & Quantitative Research Systems

| # | Study | Central Question | Key Finding | Links |
| :--- | :--- | :--- | :--- | :--- |
| **01** | **CasualLab**<br>*Experiments & Incentives* | Who should get the offer? | Complex CATE learners miss the known-truth recovery benchmark ($\text{RMSE } 0.0417$ vs $0.0247$ oracle); K-fold Empirical Bayes CATE shrinkage cuts low-SNR holdout RMSE by $57\%$ ($0.4227 \to 0.1817$), and OD network perturbation audits spillover attenuation. | [Study](https://yangxiaoshawn.github.io/projects/casuallab/) · [Repo](https://github.com/YangXiaoShawn/open-economic-quant/tree/main/CasualLab) |
| **02** | **Macroeconomics**<br>*Real-Time Forecasting* | Would the forecast work in real time? | Auditing $7,985$ feature cells shows later revisions flip all six GDP holdout model ranks; zero-leakage multi-horizon ($h=0..3$) split-conformal calibration restores $90.5\%\text{--}94.9\%$ OOS coverage alongside official U.S. Treasury yields refreshed through `2026-12-22`. | [Study](https://yangxiaoshawn.github.io/projects/macroeconomics/) · [Repo](https://github.com/YangXiaoShawn/open-economic-quant/tree/main/Macroeconomics) |
| **03** | **RealEstate**<br>*Housing & Household Finance* | Does a cheap mortgage keep a loan in place? | Each $+1\text{ pp}$ mortgage rate gap is associated with a $0.817$ payoff hazard ratio ($18.3\%$ lower exit hazard); Freddie Mac PMMS through `2026-12-17` ($30\text{Y FRM } 7.15\%$) keeps $3\%\text{--}4\%$ cohorts $+315\text{ to }+415\text{ bp}$ locked in, while Berkson metro dispersion avoids classical rate-proxy attenuation. | [Study](https://yangxiaoshawn.github.io/projects/realestate/) · [Repo](https://github.com/YangXiaoShawn/open-economic-quant/tree/main/RealEstate) |
| **04** | **TariffIncidence**<br>*Trade & Public Policy* | Who absorbed the tariff? | Pre-duty customs unit values stay near $+0.025$ log points while duty-inclusive landed costs rise $+0.154$ (surviving Rambachan–Roth parallel-trend breakdown up to $\bar{M}^* = 3.62$); two-tier Armington partial-identification bounds downstream buyer price rises to $[+0.83\%, +4.94\%]$. | [Study](https://yangxiaoshawn.github.io/projects/tariff-incidence/) · [Repo](https://github.com/YangXiaoShawn/open-economic-quant/tree/main/TariffIncidence) |
| **05** | **Microstructure**<br>*Order Flow & Execution* | How much short-horizon edge does order flow carry? | Order-flow imbalance is gross-positive in $110 / 144$ latency scenarios (up to $+2.39\text{ bp}$ vs a frozen $4.00\text{ bp}$ taker hurdle), with `2026-12-22` public Spot verification ($22,462$ aggTrades; paired log-loss $\Delta = -0.3866$ on `BTCUSDT`, $-0.1627$ on `ETHUSDT`). | [Study](https://yangxiaoshawn.github.io/projects/microstructure/) · [Repo](https://github.com/YangXiaoShawn/open-economic-quant/tree/main/Microstructure) |
| **06** | **EMFactorTiming**<br>*Emerging-Market Equities* | Can machine learning time equity factors? | Across $801,536$ country-factor-months in 22 emerging markets, regional Empirical Bayes shrinkage ($+1.20\%\ R^2_{\text{OOS}}$, $1.91$ net Sharpe; walk-forward $2.042$) beats high-turnover ML timing—and leads full-year 2026 tradable ETF OOS through `2026-12-21` ($+8.14\%$ net at $20\text{ bp}$, Sharpe $1.39$, $t=2.95$). | [Study](https://yangxiaoshawn.github.io/projects/em-factor-timing/) · [Repo](https://github.com/YangXiaoShawn/open-economic-quant/tree/main/EMFactorTiming) |
| **07** | **PolymarketFactors**<br>*Prediction Markets* | Which prediction-market signals survive a realistic backtest? | Removing five backtest artifacts across $4,000$ markets cuts naive 30d momentum IC eightfold ($-0.440 \to -0.054$); on the 365-market Data API v2 live CLOB panel through `2026-12-22`, five price-neutral signals pass $5\%$ BH-FDR and walk-forward composite Rank IC reaches $+0.0825$ ($t=+4.18$, $+0.174\text{ pp}$/5d net maker at $\$100$). | [Study](https://yangxiaoshawn.github.io/projects/polymarket-factors/) · [Repo](https://github.com/YangXiaoShawn/open-economic-quant/tree/main/PolymarketFactors) |
| **08** | **CryptoFactors**<br>*Crypto Perpetuals* | Do equity microstructure factors travel to crypto? | Across $105$ coins, corrected-cost full-sample long-short Sharpes are low-price range $+1.5151$ (wide pool), funding rate $+1.1580$ (big pool), and retail long/short $+1.1816$ (big pool). From 2026-06-19 to 2026-11-30 ($165$ days, $15\text{ bp}$) the frozen Product B hedge is $-7.72\%$ (Sharpe $-1.0462$), while in December 2026 (through `2026-12-21`/`22`, `BTC` $-24.54\%$) OKX funding gained $+11.46\%$ MTD and Binance retail L/S $+5.24\%$ MTD. | [Study](https://yangxiaoshawn.github.io/projects/crypto-factors/) · [Repo](https://github.com/YangXiaoShawn/open-economic-quant/tree/main/CryptoFactors) |

---

## October 2026 Out-of-Sample Record (Archived)

Archived October 2026 out-of-sample record (through 2026-10-28) on [yangxiaoshawn.github.io/daily-reports/](https://yangxiaoshawn.github.io/daily-reports/), with full implementation-shortfall stress audits:

- **CryptoFactors (`105` Perpetuals, Binance Vision + OKX UTC):** October archive, not recomputed in the corrected-cost rerun. Daily Binance Vision archives now extend through 2026-12-21 and OKX through 2026-12-22 (Binance monthly funding archive through 2026-11-30).
  - **Product B Deliverable (24-Perp Short Hedge, 8h Funding & 1-Min Delay), as of 2026-10-28:** $+28.41\%$ cumulative net return ($+0.81$ Sharpe) over $537$ days ($500\text{k}\text{--}1\text{M}$ capacity), gaining $+1.52\%$ market-neutral alpha on the Oct 22 crash day.
  - **High-Volume Reversal (`REV_hi`, Wide-105), as of 2026-10-28:** $+8.35\%$ October 2026 MTD ($+10.50\%$ since Sep 1).
- **EMFactorTiming (`49` US-Listed Global/EM Style & Country ETFs):**
  - **Empirical Bayes Shrinkage Factor Tilt:** $+1.98\%$ 2026 YTD tradable ETF excess return (vs $-5.48\%$ `EEM`), with $517\text{--}1,720\text{ bp}$ break-even transaction cost.
  - **Conservative Investment (`IWD - IWF`):** $+5.99\%$ October 2026 MTD ($+5.05\%$ 2026 YTD), delivering $+3.09\%$ crisis alpha during the Oct 22 equity sell-off.
