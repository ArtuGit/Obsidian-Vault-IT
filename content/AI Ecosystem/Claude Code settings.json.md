## What it is

`settings.json` is Claude Code's JSON configuration. It controls what Claude Code **enforces**: which tools run without asking (permissions), which hooks fire, environment variables, the default model, and UI options. It doesn't hold instructions for Claude; those go in `CLAUDE.md`.

## Why the exam tests this

Domain **Claude Code Configuration & Workflows** (20%; official guide Domain 2, AI Cert Guides lesson set 3). The domain summary is "manage settings, hooks, permissions". The tested skill is judgment about **where a configuration belongs**: team vs personal scope, settings vs `CLAUDE.md` vs `.mcp.json`.

## Scopes: same keys, different files

| Scope | File | Applies to | In git? |
|---|---|---|---|
| **Managed** | `managed-settings.json`, MDM policy, or server-managed (claude.ai admin console) | Everyone the org deploys it to | Deployed by admins |
| **Shared project** | `.claude/settings.json` | Everyone in the repo | ✅ Commit it |
| **Project local** | `.claude/settings.local.json` | Only you, this repo | ❌ Claude Code adds it to git excludes when it creates the file |
| **User** | `~/.claude/settings.json` | Only you, every project | N/A |

- Managed file paths: macOS `/Library/Application Support/ClaudeCode/managed-settings.json` · Linux/WSL `/etc/claude-code/managed-settings.json` · Windows `C:\ProgramData\ClaudeCode\managed-settings.json`.
- `~/.claude.json` is a **separate** file that Claude Code writes for itself: account details, user-level MCP servers, per-project state such as trust decisions, and global `/config` options.
- "Yes, and don't ask again" on a permission prompt saves an `allow` rule to `.claude/settings.local.json`.

### Same pattern, different files

| Feature | User | Project (shared) | Local |
|---|---|---|---|
| Settings | `~/.claude/settings.json` | `.claude/settings.json` | `.claude/settings.local.json` |
| MCP servers | `~/.claude.json` | **`.mcp.json`** | `~/.claude.json` (per project) |
| CLAUDE.md | `~/.claude/CLAUDE.md` | `CLAUDE.md` or `.claude/CLAUDE.md` | `CLAUDE.local.md` |
| Subagents | `~/.claude/agents/` | `.claude/agents/` | — |

## Precedence (highest first)

1. **Managed**: nothing in user files or `--settings` overrides it
2. **Command line** `--settings <file-or-json>`: one session only
3. **Project local** `.claude/settings.local.json`
4. **Shared project** `.claude/settings.json`
5. **User** `~/.claude/settings.json`

- **Single values** (such as `model`): the highest level wins.
- **Lists** (such as `permissions.allow`): **merged** across all files, not replaced.
- Environment variables aren't a level in this stack. Each variable/key pair has its own rule; for example, an exported `ANTHROPIC_MODEL` overrides `model`.
- A few security keys honor a **stricter** value from a lower scope, even over managed settings. Example: `disableClaudeAiConnectors: true`.

## Main keys

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": ["Bash(npm run lint)", "Bash(npm run test *)"],
    "ask":   ["Bash(git push *)"],
    "deny":  ["Read(./.env)", "Read(./.env.*)", "Bash(curl *)"],
    "defaultMode": "default",
    "additionalDirectories": ["../shared-lib"]
  },
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "./scripts/check-cmd.sh" }] }
    ]
  },
  "env": { "NODE_ENV": "development" },
  "model": "claude-opus-5-5"
}
```

- **`permissions`**: rules have the form `Tool` or `Tool(pattern)`, for example `Bash(...)`, `Read(...)`, `Edit(...)` or `mcp__server__tool`.
  - **Evaluation order: deny → ask → allow, first match wins.** Specificity doesn't change the order.
  - Across scopes, a deny in *any* file blocks an allow in any other file.
  - `defaultMode`: `default` (Manual), `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`.
  - Lock-down: `permissions.disableBypassPermissionsMode` / `permissions.disableAutoMode` = `"disable"`, most useful in managed settings.
- **`hooks`**: shell commands that Claude Code (not the model) runs on events such as `PreToolUse`, `PostToolUse` and `SessionStart`. A hook exiting with code 2 blocks the call even if an allow rule matches. A hook returning "allow" does **not** bypass deny/ask rules. See [[Harness]].
- **`env`**: session environment variables. It's an ordinary key and follows normal precedence.
- **Others**: `model`, `statusLine`, `outputStyle`, `disableAllHooks`, `enabledPlugins`, and more.

**Commands:** `/config` (common options) · `/permissions` (every rule and the file it came from) · `/status` (which settings sources loaded) · `claude doctor` (rejected entries). Most edits take effect without a restart because Claude Code watches the files.

> [!WARNING] Exam traps
> - **CLAUDE.md guides; settings enforce.** Claude Code enforces permission rules, not the model. "Never read .env" in CLAUDE.md blocks nothing; use a `deny` rule or a PreToolUse hook.
> - **Team vs personal scope.** Config the whole team needs goes in `.claude/settings.json`, committed. "A teammate doesn't get the hook or permission" means it sits in user or local scope.
> - **MCP servers don't go in settings.json.** Team servers go in `.mcp.json` (committed); personal ones go in `~/.claude.json`.
> - **Deny always wins**, across scopes and over a hook's "allow".
> - **Org-wide, non-overridable** → managed settings.

> [!note] Newer detail, unlikely to be tested
> Committed `allow` rules, `additionalDirectories` and most `env` values apply only after each teammate trusts the folder. `deny` and `ask` rules apply straight away.

## Related

- [[Harness]]: hooks as a harness mechanism
- [[Explore Subagent]]: subagent definitions use the same user/project scope pattern
- [[Claude Code CLI Flags (Headless & CI)]]: `--settings`, `--allowedTools`, `--permission-mode` and other per-run overrides
- [[Custom Slash Commands and Skills]]: same scope pattern for skills and commands
- [[Claude Certified Architect (Foundations)]]

## Sources

- aicertguides.com: none of the [Domain 3 lessons](https://aicertguides.com/learn/3-claude-code-config) covers settings.json itself; the domain summary only says "manage settings, hooks, permissions" (checked 2026-12-13)
- [Settings files and precedence — Claude Code Docs](https://code.claude.com/docs/en/settings)
- [Configure permissions — Claude Code Docs](https://code.claude.com/docs/en/permissions)
- [All settings (reference) — Claude Code Docs](https://code.claude.com/docs/en/settings-reference)
