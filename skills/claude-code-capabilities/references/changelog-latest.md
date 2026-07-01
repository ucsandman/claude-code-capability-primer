# Claude Code — Recent Changes

> **Refresh with:** `bash scripts/update-docs.sh` (fetches the live changelog + doc pages into `references/cache/`).
> **Generated for:** July 1, 2026. Current version: 2.1.197.

---

## Headline: Two new models (v2.1.169–v2.1.197)

### **Claude Sonnet 5** (`claude-sonnet-5`) — new, requires v2.1.197+
- Now the **default model** in Claude Code for **Pro, Team Standard, and Enterprise subscription seats** (Opus 4.8 stays default for Max, Team Premium, Enterprise pay-as-you-go, and the Anthropic API).
- **Native 1M-token context** on the Anthropic API — always on, no `[1m]` suffix, no usage credits, no 200K variant. Auto-compacts near ~967K (`CLAUDE_CODE_AUTO_COMPACT_WINDOW`). Behind an LLM gateway or with `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`, budgeted at 200K.
- Effort levels `low`–`max`, default `high`. Adaptive reasoning always on.
- Pricing $3/$15 per MTok; **introductory $2/$10 through Aug 31, 2026**.
- On the Anthropic API the `sonnet` alias now resolves to Sonnet 5.

### **Claude Fable 5** (`claude-fable-5`) — new, requires v2.1.170+
- Anthropic's most capable model in Claude Code; suited to tasks larger than a single sitting (long autonomous sessions, root-cause debugging, architecture). Effort `low`–`max`, default `high`. Pricing $10/$50; 1M context.
- Aliases: `fable` selects it; `best` now resolves to Fable 5 where your org has access, otherwise the latest Opus. **Never a default** — pick it explicitly.
- Requests its cybersecurity/biology safety classifiers flag trigger **automatic fallback to the default Opus model** (a notice shows in the transcript). Toggle "switch models when a message is flagged" via `/config`.

---

## Other capability changes

### **Models & effort**
- **Fallback chain**: `fallbackModel` (settings array) / `--fallback-model sonnet,haiku` try backups in order on overload/unavailability; capped at 3, current turn only.
- **Org default models** (v2.1.196): admins set an org-wide default, shown as "Org default"/"Role default" in `/model`. Org model restrictions enforced server-side (v2.1.187+).
- **Deprecation warning** now also covers a `model` set in agent frontmatter and prints to stderr in `-p` mode.

### **Settings from the prompt**
- **`/config [key=value ...]`** (v2.1.181): set any setting inline, e.g. `/config thinking=false`; named shorthand keys from v2.1.182 (`/config theme=dark`, `/config model=sonnet`). Works in `-p` and Remote Control. `/config --help` lists every settable key. Alias `/settings`.

### **MCP**
- **`claude mcp login <name>` / `claude mcp logout <name>`** (v2.1.186): run a server's OAuth flow (or clear creds) from the shell without the `/mcp` panel. `--no-browser` forces the paste-the-URL prompt over SSH/headless (v2.1.191).
- Startup notice when MCP servers need authentication, pointing at `/mcp`.

### **Auto mode & safety**
- **`autoMode.classifyAllShell`** (v2.1.193): route all Bash/PowerShell through the auto-mode classifier, not just arbitrary-code-execution patterns.
- Auto mode now blocks destructive git (`git reset --hard`, `git clean -fd`, `git stash drop`), `git commit --amend` on commits it didn't make, and `terraform/pulumi/cdk destroy` you didn't ask for (v2.1.183).
- **`sandbox.credentials`** (v2.1.187): block sandboxed commands from reading credential files and secret env vars.

### **Bash mode**
- `!` bash commands now trigger Claude to respond to the output automatically; set `"respondToBashCommands": false` for the previous context-only behavior (v2.1.186). Live file-path autocomplete added to bash mode (v2.1.193).

### **Reliability & telemetry**
- **Streaming idle watchdog** on by default for all providers — aborts and retries after 5 min with no stream events. Disable with `CLAUDE_ENABLE_STREAM_WATCHDOG=0` (v2.1.196).
- **`claude_code.assistant_response`** OpenTelemetry log event carries model response text; redacted unless `OTEL_LOG_ASSISTANT_RESPONSES=1` (falls back to `OTEL_LOG_USER_PROMPTS` when unset) (v2.1.193).
- `/rewind` can now resume a conversation from before `/clear` was run (v2.1.191).
- Background sessions/agents survive the process being stopped, restarted, or updated; killed workers auto-resume.

---

## Effort Level Tiers

| Level     | Notes |
|-----------|-------|
| `low`     | Short, scoped, latency-sensitive, not intelligence-sensitive |
| `medium`  | Cost-sensitive work trading some intelligence |
| `high`    | Default on Fable 5, Sonnet 5, Opus 4.8, Opus 4.6, Sonnet 4.6 |
| `xhigh`   | Deeper reasoning, higher cost. Default on Opus 4.7. Not supported on Opus 4.6 / Sonnet 4.6 (falls back to `high`) |
| `max`     | Session-only; deepest, unbounded tokens; can overthink |

**Note**: `ultracode` is NOT an effort level — it's a Claude Code setting that sends `xhigh` + orchestrates dynamic workflows. Session-only; via `/effort ultracode` or `"ultracode": true`.

---

## CLI & Settings Quick Ref

```bash
# Models
/model sonnet                  # Sonnet 5 (native 1M context)
/model fable                   # Fable 5 (hardest/longest tasks)
claude --fallback-model sonnet,haiku

# Settings from the prompt
/config thinking=false
/config model=sonnet
/config --help                 # list settable keys

# MCP auth from the shell
claude mcp login sentry
claude mcp login sentry --no-browser
claude mcp logout sentry
```

---

**Sources (verified against live docs, 2026-07-01):**
- [Model configuration](https://code.claude.com/docs/en/model-config)
- [Models overview](https://platform.claude.com/docs/en/about-claude/models/overview)
- [Commands reference](https://code.claude.com/docs/en/commands)
- [MCP](https://code.claude.com/docs/en/mcp)
- [Claude Code Changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
