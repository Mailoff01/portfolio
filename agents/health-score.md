# Health Score: the health of each client

**Problem:** a client cancelling is almost never a surprise. Dissatisfaction shows up earlier, scattered across messages and meetings, but nobody reads everything every day.

**What it does:** it reads each client's day of conversation, or a meeting, and records the sentiment behind each idea the client expressed, with the quote that supports it. **The color and the alert are not decided by the model but by code**, with a fixed rule: dissatisfaction on any channel is yellow; red is reserved for talk of cancelling.

```mermaid
flowchart LR
  F[The day's conversation<br/>or a meeting] --> A[Agent: what the client felt,<br/>idea by idea, with the quote]
  A --> R[Record with the evidence]
  R --> C{Code applies the rule}
  C --> V[Green]
  C --> Y[Yellow: dissatisfaction]
  C --> X[Red: talk of cancelling]
  Y & X --> W[Alert on the phone]
  W --> K[Owner corrects → the agent<br/>updates its own playbook]
```

## How the method shows up in it

- **The first agent built from scratch following the method**: spec sheet, locks, brake and alerts before the first line of work.
- **The golden rule in practice:** the model judges the content (what the client felt); code decides the consequence (the color).
- **No judge:** the owner calibrates it directly, day to day, so a judge would only duplicate the calibration.
- **Personal data masked** (phone, ID numbers, passwords) before anything is sent to the model.

## Two failures, diagnosed with the method

1. **In the first test run, 7 of the 15 misses were missing information in the package** (question 3 of the kitchen diagnosis: it was stored but never reached the countertop), not bad judgment. The fix went into the context, not the playbook.
2. **The playbook said "the code takes care of that," and no code did.** The agent relaxed on that point, and the error slipped through with nobody looking. It became a rule of the method: every sentence in a playbook that promises a behavior from the code is checked against the code.

## Numbers

- The context of each call is **82% fixed and 18% variable**, measured by the window log. That shows where to cut cost.
- `[to measure: agreement with the owner after calibration]`

*Every example in this repository uses fictional data.*
