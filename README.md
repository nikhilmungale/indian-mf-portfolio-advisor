# Indian Mutual Fund Portfolio Advisor — Claude Skill

A comprehensive, SEBI-aligned advisory framework for analysing Indian mutual fund portfolios,
computing blended market cap allocation, evaluating fund quality, and generating structured
investment recommendations including SIP decisions, lump sum deployment, passive income
structuring, and tax optimisation.

Built as a [Claude Skill](https://docs.claude.ai) — a reusable methodology that Claude
follows when analysing any Indian investor's mutual fund portfolio.

---

## What This Skill Does

When active, Claude follows an 8-phase advisory framework:

| Phase | What Happens |
|---|---|
| **0 — Intake** | Gathers portfolio data, investor profile, goals, horizon |
| **1 — Fund Analysis** | 10-parameter scorecard for each fund (returns, risk, AUM, manager, cost) |
| **2 — Market Cap X-Ray** | Blended large/mid/small cap calculation across entire portfolio |
| **3 — Overlap Analysis** | Weighted portfolio overlap between funds, philosophy diversification check |
| **4 — Gap Diagnosis** | What is missing: debt buffer, passive income, real assets, AMC concentration |
| **5 — Recommendations** | SIP decisions, lump sum deployment, tax-first exit sequencing |
| **6 — Passive Income** | BAF SWP architecture + REIT structure for regular income |
| **7–8 — Standards** | Portfolio construction targets by risk profile, reporting format |

---

## Skill Structure

```
indian-mf-portfolio-advisor/
├── SKILL.md                          # Core advisory framework (8 phases)
└── references/
    ├── market-cap-benchmarks.md      # Large/mid/small cap targets by investor profile
    ├── overlap-framework.md          # Weighted overlap formula + acceptability thresholds
    ├── tax-framework.md              # Post-Budget 2024 LTCG/STCG/SWP/REIT tax rules
    └── fund-category-guide.md        # SEBI fund category mandates and red flags
```

---

## How to Install

### In a Claude Project (Recommended)

1. Clone this repository
2. Upload the entire `indian-mf-portfolio-advisor/` folder to your Claude Project files
3. Claude will automatically read `SKILL.md` when portfolio-related questions are asked

### Manual Upload

Upload `SKILL.md` and all files in `references/` to your Claude Project.
Claude reads reference files on demand — only when the relevant topic arises.

---

## Trigger Phrases

Claude activates this skill when you ask anything like:

- *"Analyse my mutual fund portfolio"*
- *"Should I switch from Kotak Flexi Cap to JM Flexicap?"*
- *"What is the overlap between HDFC and Parag Parikh Flexi Cap?"*
- *"Where should I invest ₹10 lakh lump sum?"*
- *"How do I generate passive income from my portfolio?"*
- *"Is my SIP allocation correct for my risk profile?"*
- *"What is my portfolio's market cap split?"*
- Uploading a CAMS or KFintech portfolio statement

---

## Framework Highlights

### The 10-Parameter Fund Scorecard
Every fund is rated 1–10 on: return consistency, risk-adjusted returns, fund manager quality,
portfolio construction, cost efficiency, AUM manageability, investment philosophy, AMC
institutional quality, long-term fit, and track record authenticity.

### Weighted Market Cap Blending
```
Blended Large Cap % = Σ (Fund_i Large Cap % × Fund_i Corpus Weight)
```
Computed across all funds with special handling for PPFAS international allocation,
BAF hybrid splits, and REIT real asset treatment.

### Tax-First Exit Logic
Every switch recommendation includes:
- Full LTCG/STCG computation
- Phased exit strategy (spread across 2 financial years)
- Break-even months to recover tax cost through superior returns
- Annual ₹1.25L LTCG harvesting reminder

### Passive Income Architecture
Two-instrument stack:
1. **Balanced Advantage Fund (BAF) via SWP** — sustainable ₹2,000–4,000/month
2. **Indian REITs** — immediate quarterly distributions, real estate diversification

---

## Key Design Principles

**Methodology over data.** Return numbers change monthly — this skill teaches Claude
*how to fetch and interpret* returns via web search, not what returns currently are.
Only structural thresholds (tax rates, AUM limits, overlap acceptability) are hardcoded.

**Tax first, always.** No switch or exit recommendation is made without computing the
full LTCG/STCG liability and the number of months required to recover it.

**Critical self-check.** Every recommendation includes the case *against* it —
the risks, the conditions under which it could be wrong, and the watch triggers
that would change the recommendation.

**India-specific.** Built entirely around SEBI regulations, Indian tax law (post-Budget 2024),
Indian fund categories, AMFI data sources, and the Indian family financial context.

---

## What This Skill Does NOT Do

- Guarantee specific returns (never)
- Recommend ULIPs, endowment plans, or insurance-linked investments
- Recommend Regular Plan funds (always flags to switch to Direct)
- Make recommendations based purely on 1-year returns
- Replace your registered SEBI Investment Advisor or CA

---

## Keeping the Skill Current

| Update Frequency | What to Update | File |
|---|---|---|
| After every Union Budget | LTCG/STCG rates, exemption limits | `references/tax-framework.md` |
| Every April | AUM thresholds, category leaders | `references/market-cap-benchmarks.md` |
| After SEBI circulars | Category mandates, new fund types | `references/fund-category-guide.md` |
| After major market events | New red flags, new patterns | `SKILL.md` Phase 4 |

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed update guidelines.

---

## Contributing

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

Areas especially appreciated:
- Updated tax rules after new Union Budgets
- New SEBI category additions
- New passive income instruments (InvITs, new REITs)
- Corrections to AUM thresholds as the industry grows
- Additional red flag patterns from market experience

---

## Disclaimer

This skill is for **educational and advisory purposes only**. Mutual fund investments
are subject to market risk. Past performance is not indicative of future results.
All figures are approximate based on publicly available data. Consult your registered
SEBI Investment Advisor and CA before executing any investment or redemption decision.

---

## License

MIT License — see [LICENSE](LICENSE)

---

## Origin

This skill was developed through a detailed two-day portfolio advisory conversation
covering real Indian investor scenarios including flexi cap fund selection, market cap
alignment, overlap analysis, passive income structuring, and tax-optimised exit sequencing.
The framework captures the methodology of a SEBI-certified financial advisor with
experience across Indian equity, debt, and real asset markets.
