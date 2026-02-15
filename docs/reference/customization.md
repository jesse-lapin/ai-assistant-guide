# Customization & Complexity Guide

Every feature in this assistant is a choice. This page helps you understand what's easy to add, what's hard, and where to simplify if something feels like too much.

## The Complexity Spectrum

```
Simple ◄──────────────────────────────────────────► Complex

SQLite DB     Skills     Dashboard    Scheduler    Docker      Voice
  + CLI       + Email    + Charts     + Backups    Services    Commands
              Triage                  + ntfy       (Paperless, + Home
                                                   HA, n8n)   Automation
```

You can stop anywhere on this spectrum and have a useful assistant. Each step to the right adds capability but also adds things to maintain.

## Feature-by-Feature Breakdown

### Database (Core — Always Do This)

| Choice | Complexity | Notes |
|--------|-----------|-------|
| **SQLite (recommended)** | Low | Single file, no server, built into Python. This is what we use. |
| PostgreSQL | Medium | More powerful but requires a running server. Overkill for personal use. |
| Cloud database (Supabase, etc.) | Medium | Accessible from anywhere, but your data leaves your machine. |

**Recommendation:** SQLite. There's no good reason to use anything else for a personal assistant.

### Email Triage

| Choice | Complexity | Notes |
|--------|-----------|-------|
| **Manual triage with Claude** | Low | You say "triage my email", Claude processes it interactively. No automation needed. |
| Rule-based with learning | Medium | Rules build up over time, Claude proposes new ones. This is the default in the guide. |
| Scheduled auto-triage | Medium-High | Runs without you. Requires scheduler + careful safety rules. |
| Full auto with calendar detection | High | Also creates calendar events from emails. More moving parts. |

**Simplify by:** Starting with just manual triage (say "triage my email" when you want it). Skip scheduling until your rules are mature and you trust the auto-archive categories.

**Complexity comes from:** OAuth setup for Google Workspace (one-time pain), rule confidence tuning, deciding what's safe to auto-archive.

### Portfolio Monitoring

| Choice | Complexity | Notes |
|--------|-----------|-------|
| **Manual CSV import + briefing** | Low | Export CSV from your brokerage, ask Claude to analyze it. Works immediately. |
| Automated price fetching | Low-Medium | Uses yfinance (free, no API key). Prices update when you ask or on schedule. |
| Drift alerts + rebalancing | Medium | Requires defining target allocations and thresholds. |
| Sector analysis + insider monitoring | Medium-High | Additional data sources (SEC EDGAR). More to maintain. |
| Multi-account rebalancing | High | Tax-aware routing across Roth/401k/taxable. Powerful but complex config. |

**Simplify by:** Starting with just CSV import and "how's my portfolio?" You can add drift tracking later.

**Complexity comes from:** Defining target allocations (requires thinking about your investment strategy), handling multiple account types with different tax implications.

### Tax Planning

| Choice | Complexity | Notes |
|--------|-----------|-------|
| **Deduction tracker only** | Low | Just log deductions with categories. Useful at tax time. |
| + Quarterly estimates | Medium | Needs income projections and prior year tax data. |
| + Tax-loss harvesting scans | Medium | Needs portfolio data with cost basis. |
| + Full year-end projection | High | Combines all income sources, deductions, credits. |

**Simplify by:** Starting with just deduction tracking. Log deductible expenses throughout the year with `log deduction $500 charitable "Red Cross donation"`. At tax time, run the summary for your CPA.

**Complexity comes from:** Accurate income projection (especially with variable income like RSUs), understanding tax rules (but Claude knows them), getting cost basis data for TLH.

### Rental Property

| Choice | Complexity | Notes |
|--------|-----------|-------|
| **Transaction logging only** | Low | Log income and expenses. Get a Schedule E summary. Done. |
| + Receipt linking | Medium | Requires Paperless-ngx setup. |
| + Maintenance tracking | Medium | Recurring tasks with Todoist integration. |
| + Time tracking for material participation | Low | Just adds hours logging. Important if your rental shows losses. |
| + Email-to-expense automation | High | Auto-detects utility bills from email and logs them. |

**Simplify by:** Starting with just transaction logging. You can link receipts and add automation later.

**Complexity comes from:** Setting up Paperless-ngx (requires Docker), defining your property's utility providers and recurring expenses.

### Dashboard

| Choice | Complexity | Notes |
|--------|-----------|-------|
| **No dashboard (CLI only)** | None | Just use Claude in the terminal. Everything works without a dashboard. |
| Basic dashboard (2-3 pages) | Medium | Portfolio + email + tasks. Requires Docker. |
| Full dashboard (10+ pages) | Medium-High | Everything visualized. More pages to maintain. |
| + Authentication + HTTPS | High | Password protection, reverse proxy, SSL certificates. |
| + Custom domain | High | DNS configuration, certificate management. |

**Simplify by:** Skipping the dashboard entirely until you want it. The CLI is the primary interface — the dashboard is a nice-to-have for quick glances and sharing with a spouse.

**Complexity comes from:** Docker (one-time learning curve), keeping dashboard pages in sync with data schema changes, authentication if you expose it on your network.

### Automation (Scheduling)

| Choice | Complexity | Notes |
|--------|-----------|-------|
| **No automation (on-demand only)** | None | You run everything manually by talking to Claude. |
| ntfy notifications only | Low | Push notifications without scheduled jobs. |
| APScheduler with basic jobs | Medium | Morning briefing, email triage on schedule. |
| + systemd timers for infra | Medium-High | Backups, git sync, monitoring. |
| + n8n workflow automation | High | Visual workflow builder. Powerful but another service to maintain. |

**Simplify by:** Running everything on-demand. Say "morning briefing" when you wake up instead of scheduling it. Add scheduling only for things you genuinely forget to do.

**Complexity comes from:** systemd service management (Linux-specific), debugging scheduled jobs that fail silently, managing multiple automation layers (scheduler vs n8n vs systemd).

### Document Management

| Choice | Complexity | Notes |
|--------|-----------|-------|
| **Google Drive only** | None | Store documents in Drive folders. Search via Claude. |
| Paperless-ngx | Medium-High | Full OCR, auto-classification, powerful search. But requires Docker + PostgreSQL/SQLite. |
| + Google Drive sync | High | Automated pipeline from Drive → Paperless. |

**Simplify by:** Using Google Drive for now. Paperless-ngx is a substantial service to run. It's amazing once set up, but it's not required for the core assistant to work.

**Complexity comes from:** Docker setup, OCR configuration, storage management, keeping the service running.

## MCP Servers: What's Required vs Optional

| Server | Required For | Skip If |
|--------|-------------|---------|
| **filesystem** | Everything | Never skip this |
| **sqlite** | Database access | Never skip this |
| **google-workspace** | Email, Calendar, Drive, Tasks | You don't use Google |
| **todoist** | Task management | You prefer Google Tasks only |
| **ntfy** | Push notifications | You don't want mobile notifications |
| **paperless** | Document management | You use Google Drive instead |
| **fetch** | Web research | Not critical, nice to have |
| **memory** | Cross-session memory | Nice for continuity, not required |
| **home-assistant** | Smart home | You don't have HA |
| **docker** | Container management | You don't run Docker |
| **context7** | Library documentation | Only needed when building code |
| **exa** | AI-powered web search | Optional research tool |
| **n8n** | Workflow automation | You use the scheduler instead |

**Minimum viable MCP set:** filesystem + sqlite + google-workspace + todoist + ntfy

That's 5 servers that cover 90% of use cases.

## Making Things Simpler

### "I'm overwhelmed"

Build Phase 1 only. Use it for a week. Then add email triage. Use that for a week. Build incrementally — there's no rush.

### "I don't want to maintain Docker"

Skip Paperless-ngx and the dashboard. Use Google Drive for documents and the Claude terminal for everything. You lose visualization but gain simplicity.

### "I don't have a home server"

Run everything on your laptop. Skip automation (Phase 6) or use your laptop's built-in scheduler (cron/launchd) for basic jobs. The assistant works perfectly as an on-demand tool.

### "I don't care about finance/tax"

Skip Phases 3–4 entirely. Email triage + reminders + document management is a complete, useful assistant.

### "I want ALL of it"

Follow the full guide. Budget a weekend for setup. The guide is designed so each phase builds on the last, and Claude does all the actual coding. Your job is describing what you want and approving what it builds.

## Making Things More Powerful

### Add Custom Agents

Agents are like specialists that Claude can delegate to:

```
Create an agent at .claude/agents/budget-analyst.md that specializes in
monthly spending analysis. It should look at bank transactions, categorize spending,
compare to previous months, and flag unusual charges.
```

### Add Custom Skills

If you have a unique workflow:

```
Create a skill for tracking my kids' school activities:
- Detect school emails and extract event dates
- Create calendar entries for school events
- Track volunteer hours
- Remind me about permission slips and deadlines
```

### Build Hooks

Hooks are scripts that run automatically when Claude does certain things:

- **PreToolUse hooks** — validate before actions (e.g., block dangerous bash commands)
- **PostToolUse hooks** — audit after actions (e.g., scan for accidentally written secrets)
- **Notification hooks** — alert you when Claude completes a task

```
Create a hook that sends me an ntfy notification whenever Claude finishes
a task that took more than 30 seconds.
```

## Don't Optimize Prematurely

The most common mistake is trying to automate everything on day one. Resist the urge.

1. **Week 1:** Manual everything. Use Claude interactively. Learn what's useful.
2. **Week 2:** Add rules to email triage. Define your portfolio targets.
3. **Week 3:** Add scheduling for the things you actually use daily.
4. **Week 4+:** Refine, add features, optimize.

The assistant gets better as it learns your patterns. Give it time.
