## What it is

**Attention dilution** is uneven analysis depth caused by putting too many items into one pass. Lesson 1.6 defines it as what happens "when an agent processes too many items in a single pass". The model spreads its attention across everything in context, so each item gets less as the count grows. Early items get more than their share, and later items get skimmed.

It is a problem of **attention quality, not context size**. Everything fits in the window, but not everything gets the same depth of review.

## Why the exam tests this

It appears in two lessons, framed the same way:

- Domain 1, **Agentic Architecture & Orchestration**, lesson **1.6 Task Decomposition Strategies**: the multi-pass review as a kind of [[Fixed Sequential Pipelines (Prompt Chaining)|fixed pipeline]].
- **Prompt Engineering & Structured Output**, lesson **4.6 Multi-Instance and Multi-Pass Review**: the same design inside a production review system.

Both lessons use a **14-file pull request** as the practice question. Most of the wrong answers add more power or cut the work into chunks, and they leave out the integration pass.

## How to recognise it in a scenario

The scenario names the symptoms but usually not the term. Look for:

- **Depth falls off across items.** In the lesson 1.6 sample, files 1–5 get detailed feedback, files 6–9 get moderate feedback and files 10–14 get superficial feedback.
- **Inconsistent verdicts on the same pattern.** The same `forEach` loop is flagged in File 3 and passed in identical code in File 11.
- **Serious bugs missed while trivia is caught.** Null-pointer bugs and SQL injection in the later files are missed, while minor style issues elsewhere are caught. Lesson 4.6 notes obvious bugs missed "in the middle of the review".

Many items in one review call, uneven depth and contradictory findings together point to attention dilution.

## Why it happens, and why bigger isn't the fix

The cause is **how the work is allocated**, not what the model can do. Lesson 1.6 says a "better model, a larger context window or a more detailed prompt still leaves every item in one pass". Lesson 4.6 says the same about context: a bigger window "holds the whole PR, but the model still spreads its attention unevenly across files".

Any fix that keeps all items in one pass is wrong. The fix has to change the **structure**.

>[!NOTE] Sidebar: attention budget (Anthropic, not the exam guide)
> Anthropic's context-engineering article describes an "attention budget" that the model draws on as context grows. Every token attends to every other token, giving "n² pairwise relationships", and that ability "gets stretched thin" as context grows. This supports the exam point that more room in the window does not mean more attention per item.

## The fix: multi-pass architecture

The work is split into two layers:

1. **Per-item (local) passes.** One invocation per file, document or module, with a focused prompt covering bugs, security and logic errors. Every item gets the same depth. These passes catch **local** issues.
2. **One cross-item integration pass.** It runs **after** all local passes and **receives all the per-item findings**. It checks:
   - data flow between modules
   - consistent API usage across services
   - pattern consistency and dependency conflicts
   - contradictions between the per-item findings

The integration pass catches issues that no single-file review can see. Lesson 4.6's example: checkout sends an order total as text while payment expects a number. Each file looks fine on its own.

The trade-off is cost. Lesson 4.6 says multi-pass review costs more than a single pass, and it is worth it where review quality affects production reliability, such as CI/CD, financial extraction and compliance analysis.

## Worked example (lesson 1.6's fictional bookshop)

**A 30-file PR in a single pass:** the agent flags file 3 for a missing sign-in check, passes file 24 with the same missing check, and misses a wrong tax calculation in file 27.

**The same PR with multi-pass review:** 30 per-file passes catch the tax error in file 27. The integration pass spots that the same sign-in check was judged two different ways.

**The exam's 14-file version:** 14 per-file passes + 1 cross-file integration pass.

## Distractors in the 14-file practice question

| Distractor | Why it's wrong |
|---|---|
| A stronger or longer system prompt, repeated for emphasis | Every file is still in one pass. A prompt can't change how attention is spread. |
| A higher-tier model with a larger context window | Fixes context size, but the problem is attention quality. Depth is still uneven. |
| Smaller batches (3–5 files per batch or per PR) | Less dilution inside each batch, but **cross-batch issues go unseen** because nothing integrates across batches. |
| Three independent passes over the full PR, keeping issues found by at least two | Each pass still reviews all 14 files at once, so each pass is diluted. Voting doesn't restore depth or add a cross-file check. *(Inferred from the "every item still in one pass" rule; the lesson doesn't explain this option.)* |
| **Per-file local passes + a separate cross-file integration pass** | **Correct.** Even depth per file, plus a pass that looks at the relationships between files. |

## Multi-instance review: a different problem

Lesson 4.6 pairs multi-pass review with **independent instances**. That fixes a different failure. **Self-review** in the same session keeps the original reasoning, so it tends to confirm earlier decisions. An independent instance has no prior reasoning context and "judges the output on what it sees alone".

- Too many items in one pass → **multi-pass** (per-item passes + integration).
- Reviewer biased by its own reasoning → **independent instance** (not "please review carefully", not extended thinking in the same session).

The lesson's production design uses both: generation by one instance, per-file review by independent instances, and integration review by a separate instance.

## Not to confuse with

| Failure | Cause | Fix |
|---|---|---|
| **Attention dilution** | Too many items in one pass | Per-item passes + integration pass |
| **Lost in the middle** (lesson 5.1) | Position: mid-context content gets less weight | Key findings at the start, explicit section headers |
| [[Progressive Summarisation Is Lossy]] | Compaction discards exact values | Persistent case-facts block |

>[!WARNING] Exam traps
> 1. **A stronger model, a bigger context window or a more detailed prompt.** All of them leave every item in one pass.
> 2. **Batching without a cross-file integration pass.** Depth improves inside each batch, but issues that span batches are missed.
> 3. **Per-item passes with no integration pass.** Local bugs are caught, but data-flow, API and pattern-consistency issues are not.
> 4. **Same-session self-review as the quality check.** It confirms its own reasoning. Use an independent instance.

>[!TIP] One-line rule
> **Uneven depth across many items → one pass per item + one integration pass over all findings. More power in one pass never fixes it.**

## Related

- [[Fixed Sequential Pipelines (Prompt Chaining)]]: multi-pass review as a fixed pipeline
- [[Dynamic Adaptive Decomposition]]: the wrong pattern for structured multi-file review
- [[Progressive Summarisation Is Lossy]]: a different context failure (lossy compaction)
- [[Claude Certified Architect (Foundations)]]

## Sources

- [1.6 Task Decomposition Strategies — AI Cert Guides](https://aicertguides.com/learn/1-agentic-architecture/1-6-task-decomposition) (checked 2026-11-29; re-check after the 7 Dec 2026 exam update)
- [4.6 Multi-Instance and Multi-Pass Review — AI Cert Guides](https://aicertguides.com/learn/4-prompt-engineering/4-6-multi-pass-review) (checked 2026-11-29; re-check after the 7 Dec 2026 exam update)
- [5.1 Context Window Management — AI Cert Guides](https://aicertguides.com/learn/5-context-management/5-1-context-window-management) (checked 2026-11-29; re-check after the 7 Dec 2026 exam update)
- [Effective context engineering for AI agents — Anthropic](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
