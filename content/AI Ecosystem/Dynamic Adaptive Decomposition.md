## What it is

**Dynamic adaptive decomposition** is a task-decomposition strategy where the agent starts with only a **high-level goal**, investigates, and **generates or reorders subtasks based on what it discovers**. The plan isn't fixed at design time. It's rebuilt at runtime as findings come in.

Its opposite is the **fixed sequential pipeline** ([[Fixed Sequential Pipelines (Prompt Chaining)|prompt chaining]]): predetermined steps run in order, each consuming the previous step's output, and the sequence never changes based on what the steps find.

## Why the exam tests this

Domain 1, **Agentic Architecture & Orchestration** (27%), lesson **1.6 Task Decomposition Strategies**. The question is almost always a *selection* question: given a scenario, which decomposition pattern fits? The rule is to **match the pattern to the task's characteristics, not to which one sounds more sophisticated**.

## The loop

1. Start from the goal, not from a step list.
2. Investigate (map structure, read code, gather signals).
3. Generate a prioritised set of subtasks from what was found.
4. Execute, and when a discovery changes the picture, **add, drop or reorder** subtasks.
5. Repeat until the goal is met.

In a multi-agent setup this usually looks like a coordinator spawning [[Explore Subagent|subagents]] on the fly. How many subagents it spawns, and what each one does, is a model-driven decision made mid-task.

## When to use it vs. a fixed pipeline

| Task | Pattern |
|---|---|
| Open-ended, unknown scope | **Dynamic decomposition** |
| Legacy codebase exploration | **Dynamic decomposition** |
| Security audit, research | **Dynamic decomposition** |
| Debugging an unfamiliar system | **Dynamic decomposition** |
| Steps known in advance, structured input | Fixed pipeline |
| Multi-file code review | Fixed pipeline |
| Document / data extraction, compliance checks | Fixed pipeline |

|  | Dynamic adaptive decomposition | Fixed pipeline |
|---|---|---|
| Strength | Adapts to unexpected complexity; more thorough on open-ended work | Consistent; easy to debug and monitor (you know which step produced what) |
| Weakness | Less predictable; runtime and cost vary with discoveries; harder to debug | Cannot adapt: later steps follow the original plan even after a surprise |

## Worked example (lesson's fictional bookshop)

**Task:** add tests to a legacy checkout system.

- Map the code structure → identify high-impact areas → write a prioritised test plan.
- A dependency is discovered: the **basket** module depends on the **discount** module, which has **no tests**.
- The plan is **reprioritised**: test discount first, then basket. It keeps adapting as more dependencies appear.

**Contrast showing why a fixed pipeline fails here:** a fixed pipeline that finds a deleted function used across many files **cannot add a step** to check those callers.

## Practice scenario: undocumented block, limited budget

>[!QUESTION] Scenario
> An agent must raise functional coverage on a 30,000-line SystemVerilog block. Nobody has documented the block or its coverage model. The coverage report lists 1,800 bins that no test has hit, and an unknown number of them are unreachable by design. The agent has two weeks of simulation-farm time, not enough to attempt every bin.

**Recognise the pattern.** The hardware and simulation details are scenario dressing. The question tests task decomposition. Three unknowns are the signal: an undocumented block, an unknown coverage model, and an unknown number of unreachable bins. Together they mean **the full scope is unknown at the start**, which is the lesson's condition for dynamic adaptive decomposition. "Not enough budget to attempt every bin" also rules out an exhaustive fixed sweep.

**Shape of the correct answer**, mapped to the lesson's loop:

| Lesson step | In this scenario |
|---|---|
| Map the structure | Understand the block's structure and its coverage model. Separate bins that look unreachable from reachable ones. |
| Identify high-impact areas, write a prioritised plan from the map | Rank the high-impact reachable bins and write a prioritised plan. |
| Start work, discover dependencies, reprioritise | Bins found unreachable are dropped. Bins that turn out to depend on others are reordered. |
| Keep adapting | The plan keeps changing as new findings come in, until the budget runs out. |

**Likely distractors and why they're wrong:**

| Distractor | Why it's wrong |
|---|---|
| A predefined fixed sequence, e.g. iterate through all 1,800 bins in report order | Fixed pipeline for an open-ended investigation. It can't respond to findings and wastes effort on irrelevant data. |
| Spread the budget evenly across all bins, including possibly unreachable ones | No map and no prioritisation. Effort goes to bins that may never be hit. |
| Use a bigger model or a bigger context window | Doesn't change the decomposition pattern. The lesson asks you to match the pattern to the task's characteristics. |

**Accepted trade-off.** Dynamic decomposition is less predictable: runtime and cost vary with what the agent discovers. That's acceptable here, because a fixed plan can't handle unknown scope. The limited budget is the reason prioritisation matters.

**Grounding note.** Lesson 1.6 doesn't discuss budgets or coverage metrics directly. The closest point is its "identify high-impact areas" step, which directs limited effort to the most important work. The budget reasoning here extends that step. It isn't stated in the lesson.

>[!TIP] Limited budget + unknown scope → map, prioritise, adapt. Never sweep everything.

>[!WARNING] Exam traps
> 1. **Dynamic decomposition for a structured task** with known steps (e.g. a multi-file code review). Adaptive plans are less predictable and harder to debug. Pick the fixed pipeline.
> 2. **Fixed pipeline for open-ended investigation.** It can't respond to unexpected findings. Hard-coded investigation steps tend to either miss the real problem or waste effort on irrelevant data.
> 3. **Confusing it with the attention-dilution fix.** A review that degrades across many files (deep feedback early, shallow later, the same pattern flagged in one file and approved in another) is fixed by a **multi-pass fixed pipeline**: per-file passes plus one cross-file integration pass. Dynamic decomposition is the wrong fix, and so are a stronger model, a bigger context window, a stronger prompt, or batching without an integration pass.

>[!TIP] One-line rule
> **Known steps + structured input → fixed pipeline. Open-ended scope + unknown complexity → dynamic adaptive decomposition.**

## Related

- [[Model-Driven Decision-Making]]
- [[Fixed Sequential Pipelines (Prompt Chaining)]]
- [[Explore Subagent]]
- [[Claude Certified Architect (Foundations)]]

## Sources

- [1.6 Task Decomposition Strategies — AI Cert Guides](https://aicertguides.com/learn/1-agentic-architecture/1-6-task-decomposition) (checked 2026-11-29; re-check after the 7 Dec 2026 exam update)
- [claude-architect-exam-guide — exam-preparation-guide.md (GitHub)](https://github.com/daronyondem/claude-architect-exam-guide/blob/main/exam-preparation-guide.md)
