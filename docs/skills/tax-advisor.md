# Phase 3b: Tax Advisor

Track deductions, estimate quarterly payments, and find tax-loss harvesting opportunities.

## What You'll Get

- Tax-loss harvesting scans across your portfolio
- Quarterly estimated payment calculator with safe harbor
- Deduction tracking with receipt linking (via Paperless)
- Year-end tax projection combining all income sources
- Schedule E integration (if you have rental property)

## Prerequisites

- [x] Phase 3a complete (portfolio data in database)
- [ ] Know your prior year tax liability (for safe harbor calculations)
- [ ] Know your income sources and estimates for the current year

## Create the Tax Planning Module

!!! example "Say This to Claude"
    ```
    Create src/tax_planning.py with:

    1. Tax-Loss Harvesting:
       - Scan portfolio for positions with unrealized losses > $500
       - Check wash sale windows (30 days before/after)
       - Distinguish Roth (no tax impact) from taxable accounts
       - CLI: python3 src/tax_planning.py harvest --threshold -500

    2. Estimated Quarterly Payments:
       - Track income by source (W-2, rental, capital gains, etc.)
       - Calculate safe harbor amount (110% of prior year for high earners)
       - Show quarterly schedule with amounts paid vs due
       - CLI: python3 src/tax_planning.py estimate show --year 2026

    3. Deduction Tracking:
       - Categories: home_office, charitable, medical, state_local,
         mortgage_interest, property_tax, other
       - Link to Paperless documents for receipts
       - Compare standard vs itemized
       - CLI: python3 src/tax_planning.py deduction add --year 2026
         --category charitable --amount 500 --description "Donation to XYZ"

    4. Tax Projection:
       - Combine all income sources, deductions, credits
       - Estimate federal and state liability
       - Flag missing documentation
       - Suggest optimizations
       - CLI: python3 src/tax_planning.py projection --year 2026

    Database tables needed: tax_estimates, tax_deductions
    All functions should be importable AND have CLI via argparse.
    ```

## Create the Tax Advisor Skill

!!! example "Say This to Claude"
    ```
    Create a tax-advisor skill at .claude/skills/tax-advisor/SKILL.md:

    1. Trigger phrases: "tax", "estimated payments", "tax loss harvest",
       "deductions", "Schedule E", "1099"

    2. Safety rules:
       - EVERY recommendation prefixed with "for planning purposes — consult your CPA"
       - Never auto-file anything
       - Flag large deductions (>$5K) for manual review
       - Always cite the tax year explicitly
       - Distinguish federal vs state rules

    3. Key IRS publications for reference:
       - Pub 527 (Rental), 550 (Investment Income), 505 (Estimated Tax), 946 (Depreciation)

    4. Workflows:
       - TLH check: scan portfolio, show candidates with estimated savings
       - Quarterly estimate: calculate safe harbor, show schedule
       - Add deduction: log with category and optional receipt
       - Tax projection: combine all sources, estimate liability
       - Schedule E: pull from rental-property skill
    ```

## Configure Your Tax Profile

!!! example "Say This to Claude"
    ```
    Set up my tax profile:
    - Filing status: [single / married filing jointly / etc.]
    - State: [your state]
    - Prior year total tax: $[amount] (for safe harbor calculation)
    - W-2 income estimate for this year: $[amount]
    - Other income sources: [rental income, freelance, etc.]
    - Known deductions: [mortgage interest, property tax, charitable, etc.]

    Store this in the tax_estimates table so it persists between sessions.
    ```

## Try It Out

```
You: any tax loss harvest opportunities?
```

```
📉 Tax-Loss Harvesting Scan (for planning purposes — consult your CPA)

3 candidates found:

| Ticker | Account    | Cost Basis | Current  | Unrealized Loss | Wash Sale? |
|--------|-----------|------------|----------|-----------------|------------|
| INTC   | Taxable   | $4,200     | $3,100   | -$1,100         | Clear ✓    |
| VZ     | Taxable   | $2,800     | $2,350   | -$450           | Clear ✓    |
| PARA   | Taxable   | $1,500     | $890     | -$610           | Clear ✓    |

Estimated tax savings (25% bracket): ~$540

Note: INTC and PARA could be replaced with similar-sector ETFs to maintain
exposure while harvesting the loss. 30-day wash sale window applies.
```

```
You: estimated payment for Q2?
```

```
📋 Q2 2026 Estimated Payment (for planning purposes — consult your CPA)

Due: June 15, 2026

Safe harbor (110% prior year / 4): $22,000
Income-based estimate:              $19,500

Recommended payment: $22,000 (safe harbor protects against penalty)

Payments made this year:
  Q1 (Apr 15): $22,000 ✓
  Q2 (Jun 15): $0 — DUE
  Q3 (Sep 15): —
  Q4 (Jan 15): —
```

!!! success "Tax Advisor Complete"
    You now have tax planning tools that integrate with your portfolio and rental property data. Everything stays private — no data sent to tax services.

**Next →** [Phase 4: Rental Property](rental-property.md)
