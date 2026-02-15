# Build Your Own AI Personal Assistant — Guide

A comprehensive, step-by-step guide for non-engineers to build a personal AI assistant using Claude Code.

## View the Guide

### Option 1: Local Preview

```bash
# Install MkDocs Material
pip install mkdocs-material

# Serve locally
cd docs/starter-guide
mkdocs serve
```

Then open `http://localhost:8000` in your browser.

### Option 2: Deploy to GitHub Pages (Free)

1. Create a new GitHub repository (e.g., `ai-assistant-guide`)

2. Push this directory to it:
   ```bash
   cd docs/starter-guide
   git init
   git add .
   git commit -m "Initial guide"
   git remote add origin git@github.com:YOUR_USERNAME/ai-assistant-guide.git
   git push -u origin main
   ```

3. Deploy to GitHub Pages:
   ```bash
   mkdocs gh-deploy
   ```

4. Your guide is now live at `https://YOUR_USERNAME.github.io/ai-assistant-guide/`

### Option 3: Just Read the Markdown

All guide content is in `docs/` as standard Markdown files. You can read them in any text editor, on GitHub directly, or in any Markdown viewer.

## Guide Structure

```
docs/
├── index.md                          # Home page — what you'll build
├── getting-started/
│   ├── prerequisites.md              # Phase 0: Install tools
│   └── first-conversation.md         # Phase 1: Create project + database
├── skills/
│   ├── email-triage.md               # Phase 2a: Gmail triage with learning rules
│   ├── reminders.md                  # Phase 2b: Tasks + calendar
│   ├── document-management.md        # Phase 2c: Paperless-ngx OCR docs
│   ├── investment-research.md        # Phase 3a: Portfolio monitoring
│   ├── tax-advisor.md                # Phase 3b: Tax planning
│   └── rental-property.md            # Phase 4: Schedule E tracking
├── automation/
│   ├── dashboard.md                  # Phase 5: Streamlit web dashboard
│   └── scheduling.md                 # Phase 6: Cron jobs + backups + notifications
├── advanced/
│   └── voice-commands.md             # Phase 7: Voice, HA, subscriptions, self-review
└── reference/
    ├── quick-reference.md            # Command cheat sheet
    ├── customization.md              # Complexity tradeoffs — what to add/skip
    ├── hardware.md                   # Hardware options from laptop to server
    ├── costs.md                      # Monthly cost breakdown
    └── troubleshooting.md            # Common issues + fixes
```

## Built With

- [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) — documentation framework
- [Claude Code](https://claude.ai/claude-code) — the AI tool described in the guide
