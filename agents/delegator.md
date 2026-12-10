# Delegator: conversations become tasks

**Problem:** at an agency, decisions happen in WhatsApp groups and in meetings. Half of them become tasks; the other half disappear until the client asks about them.

**What it does:** on each run it reads **one source for one client**: the new messages in a group, or a meeting. Whatever was decided becomes a task in the team's task manager, with an owner, a suggested due date and the context for anyone who was not in the conversation.

```mermaid
flowchart LR
  F[New messages<br/>or a meeting] --> C{Code: anything new?}
  C -- no --> N[Nothing new.<br/>The model is not even woken up]
  C -- yes --> P[Context package:<br/>only the client drawers<br/>the task needs]
  P --> A[Agent decides:<br/>is it a decision? whose? by when?]
  A --> T[Task created,<br/>with the original message pasted in by code]
  A --> D[Doubt flagged<br/>for the owner to see first]
  T --> W[Alert on the phone]
```

## How the method shows up in it

- **Working state in code:** a cursor keeps track of how far the agent has read. It never re-reads or duplicates.
- **Code checks whether there is work before waking the model.** A run with nothing new costs nothing.
- **The source is pasted in by code:** the agent points to the message that produced the task, and code pastes the original text with author and date. The model has no way to invent the evidence.
- **Context by drawer:** the agent reads only the parts of the client's context the task needs, not the whole file.
- **No judge:** the owner calibrates it day to day, and the agent flags what it was unsure about.

## Numbers

- In production since November 2026.
- About **14 thousand tokens per call**, measured by the log of what enters the window.
- `[to measure: tasks created, % accepted without correction]`

## Still open, honestly

According to its spec sheet, it should act directly on any input. On requests made directly by the owner, it still shows the package and waits for an "ok." That is a gate the method says should go.

*Every example in this repository uses fictional data.*
