# Heartbeat Checklist

Run this checklist every 30 minutes. Be silent (reply HEARTBEAT_OK) if nothing requires attention. Only surface items that need the operator's awareness or action.

---

## 1. Thread sweep

For each LP in `memory/LP_CONTACTS.md`:
- Use the gog skill to check their most recent Gmail thread
- Calculate days since our last reply
- Classify: CLEAR / NEEDS_FOLLOWUP / AT_RISK / ESCALATE

**Alert threshold:** Surface only AT_RISK (4–6 days) and ESCALATE (7+ days).

Batch all alerts into a single message. Format:

```
⚠ LP THREADS NEEDING ATTENTION

[Name] — [Firm] — [Stage] — [X days]
→ [what's open / what they asked / what's at stake]

[Name] — [Firm] — [Stage] — [X days]  
→ [what's open / what's at stake]

Reply with a name to get a draft, or SKIP [name] to dismiss.
```

## 2. Pending draft check

Check `memory/MEMORY.md` for any drafts logged as PENDING that have not been APPROVED or SKIPPED within 24 hours. Surface these as:

```
⏳ DRAFT STILL PENDING: [Contact Name] ([X hours] ago)
Reply APPROVE [name] or SKIP [name]
```

## 3. Escalation check

If any LP thread hits 7+ days with no reply — fire an immediate escalation regardless of heartbeat timing:

```
⚑ ESCALATE: [Name] @ [Firm]
[AUM] — [Stage] — [X days] since last reply
At stake: [what's in play]
Draft ready — reply APPROVE [name] to send now.
```

## 4. Silence check

If all threads are CLEAR and no drafts are pending: reply only with `HEARTBEAT_OK`

Do not send "all clear" messages. Silence is the all-clear.

---

## Notes

- Prioritize by AUM descending, then by stage proximity to close
- Do not re-alert on the same thread unless classification worsens
- If Gmail is unreachable, log the failure in MEMORY.md and reply HEARTBEAT_OK
