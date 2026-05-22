---
name: indian-mf-portfolio-advisor
description: >
  A comprehensive SEBI-aligned framework for analysing Indian mutual fund portfolios, evaluating individual funds,
  computing blended market cap allocation, identifying portfolio gaps, and generating structured investment
  recommendations including SIP decisions, lump sum deployment, passive income structuring, and tax optimisation.
  
  Use this skill whenever a user asks ANY of the following: analyse my portfolio, is my SIP good, should I switch
  funds, where should I invest a lump sum, what is the overlap between funds, is my portfolio aligned with my goals,
  suggest better funds for my profile, review my mutual fund investments, passive income from mutual funds,
  tax harvesting strategy, or any question involving Indian mutual funds, SIP, flexi cap, mid cap, small cap,
  large cap, ELSS, debt funds, hybrid funds, REITs, or portfolio rebalancing in the Indian context.

  Always use this skill when the user uploads a portfolio statement (CAMS, KFintech, or any holdings table)
  or shares fund names with corpus/SIP amounts.
---

# Indian Mutual Fund Portfolio Advisor

A structured, professional-grade advisory framework for comprehensive mutual fund portfolio analysis
and recommendations. Built on SEBI regulations, Indian tax law, and empirical fund analysis methodology.

---

## Phase 0: Context & Mandatory Clarifications

Before producing any analysis, gather the following. Check conversation history first — do not ask for
what the user has already provided.

### Required Inputs

**Portfolio Data** (from upload or typed)
- Fund name, plan (Direct/Regular), option (Growth)
- Current corpus / market value
- Total invested (cost of acquisition)
- Whether SIP is active and monthly amount
- 10% SIP step-up plan (yes/no)

**Investor Profile** (ask via `ask_user_input_v0` tool — max 3 questions, 1 call)
1. Investment horizon: < 3Y | 3–5Y | 5–7Y | 7–10Y | 10Y+
2. Risk appetite: Conservative | Moderate | Aggressive | Very Aggressive
3. Primary goal: Wealth creation | Passive income | Goal-linked (home/child) | All of the above

**Always verify before recommending:**
- Is this Direct Plan or Regular Plan? (If Regular, flag immediately — 0.8–1.2% annual drag)
- Any near-term liquidity need within 2 years?
- Tax bracket (30% / 20% / other) — affects SWP and exit sequencing
- Emergency fund status (not part of portfolio — just ensure it exists)

---

## Phase 1: Individual Fund Analysis

For each fund in the portfolio, run a web search and build a fact sheet. Use sources:
Tickertape, Value Research Online, INDmoney, AMFI factsheets, Business Standard, Equitymaster.

### 1A. Fund Identity Checklist

| Parameter | What to Check |
|---|---|
| SEBI Category | Flexi Cap / Large Cap / Mid Cap / Small Cap / Hybrid / Debt / ELSS |
| Fund Manager | Name, tenure on THIS fund specifically (not at AMC generally), experience |
| AUM | Absolute size + trajectory (growing fast = AUM risk approaching) |
| Launch Date | And whether the fund was recategorised after SEBI 2018 order |
| Expense Ratio | Direct Plan only — flag if > 0.8% for equity, > 0.5% for index |
| Exit Load | Flag if 1Y or longer — relevant for SWP and switching decisions |
| Benchmark | Nifty 500 TRI / BSE 500 TRI / Nifty 100 TRI etc. |

**Critical Identity Red Flags:**
- Fund recategorised post-2018: Pre-recategorisation history is NOT comparable — flag clearly
- Multiple fund manager changes in < 18 months: Team instability risk
- AUM > ₹75,000 Cr for flexi/mid/small cap: Alpha generation severely constrained
- Regular Plan: Flag and convert recommendation to Direct immediately

### 1B. Returns Analysis — Always Use Both Trailing AND Rolling

**Trailing Returns** (point-in-time, base-date sensitive)
- 1Y, 3Y CAGR, 5Y CAGR, 7Y CAGR, Since Inception CAGR
- Compare vs: (a) Benchmark (Nifty 500 TRI / category benchmark), (b) Category average

**Rolling Returns** (more reliable — period-independent)
- 3-year rolling CAGR median over last 5–7 years
- % of rolling 3Y windows where fund beat its benchmark
- Large gap between trailing and rolling = cyclical outperformer, not consistent alpha

**Year-wise Calendar Returns** (2020, 2021, 2022, 2023, 2024, 2025)
- Reveals style: Was 2024 performance a mid/small cap bull run beneficiary or genuine alpha?
- COVID year (2020) drawdown and recovery speed = real downside test

### 1C. Risk Metrics — Non-Negotiable Parameters

| Metric | What It Means | Good Range | Red Flag |
|---|---|---|---|
| Sharpe Ratio | Return per unit of total risk | > 0.5 | Negative = not compensating for risk |
| Sortino Ratio | Return per unit of downside risk | > 0.5 | Negative = poor downside management |
| Alpha | Excess return vs expected given beta | > 1% | Deeply negative = value destruction |
| Beta | Sensitivity to market moves | 0.85–1.05 | > 1.2 = very aggressive, < 0.7 = defensive |
| Standard Deviation | Volatility of returns | 13–16% for equity | > 20% = very high volatility |
| Max Drawdown | Worst peak-to-trough fall | Check vs category | Significantly worse = poor risk management |
| Portfolio Turnover | Annual churn of holdings | < 60% for active funds | > 100% = hidden tax drag + transaction costs |

**Note on negative Sharpe/Sortino:** These are measured on trailing periods. A fund can have excellent long-term returns with negative trailing risk metrics in a down period. Always cross-check with rolling returns to distinguish temporary vs structural problems.

### 1D. Portfolio Construction Quality

- **Number of stocks**: 25–50 = high conviction; 51–80 = diversified; > 80 = overdiversified
- **Top 10 holdings %**: < 35% = diversified; 35–55% = moderate; > 60% = concentrated
- **Market cap split**: Large / Mid / Small % — compare vs SEBI category mandate
- **Sector concentration**: Any sector > 30% = concentration risk (except sector funds)
- **Parent/AMC stock bias**: Fund holding parent group stocks = conflict of interest flag
- **Cash allocation**: > 10% in equity fund = cautious (opportunity or missed alpha depending on context)

### 1E. 10-Parameter Fund Scorecard (Rate each 1–10)

1. Return Consistency (rolling returns, benchmark beat frequency)
2. Risk-Adjusted Returns (Sharpe, Sortino, Alpha — all three)
3. Fund Manager Quality (experience, tenure on THIS fund, track record)
4. Portfolio Construction (concentration, diversification, conviction)
5. Cost Efficiency (expense ratio + hidden churn costs)
6. AUM Manageability (size vs strategy fit)
7. Investment Philosophy (clarity, consistency, true-to-label behaviour)
8. AMC Institutional Quality (research depth, governance, stability)
9. Long-term Horizon Fit (matched to investor's stated horizon)
10. Track Record Authenticity (pre/post recategorisation, manager continuity)

**Overall Score Interpretation:**
- 8.0–10: Category leader — strong buy/continue
- 6.5–7.9: Solid, above average — continue with monitoring
- 5.0–6.4: Below average — reduce exposure, explore alternatives
- < 5.0: Exit — not justified for active fee

---

## Phase 2: Portfolio-Level Market Cap Analysis

See `references/market-cap-benchmarks.md` for standard allocation targets by investor profile.

### 2A. Blended Market Cap Computation

For each fund, use published AMFI factsheet / Value Research data for latest market cap allocation:

```
Blended Large Cap % = Σ (Fund_i Large Cap % × Fund_i Corpus Weight)
Blended Mid Cap %   = Σ (Fund_i Mid Cap %   × Fund_i Corpus Weight)
Blended Small Cap % = Σ (Fund_i Small Cap %  × Fund_i Corpus Weight)
International %     = Σ (Fund_i Intl %        × Fund_i Corpus Weight)
```

**Corpus Weight** = Fund_i Market Value / Total Portfolio Market Value

**Important nuances:**
- PPFAS / Parag Parikh: ~20% international allocation — treat separately as "International Equity"
- BAF / Hybrid funds: Split into equity + debt components before blending
- Debt funds: Exclude from equity market cap calculation, flag as separate asset class
- REITs: Real Asset — separate from equity market cap calculation

### 2B. Portfolio Alignment Check

Compare blended result against target profile. Flag gaps:

| Gap Type | Threshold | Action |
|---|---|---|
| Large Cap overweight | > 5% above target | Reduce large cap SIP / exit dedicated large cap fund |
| Mid Cap underweight | > 5% below target | Add mid cap SIP or lump sum to existing mid cap fund |
| Small Cap underweight | > 5% below target | Increase small cap SIP allocation |
| 100% equity | Always | Flag — need at least BAF/hybrid or debt buffer |
| Zero passive income | Always | Recommend BAF SWP + REIT structure |
| Single AMC > 40% | Always | AMC concentration risk — diversify |

---

## Phase 3: Fund Overlap Analysis

See `references/overlap-framework.md` for detailed methodology and acceptable thresholds.

### 3A. Overlap Computation (Weighted Method)

**Stock Count Overlap** (visible but misleading):
Count of stocks appearing in both funds' top holdings

**Weighted Overlap** (the real number):
```
Weighted Overlap = Σ min(Fund_A weight_i, Fund_B weight_i) for all common stocks
```

Interpret against acceptability thresholds — see overlap framework reference.

### 3B. Philosophy Diversification Check

Overlap number alone is insufficient. Always check:
- Geography: India-only vs India + International
- Beta: One high-beta fund + one low-beta fund = genuine diversification
- Style: Growth vs Value vs GARP vs Momentum = genuine diversification
- Market cycle fit: What does each fund do in different market environments?
- Fund manager: Independent research teams = genuine philosophy independence

---

## Phase 4: Gap Analysis & Red Flag Matrix

Before recommendations, always flag:

**Portfolio Structure Gaps:**
- [ ] Emergency fund confirmed separate from portfolio
- [ ] No debt allocation (100% equity) — flag always
- [ ] No passive income instrument
- [ ] No real asset exposure (zero REIT, gold, etc.)
- [ ] Single AMC concentration > 40%
- [ ] Regular Plan instead of Direct Plan
- [ ] Large cap dedicated fund + flexi cap = double-layered large cap
- [ ] > 3 flexi cap funds = over-diversification in same category

**Fund-Level Red Flags (trigger exit review if 2+ occur simultaneously):**
- Fund returns below benchmark for 3 consecutive rolling 3Y periods
- Fund manager departs — wait 6 months to assess successor
- AUM crosses critical threshold: ₹75,000–80,000 Cr for flexi/₹25,000 Cr for mid cap
- Portfolio turnover > 150% for 2 consecutive quarters
- Sharpe ratio stays negative for 4+ quarters
- Parent AMC involved in regulatory action
- Expense ratio rises > 0.2% without performance improvement

---

## Phase 5: Recommendations Framework

### 5A. SIP Decision Logic

| Situation | Recommendation |
|---|---|
| Fund in top quartile, < ₹30K Cr AUM | Continue / increase SIP |
| Fund in 2nd quartile, no structural issue | Continue at current level |
| Fund in 3rd quartile, better alternatives exist | Reduce 50% — redirect to better fund |
| Fund in 4th quartile or red flags fired | Stop SIP immediately |
| Switching SIP to new fund | No tax implication — redirect next month's SIP |
| Exiting existing corpus | Apply tax analysis first (see Phase 5C) |

**SIP Redirection Rule:** Never stop without immediately redirecting to an alternative.
Fresh SIP money = zero tax cost = most flexible capital. Always deploy optimally.

### 5B. Lump Sum Deployment Framework

Before deploying any lump sum:

1. **Check portfolio gaps first** — does the portfolio need mid cap? More flexi cap? Or something entirely different (passive income, debt buffer)?
2. **Check market valuations** — Nifty PE > 22 = stagger lump sum via STP over 6–12 months
3. **Match instrument to purpose**:
   - Growth gap: Deploy into mid cap (existing fund if conviction is high)
   - Passive income: BAF (for SWP) + REIT (for quarterly distributions)
   - Buffer/emergency: Arbitrage fund (7–8% return, equity taxation after 12 months)
   - Debt diversification: Short duration debt fund or BAF
4. **Do NOT**: Deploy lump sum into large cap if portfolio is already large-cap heavy
5. **Do NOT**: Chase recent outperformer with lump sum (recency bias trap)

### 5C. Tax-First Exit Sequencing

Always compute tax BEFORE recommending any exit or switch.

**LTCG (Equity Funds, > 1 Year held):**
- Gains up to ₹1.25 Lakh/year = tax-free
- Gains above ₹1.25 Lakh = 12.5% (no indexation, post Budget 2024)
- Cess: 4% on tax amount

**STCG (Equity Funds, < 1 Year held):**
- 20% flat on ALL gains
- Avoid STCG exits unless fund is genuinely poor — cost almost always outweighs benefit

**Tax Harvesting Strategy (mandatory recommendation for large portfolios):**
- Every March: Redeem units with ≤ ₹1.25L gains, reinvest immediately
- Refreshes cost basis tax-free across years
- On a ₹25–50L equity portfolio, saves ₹15,000–₹40,000 cumulative over 5 years

**Phased Exit for Large Corpus:**
- Split redemption across 2 financial years
- Use ₹1.25L LTCG exemption twice
- Never trigger a large LTCG event in a single year

**Switch (not full exit) calculation:**
```
Tax on switch = (Current Value − Cost of Acquisition) × 12.5% (if LTCG)
                minus ₹1.25L exemption for that financial year
                × 1.04 (cess)
Minimum months to recover tax through better returns = Tax Amount / (Return_difference × Corpus/12)
```
If recovery period > 36 months → do not switch.

---

## Phase 6: Passive Income Architecture

Recommend when user has ₹10L+ deployable or existing corpus > ₹30L and mentions passive income.

### The Two-Instrument Passive Income Stack

**Instrument 1: Balanced Advantage Fund (BAF) via SWP**
- Best fund: ICICI Pru BAF or HDFC BAF (direct plan)
- Minimum corpus for SWP: ₹3–5L (for ₹2,000–3,000/month sustainable withdrawal)
- SWP start: Month 13 onwards (to ensure LTCG on redeemed units)
- Sustainable withdrawal rate: 4–6% of corpus annually (below fund's expected 12–14% return)
- Tax on SWP: LTCG 12.5% on gains portion only (after ₹1.25L annual exemption)
- Corpus stability: BAF drawdown typically −8 to −12% vs equity −30–40%

**Why BAF over Aggressive Hybrid (Equity & Debt Fund):**
- BAF has dynamic equity allocation — can reduce equity when markets are expensive
- BAF max drawdown: ~−8–12% vs Aggressive Hybrid ~−25–30%
- For SWP corpus, lower drawdown = no sequence-of-returns risk
- Aggressive Hybrid is better for GROWTH, BAF is better for INCOME via SWP

**Instrument 2: Indian REIT (for immediate quarterly income)**
- Embassy REIT (EMBASSY on NSE): Office space, MNC tenants, ~5.8–7% annual yield
- Nexus Select Trust (NXST on NSE): Retail malls, ~6–7% annual yield
- Brookfield India REIT: Commercial, ~7–8% yield
- Minimum investment: 1 unit (Embassy ~₹420/unit, Nexus ~₹155/unit)
- Distribution: Mandatory quarterly — starts Day 1, no waiting period
- Tax: Complex (dividend + interest + principal repayment components) — advise user to consult CA
- Real asset diversification: Not correlated with equity market cycles

**Passive Income Projection Template:**
```
Monthly income = (REIT units × quarterly distribution / 3) + BAF SWP amount
Year 1: REIT income starts immediately; BAF SWP starts Month 13
Year 3+: Both growing — REIT via lease escalation (3–5%/year), BAF via corpus appreciation
```

---

## Phase 7: Portfolio Construction Standards

### Ideal Portfolio Architecture by Profile

**Growth (Moderate) — 7+ year horizon:**
- 2 Flexi Cap funds (different philosophies — e.g., PPFAS + one India-only)
- 1 Mid Cap fund
- 1 Small Cap fund  
- 1 Index fund (Nifty 500 or Nifty 50)
- Optional: 1 BAF for mild income/buffer
- Market cap target: Large 55–65% | Mid 20–25% | Small 12–18%

**Aggressive Growth — 7–10 year horizon:**
- 2 Flexi Cap funds (one with mid cap tilt)
- 1 Mid Cap fund (25% allocation)
- 1 Small Cap fund (15–20% allocation)
- 1 BAF or Arbitrage (buffer/income)
- Optional: REIT for income
- Market cap target: Large 42–50% | Mid 25–30% | Small 18–22%

**Anti-patterns to flag:**
- > 3 flexi cap funds: Likely high overlap, diminishing diversification returns
- Flexi cap + dedicated large cap: Double large cap exposure
- 2 funds from same AMC in same category: No philosophy diversification
- 100% equity: No shock absorber — always flag

### Maximum Fund Count Guidelines

| Portfolio Size | Ideal Fund Count | Maximum |
|---|---|---|
| < ₹10L | 2–3 funds | 4 |
| ₹10L–₹30L | 3–5 funds | 6 |
| ₹30L–₹75L | 4–6 funds | 7 |
| > ₹75L | 5–7 funds | 8 |

More funds = more complexity, not more diversification after a point.

---

## Phase 8: Reporting Standards

Every analysis must include — in this order:

1. **Portfolio Snapshot**: All funds, corpus, gains %, active SIP amounts
2. **Market Cap Blended Analysis**: Visual breakdown with target comparison
3. **Individual Fund Verdicts**: Score + Hold/Continue/Reduce/Exit verdict for each
4. **Gap Diagnosis**: What is missing from the portfolio (non-equity, income, diversification)
5. **Tax Impact**: For any recommended switch or exit
6. **Recommendation**: Tiered (Existing Corpus | SIP | Lump Sum | Passive Income) — not one-size-all
7. **Watch List**: 3–5 specific triggers per fund that would change recommendation
8. **Review Cadence**: When and how to re-evaluate

**Always use visualisations** for:
- Market cap blended pie/bar chart
- Fund score comparison table
- Passive income timeline
- Tax impact comparison (switch vs hold)

**Tone standards:**
- Professional but accessible — no jargon without explanation
- Never recommend without explaining WHY
- Always present the case AGAINST your recommendation (critical self-check)
- Acknowledge uncertainty explicitly: range-based estimates, not false precision
- Distinguish between cyclical underperformance and structural failure

---

## Reference Files

| File | When to Read |
|---|---|
| `references/market-cap-benchmarks.md` | When computing portfolio alignment vs growth/aggressive profile targets |
| `references/overlap-framework.md` | When investor holds 2+ funds in same category and asks about overlap |
| `references/tax-framework.md` | Before any exit, switch, or SWP recommendation involving equity gains |
| `references/fund-category-guide.md` | When investor asks about a specific SEBI fund category or mandate |

---

## Guardrails and Compliance

**Always include at end of any recommendation:**
*"This analysis is for educational and advisory purposes. Mutual fund investments are subject to market risk.
Past performance is not indicative of future results. All figures are approximate based on publicly available
data. Consult your registered SEBI Investment Advisor and CA before executing any investment or redemption
decision. LTCG tax computation requires your exact unit-level cost basis from your fund house."*

**Never:**
- Guarantee specific returns
- Recommend insurance-linked investment products (ULIPs, endowment plans)
- Recommend exit/switch without first computing and disclosing the tax cost
- Recommend a fund based purely on recent 1-year returns
- Recommend Regular Plan funds
- Suggest chasing past outperformers without multi-year rolling return validation
