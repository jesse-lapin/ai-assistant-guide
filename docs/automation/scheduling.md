# Phase 6: Automation & Scheduling

Make your assistant run on autopilot — scheduled briefings, automated backups, and push notifications.

## What You'll Get

- Morning briefing at 6 AM (portfolio + email summary)
- Scheduled email triage (8 AM and 1 PM on weekdays)
- Weekly portfolio digest (Sunday morning)
- Automated backups (daily to local, weekly to cloud)
- Push notifications for important events
- Git auto-commit to preserve your data

## Prerequisites

- [x] Phases 1-4 complete (skills to automate)
- [x] ntfy app installed on your phone
- [ ] A computer that stays on (or a dedicated server)

## How Automation Works

There are two approaches, and we'll set up both:

1. **APScheduler** — a Python daemon that runs jobs on a cron schedule
2. **systemd timers** — Linux system timers for backup and maintenance scripts

APScheduler handles the assistant's "brain" jobs (briefings, triage, monitoring). Systemd handles infrastructure jobs (backups, git sync).

## Set Up the Scheduler

!!! example "Say This to Claude"
    ```
    Create an APScheduler-based job scheduler:

    1. automation/scheduler/scheduler.py — daemon that reads config and runs jobs
    2. automation/scheduler/config.yaml — job definitions:

       Jobs to schedule:
       - morning_briefing: 6:00 AM daily — run portfolio_monitor + summarize
       - email_triage_morning: 8:00 AM weekdays — auto-triage safe categories
       - email_triage_afternoon: 1:00 PM weekdays — auto-triage safe categories
       - portfolio_drift: 4:30 PM weekdays — check drift, alert if threshold exceeded
       - evening_review: 8:00 PM daily — summary of day's activity
       - weekly_digest: 9:00 AM Sunday — full portfolio + activity report
       - earnings_check: 7:00 AM Monday — upcoming earnings for portfolio
       - data_freshness: 7:00 AM daily — check all data sources, alert if stale

    3. Each job should:
       - Log start/end to action_log
       - Send results via ntfy notification
       - Handle errors gracefully (don't crash the daemon)

    4. Create a systemd service file to run the scheduler as a daemon
    ```

## Set Up Push Notifications

The scheduler sends results to your phone via ntfy:

!!! example "Say This to Claude"
    ```
    Set up the ntfy MCP server for push notifications:
    1. Add to .claude/settings.json
    2. My ntfy topic is: [your-topic-name]
    3. Test it by sending a "Hello from your AI assistant!" notification
    ```

Your morning briefing notification will look like:

```
📊 Morning Briefing — Feb 15

Portfolio: $487,230 (+0.8%)
Top: NVDA +2.4%, GOOGL +1.1%
⚠️ AI/Tech drift: 24.2% (target 22%)

Email: Auto-archived 8, Flagged 2 for review:
  - Tax doc from Fidelity (1099)
  - School event from Gateway Montessori
```

## Set Up Automated Backups

!!! example "Say This to Claude"
    ```
    Create automated backup scripts:

    1. automation/backup.sh — daily backup:
       - SQLite-safe: use VACUUM INTO for WAL-mode database
       - Back up data/, src/, .claude/, docs/, automation/ to a local destination
       - Use restic for incremental, encrypted backups
       - Destination: [e.g., /mnt/nas/backups/ai-assistant or a local folder]
       - Prune: keep 7 daily, 4 weekly, 6 monthly

    2. automation/backup-offsite.sh — weekly offsite:
       - Same as above but to Backblaze B2
       - Only runs on Sundays
       - B2 bucket: [your-bucket-name]

    3. Systemd timer files:
       - ai-backup.timer — daily at 2 AM
       - ai-backup-offsite.timer — Sunday at 3 AM

    4. Failure notifications via ntfy if backup fails
    ```

Install restic (the backup tool):

=== "macOS"
    ```bash
    brew install restic
    ```

=== "Linux"
    ```bash
    sudo apt-get install -y restic
    ```

## Git Auto-Commit

Keep your code and config changes automatically committed:

!!! example "Say This to Claude"
    ```
    Create automation/git-auto-push.sh that:
    1. Stages changed files (but NOT .env, data/*.db, or logs/)
    2. Commits with message "Auto-sync: YYYY-MM-DD HH:MM"
    3. Pushes to the remote repository
    4. Sends ntfy alert only on failure
    5. Create a systemd timer to run daily at 11 PM
    ```

## Morning & Evening Briefing Scripts

!!! example "Say This to Claude"
    ```
    Create automation scripts:

    1. automation/morning_briefing.py:
       - Portfolio: prices, drift, top movers
       - Email: count by category from last triage
       - Calendar: today's events
       - Tasks: overdue + due today
       - Rental: any flagged items
       - Format as a clean summary
       - --ntfy flag to push notification
       - --format text/json/html

    2. automation/evening_review.py:
       - Actions taken today (from action_log)
       - Emails triaged
       - Tasks completed
       - Portfolio end-of-day
       - Tomorrow's calendar
       - --ntfy flag to push
    ```

## Install and Enable the Services

!!! example "Say This to Claude"
    ```
    Install all systemd services and timers:
    1. Copy service/timer files to ~/.config/systemd/user/
    2. Enable and start the scheduler service
    3. Enable all timers (backup, git-push)
    4. Verify they're running with systemctl --user status
    ```

Verify everything is running:

```bash
systemctl --user list-timers --all
```

You should see:

```
NEXT                          LEFT      LAST                          PASSED  UNIT
Sun 2026-02-15 23:00:00 CST   8h left   Sat 2026-02-14 23:00:00 CST  15h ago ai-git-push.timer
Mon 2026-02-16 02:00:00 CST   11h left  Sun 2026-02-15 02:00:00 CST  13h ago ai-backup.timer
Sun 2026-02-22 03:00:00 CST   6d left   Sun 2026-02-09 03:00:00 CST  5d ago  ai-backup-offsite.timer
```

!!! success "Automation Complete"
    Your assistant now runs on autopilot. You'll get push notifications for important events, your data is backed up daily, and email triage runs twice a day without you lifting a finger.

**Next →** [Phase 7: Advanced](../advanced/voice-commands.md)
