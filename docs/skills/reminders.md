# Phase 2b: Reminders & Tasks

Set up intelligent task management that works across Todoist and Google Calendar.

## What You'll Get

- Create tasks from natural language ("remind me to call the plumber Friday")
- Automatically route timed events to Calendar, to-do items to Todoist
- Follow-up reminders from email ("follow up on this in 3 days")
- View everything that's on your plate in one place

## Prerequisites

- [x] Phase 1 complete
- [ ] Todoist account with API token
- [ ] Google Workspace MCP server (from Phase 2a)

## Set Up Todoist MCP

Get your API token from Todoist:

1. Open [todoist.com](https://todoist.com)
2. Go to Settings → Integrations → Developer
3. Copy your API token

!!! example "Say This to Claude"
    ```
    Set up the Todoist MCP server:
    1. Add my Todoist API token to .env: TODOIST_API_TOKEN=[paste your token]
    2. Configure the todoist MCP server in .claude/settings.json
    3. Test it by listing my current tasks
    ```

## Create the Reminders Skill

!!! example "Say This to Claude"
    ```
    Create a reminders skill at .claude/skills/reminders/SKILL.md that:

    1. Trigger phrases: "remind me", "what's on my plate", "follow up", "create task"

    2. Routing logic:
       - Timed events (meetings, appointments) → Google Calendar
       - To-do items (tasks, follow-ups) → Todoist
       - If unclear, ask me

    3. Workflows:
       - "remind me to X by Y" → parse, confirm, create task/event
       - "follow up on X in N days" → create task with due date
       - "what's on my plate" → show Calendar events (7 days) + Todoist tasks
       - "create a reminder from this email" → extract deadline from email, create task

    4. Safety: always show what will be created before creating it,
       never delete without confirmation, log everything to action_log

    5. Degraded mode: if Todoist is down, fall back to Google Tasks
    ```

## Try It Out

```
You: remind me to call the insurance company about the rental policy by Friday
```

Claude will respond something like:

```
I'll create a Todoist task:

  📋 Call insurance company about rental policy
  📅 Due: Friday, Feb 21
  🏷️ Priority: P2

Create this task? [approve]
```

```
You: what's on my plate this week?
```

Claude will pull from both Calendar and Todoist and present a unified view:

```
📅 This Week:

Monday Feb 17
  09:00  Team standup (Calendar)
  --     Call insurance company (Todoist, due Fri)

Tuesday Feb 18
  14:00  Dentist appointment (Calendar)

Friday Feb 21
  ⚠️     Call insurance company (Todoist, DUE TODAY)
```

!!! success "Reminders Complete"
    You can now create tasks and events with natural language. This integrates with email triage — when triage finds an email with a deadline, it can create a reminder automatically.

**Next →** [Phase 2c: Document Management](document-management.md)
