Part of [[Anthropic Exams]]

## Purpose

This is a study hub for the **Claude Certified Architect – Foundations** exam (CCA-F / CCAR-F). It links out to atomic notes covering the specific terms and distinctions the exam tests most aggressively — mostly judgment calls (hardcoded vs. model-driven, raw vs. calibrated confidence, aggregate vs. stratified metrics) rather than trivia. Each linked note has its own worked example, the specific exam trap tied to it, and sources.

## Exam facts

> [!info] Current exam guide version
> **Version 1.1 · effective November 2026 · exam code CCAR-F**
> *Checked against Anthropic's official exam guide: 2026-11-30.*
>
> - v1.1 is a **registration, identification and support** update only. Domains, task statements, format and scoring are unchanged from v1.0 (July 2026).
> - CCAR-F is **not** part of the 7 December 2026 content update. That update covers CCAO-F, CCDV-F and CCAR-P (moving to 70 items / 60 scored, with new domain weights) plus the new CCDV-P. The same CCAR-F guide applies before and after 7 December.

- Anthropic's first official technical certification, launched March 12, 2026.
- Tests practical judgment across **Claude Code, the Claude Agent SDK, the Claude API, and MCP** — when to use a workflow vs. an autonomous agent, how to structure tools/MCP integrations, where Claude Code configuration belongs, how to produce reliable structured output, and how to manage long-running context without losing critical information.
- 60 items, 120 minutes — **multiple-choice and multiple-response**, built on four scenarios drawn from a published pool of six.
- Scaled score on a 100–1000 range; passing threshold is 720.
- Valid for 12 months; costs $125 USD; delivered via Pearson VUE (OnVUE online or test centre).
- Currently only available to employees of Anthropic Partner organizations.

## Domains

| Domain | Weight | Covers |
|---|---|---|
| 1. Agentic Architecture & Orchestration | 27% | Agentic loops, orchestration patterns, subagent invocation, workflow enforcement, Agent SDK hooks, task decomposition, session state |
| 2. Claude Code Configuration & Workflows | 20% | Project/user instructions, `CLAUDE.md`, commands, hooks, permissions, skills, headless operation, CI/CD |
| 3. Prompt Engineering & Structured Output | 20% | System prompts, few-shot examples, structured output with tool use, validation/retry/feedback loops, batch processing, multi-pass review |
| 4. Tool Design & MCP Integration | 18% | Tool naming/descriptions/schemas, MCP tools/resources/prompts, server boundaries, transport selection, safe capability selection |
| 5. Context Management & Reliability | 15% | Context window management, escalation & ambiguity, error propagation, codebase exploration, human review & confidence calibration, information provenance |

## Notes in this hub

### Exam format

- [[Exam Stimulus]] — the shared scenario a set of questions is built on; what to extract from it, reading strategy, scenario pool

### Domain 1 — Agentic Architecture & Orchestration

- [[Model-Driven Decision-Making]] — model-driven decisions vs. a hardcoded decision tree, prompt chaining vs. dynamic adaptive decomposition
- [[Dynamic Adaptive Decomposition]] — goal → investigate → generate/reorder subtasks at runtime; when it beats a fixed pipeline, exam traps
- [[Fixed Sequential Pipelines (Prompt Chaining)]] — predetermined steps, each consuming the previous output; when it fits, attention dilution and the per-item + integration multi-pass fix
- [[Attention Dilution]] — too many items in one pass → uneven depth; per-item passes + integration pass, why bigger model/context/prompt isn't the fix
- [[Explore Subagent]] — Claude Code's built-in read-only search subagent, and the general subagent/Task-tool vocabulary

### Domain 2 — Claude Code Configuration & Workflows

- [[Claude Code settings.json]] — scopes (managed / local / shared project / user), precedence and list merging, permissions deny → ask → allow, hooks, settings vs `CLAUDE.md` vs `.mcp.json`
- [[Claude Code CLI Flags (Headless & CI)]] — `-p`, `--output-format json` + `--json-schema`, tool flags, `--bare`; CI review isolation, incremental review, Batch API; `--resume` / `--continue` / `--fork-session`; plan mode
- [[Custom Slash Commands and Skills]] — built-ins (`/memory` vs `/context`, `/compact`, `/plan`); skill/command locations and scopes; frontmatter (`context: fork`, `allowed-tools`, `argument-hint`) with guide-vs-docs differences; `$ARGUMENTS`

### Domain 3 — Prompt Engineering & Structured Output

- [[Few-Shot Prompting]] — first-choice fix for inconsistent output; 2–4 examples with reasoning; what examples don't fix; placement
- [[detected_pattern Fields]] — structured fields for validation/retry feedback loops; fixable vs. unfixable retry scenarios
- [[tool_choice]] — `auto` / `any` / forced `tool` / `none`; `any` for guaranteed structured output with unknown document type; real-API restrictions to re-check after 7 Dec

### Domain 4 — Tool Design & MCP Integration

- [[Claude Code Built-in Tools]] — Read / Write / Edit / Bash / Grep / Glob (official Task 2.5, AI Cert Guides 2.5): Grep vs Glob, Edit-first with Read + Write fallback, incremental exploration; exam-vs-current-docs differences

### Domain 5 — Context Management & Reliability

- [[Confidence Score]] — the raw, uncalibrated number a model reports
- [[Confidence Calibration]] — checking the score against actual accuracy on a labelled validation set
- [[Confidence Thresholds]] — the calibrated cutoff derived from that score
- [[Confidence-Based Routing]] — routing/escalation decisions driven by calibrated confidence
- [[Stratified Random Sampling]] — auditing automated (high-confidence) output to catch hidden error patterns
- [[Progressive Summarisation Is Lossy]] — why compaction destroys transactional precision, and the persistent-facts-block mitigation
- [[First-Contact Resolution Target]] — Scenario 1's 80%+ FCR goal; escalation calibration via explicit criteria + few-shot, valid vs. invalid escalation triggers

## Sources

- [Claude Certified Architect – Foundations Exam Guide v1.1, November 2026 (official PDF, Anthropic Partner Academy)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf)
- [Claude Certification Program — Pearson VUE (December 7, 2026 update notice)](https://www.pearsonvue.com/us/en/anthropic.html)
- [Claude Certified Architect – Foundations Certification (Anthropic/Skilljar)](https://anthropic.skilljar.com/claude-certified-architect-foundations-certification/444989)
- [Claude Certified Architect (CCAR-F) Exam Guide 2026 — FlashGenius](https://flashgenius.net/blog-article/a-guide-to-the-claude-certified-architect-foundations-certification)
- [Claude Certification Guide — Free Mock Exams & Study Guides](https://claudecertificationguide.com/learn)
- [claude-architect-exam-guide — exam-preparation-guide.md (GitHub)](https://github.com/daronyondem/claude-architect-exam-guide/blob/main/exam-preparation-guide.md)
- [claude-certified-architect — community study materials (GitHub)](https://github.com/hamzafarooq/claude-certified-architect)
