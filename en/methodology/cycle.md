# The cycle: Let go → See → Pull the rein

It applies to any agent, automation or skill that runs on its own. Three stages, in this order, none optional. **Without stage 2, stage 1 is a black box. Without stage 3, stage 2 is just an alarm.**

```mermaid
flowchart LR
  S["<b>1. Let go</b><br/>free execution<br/>lock only the irreversible"] --> V["<b>2. See</b><br/>every run shows<br/>what it did, right away"]
  V --> P["<b>3. Pull the rein</b><br/>one-tap brake<br/>every correction becomes a case"]
  P -- "the agent adjusts itself" --> S
```

## 1. Let go: free execution

- **It is born working, with everything the owner wants it to do.** No made-up limits, no rules "just in case." Nobody knows in advance which failures will show up, and a restriction created before the data hides the real problem.
- **Volume first.** A new rule comes from what the data showed, never from imagination.
- **Cost is measured, not capped.**
- **The only lock on day 1 is structural risk:** deleting, touching money, keys or passwords, sending client data out, exposing a client who is still in testing, running a script downloaded from outside. Everything else is a warning.

## 2. See: verification on the spot

- **Every run shows what it did:** the input, the result and the link.
- **Who checks depends on where the human is:**
  - **where there is a human gate the owner wants to hand over**, another AI (the judge) checks, recommends what it would do, and is trained to take over that gate;
  - **where the owner calibrates the agent day to day**, there is no judge. The agent flags what it was unsure about, and the owner looks at that first.
- **The feedback must be:** immediate, countable (hits, misses, cost) and within reach (on the phone).
- **Nothing waits for the human.** A step sitting idle until someone logs in to approve it is a serious anomaly.
- **Trustworthy alerts:** only real failures trigger an alert. A false alarm teaches you to ignore the next one, which may be the real one.

## 3. Pull the rein: control and training

- **A stop button that is easy to find:** the whole agent or one type of action, in one tap. It is a brake, not a gate: nothing has to pass through it to move on.
- **Control through plain conversation:** "liked it," "didn't like it," "undo," "go on," "stop."
- **Every correction becomes an episode:** a raw record, in the owner's own words, not summarized.
- **Every correction answers one question: "how do we make this mistake impossible to happen again?"** The fix always goes to the cheapest place that solves it:
  1. **Instruction** (the agent's playbook): the default, which the agent applies itself, on the spot;
  2. **Code check**: when the failure has a pattern you can count;
  3. **Flow** (step, order, what the agent receives): only when the first two don't solve it.
  - **A failure that comes back after being fixed moves up a step.** What shows that it came back is "See," not someone's impression.
- **The agent corrects itself.** The owner's verdict arrives as a message, and the agent updates its own playbook with the general rule, never the specific case. The owner reviews afterwards, not before.
- **Learning in two tempos:** the correction applies right away. Once a week, the agent's routine merges similar corrections into a general rule, tests it against cases with a known answer, rolls back what made things worse and cleans up memory.
- **The judge is the exception:** the agent learns freely, but the judge's yardstick only changes through the owner's calibration.

## The 5 lines every project delivers before building

1. **Quick test:** how to trigger it right away, and how many times a day it can be tested.
2. **See:** what each run shows, where the owner sees it, and who checks before the owner does.
3. **Stop:** how to stop everything, and how to stop just one type of action.
4. **Corrections:** how the owner talks to the agent, where each correction is recorded, and how it reaches the agent.
5. **Structural locks:** the short list of the only restrictions on day 1. Everything else: "to be defined after measuring."
