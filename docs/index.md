# Build Your Own AI Personal Assistant

A complete, step-by-step guide for building a powerful AI personal assistant using Claude Code — no engineering experience required.

## What You'll Build

By the end of this guide, you'll have a personal AI assistant that can:

- **Triage your email** — automatically classify, archive junk, flag important messages, and learn your preferences over time
- **Track your investments** — monitor portfolio drift, check earnings calendars, get morning briefings, and plan rebalances
- **Manage rental property** — log income and expenses for Schedule E tax reporting, track maintenance, link receipts
- **Plan your taxes** — estimate quarterly payments, track deductions, find tax-loss harvesting opportunities
- **Organize documents** — auto-file receipts and statements with OCR search
- **Handle reminders** — create tasks, calendar events, and follow-ups from natural conversation
- **Run on autopilot** — morning briefings, scheduled email checks, automated backups, and push notifications
- **Show you a dashboard** — a web interface with charts, tables, and quick actions for everything above

## How This Works

You won't write code. Instead, you'll have conversations with **Claude Code**, an AI that lives in your terminal. You describe what you want in plain English, and it builds the code, configures the services, and sets everything up.

Think of it like having a software engineer on call 24/7 who works for free and never gets tired. Your job is to be the **architect** — you decide *what* to build. Claude handles *how*.

## What Makes This Different

Unlike off-the-shelf apps (Mint, YNAB, etc.), your assistant is:

- **Completely private** — your data stays on your computer, not some company's servers
- **Fully customizable** — every behavior can be tweaked by talking to Claude
- **Self-improving** — it learns your patterns and gets better over time
- **Integrated** — email, finance, documents, and tasks all talk to each other

## Guide Structure

This guide is organized in phases. Each phase builds on the previous one, and you can stop at any phase and have a useful assistant.

| Phase | What You Get | Time Estimate |
|-------|-------------|---------------|
| [Phase 0: Setup](getting-started/prerequisites.md) | Computer ready for Claude Code | 1-2 hours |
| [Phase 1: Foundation](getting-started/first-conversation.md) | Working project + database | 30 minutes |
| [Phase 2: Core Skills](skills/email-triage.md) | Email triage + reminders + documents | 2-3 hours |
| [Phase 3: Finance](skills/investment-research.md) | Portfolio tracking + tax planning | 1-2 hours |
| [Phase 4: Property](skills/rental-property.md) | Rental accounting + maintenance | 1 hour |
| [Phase 5: Dashboard](automation/dashboard.md) | Web interface for everything | 1-2 hours |
| [Phase 6: Automation](automation/scheduling.md) | Scheduled jobs + backups + notifications | 2-3 hours |
| [Phase 7: Advanced](advanced/voice-commands.md) | Voice commands + home automation | Optional |

**Total: About a weekend to get fully set up.**

## Before You Start

You'll need:

- A computer running **Linux** or **macOS** (Windows works with WSL2)
- A **Claude Pro or Max subscription** ($20-100/month from [claude.ai](https://claude.ai))
- A **Google account** (for Gmail, Calendar, Drive)
- About **$0-50/month** for optional services (most are free)
- Willingness to use a terminal (black screen with text — it's easier than it looks)

Ready? Let's go → [Phase 0: Prerequisites](getting-started/prerequisites.md)
