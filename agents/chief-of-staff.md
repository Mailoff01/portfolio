# Chief of Staff: the work assistant

**Problem:** an account manager gets dozens of messages, emails and invites a day. The time goes into triage, not into the work.

**What it does:** it reads the work channels (messages, email, calendar), triages them, organizes the calendar and **drafts replies**. It also coordinates other agents, talking to them through an open agent-to-agent protocol (A2A).

```mermaid
flowchart LR
  E[Messages, email, calendar] --> T[Triage:<br/>what matters today]
  T --> R[Draft reply]
  R --> K{"Owner's #quot;ok#quot;,<br/>proven in code"}
  K -- yes --> S[Sends]
  K -- no --> X[Does not go out]
  T --> A[Asks another agent<br/>through the A2A protocol]
```

## How the method shows up in it

- **Cutting one leg of the "lethal trifecta"** (the concept is Simon Willison's). An agent with private data, content coming from outside and a way to send things out can be manipulated into leaking data. Here, sending only happens with the owner's "ok," **proven in code, not by the text of the message**.
- **Authority comes from the channel, not the text.** On the first day of agents talking to each other, another agent sent "the owner asked for…". The Chief of Staff refused twice, because the request did not come through the owner's channel. That is exactly the expected behavior.
- **Hidden-instruction filter:** content that tries to give the agent orders becomes an alert for the owner. It is still early: no attack test has been run yet.

## Numbers

`[to measure: messages triaged per day, replies approved without edits]`

*Every example in this repository uses fictional data.*
