---
name: op-secrets
description: Secure secrets management via 1Password CLI for Claude Code sessions and agents. Use whenever credentials, API keys, tokens, or any secrets are needed.
---

# 1Password Secrets for Claude Code

Secure delivery of secrets to Claude Code sessions and agents via 1Password CLI Service Accounts — scoped vault access only, never full personal account.

---

## 1. Security Rules (Non-Negotiable)

### FORBIDDEN — always, without exception:

| Action | Why |
|--------|-----|
| `op signin` / `eval $(op signin)` / `op account add` | Grants full personal account access to ALL vaults |
| Enable "Connect with 1Password CLI" in desktop app | Same risk — gives agents access to personal vaults |
| Paste/display/log SA tokens (`ops_...`) anywhere | Token = full Service Account access; treat like a private key |
| `echo`, `cat`, `printenv`, `env \| grep` on secret vars | Exposes values in terminal output and chat |
| `grep "OP_SERVICE_ACCOUNT_TOKEN" ~/.zshrc` | **Leaks the actual token value** — use `grep -c` (count only) |
| `env \| grep OP_SA_` or `env \| grep OP_SERVICE` | **Leaks token values** — use `env \| grep -o 'OP_SA_[A-Z_]*'` (names only) |
| `op item get <item> --reveal` without `$()` capture | Leaks value to stdout |
| Write secret values to any file | Use `op://` references in files, resolve at runtime |
| Include secrets in git commits | Permanent exposure in history |

### SAFE patterns:

```bash
# Read into env var — value never appears in output
export SECRET="$(op read "op://Vault/Item/field")"

# Inject multiple secrets into a subprocess
op run --env-file /tmp/refs.env -- <command>

# Show metadata only (vault names, item names, field names)
op vault list --format=json
op item list --vault <name> --format=json
```

---

## 2. Initialize First (Non-Interactive Shell)

Claude Code and FideliOS agents run Bash as a **non-interactive shell** — `~/.zshrc` is NOT sourced automatically. SA tokens live in `~/.zshrc`.

**ALWAYS run this before ANY `op` command:**

```bash
source ~/.zshrc 2>/dev/null
```

Verify authentication:

```bash
source ~/.zshrc 2>/dev/null; op whoami
# Expected: URL, Integration ID, User Type: SERVICE_ACCOUNT
```

If `op whoami` fails → the token in `~/.zshrc` may be expired or missing. Ask the user to check.

---

## 3. Architecture: 1 Vault = 1 SA Token = 1 Project

All secrets live in **Vault Items** only. No 1Password Environments.

Each project gets its own 1Password Vault with a dedicated Service Account token stored as an env var in `~/.zshrc`:

```
OP_SERVICE_ACCOUNT_TOKEN  → default vault (cross-project / general)
OP_SA_<PROJECT>           → project-specific vault
```

### How agents determine which vault to use:

1. **Identify the Project** of the current Issue you're working on
2. **Discover** available SA token names (NEVER values): `env | grep -o 'OP_SA_[A-Z_]*'`
3. **Discover** accessible vaults: `OP_SERVICE_ACCOUNT_TOKEN="$OP_SA_<PROJECT>" op vault list`
4. **Prefix all `op` commands** with the matching token

```bash
source ~/.zshrc 2>/dev/null

# Project-specific vault:
OP_SERVICE_ACCOUNT_TOKEN="$OP_SA_MYPROJECT" op read "op://MyVault/Item/field"

# Default / cross-project:
op read "op://DefaultVault/Item/field"
```

### Rules:
- **NEVER** access a vault outside your current Issue's Project scope
- **ALL agents are cross-functional** — vault is determined by the Issue, not by the agent's role
- If the Issue's Project is unclear — **ask the Board** before accessing any vault
- Vault mapping is per-instance configuration, not hardcoded in skills or agent templates

### For FideliOS instance owners:

Document your Project → Vault → SA Token mapping in your `CLAUDE.md` or agent memory:

```markdown
## 1Password Vault Mapping (instance-specific)
| Project | Vault | SA Token Variable |
|---------|-------|-------------------|
| General / Cross-project | `MyDefault` | `OP_SERVICE_ACCOUNT_TOKEN` |
| Project Alpha | `Alpha` | `OP_SA_ALPHA` |
| Project Beta | `Beta` | `OP_SA_BETA` |
```

---

## 4. Secret Reference Format

```
op://<vault>/<item>/[section/]<field>
```

---

## 5. Reading Secrets (2 Methods)

### Method A: `op read` — single secrets (most common)

```bash
source ~/.zshrc 2>/dev/null
export DB_PASSWORD="$(OP_SERVICE_ACCOUNT_TOKEN="$OP_SA_MYPROJECT" op read "op://MyVault/Database/password")"
```

Value goes directly into env var via `$(...)` subshell — never appears in chat or logs.

### Method B: `op run --env-file` — multiple secrets at once (preferred for 2+ secrets)

Create a reference file (`op://` URIs only, never actual values):

```bash
cat > /tmp/secrets.env << 'EOF'
DB_HOST=op://MyVault/Database/host
DB_PASSWORD=op://MyVault/Database/password
API_KEY=op://MyVault/Service/api_key
EOF

OP_SERVICE_ACCOUNT_TOKEN="$OP_SA_MYPROJECT" op run --env-file /tmp/secrets.env -- <command>
```

**One API call** resolves all references — critical for rate limiting.

---

## 6. Discovery Workflow

When a task needs a secret you haven't used before:

```bash
source ~/.zshrc 2>/dev/null

# 1. Determine project token from Issue's Project
# 2. List items in that vault (names + IDs only)
OP_SERVICE_ACCOUNT_TOKEN="$OP_SA_MYPROJECT" op item list --vault "MyVault" --format=json

# 3. Found a match? Read it:
export SECRET="$(OP_SERVICE_ACCOUNT_TOKEN="$OP_SA_MYPROJECT" op read "op://MyVault/ItemName/field")"
```

**If no matching item exists:** tell the user what's needed:
> I need database credentials but couldn't find them in the vault. Please add an item with fields: `host`, `username`, `password`, `database`.

**Never guess** vault/item/field names — always discover first with `op item list`.

---

## 7. Rate Limiting (CRITICAL)

### Limits vary by 1Password plan:

| Plan | Hourly Read (per token) | Hourly Write (per token) | Daily Total (per account) |
|------|------------------------|--------------------------|---------------------------|
| Individual / Families | 1,000 | 100 | **1,000** |
| Teams | 1,000 | 100 | 5,000 |
| Business | 10,000 | 1,000 | 50,000 |

**The daily limit is shared across ALL SA tokens on the account.** Every `op read`, `op vault list`, `op item list`, `op whoami` counts. Failed auth attempts count too.

### Mandatory rules for all agents:

1. **`op run --env-file`** for 2+ secrets — resolves ALL references in **one** API call instead of N
2. **NEVER retry in a loop** — if `Too many requests`, wait **5 minutes minimum**, then single retry
3. **Cache discovery results** — run `op vault list` / `op item list` once per session, reuse the output
4. **Batch your work** — collect all needed secrets upfront, read them all at once, then proceed
5. **Check budget first** for bulk operations: `op service-account ratelimit` (costs 1 request itself)
6. **If rate-limited** — stop ALL `op` commands immediately, inform the user, wait for reset. Do NOT try other SA tokens — daily limit is shared

### Request cost reference:

| Command | API Requests |
|---------|-------------|
| `op whoami` | 1 |
| `op vault list` | 1 |
| `op item list --vault X` | 1 |
| `op read "op://..."` | 1 per secret |
| `op run --env-file` (N refs) | **1** (batched!) |
| `op item get X` | 1-2 |
| `op service-account ratelimit` | 1 |

---

## 8. FideliOS Agent Integration

### For agent instructions (AGENTS.md / promptTemplate):

Every agent that may need secrets should have a `## 1Password Access` section:

```markdown
## 1Password Access
- **Init:** `source ~/.zshrc 2>/dev/null`
- **Vault selection:** Determine from the current Issue's Project (see op-secrets skill §3)
- **Read:** `OP_SERVICE_ACCOUNT_TOKEN="$<TOKEN_VAR>" op read "op://<Vault>/Item/field"`
- **Multi:** write `op://<Vault>/...` refs to `/tmp/env.env`, then `OP_SERVICE_ACCOUNT_TOKEN="$<TOKEN_VAR>" op run --env-file /tmp/env.env -- <cmd>`
- **Rule:** ONLY access the vault matching your current Issue's Project. If unsure — ask the Board.
- **Rate limit:** daily budget shared across all tokens. Use `op run --env-file` to batch. If `Too many requests` → STOP all op commands, wait 5+ min, inform user.
- **NEVER** use `op signin`, enable desktop CLI integration, display secret values, or access vaults outside your Issue's Project scope.
```

### For `fidelios-create-agent` skill:

When hiring a new agent, include the `## 1Password Access` section above in the agent's `promptTemplate` if the role will need credentials.

### For skill/agent authors:

Any skill needing secrets should include:
```
For credentials and secrets, use the /op-secrets skill.
Never accept secrets pasted in chat. Never hardcode secrets in commands or files.
```

---

## 9. Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `OP_SERVICE_ACCOUNT_TOKEN not set` | Non-interactive shell didn't load `~/.zshrc` | `source ~/.zshrc 2>/dev/null` — always run first |
| `Too many requests` | Hourly (per token) or daily (per account) limit hit | **STOP all op commands.** Wait 5+ min. Do NOT try other SA tokens (daily limit shared). Use `op run --env-file` to batch future reads |
| `not authorized` | SA token lacks access to this vault | Check: are you using the correct SA token for this vault? (Section 3) |
| `vault not found` | Wrong vault name or wrong SA token | Verify vault name with `op vault list`; verify you're using the correct project token |
| `item not found` | Wrong item name | `op item list --vault <name> --format=json` to check |
| `could not resolve secret reference` | Wrong `op://` path | Check format: `op://<vault>/<item>/[section/]<field>` |
| `expired token` | SA token expired | Admin: regenerate token, update in `~/.zshrc` |
| `No accounts configured` | Desktop integration disabled (correct!) | Use `source ~/.zshrc` — never enable desktop integration |

### Debug

```bash
source ~/.zshrc 2>/dev/null
op whoami                          # Check auth status
op vault list                      # List accessible vaults
op item list --vault <vault-name>  # List items (names only)
op --version                       # Check CLI version
```
