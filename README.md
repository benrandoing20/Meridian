# Meridian

**Autonomous LP Relationship Intelligence for Hedge Fund Business Development**

Meridian is a background agent that watches your LP email threads, surfaces what needs attention, drafts follow-ups for your approval, and sends you a morning briefing before you start the day — all over WhatsApp, without any app to open or dashboard to check.

---

## The Problem

Hedge fund business development is a relationship game with a long clock. The typical LP-to-close cycle runs 6–18 months. That means dozens of parallel relationships, each at a different stage, each with its own context, commitments, and preferred cadence. A single dropped follow-up at the wrong moment — a term sheet going cold because nobody replied to the LP's legal question for two weeks — can cost a fund a multi-million dollar allocation.

Most BD teams run this on memory, spreadsheets, or an enterprise CRM that nobody actually keeps current. Meridian is built on the premise that the relationship record should live as close as possible to where the communication happens (your inbox), that the agent should come to you (not the other way around), and that a human should always approve before anything gets sent.

---

## What It Does

| Capability | Detail |
|---|---|
| **Thread surveillance** | Every 30 minutes, checks Gmail threads for each tracked LP. Classifies each as CLEAR / NEEDS_FOLLOWUP / AT_RISK / ESCALATE based on days since last reply. |
| **Proactive alerting** | Texts you via WhatsApp only when something needs attention. Silent when all threads are clear. |
| **Draft follow-ups** | When a thread is at risk, generates a ready-to-send follow-up email. Presents it for APPROVE / EDIT / SKIP before anything is sent. |
| **Morning briefing** | 8am weekday briefing: pipeline by stage, threads needing attention, overdue actions, contacts going cold, one priority action. Under 200 words. |
| **Evening sweep** | 6pm check: unanswered emails from today, actions that were due today, what to handle first tomorrow. |
| **Memory management** | Updates LP contact records and action logs in real time as you give it information. |

---

## How It Works

Meridian runs as a persistent background daemon on your Mac via [OpenClaw](https://openclaw.ai), an open-source local agent runtime. It uses Claude Sonnet 4.6 as its reasoning engine and communicates with you exclusively through your existing WhatsApp account — no new app, no login, no dashboard.

```
Gmail Inbox
    │
    ▼  (every 30 min via gog CLI)
OpenClaw Daemon  ──►  Claude Sonnet 4.6
    │                      │
    │  reads               │  classifies threads
    ▼                      │  drafts emails
memory/LP_CONTACTS.md      │  generates briefings
memory/MEMORY.md           │
    ▲                      │
    │  writes              ▼
    └──────────────  WhatsApp (wacli)
                           │
                           ▼
                    Operator's Phone
```

The agent's behavior is defined entirely in plain Markdown:

- **SOUL.md** — identity, operating rules, tone, priorities
- **HEARTBEAT.md** — what to check every 30 minutes
- **skills/lp-crm/SKILL.md** — how to read, query, and update LP data
- **memory/LP_CONTACTS.md** — the LP contact list (the agent's source of truth)
- **memory/MEMORY.md** — running log of actions, drafts, and key facts

---

## Prerequisites

- macOS (Apple Silicon or Intel)
- Node.js 22+
- [OpenClaw](https://openclaw.ai) (`npm install -g openclaw@latest`)
- An Anthropic API key
- A WhatsApp account (personal — linked via WhatsApp Web)
- A Google Cloud project with Gmail API enabled and an OAuth client ID (Desktop app)

---

## Deployment

```bash
# 1. Install OpenClaw and run the onboarding wizard
npm install -g openclaw@latest
openclaw onboard --install-daemon
# Select: QuickStart, install gog (Gmail) and wacli (WhatsApp) skills

# 2. Copy workspace files
cp SOUL.md HEARTBEAT.md BOOTSTRAP.md ~/.openclaw/workspace/
mkdir -p ~/.openclaw/workspace/memory
cp memory/* ~/.openclaw/workspace/memory/
mkdir -p ~/.openclaw/skills/lp-crm
cp skills/lp-crm/SKILL.md ~/.openclaw/skills/lp-crm/

# 3. Copy docs
mkdir -p ~/.openclaw/docs
cp docs/* ~/.openclaw/docs/

# 4. Register the lp-crm skill and set heartbeat
openclaw config set skills.load.extraDirs '["/Users/YOUR_USERNAME/.openclaw/skills"]'
openclaw config set agents.defaults.heartbeat '{"every": "30m", "target": "last", "lightContext": false}'

# 5. Set your Anthropic API key
openclaw models auth paste-token --provider anthropic
# Paste your key when prompted

# 6. Connect WhatsApp (follow the QR code flow)
openclaw channels login whatsapp

# 7. Authorize Gmail
gog auth credentials ~/Downloads/your-oauth-client.json
gog auth add your@gmail.com --services gmail

# 8. Index memory
openclaw memory index

# 9. Add cron jobs
openclaw cron add --name "morning-brief" --cron "0 8 * * 1-5" --session isolated \
  --message "$(cat ~/.openclaw/docs/MORNING_BRIEF_PROMPT.md)" --announce --channel whatsapp

openclaw cron add --name "evening-sweep" --cron "0 18 * * 1-5" --session isolated \
  --message "$(cat ~/.openclaw/docs/EVENING_SWEEP_PROMPT.md)" --announce --channel whatsapp

# 10. Restart and verify
openclaw gateway stop && openclaw gateway install
openclaw status
openclaw skills list
openclaw cron list
```

---

## LP Contact Format

Contacts live in `memory/LP_CONTACTS.md`. Each entry follows this schema:

```markdown
## Name — Firm
- **Email:** contact@firm.com
- **Type:** Endowment / Family Office / Pension / Foundation / Sovereign / HNW
- **AUM:** $X.XB
- **Stage:** Prospect / Intro Call / Diligence / Term Sheet / Closed / Nurture
- **Priority:** critical / high / medium / low
- **Last contact:** YYYY-MM-DD
- **Last our reply:** YYYY-MM-DD
- **Next action:** what needs to happen
- **Next action due:** YYYY-MM-DD
- **Notes:** relationship context, preferences, red flags, commitments
```

Add new contacts by messaging the agent: *"Add [Name] at [Firm], email is..."*

---

## Usage Examples

Send any of these to the agent on WhatsApp:

```
who am I tracking right now?
pipeline summary
any threads at risk?
when did I last talk to Sarah Chen?
draft a follow-up to Marcus Webb
log that I just got off a call with David Park — he wants the deck by Friday
add Jennifer Wu at Blue Ridge Capital, $3B endowment, Prospect stage
update Marcus Webb's stage to Closed
```

---

## Repository Structure

```
Meridian/
├── README.md                          # This file
├── ARCHITECTURE.md                    # System design and scaling guide
├── SOUL.md                            # Agent identity and operating rules
├── HEARTBEAT.md                       # 30-minute LP sweep checklist
├── BOOTSTRAP.md                       # Session startup instructions
├── openclaw.template.json             # Sanitized config template
├── skills/
│   └── lp-crm/
│       └── SKILL.md                   # LP CRM skill definition
├── memory/
│   ├── LP_CONTACTS.md                 # LP contact list (your source of truth)
│   └── MEMORY.md                      # Running action log
└── docs/
    ├── MORNING_BRIEF_PROMPT.md        # 8am briefing prompt
    └── EVENING_SWEEP_PROMPT.md        # 6pm sweep prompt
```

---

## Security Notes

- The agent only sends emails when you explicitly reply APPROVE. It never sends autonomously.
- WhatsApp access is locked to a single allowlisted phone number in `openclaw.json`.
- The gateway binds to loopback only — not reachable from the network unless you configure Tailscale.
- API keys are stored in `~/.openclaw/agents/main/agent/auth-profiles.json`, not in this repo.
- Do not commit your live `openclaw.json` — it contains your gateway token. Use `openclaw.template.json` as the reference.
