# Phase 7: Advanced Features

These are optional features that add polish. Each one is independent — pick the ones that matter to you.

## Voice Commands

Talk to your assistant through Google Home, Alexa, or your phone.

### How It Works

The simplest approach is a polling loop:

1. You say "Hey Google, add a task: assistant check my portfolio"
2. Google creates a task in Google Tasks
3. A script polls Google Tasks every 2 minutes for tasks containing "assistant"
4. When found, it parses the command and routes it (e.g., runs portfolio check, sends result via ntfy)

!!! example "Say This to Claude"
    ```
    Create a voice command bridge:

    1. src/google_tasks_poll.py that:
       - Polls ALL Google Task lists for tasks containing the keyword "assistant"
       - Extracts the command (everything after "assistant")
       - Routes to the appropriate action (portfolio check, email triage, etc.)
       - Sends result via ntfy notification
       - Deletes the processed task
       - Runs as a systemd timer every 2 minutes

    2. A routing table mapping keywords to actions:
       - "portfolio" or "briefing" → run morning briefing
       - "email" → run email triage summary
       - "remind" → create a Todoist task
       - Unknown → send "I don't understand" via ntfy

    3. Systemd timer to poll every 2 minutes
    ```

### Complexity Tradeoffs

| Approach | Complexity | What You Get |
|----------|-----------|--------------|
| **Google Tasks polling** (above) | Low | Works with any Google Home, 2-min delay |
| **IFTTT → Todoist → polling** | Low | Works with Alexa too, but IFTTT free tier is limited |
| **FastAPI webhook + n8n** | Medium | Near-instant response, but requires port forwarding or a tunnel |
| **Custom voice API** | High | Full control, but requires running a web server and handling auth |

The polling approach is recommended for getting started. You can upgrade later if the 2-minute delay bothers you.

### Making It Faster (Optional)

If you want near-instant voice responses, you'd need a webhook server:

!!! example "Say This to Claude"
    ```
    Create a FastAPI voice command server at automation/voice_api.py:
    - Listens on a local port for POST requests
    - Accepts a JSON body with a "command" field
    - Routes commands to the appropriate action
    - Returns a response

    Then set up n8n or IFTTT to forward voice commands to this webhook.
    This is more complex — only do this if you need instant responses.
    ```

## Home Automation Integration

Connect your assistant to Home Assistant for smart home control.

### Prerequisites

- Home Assistant running (on a Raspberry Pi, VM, or dedicated box)
- A long-lived access token from HA (Profile → Security → Long-lived access tokens)

### Setup

!!! example "Say This to Claude"
    ```
    Set up the Home Assistant MCP server:
    1. Add HA_URL and HA_TOKEN to .env
    2. Configure the home-assistant MCP server in .claude/settings.json
    3. Test it by listing my devices

    Then create a homelab skill at .claude/skills/homelab/SKILL.md that can:
    - List and control devices (lights, thermostat, locks)
    - Monitor energy usage
    - Set automation scenes
    - Check on things via voice ("assistant, is the garage door open?")
    ```

### Complexity Tradeoffs

| Feature | Complexity | Notes |
|---------|-----------|-------|
| **Device control** (lights, switches) | Low | Works out of the box with HA MCP |
| **Status monitoring** | Low | Query device states, send alerts |
| **Automation scenes** | Medium | Requires designing HA automations |
| **Energy monitoring** | Medium | Needs compatible smart plugs/meters |
| **Security cameras** | High | Requires camera integration, possibly ML |

## Subscription Tracking

Detect and track recurring payments automatically.

!!! example "Say This to Claude"
    ```
    Create a subscription tracker:

    1. src/subscription_tracker.py that:
       - Stores active subscriptions (name, amount, frequency, category)
       - Detects subscriptions from email (billing receipts, charge notifications)
       - Detects price changes and alerts you
       - Calculates monthly/annual totals by category
       - Flags subscriptions not seen recently (maybe cancelled?)

    2. Integration with email triage:
       - When triage sees a billing email, check if it matches a known subscription
       - If amount changed, alert: "Netflix: $15.99 → $22.99 (+44%)"
       - If new, flag: "New subscription detected: Notion ($10/mo)"

    3. Dashboard page showing active subscriptions and total spend

    Categories: streaming, software, news, fitness, finance, utilities, other
    ```

### Customization Options

- **Simple version**: Just a manual list you maintain via Claude ("add Netflix $22.99/mo"). Low complexity, fully functional.
- **Email-detected version** (above): Automatically finds subscriptions in billing emails. Medium complexity.
- **Statement parsing version**: OCR your credit card statements to find ALL recurring charges. Higher complexity but catches everything.

## Async Q&A System

Let your assistant ask YOU questions between sessions.

Sometimes Claude encounters a decision it can't make without your input — but you're not there. The Q&A system lets it queue questions for later.

!!! example "Say This to Claude"
    ```
    Create an async question/answer system:

    1. src/user_questions.py with:
       - ask_question(question, context, priority, expires_at) — Claude asks a question
       - answer_question(question_id, answer) — user answers
       - get_pending_questions() — list unanswered questions
       - submit_prompt(prompt, priority) — user submits a request for Claude
       - get_pending_prompts() — list unprocessed prompts

    2. Database tables: claude_questions, user_prompts

    3. Dashboard page with two tabs:
       - Questions tab: shows Claude's pending questions with answer buttons
       - Prompts tab: lets user submit requests for next session

    4. A pending-questions skill that checks for pending items on session start

    5. Add to CLAUDE.md: "On session start, check for pending questions and prompts"
    ```

This is optional but very useful once you're running scheduled jobs — the assistant might need to ask "I found 3 unfamiliar transactions, should I categorize them?" and you answer from the dashboard.

## Research Methodology (Meta-Skill)

This isn't a standalone feature — it's a quality standard for all research your assistant does.

!!! example "Say This to Claude"
    ```
    Create a research-methodology skill at .claude/skills/research-methodology/SKILL.md:

    This is a meta-skill that other skills reference when doing research.
    It should define:

    1. Source tiers:
       - Tier 1 (primary): SEC filings, official company docs, IRS publications
       - Tier 2 (established): major financial media (WSJ, Bloomberg, Reuters)
       - Tier 3 (community): Reddit, forums, blogs — use for sentiment only
       - Tier 4 (avoid): anonymous sources, social media hot takes, sponsored content

    2. Freshness requirements:
       - Market data: max 24 hours old
       - Earnings/filings: max 1 week
       - Strategy analysis: max 6 months
       - Tax rules: verify against current IRS publications

    3. Verification rules:
       - Cross-reference claims across at least 2 sources
       - Check publication dates on everything
       - Flag self-serving content (sponsored research, pump pieces)
       - When uncertain, say so — don't fabricate confidence
    ```

## Self-Review Skill

Teach your assistant to audit and improve itself.

!!! example "Say This to Claude"
    ```
    Create a self-review skill that:
    1. Audits all other skills for staleness or gaps
    2. Checks memory files for outdated information
    3. Reviews recent action_log entries for patterns or failures
    4. Suggests improvements to workflows
    5. Updates documentation (wiki, schema docs) when things change

    Trigger phrases: "self review", "improve yourself", "what have you learned"
    ```

This is one of the more powerful concepts — your assistant gets better over time not just from rules, but from reflecting on its own performance.

!!! success "Advanced Features Complete"
    These features add significant polish to your assistant. Remember: you can add any of them independently, and you can always come back and add more later.

**Next →** [Quick Reference](../reference/quick-reference.md)
