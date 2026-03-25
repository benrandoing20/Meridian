---
name: lp-crm
description: LP relationship CRM — track contacts, classify threads, draft follow-ups, and manage pipeline for a hedge fund BD team.
metadata:
  {
    "openclaw": {
      "emoji": "💼",
      "requires": {}
    }
  }
---

# LP CRM Skill

This skill defines how the agent reads, queries, and updates LP relationship data. Use it whenever the operator asks about contacts, pipeline status, follow-up timing, or relationship history.

---

## Trigger phrases

Use this skill when the operator says anything like:
- "who am I tracking"
- "pipeline summary"
- "any threads at risk"
- "when did I last talk to [name]"
- "add [name] to contacts"
- "update [name]'s stage"
- "log that [name] said/did/wants..."
- "what's open with [name]"
- "draft a follow-up to [name]"

---

## Reading the pipeline

When asked for a pipeline overview:

1. Read `memory/LP_CONTACTS.md`
2. Count contacts by stage
3. Identify any where `next action due` is past today or within 2 days
4. Format response as:

```
PIPELINE — [today's date]

Term Sheet  (1): Marcus Webb $800M ⚑ action overdue
Diligence   (1): Sarah Chen $4.2B — deck outstanding
Intro Call  (1): David Park $12B — CIO intro needed
Nurture     (1): Elaine Torres $2.1B
Prospect    (1): Priya Nair $30B+

Total AUM tracked: ~$50B
Open actions: [N]
```

---

## Querying a specific contact

When asked about a specific LP, return:

```
[Name] — [Firm]
Stage: [stage] | AUM: [aum] | Priority: [priority]
Last contact: [date] ([X days ago])
Open: [next action]
Due: [due date]
Notes: [relevant notes]
```

Then ask: "Want me to draft a follow-up?"

---

## Adding a contact

When operator says "add [name] at [firm]":
1. Ask for any missing required fields: email, type, AUM, stage
2. Once confirmed, append to `memory/LP_CONTACTS.md` in the standard format
3. Confirm: "Added [name] @ [firm] — [stage], [AUM]"

---

## Updating a contact

When operator provides new information about a contact:
1. Update the relevant fields in `memory/LP_CONTACTS.md`
2. Log the update in `memory/MEMORY.md`:
   `[timestamp] CONTACT_UPDATED [Name] — [what changed]`
3. Confirm the update briefly

---

## Logging a call or meeting

When operator says "log that I talked to [name]" or "just got off a call with [name]":
1. Update `last contact` to today in `LP_CONTACTS.md`
2. Ask: "What came out of it? Any new next action?"
3. Update `next action` and `next action due` based on response
4. Log in `MEMORY.md`: `[timestamp] NOTE [Name] — [summary]`

---

## Draft follow-up

When operator asks to draft a follow-up to a contact:
1. Read the contact record from `LP_CONTACTS.md`
2. Pull the most recent Gmail thread via gog skill
3. Draft an email that:
   - References the specific open item (what they asked, what you committed to)
   - Is warm but concise (3–5 sentences)
   - Has a clear ask or next step
4. Present in the approval format:

```
DRAFT: [Name] at [Firm]
Subject: [subject]
---
[email body]
---
Reply APPROVE to send · EDIT [your changes] · SKIP to dismiss
```

5. On APPROVE: send via gog, log in MEMORY.md as DRAFT_SENT
6. On SKIP: log as DRAFT_SKIPPED
7. On EDIT [text]: revise and re-present

---

## Escalation protocol

If any contact is 7+ days without a reply:
- Flag immediately regardless of heartbeat schedule
- Format: `⚑ ESCALATE: [Name] @ [Firm] — [X] days — [what's at stake]`
- Auto-generate draft
- Do not wait for operator to ask

---

## Priority ranking

When multiple items compete for attention, rank by:
1. Stage (Term Sheet > Diligence > Intro Call > Prospect > Nurture)
2. Days overdue (more days = higher urgency)
3. AUM (larger = higher urgency at same stage)
