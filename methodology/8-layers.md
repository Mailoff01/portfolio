# Anatomy: the 8 layers

Diagnosing an agent is like diagnosing an ad campaign. First you find out whether the problem is the creative, the audience, the bid or the landing page, and only then do you change something. **One fix, one layer.**

| # | Layer | What it is | The failure belongs here if… |
|---|---|---|---|
| 1 | **SOUL** | The role: who the agent is, the order of the steps, what it never does | it did the steps out of order, did another role's job, or acted without a criterion |
| 2 | **Skills** | The playbook: how to do the job well, including the output format | the rule was not written, was ambiguous or contradicted itself |
| 3 | **Guardrails** | What must never happen. **Always in code**, only for the irreversible | the failure cannot be undone (deleting, money, keys, data leaving) or the agent did something it should not have been able to |
| 4 | **Orchestration** | How many agents, in what pattern, when they run, on which model | the work came out at the wrong time, twice, slowly, expensively or to the wrong agent |
| 5 | **Tools** | What the agent can call. Any calculation with a right answer is done **in the tool**, never by the model | the tool was missing or returned something confusing, or the model did math |
| 6 | **Context** | What enters the context window at decision time | the rule was right, but the information did not arrive, arrived truncated, stale or buried |
| 7 | **Memory** | What is kept between one run and the next, with an expiry date | it treated an old fact as true, repeated work already done, or a single case became a rule |
| 8 | **Evaluation** | Proves the failure and points to the layer. **Fixes nothing** | — |

## The boundaries that cause the most confusion

- **Playbook × Guardrail:** "is it good enough to ship?" belongs to the playbook and the judge. "Can it happen at all?" belongs to code. A quality criterion never becomes a lock.
- **Playbook × Tool:** the playbook teaches how to choose ("due in 3 business days"); the math lives in the tool.
- **Context × Memory:** memory decides what stays **stored**; context decides what **comes out of it into the window** for each task. They are the two ends of the same pipe: storing well does not guarantee using well.
- **Playbook × Context:** what applies to every client goes in the playbook; one client's exception goes in that client's context.

## The kitchen diagnosis: 4 questions, in this order

Memory is the pantry. Context is the assistant who sets up the countertop. The model is the cook. Evaluation is the inspector watching the recording. When the dish comes out wrong, the inspector asks:

```mermaid
flowchart TD
  E[The agent failed] --> P1{Question 1: was the<br/>ingredient in the pantry?}
  P1 -- no --> M1[Memory: the fact was never stored]
  P1 -- yes --> P2{Question 2: was it<br/>still within its expiry date?}
  P2 -- no --> M2[Memory: an expired fact was still treated as valid]
  P2 -- yes --> P3{Question 3: was it put on the<br/>countertop at the right time?}
  P3 -- no --> C3[Context: it was stored but never got in]
  P3 -- yes --> P4{Question 4: was everything on the<br/>countertop and it still failed?}
  P4 -- yes --> S4[Playbook: the rule was missing or ambiguous.<br/>Only here is it judgment]
```

The first three questions are **plumbing** and are answered by reading the log, almost always in code. Only the fourth is **judgment**. Without this sequence, every failure looks like the cook's fault, and the playbook gets rewritten when the problem was in the pantry, the expiry date or the countertop.

**Evidence:** in the first test run of the client-health agent, **7 of the 15 misses** came from information missing on the countertop (question 3), not from judgment.

## From failure type to layer

| Type | What happened | Likely layer |
|---|---|---|
| **Specification** | the rule was not written | Playbook, or Context if it applies to one client only |
| **Generalization** | the rule was written and the model did not follow it | Playbook with reinforcement; if it persists, Evaluation; if it is math, Tool |
| **System** | the failure is in the plumbing, not the model | Context, Orchestration, Tool or Guardrail. **Never becomes a rule in the playbook** |
