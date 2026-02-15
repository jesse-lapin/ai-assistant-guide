# Phase 3a: Investment Research & Portfolio Monitoring

Track your portfolio, monitor drift from targets, and get daily briefings.

## What You'll Get

- Morning briefings with top movers and drift alerts
- Weekly portfolio digests with sector analysis
- Earnings calendar for your holdings
- Rebalance recommendations with tax-aware account routing
- Insider trade monitoring via SEC filings

## Prerequisites

- [x] Phase 1 complete
- [ ] Your brokerage account info (account numbers, holdings)
- [ ] A target allocation in mind (we'll define it together)

## How Portfolio Tracking Works

Your assistant tracks your portfolio using three data sources:

1. **CSV exports** from your brokerage (Fidelity, Schwab, etc.) — you upload these periodically
2. **Yahoo Finance** (via the `yfinance` Python library) — for daily price updates
3. **SEC EDGAR** (via `edgartools`) — for earnings and insider trades

No brokerage API credentials needed. You manually export CSV files from your brokerage's website, and the assistant reads them.

## Define Your Portfolio

First, let's set up your configuration:

!!! example "Say This to Claude"
    ```
    Create a portfolio configuration module at src/config.py with:

    1. My account info:
       - Account name: [e.g., "Roth IRA"], Account number: [last 4 digits or ID]
       - Account name: [e.g., "401k"], Account number: [last 4 digits or ID]
       [List all your investment accounts]

    2. Target allocations (I'll tell you my targets):
       [Example: 25% broad market (IVV/VTI), 20% tech/AI (NVDA, AMD, etc.),
       15% dividend/income (SCHD, VIG), 10% bonds (BND), 10% international (VXUS),
       10% crypto (IBIT, ETH), 10% moonshots (TSLA, PLTR)]

       Adjust these to match MY actual targets. If I'm not sure, suggest a
       reasonable allocation for my risk profile.

    3. Drift thresholds:
       - DRIFT_ALERT_PCT = 2.0 (alert when a position drifts 2% from target)
       - DRIFT_REBALANCE_PCT = 5.0 (suggest rebalance at 5% drift)

    4. Any tickers to exclude from rebalancing (e.g., restricted stock,
       cannabis stocks that can't be traded in certain accounts)
    ```

## Create the Finance Scripts

!!! example "Say This to Claude"
    ```
    Create these Python modules for portfolio management:

    1. src/portfolio_monitor.py — Daily price checking:
       - Read positions from DB or CSV
       - Fetch current prices via yfinance
       - Calculate drift from targets
       - Alert when drift exceeds threshold
       - CLI: python3 src/portfolio_monitor.py [--csv file.csv]

    2. src/sector_monitor.py — Macro context:
       - Track sector ETF performance vs SPY
       - Monitor VIX (volatility) and 10Y Treasury yield
       - Detect sector rotation patterns
       - CLI: python3 src/sector_monitor.py

    3. src/earnings_tracker.py — Earnings and insider activity:
       - Upcoming earnings dates for portfolio holdings
       - Recent earnings results
       - Notable insider trades (exclude routine 10b5-1 plans)
       - CLI: python3 src/earnings_tracker.py --days 30

    4. src/rebalance_calculator.py — Trade recommendations:
       - Calculate optimal trades to reach target allocation
       - Tax-aware: prefer tax-advantaged accounts for taxable events
       - Show dollar amounts and share counts
       - CLI: python3 src/rebalance_calculator.py --mode combined

    5. src/weekly_digest.py — Comprehensive weekly report:
       - Combines all of the above into one report
       - CLI: python3 src/weekly_digest.py

    All scripts should: import from src.db, update data_freshness after fetching,
    have both run_*() and main() functions, use argparse for CLI.
    ```

## Create the Investment Research Skill

!!! example "Say This to Claude"
    ```
    Create an investment-research skill at .claude/skills/investment-research/SKILL.md:

    1. Trigger phrases: "morning briefing", "portfolio", "rebalance",
       "earnings", "weekly digest"

    2. Workflows:
       - Morning briefing: prices + drift + sector context
       - Weekly digest: full report with all metrics
       - Earnings prep: upcoming earnings + insider trades
       - Rebalance check: drift analysis + recommended trades
       - Research a thesis: investigate an investment idea

    3. Data freshness: check before analysis, warn if stale (>24h for prices)

    4. Event logging: log all rebalances, research, recommendations to a
       portfolio_events table for future recall

    5. Safety rules:
       - NEVER execute trades — only recommend
       - Flag uncertainty when data is stale
       - Position sizing limits (max 5% per stock, 25% per theme)
       - 48-hour cooling-off period for new positions
       - Require bull/bear thesis before any buy recommendation
    ```

## Upload Your First Portfolio CSV

Export your positions from your brokerage:

- **Fidelity**: Positions page → "Download" → CSV
- **Schwab**: Positions → Export → CSV
- **Vanguard**: My Accounts → Download → CSV

Then:

!!! example "Say This to Claude"
    ```
    I've exported my portfolio positions to ~/Downloads/positions.csv
    Please import them and run a morning briefing.
    ```

Claude will parse the CSV, fetch current prices, calculate drift, and give you a summary like:

```
📊 Morning Briefing — Feb 15, 2026

Portfolio Value: $312,450 (+0.8% today)

Top Movers:
  NVDA  +2.4%  ($142.50)
  AMD   -1.1%  ($168.30)
  BND   +0.1%  ($72.80)

⚠️ Drift Alerts:
  AI/Tech: 24.2% (target 22%, +2.2% over)
  Bonds:   8.1% (target 10%, -1.9% under)

Macro Context:
  VIX: 16.2 (low volatility)
  10Y: 4.15% (stable)
  SPY: +0.5% today

No earnings this week for your holdings.
```

## Research Commands

Once set up, you can ask things like:

- "morning briefing" — daily portfolio check
- "should I rebalance?" — drift analysis + trade recommendations
- "what earnings are coming up?" — earnings calendar
- "research MSFT" — deep dive on a specific stock
- "weekly digest" — comprehensive report

!!! success "Investment Research Complete"
    You now have portfolio monitoring with drift alerts, earnings tracking, and rebalance recommendations. Your data stays private — nothing leaves your machine except Yahoo Finance price requests.

**Next →** [Phase 3b: Tax Advisor](tax-advisor.md)
