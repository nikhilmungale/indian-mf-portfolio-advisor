# Portfolio Overlap Framework — Indian Mutual Funds

---

## Why Stock Count Overlap Is Misleading

When two funds each hold HDFC Bank at 8% and 1% respectively, the stock appears in
"overlap" but the actual shared exposure is only 1% (the minimum weight). Always use
weighted overlap for real decision-making.

---

## Weighted Overlap Formula

```
Weighted Overlap = Σ [ min(Fund_A_weight_i, Fund_B_weight_i) ] for all common stocks_i
```

Example:
- Fund A: ICICI Bank 8%, HDFC Bank 6%, Infosys 5%
- Fund B: ICICI Bank 4%, HDFC Bank 7%, TCS 3%
- Common: ICICI Bank (min = 4%), HDFC Bank (min = 6%)
- Weighted Overlap = 4% + 6% = 10%

---

## Acceptability Thresholds

| Weighted Overlap | Rating | Action |
|---|---|---|
| > 60% | Redundant | Exit one fund immediately. Paying double ER for same portfolio. |
| 40–60% | Caution zone | Only acceptable if non-overlapping portions serve clearly different risk roles |
| 25–40% | Acceptable | Standard for two funds in same SEBI category. Assess philosophy difference. |
| 15–25% | Good | Genuine diversification. Different enough to justify holding both. |
| < 15% | Excellent | Truly non-correlated. Typical across categories (flexi cap + small cap). |

---

## Philosophy Diversification Check (Beyond Numbers)

Overlap numbers alone are insufficient. Two funds can share 25% by weight but still
be genuine complements if:

**Dimension 1: Geography**
- India-only (e.g., HDFC Flexi Cap) vs India + International (e.g., PPFAS Flexi Cap)
→ Non-correlated in India-specific macro events (currency, political, RBI actions)

**Dimension 2: Beta**
- High beta fund (> 1.0) + Low beta fund (< 0.7)
→ Portfolio smoothing — one leads in bull markets, other protects in corrections

**Dimension 3: Investment Style**
- Growth-at-reasonable-price (GARP) vs Deep value vs Momentum
→ Different market conditions favour different styles — combining reduces style risk

**Dimension 4: Market Cap Tilt**
- Large cap dominant flexi cap (e.g., Kotak) vs Mid cap tilted flexi cap (e.g., Motilal Oswal)
→ Different return drivers even within same SEBI category

**Dimension 5: Portfolio Churn**
- Low churn (< 30% annual) = conviction-based, long-term compounding
- High churn (> 80%) = tactical, short-cycle opportunities
→ Complementary time horizons of portfolio decisions

**Dimension 6: Fund Manager Independence**
- Different AMCs = independent research teams = genuine thought diversity
- Same AMC, different managers = partial independence
- Same fund manager on both funds = no real diversification regardless of overlap %

---

## Common High-Overlap Pairs to Flag

| Pair | Typical Weighted Overlap | Why High |
|---|---|---|
| Any two Large Cap funds | 50–70% | Same top-100 universe, SEBI-constrained |
| HDFC Flexi Cap + Kotak Flexi Cap | 35–45% | Both large-cap dominant, similar bank holdings |
| Two funds from same AMC, same category | 55–75% | Shared research team, similar stock universe |
| Mid Cap Fund + Large & Mid Cap Fund | 20–35% | Share mid cap universe (rank 101–250) |
| Nifty 50 Index + Large Cap Active | 60–80% | Active fund heavily mirrors benchmark |

---

## Cross-Category Natural Overlap

Inherent overlap even across categories — NOT a concern:

| Cross-Category Pair | Typical Overlap | Accept? |
|---|---|---|
| Flexi Cap + Mid Cap | 10–20% | Yes — small overlap, different drivers |
| Flexi Cap + Small Cap | 5–15% | Yes — very different universe |
| Large Cap + Small Cap | < 5% | Yes — almost entirely distinct |
| Flexi Cap (India) + International Fund | < 5% | Yes — geography diversification |

---

## When Overlap IS Acceptable Despite High %

Even 45–55% overlap can be acceptable if:
1. The non-overlapping ~50% is genuinely different (e.g., one holds IT, other holds metals)
2. The two funds have materially different betas (one defensive, one aggressive)
3. One fund has meaningful international or debt allocation the other lacks
4. The investor needs both for AUM management (one is very large, the other small and agile)

Always explain the specific reason — never just quote the number.
