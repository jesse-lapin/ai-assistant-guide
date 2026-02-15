# Hardware Options

Your AI assistant can run on anything from your existing laptop to a dedicated home server. Here's how to choose.

## Quick Decision Guide

| Your Situation | Recommendation | Budget |
|---------------|----------------|--------|
| Just trying it out | Use your existing Mac or Linux laptop | $0 |
| Want it always-on but budget-tight | Old laptop or Raspberry Pi 5 | $0–100 |
| Ready to commit | Intel NUC or mini PC | $150–400 |
| Want the full setup | Mini PC + NAS for storage | $300–800 |
| Going all-in | Dedicated server + UPS + NAS | $500–1500 |

## Option 1: Your Existing Computer (Free)

**Best for:** Getting started, testing the concept

Just install everything on the computer you already use. This works perfectly for Phases 0–4. The limitation is that scheduled jobs (morning briefings, email triage) only run when your computer is on and awake.

**Pros:** Free, no setup, works immediately
**Cons:** Automation stops when you close your laptop, dashboard only available when computer is on

!!! tip
    This is the right starting point for everyone. Don't buy hardware until you've built through Phase 4 and know you want always-on automation.

## Option 2: Raspberry Pi 5 ($80–120)

**Best for:** Budget always-on server

The Raspberry Pi 5 (8GB model) is a small, quiet, low-power computer that can run your entire assistant 24/7 for about $5/year in electricity.

**What to buy:**

| Component | Price | Notes |
|-----------|-------|-------|
| Raspberry Pi 5 (8GB) | $80 | The 8GB model — don't get 4GB |
| Official power supply | $12 | Use the official one, cheap ones cause issues |
| MicroSD card (128GB) | $15 | Or better: NVMe SSD via hat |
| Case with fan | $10 | Active cooling recommended |

**Pros:** Cheap, silent, sips power (5W), small enough to hide anywhere
**Cons:** Slower than a full PC (building skills takes longer), limited to 8GB RAM, ARM architecture means some Docker images don't work

**Can it handle everything?** Yes, but with caveats:

- Scheduler, email triage, backups: Runs great
- Dashboard (Streamlit): Works but loads slower
- Paperless-ngx: Works but OCR is slow on ARM
- Portfolio price fetching: Works fine
- Multiple things at once: Gets sluggish with <2GB free RAM

## Option 3: Intel NUC / Mini PC ($150–400)

**Best for:** The sweet spot — powerful, quiet, efficient

A mini PC gives you full x86 performance in a small, quiet package. This is what most home lab enthusiasts use.

**Recommended models (new or refurbished):**

| Model | RAM | Storage | Price Range | Notes |
|-------|-----|---------|-------------|-------|
| Intel NUC 12/13 (i5) | 16GB | 500GB NVMe | $250–400 | Best overall option |
| Beelink Mini S12 Pro | 16GB | 500GB | $150–200 | Budget champion |
| Minisforum UM560 | 16GB | 500GB | $200–300 | Good AMD option |
| Dell Optiplex Micro (refurb) | 16GB | 256GB | $100–200 | Great refurb value |
| Lenovo ThinkCentre Tiny (refurb) | 16GB | 256GB | $100–180 | Reliable refurb option |

!!! tip "The Sweet Spot"
    A **Beelink Mini S12 Pro** or similar N100-based mini PC ($150–200) with 16GB RAM is the best value for this project. It's fanless (silent), uses ~15W of power, and handles everything including Docker, Paperless-ngx, and the dashboard without breaking a sweat.

**Pros:** Quiet, powerful enough for everything, x86 compatible (all Docker images work), 16GB+ RAM
**Cons:** Costs money, needs a spot to live (shelf, behind TV, etc.)

## Option 4: Mini PC + NAS ($300–800)

**Best for:** Full setup with proper storage and backups

Add a NAS (Network Attached Storage) for document storage, backups, and media. The NAS handles long-term storage while the mini PC handles compute.

**NAS options:**

| Model | Bays | Price | Notes |
|-------|------|-------|-------|
| Synology DS224+ | 2 | $300 | Best software, easy setup |
| QNAP TS-233 | 2 | $180 | Good value |
| TerraMaster F2-223 | 2 | $200 | Budget friendly |
| DIY (old PC + OpenMediaVault) | varies | $0–100 | Free if you have spare hardware |

Plus hard drives (~$50–80 each for 4TB).

**What the NAS does:**

- Stores Paperless-ngx documents (originals + OCR'd versions)
- Receives daily restic backups of your database and config
- Can run Docker containers itself (offloading from mini PC)
- Shares files across your network

**Pros:** Proper backup destination, document storage, RAID protection
**Cons:** More complexity, more money, another thing to maintain

## Option 5: Repurpose an Old Laptop ($0)

**Best for:** Free always-on server

That old laptop gathering dust in a drawer? Perfect.

**Minimum specs:** Any laptop from ~2015+ with 8GB RAM and an SSD. Even an old MacBook works.

**Setup tips:**

- Install Ubuntu Server (lightweight, no desktop GUI needed)
- Configure lid-close to "do nothing" (so it runs with the lid shut)
- Connect via ethernet if possible (more reliable than WiFi)
- Set BIOS to power on after power loss (auto-restart after outage)

**Pros:** Free, already have it, usually more powerful than a Pi
**Cons:** Uses more power than a mini PC, fan noise, takes up space, battery may swell over time (remove it if possible)

## Networking Basics

Regardless of hardware, you'll want:

### Static IP Address

Give your server a fixed IP so other devices can find it reliably.

!!! example "Say This to Claude"
    ```
    Help me set a static IP address on my server. My router is at 192.168.1.1
    and I want my server at 192.168.1.100.
    ```

### Local DNS (Optional but Nice)

Instead of typing `192.168.1.100:8501` for the dashboard, set up local DNS so you can use `assistant.home` or similar.

**Options by complexity:**

| Approach | Complexity | What You Get |
|----------|-----------|--------------|
| Just use the IP address | None | `http://192.168.1.100:8501` — works fine |
| Router DNS entry | Low | Some routers let you add custom DNS entries |
| AdGuard Home / Pi-hole | Medium | DNS rewrite rules, also blocks ads network-wide |
| Nginx Proxy Manager | Medium | Pretty URLs + HTTPS for all your services |

### Reverse Proxy with HTTPS (Optional)

If you want secure access to your dashboard with a custom domain:

!!! example "Say This to Claude"
    ```
    Help me set up Nginx Proxy Manager in Docker for HTTPS access to my services.
    I want:
    - assistant.myhost → dashboard (port 8501)
    - paperless.myhost → Paperless-ngx (port 8010)
    ```

## Power Protection (Optional)

If you're running an always-on server, a small UPS (Uninterruptible Power Supply) prevents data corruption during power outages.

- **APC Back-UPS 600VA** (~$60) — gives 10-15 minutes of battery, enough for clean shutdown
- **CyberPower CP1500** (~$150) — longer runtime, USB monitoring

This is genuinely optional. SQLite with WAL mode is pretty resilient to sudden power loss, and your backups protect against data loss.

## What I Actually Use

For reference, the assistant this guide is based on runs on:

- **Server:** An older desktop PC running Debian Linux (always-on)
- **Storage:** NAS with shared folders for backups and documents
- **Network:** AdGuard Home for DNS, Nginx Proxy Manager for HTTPS
- **Services:** Dashboard, Paperless-ngx, Home Assistant, n8n — all in Docker

But it was originally developed on a laptop. You don't need dedicated hardware to start — it just makes automation more reliable.

## Recommendation by Phase

| Phase | Hardware Needed |
|-------|----------------|
| Phase 0–4 (Setup + Skills) | Your existing computer |
| Phase 5 (Dashboard) | Your existing computer (Docker required) |
| Phase 6 (Automation) | Ideally always-on hardware |
| Phase 7 (Voice + HA) | Always-on hardware recommended |

**Bottom line:** Start on your laptop. If you find yourself wanting always-on automation after Phase 5, buy a $150–200 mini PC. Everything else is gravy.
