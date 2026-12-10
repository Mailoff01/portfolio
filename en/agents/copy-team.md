# Copy team: from brief to finished piece, with a defense

**Problem:** good copy depends on research, strategy and review, and each of those steps stalls waiting for a person.

**What it does:** a team of agents with separate roles, like at an agency:

| Role | What it does |
|---|---|
| **Orchestrator** | Triage (format, depth, what to research), the Big Ideas and the strategic Canvas. Does not write pieces |
| **Researcher** | The audience's voice, ads currently running, competitors, what is happening in the market |
| **Creation** | A core (angle, Big Idea, proof, what never to say) and one arm per format: landing page, static ad, short video |
| **Judge** | Gives an opinion before the owner does: "I would approve it" or "I would redo it, because…". Never rewrites anything |

```mermaid
flowchart LR
  B[Brief] --> O[Orchestrator:<br/>triage and Canvas]
  O --> P[Researcher]
  P --> O
  O --> H1{Owner approves<br/>the Canvas}
  H1 --> C[Creation:<br/>piece with its defense]
  C --> J[Independent judge:<br/>opinion]
  J --> H2{Owner's verdict}
  H2 -- agrees or disagrees --> L[The verdict teaches the agent<br/>that owns the decision, and the judge]
```

## How the method shows up in it

- **Every piece carries its defense:** the buying reason it addresses, the audience's literal quotes with a source link, the angle, the hypothesis to measure and the judge's opinion. The owner evaluates the defense, not just the text.
- **A judge from a different model family**, so it does not share the writer's blind spot.
- **Being rolled out: a judge blind to the writer's reasoning.** It will receive only the piece, the format and the goal, so it cannot agree in a loop, and judge against a library of yes/no criteria.
- **A judge only where there is a human gate to hand over.** There is one here: the owner approves piece by piece and wants to step out of that role one day.
- **The verdict goes to whoever caused the failure:** a critique of the buying reason goes to the orchestrator, which chose it, not to creation, which only wrote it.

## Two failures, diagnosed with the method

1. **A rule it was taught rejected the very example that created it.** The judge learned "the hook has to show a scene from the day" and started rejecting a piece the owner had called perfect. Lesson: at first, the owner calibrates the judge, verdict by verdict.
2. **LED screens in a shopping mall were being forced into the "static ad" template**, with a social network's character limit applied to a piece that would never run there. The gatekeeper had quality rules hard-coded. The lesson became a principle of the method: **guard rail, not a cage**. A code wall only for the irreversible; format and quality belong to the playbook, the judge and the owner.

## Numbers

- The judge's agreement with the owner at the start of calibration: **3 out of 5**. It is low on purpose: the judge was tuned to be bold, because early on you want disagreement in order to learn.
- `[to measure: current agreement, campaigns delivered]`

## In progress

The team is moving from a code pipeline to a **team room in a group chat**: one topic per campaign, one bot per role, the agents talking to each other. The first phase has been proven live.

*Every example in this repository uses fictional data.*
