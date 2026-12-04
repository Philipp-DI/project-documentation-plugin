# Interview rounds

Adapted from Matt Pocock's `grilling` skill (MIT), made self-contained.

Map the open decisions as a **design tree**: each decision branches into the decisions that depend on it. The **frontier** is every open decision whose prerequisites are settled. Each round asks the whole frontier at once, then waits.

Format:

```
❓ **Q1** - **<title>**: <question; include the evidence from the code: file, line, consumer trace>

➡️ <recommended answer>

---

❓ **Q2** - ...
```

Rules:

- Word each question so "yes" accepts the recommendation.
- Phrase a recommendation as your best hypothesis of the _why_. A wrong hypothesis corrected by the user is the most valuable answer you can get.
- Facts are yours to find (read, grep, unzip, git); decisions and intent are the user's. Never ask for something a lookup answers.
- A question that depends on another open question in the same round belongs to a later round.
- After each round: record answers as decision records in the session file, recompute the frontier, report any contradictions the answers created with the trace.
- Done when the frontier is empty and the user confirms shared understanding.
