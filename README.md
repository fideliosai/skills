# FideliOS Skills

Official skills for [FideliOS](https://github.com/fideliosai/fidelios) — AI Agent Orchestration Platform.

## Available Skills

| Skill | Description |
|-------|-------------|
| [op-secrets](./op-secrets/) | Secure secrets management via 1Password CLI. Vault isolation, rate limiting, agent access control. |

## Installation

Clone this repo and copy the skill folder into your Claude Code skills directory:

```bash
git clone https://github.com/fideliosai/skills.git /tmp/fidelios-skills
cp -r /tmp/fidelios-skills/op-secrets ~/.claude/skills/op-secrets
```

Or clone directly into skills:

```bash
git clone https://github.com/fideliosai/skills.git ~/.claude/skills/fidelios-skills
# Then symlink or copy the skills you need:
ln -s ~/.claude/skills/fidelios-skills/op-secrets ~/.claude/skills/op-secrets
```

## Requirements

Skills are designed for [Claude Code](https://claude.com/claude-code) agents running inside FideliOS, but work standalone with any Claude Code session.

Individual skill prerequisites (e.g., `op-secrets` requires [1Password CLI](https://developer.1password.com/docs/cli/get-started/)) are documented in each skill's `SKILL.md`.
