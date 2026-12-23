---
"@herdctl/core": patch
---

Raise the `@anthropic-ai/claude-agent-sdk` floor to `^0.3.357` (current npm `latest`, bundling Claude Code 2.1.357), and pin the Docker runtime image to the same versions.

This is the release that brings in **Claude Opus 5.6** (`claude-opus-5-6`) and **Claude Sonnet 5.6** (`claude-sonnet-5-6`), launched 2026-12-21 and first supported in Claude Code 2.1.354. The API gates new models on the client's Claude Code version, and the SDK runtime runs the SDK's bundled binary, so consumers need this floor to run either model.

No code changes were needed: herdctl uses none of the APIs changed across 0.3.353–0.3.357 in an incompatible way. Behaviour changes worth knowing about:

- **Opus 5.6 and Sonnet 5.6 default to `medium` effort**, and thinking is always on. Sonnet 5.6 returns an error if thinking is set to `disabled` or `between_tools`.
- **0.3.354:** `persistSession: false` now removes a background task's `output_file` when Claude Code exits normally. Fixed prompt-cache misses across restarts caused by a system-prompt hint that came and went.
- **0.3.353:** fixed `result` being empty when a reply switched to a fallback model partway through.
