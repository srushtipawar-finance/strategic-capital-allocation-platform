# AI-Enabled Strategic Capital Allocation & Portfolio Optimisation Platform
### RetailCo Strategic Finance | $5M Capital Budget | FY2024

---

## Project Overview

As **Strategic Finance Analyst** at fictional RetailCo, I built a complete AI-enabled capital allocation decision platform to determine the optimal allocation of a $5,000,000 budget across 8 competing investment opportunities totalling $6,700,000.

The platform answers: **"Which combination of investments maximises shareholder value within our capital budget?"**

---

## The 8 Investments Evaluated

| # | Investment | Cost | NPV (10% WACC) | IRR | Risk Score | P(NPV > 0) | Decision |
|---|-----------|------|-----|-----|-----------|-----------|----------|
| 1 | Customer Loyalty Prog | $0.4M | $127,776 | 20.35% | 2.72/10 | 100.0% | FUND |
| 2 | Mobile App Investment | $0.5M | $111,297 | 17.31% | 4.13/10 | 98.8% | FUND |
| 3 | E-Commerce Platform | $0.8M | $74,789 | 13.21% | 5.28/10 | 84.7% | FUND |
| 4 | New Product Line | $0.6M | $72,210 | 14.02% | 4.57/10 | 93.8% | FUND |
| 5 | Warehouse Automation | $0.7M | $55,224 | 12.79% | 4.30/10 | 90.9% | FUND |
| 6 | New Store Expansion | $1.2M | -$68,999 | 8.01% | 7.74/10 | 27.3% | REJECT |
| 7 | Strategic Acquisition | $1.5M | -$73,469 | 8.47% | 10.00/10 | 36.7% | REJECT |
| 8 | Geographic Expansion | $1.0M | -$80,609 | 7.45% | 7.68/10 | 23.4% | REJECT |

---

## Key Results

- **Recommended Portfolio:** Fund the 5 positive-NPV projects for $3.0M, with a combined NPV of $441,296
- **Projects Rejected:** 3 projects have IRRs below the 10% hurdle rate (negative NPV), so they destroy value even though budget is available
- **Unused Capital:** $2.0M is held back rather than forced into value-destroying projects; it can fund future opportunities or be returned to shareholders
- **Best Risk-Adjusted Return:** Customer Loyalty Program, with the highest NPV, highest IRR (20.35%) and lowest risk score
- **Monte Carlo Confidence:** All 5 funded projects show >80% probability of positive NPV across 40,000 simulations; all 3 rejected projects are below 40%
- **Key Insight:** A capital budget is a limit, not a target. The optimiser tested all 255 combinations, and with corrected NPVs the best portfolio is every project that clears the hurdle rate, since together they fit within the budget.

> **Correction note:** An earlier version of the optimiser and CFO memo used outdated NPV inputs that did not match the final DCF script. The figures above are taken from the final DCF and Monte Carlo outputs (Script 1 and Script 2).

---

## 4 Advanced Upgrades Included

| Upgrade | Implementation |
|---------|---------------|
| Portfolio Optimiser | Python brute-force tests all 255 investment combinations against the $5M budget |
| Monte Carlo Simulation | 5,000 simulations × 8 investments = 40,000 total runs with investment-specific volatility |
| CFO Decision Memo | Executive recommendation letter with rationale and next steps |
| Advanced KPIs | Profitability Index, NPV per Dollar Invested, Risk-Adjusted NPV |

---

## Methodology

- **Discount rate:** 10% WACC used as the hurdle rate for all projects
- **Cash flows:** 5-year forecasts per project (Year 0 cost, Years 1–5 inflows)
- **Metrics:** NPV, IRR, Payback Period, ROI, Profitability Index, NPV per Dollar, Risk-Adjusted NPV
- **Risk score (1 = safest, 10 = riskiest):** 40% Volatility + 30% Capital Requirement + 30% Payback Period, each normalised to a 1–10 scale
- **Monte Carlo:** each simulation applies a random multiplier to every year's cash flow, with a spread based on each investment's volatility (10%–30%)

---

## Tools & Deliverables

| Tool | Deliverable |
|------|------------|
| **Excel** | 12-tab model: DCF, NPV/IRR, Advanced KPIs, Sensitivity, Scenarios, Portfolio, Risk Scoring |
| **SQL** | 3-table SQLite database, 7 business queries including advanced KPIs and CFO summary |
| **Python** | 4 scripts: DCF + KPIs, Monte Carlo (40K sims), Risk Scoring, Portfolio Optimiser |
| **Power BI** | 5-page interactive executive dashboard |
| **Word** | CFO Decision Memo with investment rationale and board next steps |
| **PowerPoint** | 16-slide board presentation with embedded Python charts and Power BI screenshots |

---

## Finance Concepts Demonstrated

`Capital Budgeting` `DCF Analysis` `NPV` `IRR` `WACC` `Payback Period` `ROI` `Profitability Index` `NPV per Dollar` `Risk-Adjusted NPV` `Portfolio Optimisation` `Monte Carlo Simulation` `Scenario Analysis` `Sensitivity Analysis` `Risk Scoring` `Capital Allocation` `Investment Appraisal` `Financial Modelling` `Strategic Finance` `Corporate Finance` `FP&A` `Executive Reporting` `CFO Communication`

---

## Dashboard Preview

### Power BI — 5-Page Executive Dashboard
![Executive Summary](07_Screenshots/powerbi_p1_executive.png)
![Investment Comparison](07_Screenshots/powerbi_p2_comparison.png)
![Risk Analysis](07_Screenshots/powerbi_p3_risk.png)
![Portfolio Optimisation](07_Screenshots/powerbi_p4_portfolio.png)
![Scenario Planning](07_Screenshots/powerbi_p5_scenarios.png)

### Python — Analytics Output Charts
![Monte Carlo Simulation](03_Python/outputs/monte_carlo_histograms.png)
![Advanced KPIs](03_Python/outputs/advanced_kpi_charts.png)
![Optimal Portfolio](03_Python/outputs/optimal_portfolio_chart.png)

---

## Known Limitations

- **Single discount rate:** all projects use a 10% WACC; riskier projects (e.g. the acquisition) would normally get a higher rate
- **Fictional data:** cash flows and volatility assumptions were created for demonstration
- **Earlier outputs:** the CFO memo, PowerPoint and optimiser chart were produced with outdated NPV inputs and differ from the corrected figures above

---

*All data is fictional and created for portfolio demonstration purposes.*
*Prepared by: Srushti Mahant Pawar | Strategic Finance Analyst*
