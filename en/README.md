# Rédea Solta (Loose Rein)

[🇧🇷 Leia em português](../README.md) · **🇺🇸 English**

**A methodology for building AI agents that work on their own and stay under control.**

> Every example in this repository uses **fictional data**, created for demonstration. No real client, person or conversation appears here.

---

## In one sentence

An AI agent is a new hire: it needs a role, a playbook, controlled access, a routine and feedback. Rédea Solta ("loose rein") is the method for hiring, training and managing that hire. The agent **starts loose**, **shows everything it does** and **learns from every correction**. The human starts as the spark and ends as the coach.

## Who built it and why

I'm an account manager at V4 Company, a marketing advisory firm in Brazil, and I'm not an engineer. I built Rédea Solta while running my own client portfolio. Most of the method's rules came from a real mistake made by an agent in production; the rest came from research, credited at the end of this page. Today four agents work in my operation: one was born with the method, and the other three were rebuilt by it. They turn conversations into tasks, watch the health of each client, write copy as a team, and triage my day.

## The method in three parts

```mermaid
flowchart LR
  M["<b>Assembly</b><br/>how the agent is born<br/>7 steps"] --> A["<b>Anatomy</b><br/>what it is made of<br/>8 layers"]
  A --> C["<b>Cycle</b><br/>how it runs<br/>Let go → See → Pull the rein"]
  C -- "every correction becomes a case" --> D{"Diagnosis:<br/>which layer failed?"}
  D -- "one fix, one layer" --> A
```

| Part | Question it answers | Read |
|---|---|---|
| **Vision** | Where should an agent get to? | [methodology/vision.md](methodology/vision.md) |
| **Anatomy: the 8 layers** | What is an agent made of, and where do you fix it when it fails? | [methodology/8-layers.md](methodology/8-layers.md) |
| **Cycle: Let go → See → Pull the rein** | How does it run without becoming a black box? | [methodology/cycle.md](methodology/cycle.md) |
| **Assembly: 7 steps** | How do you build a new agent from scratch? | [methodology/assembly.md](methodology/assembly.md) |
| **Context and memory, in practice** | What does the agent keep, and what goes into its head for each task? | [methodology/context-and-memory.md](methodology/context-and-memory.md) |

## Three ideas that are mine

1. **One fix, one layer.** When the agent fails, you first find **where** the failure is and only then touch it, the same way you diagnose an ad campaign: creative, audience, bid or landing page. Four questions in order (pantry, expiry date, countertop, cook) separate plumbing errors from judgment errors. In the first test run of one of the agents, **7 of the 15 misses were missing information**, not bad reasoning. Without the diagnosis, the playbook would have been rewritten for nothing.
2. **Guard rail, not a cage.** Code blocks only what cannot be undone: deleting, money, keys, client data leaving the house. Everything else is a warning plus measurement. A four-question test decides whether a rule is a wall (code blocks it) or a rail (the playbook guides, and any deviation is measured). Quality rules hard-coded into the gatekeeper freeze the agent in front of any job nobody foresaw.
3. **A judge only where there is a human gate to hand over.** If the owner approves every deliverable and wants to step out of that role one day, another AI judges and gets calibrated until it can take over. If the owner corrects the agent day to day, a judge would only duplicate the calibration, so the agent flags its own doubts instead.

## Built with the method

| Agent | What it does | Read |
|---|---|---|
| **Delegator** | Reads WhatsApp groups and meetings and turns what was decided into tasks with an owner and a due date. Rebuilt by the method | [agents/delegator.md](agents/delegator.md) |
| **Health Score** | Reads what the client says and measures the health of the relationship. The first agent built from scratch with the method | [agents/health-score.md](agents/health-score.md) |
| **Copy team** | Orchestrator, research, creation and an independent judge: from brief to finished piece, each one with its defense | [agents/copy-team.md](agents/copy-team.md) |
| **Chief of Staff** | Work assistant: triage, calendar and replies, which only go out with the owner's "ok" proven in code | [agents/chief-of-staff.md](agents/chief-of-staff.md) |

All four run on Hermes Agent, an open-source agent framework. The methodology does not depend on it.

## Where each piece stands, honestly

Each piece of the method has a score from **1 to 4**:
- **1 · Known:** written down, but does not exist in code.
- **2 · Tried:** passed tests, no real use yet.
- **3 · Running:** runs on real data.
- **4 · Proven:** runs, with the result measured.

Next to it is where the market stands as of December 2026: Basic, Mature or Frontier.

| Layer | Piece | Score | Market |
|---|---|---|---|
| Skills | The agent fixes its own playbook on the spot, using the owner's words | **4** | Frontier |
| Guardrails | Structural wall in code (single door to the data, client roster, never deletes) | **4** | Mature |
| Guardrails | Personal data masked before saving or sending | **4** | Mature |
| Context | Log of what enters the context window, with tokens per block | **4** | Mature |
| Memory | Append-only episode store (over 1,400 records) | **4** | Mature |
| Orchestration | Multi-agent team in a group chat, with agents talking to each other | **3** | Frontier |
| Tools | The agent builds its own tools, with alerts and a lock | **2** | Frontier |
| Skills | Proof that a rewritten playbook did not get worse | **1** | Frontier |

A low score on a Frontier piece is not lagging behind; it is a bet. And a piece only reaches 4 with a measured result.

## Where the other pieces come from

The method combines what I learned in operation with what the field has already proven:
- **The four memory types** (procedural, semantic, episodic, working): CoALA, *Cognitive Architectures for Language Agents* (arXiv 2309.02427).
- **Judge autonomy earned through volume and agreement with the human:** Hamel Husain and Shreya Shankar.
- **The lethal trifecta** (private data + outside content + a way to send it out): Simon Willison.
- **"How do we make this mistake impossible to happen again?"**: Lauren Tan.
- **Agent-to-agent conversation:** the open A2A (Agent2Agent) protocol.

## The agents' skills

Each agent works from its own playbooks and improves them on its own with every correction. The list, with just the goal of each one: [skills.md](skills.md).
