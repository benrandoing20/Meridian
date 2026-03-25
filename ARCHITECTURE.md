# Meridian — Architecture & Design Decisions

## Overview

Meridian is a single-operator autonomous agent optimized for one specific job: making sure no LP relationship goes cold in a hedge fund BD context. This document explains the system architecture, the rationale behind each design decision, and the path to scaling Meridian into a full team-grade IR operations platform.

---

## System Architecture

### Runtime Layer

```
┌─────────────────────────────────────────────────────────┐
│                    macOS LaunchAgent                    │
│  ┌───────────────────────────────────────────────────┐  │
│  │              OpenClaw Gateway (ws://localhost)    │  │
│  │                                                   │  │
│  │  ┌─────────────┐    ┌──────────────────────────┐  │  │
│  │  │  Scheduler  │    │     Agent Runtime        │  │  │
│  │  │  (cron)     │───►│  Claude Sonnet 4.6       │  │  │
│  │  │             │    │                          │  │  │
│  │  │  08:00 M-F  │    │  Context:                │  │  │
│  │  │  18:00 M-F  │    │  - SOUL.md               │  │  │
│  │  │  :00/:30    │    │  - HEARTBEAT.md          │  │  │
│  │  │  (heartbeat)│    │  - BOOTSTRAP.md          │  │  │
│  │  └─────────────┘    │  - Skills (lp-crm, gog)  │  │  │
│  │                     └──────────┬───────────────┘  │  │
│  └──────────────────────────────┬─┘                  │  │
└─────────────────────────────────┼──────────────────┬─┘
                                  │                  │
                    ┌─────────────▼───┐  ┌───────────▼──────┐
                    │   Gmail API     │  │  WhatsApp Web    │
                    │   (gog CLI)     │  │  (wacli CLI)     │
                    │                 │  │                  │
                    │  Read threads   │  │  Send alerts     │
                    │  Draft messages │  │  Receive cmds    │
                    │  Send approved  │  │  Deliver briefs  │
                    └─────────────────┘  └──────────────────┘
                             │
                    ┌────────▼──────────┐
                    │  Local Filesystem │
                    │                   │
                    │  LP_CONTACTS.md   │
                    │  MEMORY.md        │
                    └───────────────────┘
```

### Data Flow

**Heartbeat cycle (every 30 minutes):**
1. OpenClaw scheduler fires the heartbeat against the main agent session
2. Agent reads `HEARTBEAT.md` as its instruction set for the cycle
3. Agent reads `memory/LP_CONTACTS.md` to get the current LP list
4. For each LP, agent calls `gog` to pull the most recent Gmail thread
5. Agent classifies each thread: CLEAR / NEEDS_FOLLOWUP / AT_RISK / ESCALATE
6. If any threads are AT_RISK or ESCALATE, agent batches alerts and sends via WhatsApp
7. Agent checks `memory/MEMORY.md` for pending drafts older than 24 hours and re-surfaces them
8. If everything is CLEAR, agent responds `HEARTBEAT_OK` — no message sent

**Operator interaction:**
1. Operator sends a message to the agent on WhatsApp
2. OpenClaw routes the inbound message to the main agent session
3. Agent processes with full context (SOUL.md, skills, memory)
4. Response delivered back to WhatsApp
5. If a draft is approved, `gog` sends the email and agent logs the action to `MEMORY.md`

**Scheduled briefings:**
1. Cron fires at 8am or 6pm on weekdays with a pre-written prompt
2. Agent runs an isolated session (no shared context with main thread)
3. Reads LP contacts + memory, pulls Gmail via gog
4. Formats and delivers briefing to the operator's WhatsApp

---

## Component Breakdown

### OpenClaw

OpenClaw is the agent runtime — the layer that handles scheduling, channel routing, session management, and tool execution. It wraps Claude and exposes it as a persistent background service with a WebSocket gateway.

Chosen over building a custom harness because:
- Handles the daemon/LaunchAgent lifecycle natively
- Provides first-class WhatsApp and Gmail integrations via published skills
- Cron scheduling with isolated session support built in
- Single-operator security model matches the use case exactly

### Claude Sonnet 4.6

The reasoning engine. Sonnet 4.6 is used rather than a smaller model because:
- LP relationship context requires nuanced judgment (what is AT_RISK vs CLEAR is not always obvious from thread age alone)
- Draft quality matters — emails going to $10B pension fund CIOs need to be crisp
- The 200k context window handles full Gmail thread history without chunking

### gog (Google OAuth + Gmail CLI)

A purpose-built CLI for Google Workspace. Used for:
- Reading Gmail threads per LP contact
- Drafting and sending approved messages
- Checking thread timestamps to calculate days since last reply

Chosen over direct Gmail API calls because it handles OAuth refresh automatically, works well as a tool the agent can invoke via shell, and requires no custom integration code.

### wacli (WhatsApp CLI)

Used to send outbound WhatsApp messages to the operator. The operator's existing personal WhatsApp number is linked — no new number, no business API account, no Meta verification.

### Markdown Persistence

LP contacts and action history are stored as structured Markdown files (`LP_CONTACTS.md`, `MEMORY.md`) rather than a database.

**Why Markdown:**
- The agent can read, write, and reason over Markdown natively as part of its context window — no ORM, no query layer, no schema migrations
- Files are human-readable and directly editable by the operator if needed
- Version control (git) works on flat files — full audit trail for free
- Trivially portable: the entire state of the system is two text files
- Appropriate for the scale: a hedge fund BD team actively manages 20–100 LP relationships, not millions of records

The tradeoff is that file I/O becomes a bottleneck at scale and concurrent writes from multiple agents would create conflicts. This is addressed in the scaling section below.

### SOUL.md / HEARTBEAT.md Identity Pattern

Rather than encoding agent behavior in code, Meridian uses plain Markdown documents that the LLM reads as its operating instructions. This is the core architectural choice.

**Why this matters:**
- A senior IR professional with no engineering background can read, understand, and edit the agent's behavior directly
- Behavior changes (adjust escalation threshold from 7 days to 5 days, change tone, add a new contact type) require editing a text file, not a pull request
- The agent's "personality" and business logic are version-controlled alongside the data it operates on
- New team members can audit exactly what the agent does and why

The pattern separates concerns cleanly: OpenClaw handles *when* and *how* to run the agent; Markdown files define *what* it does and *who* it is.

---

## Design Decisions

### Decision 1: Push over Pull

Meridian texts the operator rather than waiting to be queried. This was an explicit design choice against the dashboard model.

In BD, attention is the scarce resource. A dashboard that requires login and navigation creates friction at exactly the moment when the operator is context-switching between calls, investor meetings, and internal work. A WhatsApp message arrives in the same channel as everything else important in their life. The agent earns access to that channel by being disciplined about when it uses it — silent when nothing is urgent, direct when something needs attention.

### Decision 2: Operator Approval on All Outbound

The agent never sends an email without explicit `APPROVE` from the operator. This is non-negotiable.

LP relationships carry reputational risk. An autonomously sent email with the wrong tone, wrong facts, or wrong timing can damage a relationship that took months to build. The draft-and-approve flow captures the productivity benefit of AI drafting while keeping the human in the loop for all external communication.

### Decision 3: Single Operator, Personal Channels

The v1 architecture is designed for one operator with their personal WhatsApp and Gmail. This is intentional — it mirrors how hedge fund BD actually works at the sub-$5B AUM level, where there is typically one or two people managing all LP relationships directly.

This constraint enables simplicity: no multi-user auth, no role management, no shared inbox complexity. The operator IS the system boundary.

### Decision 4: Local-First

The daemon runs on the operator's Mac, not in the cloud. Data never leaves the machine except to reach Gmail (which it would anyway) and WhatsApp.

For a hedge fund, LP contact data and deal stage information is sensitive. A local deployment means no third-party cloud service has access to the LP list, AUM figures, or deal pipeline. The tradeoff is that the Mac needs to be on and awake for the agent to run — acceptable for a laptop that's open during the business day.

### Decision 5: AUM × Stage Priority Ranking

When multiple threads need attention, the agent ranks by AUM descending within each stage tier. A $12B pension in Intro Call gets more weight than a $200M family office in the same stage, and Term Sheet contacts get priority over Diligence regardless of AUM.

This matches how an experienced IR professional would actually triage: protect the large allocations and the deals closest to closing first.

---

## Scaling Path

The current architecture handles one operator and one fund's LP pipeline well. Here is how it extends to a full IR operations platform.

### Phase 1: Multi-Operator, Same Fund

**Trigger:** BD team grows to 2–3 people, each managing different LP relationships.

**Changes required:**
- Replace Markdown files with a shared structured store (SQLite or Postgres) that multiple agent instances can read/write without conflict
- One agent instance per operator, each with its own WhatsApp channel and Gmail auth
- Shared LP contact records with ownership fields (which operator manages which relationship)
- Conflict resolution logic when two operators have threads with the same LP

**Estimated effort:** 2–3 weeks engineering. The agent behavior (SOUL.md, SKILL.md) is largely unchanged — only the persistence layer and routing change.

### Phase 2: CRM Integration

**Trigger:** Fund needs LP activity to feed into an existing system (Salesforce, HubSpot, Affinity).

**Changes required:**
- Add a write-through layer: when the agent updates `LP_CONTACTS.md`, it also pushes the update to the CRM API
- Add a read layer: on session start, pull fresh LP data from the CRM rather than (only) from local files
- Map Meridian's stage schema (Prospect / Intro Call / Diligence / Term Sheet) to the fund's internal CRM pipeline stages

**What this unlocks:** Meridian becomes the AI layer on top of an existing CRM rather than a standalone system. The CRM remains the record of truth; Meridian handles the surveillance and drafting.

### Phase 3: Multi-Fund / Platform Mode

**Trigger:** Operator manages LP relationships across multiple fund vehicles, or a placement agent wants to deploy Meridian across client funds.

**Changes required:**
- Multi-tenant architecture: each fund gets its own isolated agent context, LP contact file, and memory log
- Shared operator interface: a single WhatsApp number routes to the right fund context based on conversation thread or prefix
- Fund-level configuration: different escalation thresholds, different tone guidelines, different email templates per fund
- Billing and usage tracking per tenant

### Phase 4: Compliance and Audit Layer

**Trigger:** Institutional LP due diligence requires evidence of communication controls, or a regulatory requirement mandates communication logging.

**Changes required:**
- All approved drafts and sent emails logged to an immutable append-only store (S3 with object lock, or equivalent)
- `MEMORY.md` promoted from a flat file to a structured event log with timestamps, operator identity, and action type
- Compliance dashboard: searchable log of all LP communications, drafts presented vs approved vs skipped, response time metrics by LP tier

### Phase 5: Inbound Intelligence

**Trigger:** LP volumes are high enough that the operator can't read every inbound email, even with the current triage system.

**Changes required:**
- Expand Gmail surveillance to classify inbound emails beyond thread age (intent detection: is this an information request? a soft pass? a re-engagement signal?)
- Add a "reading list" to the morning briefing: summaries of inbound emails from non-tracked contacts that may be worth pursuing
- Warm introduction routing: if an LP mentions another potential LP in an email, flag it as a prospecting signal

---

## What This Is Not

Meridian is not a general-purpose CRM, a marketing automation tool, or a compliance system. It is purpose-built for one workflow: making sure an experienced IR professional does not drop the ball on an active LP relationship because of the sheer cognitive load of managing a large parallel pipeline.

The complexity budget is deliberately minimal. Every component in the system (the agent runtime, the Gmail CLI, the WhatsApp integration, the Markdown files) is something a single engineer can understand, debug, and replace in an afternoon. That is a feature, not a limitation.
