---
"@herdctl/core": patch
---

Raise the `@anthropic-ai/claude-agent-sdk` floor to `^0.3.352` (current npm `latest`, bundling Claude Code 2.1.352), and pin the Docker runtime image to the same versions.

`^0.3.325` already let a fresh install resolve 0.3.352, so consumers could be running a version herdctl's CI had never tested. Raising the floor means what CI tests is what consumers get.

**Docker runtime image:** the `Dockerfile` installed `@anthropic-ai/claude-code` and the SDK without a version. The image only rebuilds when the `Dockerfile` changes, and the build reuses cached layers, so `herdctl/runtime:latest` was stuck on **Claude Code 2.1.47 / SDK 0.2.47** from February 2026. That is too old for any model released since. Both are now pinned via `CLAUDE_CODE_VERSION` / `CLAUDE_AGENT_SDK_VERSION` build args (2.1.352 / 0.3.352). Bumping them changes the `Dockerfile`, which triggers a fresh image build.

No code changes were needed: herdctl uses none of the APIs changed across 0.3.326–0.3.352 in an incompatible way. Behaviour changes worth knowing about if you configure permissions or MCP yourself:

- **0.3.347 (breaking upstream):** in `acceptEdits` (herdctl's default `permission_mode`) and for read-only commands, Bash commands containing `$`, brackets, comments, assignments, newlines or non-ASCII letters now go to the permission check instead of being auto-approved. With no callback they are denied. An agent whose `allowed_tools` includes `Bash` is unaffected.
- **0.3.340:** `acceptEdits` no longer auto-approves `mv`. Same remedy: allow `Bash` or `Bash(mv *)`.
- **0.3.334:** Claude Code is rolling out a default auto-compact threshold near **400K tokens** on 1M-context models. To keep the full 1M window, set `autoCompactWindow` under `modelSettings`.
- **0.3.333:** `mcpServers` are now sent in the initialize request rather than on Claude Code's command line by default, so MCP server config (including any `env`) no longer appears in the process's argv on the SDK runtime.
- **0.3.327:** `createSdkMcpServer()` servers listed under a *subagent's* `mcpServers` are ignored with a warning. herdctl's injected servers go to the top-level `mcpServers` and are unaffected.
