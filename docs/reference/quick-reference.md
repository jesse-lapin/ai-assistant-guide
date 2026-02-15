# Quick Reference Card

A cheat sheet of what to say to your assistant for common tasks.

## Everyday Commands

| What You Want | What to Say |
|--------------|-------------|
| Check email | "triage my email" |
| Morning update | "morning briefing" |
| Create a task | "remind me to [task] by [date]" |
| What's due | "what's on my plate?" |
| Find a document | "find my [description] in paperless" |
| Upload a receipt | "upload [file] to paperless as [type]" |

## Finance Commands

| What You Want | What to Say |
|--------------|-------------|
| Portfolio check | "how's my portfolio?" or "morning briefing" |
| Drift check | "should I rebalance?" |
| Weekly report | "weekly digest" |
| Earnings calendar | "what earnings are coming up?" |
| Research a stock | "research [TICKER]" |
| TLH check | "any tax loss harvest opportunities?" |
| Tax estimate | "estimated payment for Q[N]?" |

## Rental Property Commands

| What You Want | What to Say |
|--------------|-------------|
| Log expense | "log a $[amount] [category] expense for [property]" |
| Log rent | "log rent payment for [property]" |
| Tax summary | "show Schedule E for [year]" |
| Maintenance | "what maintenance is due?" |
| Log hours | "log [N] hours of [activity] for [property]" |

## System Commands

| What You Want | What to Say |
|--------------|-------------|
| Check services | "is everything running?" |
| Self audit | "self review" |
| Pending questions | "any questions for me?" |
| Subscription check | "show my subscriptions" |

## Claude Code Built-in Commands

These are built into Claude Code itself (not your skills):

| Command | What It Does |
|---------|-------------|
| `/help` | Show available commands |
| `/exit` | Exit Claude Code |
| `/clear` | Clear conversation history |
| `/compact` | Summarize conversation to save context |
| `/cost` | Show token usage for this session |
| `/model` | Show or change the AI model |

## Skill Trigger Phrases

Your assistant recognizes these phrases and activates the corresponding skill:

| Skill | Trigger Phrases |
|-------|----------------|
| Email Triage | "triage my email", "check email", "email rules", "inbox" |
| Reminders | "remind me", "what's on my plate", "follow up", "create task" |
| Documents | "upload document", "find receipt", "paperless", "tax documents" |
| Investment | "morning briefing", "portfolio", "rebalance", "earnings", "weekly digest" |
| Tax Advisor | "tax", "estimated payments", "tax loss harvest", "deductions" |
| Rental | "log expense", "rental", "Schedule E", "property", "maintenance" |
| Homelab | "homelab", "home assistant", "docker" |
| Self Review | "self review", "improve yourself", "what have you learned" |
| Research | "research", "verify source", "check facts" |
| Questions | "check questions", "pending questions", "any questions for me" |

## Data Locations

| What | Where |
|------|-------|
| Database | `data/portfolio.db` |
| Environment config | `.env` |
| Skills | `.claude/skills/[name]/SKILL.md` |
| Agents | `.claude/agents/[name].md` |
| MCP config | `.claude/settings.json` |
| Automation | `automation/` |
| Dashboard | `dashboard/` |
| Python modules | `src/` |
| Logs | `logs/` |

## Architecture Diagram

```
You (voice, terminal, dashboard)
 │
 ├─ Claude Code (terminal) ──── Skills (email, finance, tax, etc.)
 │    │
 │    ├─ MCP Servers
 │    │   ├─ google-workspace (Gmail, Calendar, Drive, Tasks)
 │    │   ├─ todoist (tasks)
 │    │   ├─ paperless (documents)
 │    │   ├─ ntfy (notifications)
 │    │   ├─ home-assistant (smart home)
 │    │   ├─ sqlite (database)
 │    │   ├─ filesystem (files)
 │    │   └─ ... (more as needed)
 │    │
 │    └─ Python Scripts (src/)
 │        ├─ portfolio_monitor.py
 │        ├─ email_triage.py
 │        ├─ rental_accounting.py
 │        ├─ tax_planning.py
 │        └─ ... (more as needed)
 │
 ├─ Dashboard (Streamlit, port 8501)
 │    └─ Reads from SQLite database
 │
 ├─ Scheduler (APScheduler daemon)
 │    └─ Runs jobs on cron schedule → ntfy notifications
 │
 └─ Backups (restic → NAS + cloud)
```
