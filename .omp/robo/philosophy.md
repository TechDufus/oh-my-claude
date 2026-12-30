Enhance Claude Code without replacing its built-ins. Keep specialized agents on `model: inherit` and use `Agent(...)` in new guidance.

- Only `plugins/oh-my-claude/` ships in the plugin cache. Keep runtime paths inside it; put workflow guidance in `skills/oh-my-claude-runtime/SKILL.md`, not plugin-root `CLAUDE.md`.
- Register skill directories in both manifests. Let Claude Code discover `hooks/hooks.json`, agents, commands and `.mcp.json` automatically.
- Keep hooks portable across macOS, Linux and Windows. Use PEP 723 dependencies per script, stdlib-only `hook_utils.py`, `@hook_main`, JSON on stdout and diagnostics on stderr.
