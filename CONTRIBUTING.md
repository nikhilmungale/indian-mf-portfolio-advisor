# Contributing to Indian MF Portfolio Advisor

Thank you for helping keep this skill current and accurate. The Indian financial
ecosystem changes regularly — tax rules, SEBI regulations, new fund categories,
and market dynamics all evolve. Your contributions keep this framework useful.

---

## Types of Contributions

### 1. Tax Rule Updates (High Priority)
After every Union Budget (typically February), LTCG/STCG rates, exemption limits,
surcharge slabs, and dividend taxation may change.

**File to edit:** `references/tax-framework.md`

**What to check:**
- LTCG exemption limit (currently ₹1.25L — may be revised)
- STCG tax rate on equity funds (currently 20%)
- LTCG tax rate on equity funds (currently 12.5%)
- Debt fund taxation (currently slab rate, no indexation)
- REIT distribution tax treatment
- STT rates

**How to submit:** Open a PR with the specific line changed and a reference to the
official Finance Bill or CBDT circular.

---

### 2. SEBI Category Updates
SEBI periodically introduces new fund categories or modifies existing mandates.

**File to edit:** `references/fund-category-guide.md`

**Recent examples of changes to watch for:**
- New category introductions (e.g., Special Situations Funds)
- Changes to equity/debt allocation mandates
- Changes to market cap definition (SEBI revises the list of top 100/250 companies bi-annually)

**Reference:** https://www.sebi.gov.in/legal/circulars/

---

### 3. AUM Threshold Updates
As the Indian MF industry grows, AUM thresholds that constrain alpha generation rise.
Update the thresholds in `references/market-cap-benchmarks.md` when industry AUM doubles
(approximately every 3–4 years at current growth rates).

**Current thresholds (as of early 2026):**

| Category | Warning | Critical |
|---|---|---|
| Flexi Cap | ₹40,000 Cr | ₹75,000 Cr |
| Mid Cap | ₹15,000 Cr | ₹25,000 Cr |
| Small Cap | ₹8,000 Cr | ₹15,000 Cr |

---

### 4. New Passive Income Instruments
The Indian passive income landscape is expanding rapidly.

**File to edit:** `SKILL.md` Phase 6

**Instruments to consider adding when they mature:**
- InvITs (Infrastructure Investment Trusts): IRB InvIT, PowerGrid InvIT, etc.
- New REIT listings (beyond Embassy, Nexus, Mindspace, Brookfield)
- NPS-based systematic withdrawal structures
- Senior Citizens Savings Scheme (SCSS) for relevant investor profiles

**Threshold for adding:** Instrument must have at least 2 years of distribution history
and be available to retail investors via normal brokerage accounts.

---

### 5. New Red Flags
Share red flags discovered through real advisory experience that aren't currently in the framework.

**File to edit:** `SKILL.md` Phase 4

**Format for new red flags:**
```markdown
- [Observable condition]: [What it signals] — [Recommended action]
Example:
- Fund manager moves to competitor AMC within 6 months of joining: Instability signal — wait 12 months before new investment
```

---

### 6. New Fund Analysis Patterns
If a specific fund analysis revealed a pattern not covered by the current framework
(e.g., the JM Flexicap churn problem, the Mirae Large Cap structural trap), document it.

**File to edit:** `SKILL.md` Phase 1 (add to the relevant section)

---

## Contribution Standards

**Do:**
- Cite official sources (SEBI circulars, Finance Bills, AMFI data, RBI notifications)
- Keep the methodology vs data distinction — thresholds go in files, live data does not
- Test your changes by running a sample analysis through Claude with the updated skill
- Keep language accessible — explain jargon, not just use it

**Do not:**
- Add specific fund return numbers (these change monthly — the skill uses web search for live data)
- Recommend specific funds by name in the framework (the framework teaches how to evaluate)
- Change the disclaimer or compliance guardrails without discussion

---

## How to Submit Changes

1. Fork this repository
2. Create a branch: `git checkout -b update/budget-2027-tax-rules`
3. Make your changes with a clear commit message:
   ```
   git commit -m "Update LTCG exemption limit to ₹2L per Finance Act 2027"
   ```
4. Open a Pull Request with:
   - What changed and why
   - Official source/citation
   - Which section of the skill is affected

---

## Versioning

This skill uses date-based versioning: `YYYY.MM` (e.g., `2026.05` for May 2026).

Update the version in `SKILL.md` frontmatter when making substantive changes:
```yaml
version: 2026.05
```

---

## Questions

Open a GitHub Issue for:
- Unclear framework sections
- Requests for new topic coverage
- Disagreements with current methodology
- India-specific regulatory questions

---

## Code of Conduct

This is a financial education project. All contributions and discussions must be:
- Factually grounded (cite sources)
- Free of specific investment promotion
- Respectful of the disclaimer — this is methodology, not advice
