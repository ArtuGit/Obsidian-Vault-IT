## What it is

**Slash commands** are `/name` shortcuts typed in a Claude Code session. Some are **built in** (`/memory`, `/compact`, `/plan`…); **custom** ones are defined as skills (`SKILL.md`) or as flat command files. A skill is an on-demand workflow: its description is always in context, its full body loads only when invoked by `/name` or when Claude matches the description to the request.

## Why the exam tests this

Domain **Claude Code Configuration & Workflows** (20%; official guide Domain 2, AI Cert Guides lessons 3.1, 3.2, 5.4). Tested judgment: **where a command lives** (team vs personal), **which frontmatter** solves the problem, and **skill vs CLAUDE.md vs `.claude/rules/`**.

## Built-in commands worth knowing

| Command                              | What it does                                                                                                              | Exam note                                                                                                    |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `/memory`                            | Lists CLAUDE.md, CLAUDE.local.md and auto-memory locations; opens them in your editor.                                    | **Exam guide v1.0 names `/memory` as the "which files are loaded" diagnostic** → answer `/memory`.           |
| `/context`                           | Shows what loaded at launch (under *Memory files*).                                                                       | What current docs use for verification. Use it in real life, not as the exam answer.                         |
| `/compact [what to keep]`            | Summarises the conversation to free context, e.g. `/compact keep the OrderRepository findings and the refund call chain`. | Use **proactively**, not only at the limit. Omitted details are lost → save them to a scratchpad file first. |
| `/plan <prompt>`                     | Runs that one prompt in plan mode (Shift+Tab toggles).                                                                    | See [[Claude Code CLI Flags (Headless & CI)]].                                                               |
| `/rename`                            | Names the current session (resume it later with `--resume <name>`).                                                       |                                                                                                              |
| `/config`, `/permissions`, `/status` | Settings, rules and loaded sources.                                                                                       | See [[Claude Code settings.json]].                                                                           |

- `/memory` and `/context` **load nothing**; they only show what's loaded. Files load by their position in the hierarchy.
- After `/compact`, the project-root CLAUDE.md reloads in full; nested CLAUDE.md and path-scoped rules reload only when a matching file is read again; instructions given only in chat may be lost.
- `@path/to/file.md` on its own line inside CLAUDE.md inlines that file. It's **not** a slash command and there's **no `@import` keyword**.

## Custom commands: where they live

| Scope | Skill (canonical) | Command (alias, still works) |
|---|---|---|
| **Project** (shared via git) | `.claude/skills/<name>/SKILL.md` | `.claude/commands/<name>.md` |
| **User** (personal, all projects) | `~/.claude/skills/<name>/SKILL.md` | `~/.claude/commands/<name>.md` |

- Both forms create the same `/name` command.
- A **flat `.md` directly in `.claude/skills/` creates nothing**: a skill needs its own directory with `SKILL.md`. Supporting files sit beside `SKILL.md`.
- Skill and command with the same name → **skill wins**. A personal skill with the same name as a team skill overrides it for its creator only.

## Frontmatter

YAML between `---` lines at the top. Command files accept the same fields as skills except `name` and `paths`.

```markdown
---
description: Brainstorm options for a feature without cluttering the main chat
context: fork
allowed-tools: Read, Grep, Glob
argument-hint: [feature-name]
---
Brainstorm implementation approaches for $ARGUMENTS ...
```

| Field | Meaning |
|---|---|
| `description` | Recommended. Claude uses it to decide whether the skill matches a request (fallback: first non-empty body line). |
| `context: fork` | Runs in an **isolated sub-agent**: verbose output stays out of the main conversation. For codebase analysis, brainstorming, noisy exploration. |
| `allowed-tools` | ⚠️ **Exam guide: restricts tool access.** Current Claude Code: pre-approves the listed tools (no prompt) and restricts nothing. **Answer per the guide.** |
| `argument-hint` | ⚠️ **Exam guide: prompts for required parameters when none are given.** Current docs: autocomplete hint only. **Answer per the guide.** |
| `disable-model-invocation: true` | Only explicit `/name` invocation; Claude won't auto-trigger it. |
| `disallowed-tools` | Removes tools while the skill is active (with permission deny rules, the real security boundary). |
| `paths` | Skills only: auto-loads when matching files are worked on. |
| Others | `model`, `effort`, `when_to_use`. |

**Arguments** (official docs; not on AI Cert Guides): `$ARGUMENTS` = everything typed after the command; `$ARGUMENTS[0]` or `$0`, `$1`… = 0-based positions with shell-style quoting; `arguments: [issue, branch]` in frontmatter gives `$issue`, `$branch`. If no placeholder is used, Claude Code appends `ARGUMENTS: <value>` to the skill content.

## Skill vs CLAUDE.md vs rules

| Put it in… | When |
|---|---|
| **CLAUDE.md** | Always-on universal standards (e.g. API naming conventions). Project file shared; `~/.claude/CLAUDE.md` personal. |
| **`.claude/rules/`** with `paths:` globs | Conventions for specific file types spread across directories (e.g. `["**/*.test.ts"]`). Loads alongside matching files and stays loaded. |
| **Skill / command** | Task-specific procedures invoked on demand. |

> [!WARNING] Exam traps
> - **Flat `.md` in `.claude/skills/`** and expecting a command.
> - **Team command in a user-scoped path** (`~/.claude/...`): teammates won't get it → put it in `.claude/` and commit.
> - **Expecting skills to give always-on guidance** like CLAUDE.md.
> - **Running a verbose analysis skill inline** instead of with `context: fork`.
> - **Task-specific workflows in CLAUDE.md** (wastes tokens every session) → skill.
> - **Answering `/context`** for the "which memory files are loaded" question → the guide's answer is `/memory`.
> - **`/compact` only at the context limit** → use it proactively.

> [!example] Classic question
> Team wants `/review` shared with everyone who clones the repo; one developer wants a personal `/brainstorm` with verbose output that doesn't clutter the conversation.
> **Answer:** `/review` in `.claude/commands/` (project) + `/brainstorm` as `~/.claude/skills/brainstorm/SKILL.md` with `context: fork`.

## Related

- [[Claude Code CLI Flags (Headless & CI)]]
- [[Claude Code settings.json]]
- [[Explore Subagent]]: same isolated-context idea as `context: fork`
- [[Progressive Summarisation Is Lossy]]: why `/compact` loses detail
- [[Claude Certified Architect (Foundations)]]

## Sources

- [3.2 Custom Slash Commands and Skills — AI Cert Guides](https://aicertguides.com/learn/3-claude-code-config/3-2-slash-commands-skills)
- [3.1 CLAUDE.md Hierarchy, Scoping, and Modular Organisation — AI Cert Guides](https://aicertguides.com/learn/3-claude-code-config/3-1-claude-md-hierarchy)
- [3.3 Path-Specific Rules — AI Cert Guides](https://aicertguides.com/learn/3-claude-code-config/3-3-path-specific-rules)
- [5.4 Codebase Exploration & Context Degradation — AI Cert Guides](https://aicertguides.com/learn/5-context-management/5-4-codebase-exploration)
- [Extend Claude with skills — Claude Code Docs](https://code.claude.com/docs/en/skills)
