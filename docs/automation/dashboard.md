# Phase 5: The Dashboard

Build a web interface for your assistant — charts, tables, and quick actions accessible from any device.

## What You'll Get

- A web dashboard at `http://your-server:8501` (or a custom domain)
- Pages for: email triage, expenses, rental, portfolio, tax, tasks, calendar
- Password protection
- Charts and interactive tables powered by Plotly

## Prerequisites

- [x] Phases 1-4 complete (or whichever skills you've built)
- [x] Docker installed

## How It Works

The dashboard is built with [Streamlit](https://streamlit.io) — a Python framework that turns data scripts into web apps. It reads from the same SQLite database your assistant writes to, so everything stays in sync.

You don't need to know Streamlit. Claude will build all the pages.

## Create the Dashboard

!!! example "Say This to Claude"
    ```
    Create a Streamlit dashboard for my AI personal assistant:

    1. Main structure:
       - dashboard/dashboard.py — main landing page with quick stats
       - dashboard/auth.py — simple password authentication
       - dashboard/styles.py — consistent styling

    2. Pages (create one file per page in dashboard/pages/):

       a. Email Triage — show recent triage activity, rule statistics,
          captured ideas, archive/flag counts over time

       b. Expenses — monthly spending summary, category breakdown charts,
          recent transactions table

       c. Rental Property — income vs expenses chart, Schedule E preview,
          maintenance calendar, missing receipts list

       d. Todos — pull from Todoist, show tasks grouped by project/priority

       e. Portfolio — current positions table, drift from targets chart,
          sector allocation pie chart, recent portfolio events

       f. Tax — deduction summary, quarterly payment schedule,
          TLH candidates, year-end projection

       g. Calendar — upcoming events from Google Calendar

       h. Subscriptions — active subscriptions, monthly total,
          recent price changes

    3. Sidebar with:
       - Data freshness badges (green/amber/red) for each data source
       - Quick links to external services (Paperless, Todoist, etc.)
       - Logout button

    4. Docker deployment:
       - dashboard/Dockerfile (Python 3.11-slim)
       - dashboard/docker-compose.yml
       - dashboard/requirements.txt (streamlit, plotly, pandas, etc.)
       - Volume mount the data/ and src/ directories

    5. Password protection via DASHBOARD_PASSWORD environment variable
    ```

## Deploy the Dashboard

!!! example "Say This to Claude"
    ```
    Deploy the dashboard:
    1. Build and start the Docker container
    2. Set DASHBOARD_PASSWORD in .env
    3. Verify it's accessible at http://localhost:8501
    ```

After it starts, open `http://localhost:8501` in your browser. You should see a login page. Enter your dashboard password.

```
Dashboard running at http://localhost:8501

  📊 Quick Stats:
  ├── Portfolio: $312,450 (+0.8% today)
  ├── Email: 12 triaged today, 3 flagged
  ├── Rental: $2,500 rent received this month
  ├── Tasks: 5 due this week
  └── Tax: Q2 estimated payment due Jun 15

  Data Freshness:
  ├── 🟢 Portfolio prices (2h ago)
  ├── 🟢 Email triage (4h ago)
  ├── 🟡 Earnings calendar (5d ago)
  └── 🔴 Sector data (3d ago — refresh recommended)
```

## Custom Domain (Optional)

If you're running this on a home server, you can access it by hostname instead of IP:

!!! example "Say This to Claude"
    ```
    Help me set up a custom domain for my dashboard:
    1. If I have a reverse proxy (Nginx Proxy Manager, Caddy, etc.),
       configure it to proxy assistant.myhost to port 8501
    2. If I have a DNS server (Pi-hole, AdGuard Home), add a DNS rewrite
    3. Add HTTPS via the reverse proxy
    ```

## Updating the Dashboard

When you add new skills or data sources, update the dashboard:

!!! example "Say This to Claude"
    ```
    Add a new dashboard page for [describe what you want to see].
    Then rebuild the Docker container to pick up the changes.
    ```

Rebuild command (Claude will do this, but for reference):

```bash
cd ~/ai_personal_assistant/dashboard
docker compose down && docker compose up -d --build
```

!!! success "Dashboard Complete"
    You now have a web interface for your entire assistant. Access it from your phone, tablet, or any browser on your network.

**Next →** [Phase 6: Automation](scheduling.md)
