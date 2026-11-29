## What it is

A **fixed sequential pipeline** (also called **prompt chaining**) splits a task at design time into an ordered series of steps. Each step takes the previous step's output as its input, and **the sequence never changes based on what the steps find**.

Anthropic's own definition says the same: prompt chaining "decomposes a task into a sequence of steps, where each LLM call processes the output of the previous one". Its opposite is [[Dynamic Adaptive Decomposition]], where the plan is rebuilt at runtime.

## Why the exam tests this

Domain 1, **Agentic Architecture & Orchestration** (27%), lesson **1.6 Task Decomposition Strategies**. Two kinds of question come up:

1. **Selection**: does this scenario need a fixed pipeline or dynamic decomposition? Match the pattern to the task's characteristics, not to the option that sounds more sophisticated.
2. **Attention dilution**: a review that gets worse across many files. The fix is a multi-pass fixed pipeline, and most of the wrong answers are "more power" options.

The multi-pass design comes back in **Prompt Engineering & Structured Output**, lesson **4.6 Multi-Instance and Multi-Pass Review**.

## How it works

- Steps are known and ordered in advance. The path is the same for every input.
- Each step is a separate call with a narrow job, so each call is an easier task. Anthropic describes the trade-off as giving up **latency** for **higher accuracy**.
- You can put **programmatic checks ("gates")** between steps to confirm the process is still on track before the next step runs.
- Each step is its own API call, so you can **log, evaluate or branch at any point** (Claude docs).

| Strength | Weakness |
|---|---|
| Consistent results | Cannot adapt: it **can't add a step** when something unexpected turns up |
| Easy to debug: you know which step produced what | Later steps follow the original plan even after a surprise |
| Easy to monitor and log each step's output | |

**Contrast from the lesson:** a fixed pipeline that finds a deleted function used across many files **cannot add a step** to check those callers. Dynamic decomposition could.

## When to use it vs. dynamic decomposition

| Task | Pattern |
|---|---|
| Steps known in advance, structured input | **Fixed pipeline** |
| Multi-file code review | **Fixed pipeline** |
| Document / data extraction | **Fixed pipeline** |
| Compliance checks | **Fixed pipeline** |
| Open-ended investigation, unknown scope | Dynamic decomposition |
| Legacy codebase exploration, security audit, debugging an unfamiliar system | Dynamic decomposition |

## Attention dilution and the multi-pass design

Deep dive: [[Attention Dilution]].

**Attention dilution** is uneven attention when one pass reviews too much at once. Symptoms:

- Depth falls off across items: detailed feedback on early files, shallow feedback on later ones.
- The same pattern is flagged in one file and approved in another.
- Obvious bugs are missed while minor style issues are caught.

**The problem is attention quality, not context size**, so the fix is **structural**. A better model, a larger context window or a more detailed prompt still leaves every item in one pass.

**Multi-pass architecture**, a fixed pipeline with two layers:

1. **Per-item (local) passes.** Each file or module gets its own separate pass with full attention, so depth stays even.
2. **One cross-item integration pass.** It receives all the per-file findings and checks **data flow, API contracts / consistency, pattern consistency, dependencies** and contradictions between findings. It catches cross-file issues no single-file review can see. Lesson 4.6's example is an order total passed as text where a number is expected.

## Worked example (lesson's fictional bookshop)

**Task:** review a pull request that touches **14 files**.

- ❌ One pass over all 14 files leads to attention dilution: later files get shallow review, and the same pattern gets inconsistent verdicts.
- ✅ **14 per-file passes + 1 integration pass.** The per-file passes catch local bugs in the later files. The integration pass catches inconsistent pattern judgements and cross-file problems.
- Pipeline shape: per-file analysis → cross-file integration pass → compiled report.

>[!WARNING] Exam traps
> 1. **A stronger model, a bigger context window or a longer/more detailed prompt** as the fix for attention dilution. All of them leave every item in one pass. Pick per-item passes plus an integration pass.
> 2. **Dynamic decomposition for a structured task with known steps** (e.g. multi-file code review). It is less predictable and harder to debug. Pick the fixed pipeline.
> 3. **A fixed pipeline for open-ended investigation.** It can't respond to unexpected findings, so it either misses the real problem or wastes effort on irrelevant data.
> 4. **Batching files without a cross-file integration pass.** Smaller batches help depth, but issues that cross batch boundaries go undetected.

>[!TIP] One-line rule
> **Known steps + structured input → fixed pipeline. Too many items for one pass → per-item passes + one integration pass, not a bigger model.**

## Related

- [[Dynamic Adaptive Decomposition]]: the adaptive alternative
- [[Attention Dilution]]: the failure mode the multi-pass design fixes
- [[Model-Driven Decision-Making]]: hardcoded vs. model-driven decomposition
- [[detected_pattern Fields]]: validation-retry, the kind of check a gate between steps can run
- [[Claude Certified Architect (Foundations)]]

## Sources

- [1.6 Task Decomposition Strategies — AI Cert Guides](https://aicertguides.com/learn/1-agentic-architecture/1-6-task-decomposition) (checked 2026-11-29; re-check after the 7 Dec 2026 exam update)
- [4.6 Multi-Instance and Multi-Pass Review — AI Cert Guides](https://aicertguides.com/learn/4-prompt-engineering/4-6-multi-pass-review) (checked 2026-11-29; re-check after the 7 Dec 2026 exam update)
- [Building effective agents — Anthropic](https://www.anthropic.com/research/building-effective-agents)
- [Prompting best practices: Chain complex prompts — Claude Docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/chain-prompts)
