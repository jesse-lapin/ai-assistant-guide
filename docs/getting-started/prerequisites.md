# Phase 0: Prerequisites

Before we start building, let's get your computer set up with everything you'll need.

## Hardware

Any modern computer works. Ideally:

- **Mac** (any recent MacBook or iMac) — easiest setup
- **Linux** (Ubuntu, Debian, etc.) — best for always-on server
- **Windows** — works, but you'll need to install WSL2 (Windows Subsystem for Linux) first

If you have an old laptop or desktop lying around, that makes a great always-on server for running your assistant 24/7. But it's not required — you can run everything on your daily driver.

!!! tip "Dedicated Server"
    The ideal setup is a small, quiet computer (like an Intel NUC or old laptop) that stays on 24/7 at home. This lets your assistant check email, run scheduled tasks, and serve your dashboard even when your main computer is off. You can pick one up for $100-200 used.

## Accounts You'll Need

Set these up before proceeding. All have free tiers.

### Required

| Service | Cost | What It's For | Sign Up |
|---------|------|---------------|---------|
| **Claude Pro or Max** | $20-100/mo | The AI that builds and runs everything | [claude.ai/pricing](https://claude.ai/pricing) |
| **Google Account** | Free | Gmail, Calendar, Drive, Tasks | [accounts.google.com](https://accounts.google.com) |
| **GitHub** | Free | Stores your code, enables backups | [github.com](https://github.com) |
| **Todoist** | Free tier | Task management, reminders | [todoist.com](https://todoist.com) |

### Recommended

| Service | Cost | What It's For | Sign Up |
|---------|------|---------------|---------|
| **ntfy.sh** | Free | Push notifications to your phone | [ntfy.sh](https://ntfy.sh) (no signup needed) |
| **Backblaze B2** | Free (10GB) | Offsite backup for your data | [backblaze.com/b2](https://www.backblaze.com/b2/cloud-storage.html) |

### Optional (Set Up Later)

| Service | Cost | What It's For |
|---------|------|---------------|
| **Paperless-ngx** | Free (self-hosted) | Document management with OCR |
| **Home Assistant** | Free (self-hosted) | Smart home control |
| **n8n** | Free (self-hosted) | Workflow automation |

## Software Installation

### Step 1: Open Your Terminal

=== "macOS"
    Press `Cmd + Space`, type "Terminal", press Enter.

=== "Linux"
    Press `Ctrl + Alt + T` or find "Terminal" in your applications menu.

=== "Windows (WSL2)"
    First, install WSL2:

    1. Open PowerShell as Administrator
    2. Run: `wsl --install`
    3. Restart your computer
    4. Open "Ubuntu" from your Start menu

    From here on, all commands go in the Ubuntu terminal.

### Step 2: Install Node.js

Claude Code requires Node.js 18 or newer.

```bash
# Check if you already have it
node --version

# If not installed or too old, install it:
```

=== "macOS"
    ```bash
    # Install Homebrew first (if you don't have it)
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

    # Then install Node.js
    brew install node
    ```

=== "Linux (Ubuntu/Debian)"
    ```bash
    curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
    sudo apt-get install -y nodejs
    ```

### Step 3: Install Python

You'll need Python 3.10 or newer for the assistant's scripts.

```bash
# Check your version
python3 --version

# If not installed:
```

=== "macOS"
    ```bash
    brew install python@3.11
    ```

=== "Linux (Ubuntu/Debian)"
    ```bash
    sudo apt-get install -y python3 python3-pip python3-venv
    ```

### Step 4: Install Claude Code

This is the AI tool that will do all the heavy lifting.

```bash
npm install -g @anthropic-ai/claude-code
```

After installing, run it once to log in:

```bash
claude
```

It will open your browser to authenticate with your Claude account. Follow the prompts.

You should see something like:

```
╭──────────────────────────────────────╮
│  Claude Code                         │
│  v1.x.x                             │
│                                      │
│  Type your message or /help          │
╰──────────────────────────────────────╯

>
```

!!! success "Checkpoint"
    You should now be able to type `claude` in your terminal and see a prompt where you can type messages to the AI. Type `/exit` to leave for now.

### Step 5: Install Git

Git tracks changes to your code and enables backups.

```bash
# Check if installed
git --version

# If not:
```

=== "macOS"
    ```bash
    # Git comes with Xcode Command Line Tools
    xcode-select --install
    ```

=== "Linux"
    ```bash
    sudo apt-get install -y git
    ```

Configure it:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@gmail.com"
```

### Step 6: Install Docker (Optional but Recommended)

Docker runs your dashboard and other services in isolated containers. Not required for Phase 1-3, but you'll want it for the dashboard.

=== "macOS"
    Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop/).

=== "Linux"
    ```bash
    curl -fsSL https://get.docker.com | sh
    sudo usermod -aG docker $USER
    # Log out and back in for group change to take effect
    ```

### Step 7: Install the ntfy App (Notifications)

Install the ntfy app on your phone so your assistant can send you push notifications:

- **iOS**: [App Store](https://apps.apple.com/us/app/ntfy/id1625396347)
- **Android**: [Google Play](https://play.google.com/store/apps/details?id=io.heckel.ntfy)

After installing, subscribe to a topic (any unique name, like `myname-assistant-alerts`). Remember this name — you'll use it later.

## Verify Everything

Run this to confirm all tools are installed:

```bash
echo "Node.js: $(node --version)"
echo "Python: $(python3 --version)"
echo "Git: $(git --version)"
echo "Claude Code: $(claude --version 2>/dev/null || echo 'not found')"
echo "Docker: $(docker --version 2>/dev/null || echo 'not installed (optional)')"
```

You should see version numbers for at least Node.js, Python, Git, and Claude Code.

You should see version numbers for each tool, like:

```
Node.js: v20.11.0
Python: Python 3.11.7
Git: git version 2.43.0
Claude Code: 1.0.0
Docker: Docker version 24.0.7 (or "not installed" — that's OK for now)
```

!!! success "Phase 0 Complete"
    Your computer is ready. Let's create your assistant project.

**Next →** [Phase 1: Your First Conversation](first-conversation.md)
