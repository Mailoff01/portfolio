# Context and memory, in practice

Layers 6 (Context) and 7 (Memory) are the two ends of the same pipe. **Memory decides what stays stored. Context decides what comes out of it and enters the agent's window for each task.** Storing well does not guarantee using well.

## How I got here

I used to keep everything about each client in a single file, one context document per client. **But** when I measured the files across the portfolio, the numbers did not add up:
- **39%** of the text was history;
- the working rules, which every agent needs to read, were **under 4%**;
- the copy agent read a months-old campaign table as if it were current.

The problem was not the model. **What weighed the most was what least needed to be there, and what mattered most was buried in the middle.**

**So** the file became a database of **drawers**, each agent started opening only the drawers it needs, and each type of memory got its own address. **That is** the method's context engineering.

---

## The four memory types, each with an address

The split comes from the field (CoALA, *Cognitive Architectures for Language Agents*). The application below is mine.

| Type | Question it answers | Where it lives in practice | Who writes it | How it ages |
|---|---|---|---|---|
| **Procedural** | "How do I do it?" | The agent's playbook (skill) and role (SOUL). **Only there** | The agent itself, with every owner correction | By version, with rollback. A rule that is never used becomes a candidate for removal |
| **Semantic** | "What is true about this client?" | The client's **drawers**, in the database | The producers (meeting, conversation, owner correction), through a single door | A new fact archives the old one; nothing is deleted |
| **Episodic** | "Have we seen this before? What did the owner say?" | The **episode store**: every correction, verdict and run, raw | Only the door's code | Append-only, locked in the database. **Never read as a rule** |
| **Working** | "Which step am I on? What have I read?" | Cursor, queue and run log | Only code | Expires when the task ends |

**The rules that keep the types apart:**
- **"Next time, do it this way" is procedural** and goes into the playbook. It never stays as a loose memory.
- **A concrete case is an episode, not a rule.** If one client's case enters the playbook, the agent starts treating everyone like that client.
- **The agent does not decide based on an episode.** It learns through the playbook update, on the spot, and through the weekly routine that turns episodes into rules and tests them before keeping them.

---

## The drawers: the client's semantic memory

### Every piece of information comes in as an event

```mermaid
flowchart LR
  F[Meeting, conversation,<br/>owner correction] --> A[Event:<br/>the fact, the date and the source]
  A --> L{Each drawer looks<br/>through its own lens}
  L --> G1[Projects:<br/>moved forward? stuck?]
  L --> G2[People:<br/>what did we learn about someone?]
  L --> G3[Registry:<br/>a new value?]
  L --> G4[Structural:<br/>a new definition?]
```

The event is the raw data and never changes. Each drawer looks at it through its own lens and keeps only **the current state**. A single event can feed several drawers: "the client launched the new website" is progress in Projects **and** a new value in Registry.

### Eight drawers, separated by how fast the information changes

| # | Drawer | What it holds | Changes… |
|---|---|---|---|
| 1 | **Structural** | Working rules, business, audience, tone of voice, visual identity, competition | Almost never |
| 2 | **People and communication** | Who is who, who decides what, how to talk to each person | When someone changes |
| 3 | **Projects** | Scope, each project with status, goal and what was promised in the sale | With every decision |
| 4 | **Campaigns** | State, account operating rules and observed patterns | Every week |
| 5 | **Diagnosis** | The advisory team's conclusions and the client's response | With every strategy meeting |
| 6 | **Health** | The pulse of the relationship, from the health agent | With every thing the client says |
| 7 | **Events** | The raw history | Every day |
| 8 | **Registry** | Accounts, IDs, links and technical settings | Rarely |

The speed criterion prevents the mistake that started all of this: **mixing what is volatile with what is structural makes the agent read an old number as the truth.**

### The drawer principles

1. **A drawer keeps only what the source does not.** Ad or CRM numbers are not stored: they are fetched live from the source. The drawer keeps decisions, goals, people and what was said.
2. **Never delete.** Replacing means archiving the old and adding the new. A contradiction becomes a **divergence to confirm**, and what is on record stands until the owner decides.
3. **Every piece of information carries its evidence:** the status (decided, proposed, mentioned), the literal quote and where it came from. A proposal never becomes a decision.
4. **The automatic writer never overwrites the human.**
5. **No place, no forcing.** What fits no drawer goes into a "no layer" box, with a suggested new drawer. Nobody forces it in.
6. **Subdivide only with a reason:** when a different reader needs only one part, or when the expiry is different. The internal diagnosis, for example, is kept separate because it can never go into a message to the client.

---

## Context: what enters the window

### Index and map per function

The drawers are the stock. **The index**, which also lives in the database, says what lives in each drawer, who may write to it and who reads it. **The map** says, for each function of each agent:
- what it **always** reads, in order;
- the drawers it opens **sometimes**, with the trigger written in the task text (the task names a person → open People);
- what it **never** reads.

The map lives in the agent's playbook, which the agent owns and can adjust. **What is a wall stays in code, not in the playbook:** the internal diagnosis never goes into a piece of copy or a task, however much the agent wants it to.

### Measuring what goes in

Every call logs what entered the window, with the tokens of each block. That is what turns "I think the context is too big" into a number:
- in the health agent, **82%** of the context is fixed and **18%** variable, which shows where to cut;
- in the task agent, about **14 thousand tokens** per call.

The same log answers question 3 of the kitchen diagnosis ("was it put on the countertop?") in code, without judging anything.

---

## Where each piece stands

| Piece | Score (1 to 4) |
|---|---|
| Log of what enters the window, with tokens per block | **4** · proven |
| Append-only episode store (over 1,400 records) | **4** · proven |
| Client drawers fed automatically | **3** · running |
| Agents reading only the right drawer, through the map | **3** · running |
| A new fact archives the old one; the human is never overwritten | **2** · tested, no real case yet |
| Weekly routine that turns episodes into rules and proves nothing got worse | **1** · designed |

The last line is the next step, and it is the market's frontier: proving that a rewritten playbook did not lose a single detail that worked.
