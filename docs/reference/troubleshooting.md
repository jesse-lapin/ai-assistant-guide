# Troubleshooting & Common Issues

## "I Broke Something"

First rule: **don't panic**. Almost everything is reversible.

- **Git is your undo button.** Run `git diff` to see what changed, and `git checkout -- [file]` to undo a specific file. Tell Claude "undo the last change to [file]" and it will handle this for you.
- **Database has backups.** If your database gets corrupted, your backup scripts (Phase 6) have daily snapshots.
- **Skills can be regenerated.** If a skill file gets mangled, tell Claude to recreate it — the skill itself is just instructions, not data.

## MCP Server Issues

### "Google Workspace MCP isn't connecting"

**Symptoms:** Claude says it can't search Gmail, create calendar events, etc.

**Common causes:**

1. **OAuth token expired.** Tokens expire periodically. Tell Claude:
   ```
   My Google OAuth seems to have expired. Can you help me re-authenticate?
   ```

2. **MCP server not running.** Check if the process is alive:
   ```
   Check if the google-workspace MCP server is running and restart it if needed
   ```

3. **Wrong port or path in settings.** Tell Claude:
   ```
   Show me my MCP server configuration in .claude/settings.json
   ```

### "Paperless-ngx isn't responding"

**Check if Docker container is running:**
```
Is the Paperless-ngx Docker container running? Check docker ps and restart if needed.
```

**Check the URL and API token:**
```
Test the Paperless-ngx connection — list my documents to verify it's working
```

### "Todoist MCP can't create tasks"

Usually an API token issue. Get a fresh token from Todoist Settings → Integrations → Developer, then:
```
Update my Todoist API token in .env to [new-token] and test it
```

## Database Issues

### "SQLite database is locked"

This happens when multiple processes try to write simultaneously. WAL mode (which we enable by default) prevents most cases, but if it happens:

```
My database seems locked. Can you check for stuck processes and fix it?
```

Claude will check for lock files and stale connections.

### "My data disappeared"

Data doesn't disappear on its own. Common causes:

- **Wrong database path.** Check that `PORTFOLIO_DB_PATH` in `.env` points to the right file.
- **New database created.** If you ran from a different directory, a new empty database might have been created. Tell Claude to check.
- **Restore from backup.** If data was genuinely lost, your daily backups have it.

## Scheduler Issues

### "My morning briefing didn't run"

Check the scheduler:
```
Is the scheduler service running? Check its logs for errors.
```

Common causes:

- **Scheduler crashed.** systemd will auto-restart it, but check logs for the crash reason.
- **Job errored.** The job might have run but hit an error (API rate limit, network timeout). Check `action_log` for error entries.
- **Wrong timezone.** Make sure your scheduler config uses your local timezone.

### "I'm getting duplicate notifications"

You might have both the scheduler AND an n8n workflow running the same job. Pick one:
```
Show me all scheduled jobs and check if any are duplicated between
the scheduler and n8n workflows
```

## Dashboard Issues

### "Dashboard won't load"

```bash
# Check if container is running
docker ps | grep dashboard

# Check container logs
docker logs ai-assistant-dashboard --tail 50

# Restart
cd ~/ai_personal_assistant/dashboard
docker compose down && docker compose up -d
```

### "Dashboard shows stale data"

The dashboard reads directly from SQLite. If data looks stale:

1. Check data freshness badges in the sidebar
2. Run the relevant update: "update portfolio prices" or "triage my email"
3. Refresh the browser page

### "Can't log into dashboard"

Check your `DASHBOARD_PASSWORD` in `.env`. If you changed it, rebuild the container:
```bash
cd ~/ai_personal_assistant/dashboard
docker compose down && docker compose up -d --build
```

## Backup Issues

### "Backup failed"

Check the backup logs:
```
Show me the most recent backup log
```

Common causes:

- **Disk full.** Clean up old snapshots: `restic forget --prune --keep-daily 7 --keep-weekly 4`
- **Network unreachable.** Offsite backups need internet. Local backups need the NAS mounted.
- **Permission denied.** Some Docker volumes are root-owned and can't be backed up by your user.

### "How do I restore from backup?"

Tell Claude:
```
I need to restore my database from the most recent backup.
Show me what snapshots are available and help me restore.
```

## General Tips

### "Claude seems confused about my project"

Claude Code reads your `CLAUDE.md` and skill files at the start of each conversation. If it seems confused:

1. **Start a new conversation.** Type `/exit` then `claude` to start fresh.
2. **Check CLAUDE.md.** Make sure it's not corrupted: `cat CLAUDE.md`
3. **Compact the context.** If the conversation is very long, type `/compact` to summarize it.

### "Claude made a mistake in my code"

It happens. The fix is usually:

```
That change broke [describe what's wrong]. Please revert it and try a different approach.
```

Or if you want to be safe:

```
Before making changes, show me what you plan to do and let me approve.
```

### "I want to customize something Claude built"

Just describe what you want changed:

```
The email triage skill currently archives all LinkedIn emails.
I actually want to keep LinkedIn job alerts but archive everything else from LinkedIn.
Update the skill and rules accordingly.
```

Claude will modify the relevant files.

### "How do I update Claude Code?"

```bash
npm update -g @anthropic-ai/claude-code
```

### "How do I add a completely new feature?"

Just describe it. For example:

```
I want to track my workout routine. Create a system that:
- Logs exercises, sets, reps, and weight
- Shows weekly progress
- Adds a dashboard page
- Reminds me if I haven't worked out in 3 days
```

Claude will create the database tables, Python module, skill, and dashboard page.
