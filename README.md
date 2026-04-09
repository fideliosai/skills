# FideliOS Skills

Official skills for [FideliOS](https://github.com/fideliosai/fidelios) — AI Agent Orchestration Platform.

## Available Skills

| Skill | Description |
|-------|-------------|
| [op-secrets](./op-secrets/) | Secure secrets management via 1Password CLI. Vault isolation, rate limiting, agent access control. |

## Installation

```bash
# Install a skill into Claude Code
npx ctx7@latest skills install /fideliosai/skills op-secrets
```

Or manually: copy the skill folder into `~/.claude/skills/`.

## Requirements

Skills are designed for [Claude Code](https://claude.com/claude-code) agents running inside FideliOS, but work standalone with any Claude Code session.

Individual skill prerequisites (e.g., `op-secrets` requires 1Password CLI) are documented in each skill's `SKILL.md`.
