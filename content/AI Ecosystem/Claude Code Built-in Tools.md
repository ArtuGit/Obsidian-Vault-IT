## What it is

Claude Code's six **built-in tools** for working on a codebase: **Read, Write, Edit, Bash, Grep, Glob**. On the CCA-F this is official guide **Task 2.5: "Select and apply built-in tools (Read, Write, Edit, Bash, Grep, Glob)"** (AI Cert Guides lesson 2.5, Tool Design & MCP Integration).

## Why the exam tests this

The questions are about choosing the **right tool for the job** and the **order to use them in**: search by content or by path, edit or rewrite, explore step by step or read everything. The wrong answers are usually tools that *could* work but aren't purpose-built for the job, or that waste context.

## The six tools

| Tool | What it does | Use it for | Not for |
|---|---|---|---|
| **Read** | Loads a file's full contents into context | Files already identified as relevant | Bulk-reading "just in case": every read costs context tokens |
| **Write** | Saves a complete file (create or overwrite) | Whole-file rewrites; **fallback** when Edit can't target the change | Small targeted changes (that's Edit) |
| **Edit** | Replaces an exact text match (`old_string` → `new_string`) | **Default for modifications**: touches only the target text | Anchors that match more than once: Edit fails |
| **Bash** | Runs shell commands | Builds, tests, git, scripts | — (covered lightly on the exam) |
| **Grep** | Searches **file contents** | Function callers, imports, error messages, assignments | Finding files by name |
| **Glob** | Matches **file paths** by pattern (`**/*.test.ts`, `src/**/*.ts`) | Test files, config files, all files of a type | Finding what's *inside* files |

## Decision rules

- **Text inside files → Grep. Files by name/extension → Glob.**
- **Changing a file → Edit first.** Read + Write only when Edit can't do it.
- **Exploring a codebase → incremental.** Grep for an entry point → Read the relevant file(s) → Grep again for the new names you discovered → Read only what each step justifies.

## Worked patterns

- **Tracing through wrappers / barrel files:** Grep finds the definition → Read the defining module and its barrel (`index.ts`) → spot a re-export under a new name → Grep for **that** name too. Consumers that import the alias never contain the original name, so one Grep misses them.
- **Finding callers and their tests:** Grep the function name (callers) → Glob sibling test files by naming convention (e.g. `**/*.test.ts`) → Grep again for wrapper names to catch tests that reach the function indirectly.

> [!WARNING] Exam traps
> - **Glob to find function callers**: Glob only sees paths → Grep.
> - **Grep for path patterns**: Glob is the purpose-built tool.
> - **Reading all source files up front** before knowing what's relevant → incremental Grep → Read.
> - **Defaulting to Read + Write** instead of trying Edit first.
> - **Widening `old_string` / `replace_all`** when the anchor can't be made unique, or when only one of several occurrences should change.

> [!WARNING] Exam guide vs current Claude Code
> - **Non-unique Edit anchor:** the exam guide names **Read + Write** as the fallback → **answer Read + Write**. Current docs also allow widening `old_string` until it's unique, or `replace_all` when every occurrence should change. Use those in real work.
> - **Grep/Glob availability:** the current tools reference says Claude Code on macOS, Linux and WSL leaves Grep and Glob out of the default tool set and searches through Bash instead. **For the exam, treat Grep and Glob as built-in tools.**

> [!example] Classic question
> You need every call site of `calculateRefund()` and the tests that cover it. → **Grep** `calculateRefund` for callers, **Glob** `**/*.test.ts` (or the repo's convention) for test files, **Grep** again for any wrapper/alias names found while reading. Not Glob for callers; not Read on every file.

## Related

- [[Claude Certified Architect (Foundations)]]
- [[Explore Subagent]]: the read-only subagent built around Read / Grep / Glob
- [[Custom Slash Commands and Skills]]: `allowed-tools: Read, Grep, Glob`
- [[Claude Code CLI Flags (Headless & CI)]]: `--tools` restricts which built-in tools exist
- [[Claude Code settings.json]]: permission rules per tool

## Sources

- [2.5 Built-in Tools — AI Cert Guides](https://aicertguides.com/learn/2-tool-design-mcp/2-5-built-in-tools) (checked 2026-12-14)
- [Domain 2 Tool Design & MCP Integration — AI Cert Guides](https://aicertguides.com/learn/2-tool-design-mcp)
- [Claude Certified Architect – Foundations Exam Guide v1.1 (official PDF)](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946250/Claude_Certified_Architect_-_Foundations_Exam_Guide.pdf)
