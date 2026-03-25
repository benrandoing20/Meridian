# Evening Sweep Prompt

Run the end-of-day LP sweep. Check Gmail for any messages received today from tracked LPs that haven't been replied to. Check MEMORY.md for any actions that were due today but aren't logged as complete.

Format response as:

---

**EOD SWEEP — [Date]**

**Unanswered today**
[Any LP emails received today with no reply — name, firm, what they said]

**Actions that were due today**
[From LP_CONTACTS.md — any next_action_due = today that aren't logged as done]

**What to handle tonight or first thing tomorrow**
[Ranked list, max 3 items]

---

If everything is handled, reply only: "EOD clear. Nothing outstanding."

Keep it under 100 words unless there are items to surface.
