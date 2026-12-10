# Assembly: a new agent in 7 steps

Each step is only finished when its **"done when"** is met. Without that, the step is not over, however finished it looks.

| # | Step | What to do | Done when |
|---|---|---|---|
| 1 | **See what the platform already does** | Start from the need, not from the tool at hand. Read the platform from the inside (docs, plugins, what is switched off). Build only what does not exist | It is written down what is native, what must be built, and why |
| 2 | **Spec sheet** | Decide only what is different for this agent; the rest is inherited from the defaults. Which data leaves and where to, whether it acts directly or asks for approval, who may ask it for things, what wakes it up, which memory it uses | The owner has approved the sheet, with the data authorization recorded |
| 3 | **Access and locks** | Data only comes in through the single door. Code locks only for the irreversible. The agent is born with its own tools, and their limits go in at the same time | A forbidden test action is blocked, logged and reported |
| 4 | **Brain** | Role (SOUL) + playbook (skill) + the map of what it reads for each type of task | The agent uses the playbook in a real call, and the context package holds what it needs, with nothing that is not a fact |
| 5 | **See and brake** | An alert on the phone for every action. One-tap brake. A usage meter on every run | The alert arrives, "stop" stops and "resume" turns it back on |
| 6 | **Learn** | Every correction becomes an episode. The weekly routine consolidates and tests. The judge, where there is one, is calibrated by the owner | A correction changes the behavior on the next run, and the episode is stored |
| 7 | **Go live on the real path** | A test with fictional data proves the written rule, not reality. The final proof is the owner's original question answered through the agent's own door, with real data, checked by an independent reading | The first two real runs are checked: log, result and alert |

## What is inherited without asking

Every new spec sheet starts with these defaults. Only what departs from them gets decided:

- **Acts directly**, on any input. Verification is the alert with the code to undo it.
- **Every output has an owner:** who will carry it out is written down.
- **Only those allowed to ask can ask**, and that is proven by structure (pairing, the origin of the request), never by the text of the message.
- **Usage:** a meter, not a cap.
- **Learning:** the correction applies right away; the rule lives only in the playbook; the case stays in the log.
- **Every deliverable carries its defense:** the why, the source, the confidence. The human evaluates the defense, not just the result.

## Principles behind the assembly

1. **Code checks whether there is work before waking the model.** A cheap query decides whether a task enters the run.
2. **The original source is pasted in by code.** The model points to what it used; code pastes the literal text with author and date. The model never rewrites the evidence.
3. **Whoever searches for facts does not get the hypothesis**, only the neutral question. Otherwise the research comes back confirming what you wanted to hear.
4. **The verdict goes to the agent that owns the decision that caused the failure**, not to the one that revealed it.
5. **A failure is never silent.** An error never turns into "empty," and a door never returns success when it failed.
6. **Minimum access.** The agent gets only the login it needs, never a copy of the owner's access.
