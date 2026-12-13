## What it is

The `claude` command-line flags that control **non-interactive (headless) runs**, structured output, tool access, sessions and launch modes. Headless = an event-triggered job (CI pipeline, script) with no person present to answer prompts.

## Why the exam tests this

Domain **Claude Code Configuration & Workflows** (20%; official guide Domain 2, AI Cert Guides lessons 3.4 and 3.6; session flags also in 1.7). This is the lowest-scoring domain on AI Cert Guides (median first attempt 58%). Typical questions: "the CI job hangs", "how do we get machine-parseable findings", "how do we review without self-review bias", "resume vs. fork vs. fresh start".

## Headless / CI flags

| Flag | What it does |
|---|---|
| `-p` / `--print` | Non-interactive: runs the prompt, writes to stdout, exits. **Without it a CI job waits for input and hangs.** |
| `--output-format text\|json\|stream-json` | Output shape for `-p`. `json` = envelope with result text, session ID, cost/usage. |
| `--input-format text\|stream-json` | Input shape for `-p`. |
| `--json-schema '<schema>'` | Validates the final output against a JSON Schema (print mode only). With `--output-format json` the data lands in `structured_output`. **The field is absent when no valid output was produced, so check for it first.** Extract with `jq '.structured_output'`. |
| `--max-turns <n>` | Caps agentic turns, then exits. |
| `--allowedTools "<rules>"` | Tools that run **without a permission prompt**, e.g. `"Bash(git diff *)" "Read"`. |
| `--disallowedTools "<rules>"` | Deny rules. A bare tool name removes the tool from context entirely. |
| `--tools "Bash,Edit,Read"` | Restricts which built-in tools **exist**. |
| `--system-prompt` / `--system-prompt-file` | **Replace** the whole default system prompt (only for non-coding agents). |
| `--append-system-prompt` / `--append-system-prompt-file` | **Append** to the default prompt (preferred for coding-assistant roles). |
| `--model <alias\|name>` | Sets the model. |
| `--bare` | Minimal mode: skips hooks, skills, plugins, MCP servers, auto memory and CLAUDE.md; keeps Bash + file read/edit. Recommended for scripted calls. |

```bash
claude -p "Review this PR for security issues" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"findings":{"type":"array"}}}' \
  --allowedTools "Read" "Bash(git diff *)" \
  --max-turns 10 \
  | jq '.structured_output'
```

- Without `--bare`, a `-p` run **still** executes project hooks from `.claude/settings.json` and connects MCP servers from `.mcp.json`. See [[Claude Code settings.json]].
- **CLAUDE.md** is how CI runs get project context: testing standards, fixtures, review criteria, existing coverage.
- Include existing test files in context to avoid duplicate test suggestions.

## CI review patterns

- **Session isolation:** the generating session keeps its own reasoning context and is less likely to question its own decisions → run review as a **separate `claude -p` call with no shared context**.
- **Incremental review:** store prior findings, pass them to a **fresh whole-PR run**, report only new or still-unaddressed issues; don't re-report findings the developer chose not to act on (duplicate comments erode trust).
- **Batch API** (50% cheaper, up to 24 h, no latency SLA): overnight debt reports, weekly audits, nightly test generation. **Not** for blocking pre-merge checks.
- GitHub Actions (outside the guide): `anthropics/claude-code-action@v1` takes the same CLI flags via `claude_args`.

## Session flags

| Flag / command | What it does |
|---|---|
| `-c` / `--continue` | Resumes the most recent conversation in the current directory (no name needed). |
| `-r` / `--resume <name\|id>` | Resumes a specific session with full history and every tool result. Never creates a session. |
| `--name` / `-n` | Names a session at start. `/rename` names it mid-session. |
| `--fork-session` (with `--resume`) | New session from a **copy** of the history instead of appending. SDK: `fork_session: true` beside `resume`. |

## Launch modes

- `--permission-mode <mode>`: `default` (alias `manual`), `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`.
- **Plan mode**: `claude --permission-mode plan` at start, `/plan <prompt>` for one prompt, or **Shift+Tab** to toggle mid-session.
- `--add-dir <path>`: grants read/edit access to another directory; does **not** change configuration discovery.
- `--settings <file-or-json>`: one-session settings layer (see precedence in [[Claude Code settings.json]]).
- `--worktree <name>` (outside the guide): creates `.claude/worktrees/<name>/` on branch `worktree-<name>` so parallel sessions don't overwrite each other.

> [!WARNING] Exam traps
> - **CI job hangs** → add `-p`. `CLAUDE_HEADLESS=true` and `--batch` **don't exist**; redirecting stdin from `/dev/null` doesn't properly fix it.
> - **Same-session self-review ≠ independent review.** Use a separate `claude -p` call.
> - **Batch API for pre-merge checks** is wrong: no latency SLA.
> - **Suppressing repeat findings** by reviewing only the new diff or resuming the first session is wrong → fresh run + prior findings injected.
> - **`fork_session` is for comparing divergent approaches**, not for continuing one line of work (that's `--resume`).
> - **Forking doesn't fix stale context**: the fork inherits stale tool results. After files changed → fresh session + injected summary + targeted re-analysis of the changed files.
> - **Plan mode** for multi-file / multiple-valid-approach changes; **direct execution** for a single-file bug with a clear stack trace.

## Related

- [[Custom Slash Commands and Skills]]: built-in and custom `/commands`
- [[Claude Code settings.json]]: permissions, hooks, scopes
- [[Explore Subagent]]
- [[Progressive Summarisation Is Lossy]]
- [[Claude Certified Architect (Foundations)]]

## Sources

- [3.6 CI/CD Integration — AI Cert Guides](https://aicertguides.com/learn/3-claude-code-config/3-6-cicd-integration)
- [3.4 Plan Mode vs Direct Execution — AI Cert Guides](https://aicertguides.com/learn/3-claude-code-config/3-4-plan-mode-execution)
- [1.7 Session State and Resumption — AI Cert Guides](https://aicertguides.com/learn/1-agentic-architecture/1-7-session-state-resumption)
- [CLI reference — Claude Code Docs](https://code.claude.com/docs/en/cli-reference)
- [Run Claude Code programmatically (headless) — Claude Code Docs](https://code.claude.com/docs/en/headless)
