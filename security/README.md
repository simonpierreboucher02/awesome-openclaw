# OpenClaw Security

[← Back to main list](../README.md)

> 🛑 **OpenClaw is an AI with hands.** It reads and writes your files, runs shell commands, and moves data between apps. Security is not optional.

## Official documentation

- [Security (Gateway)](https://docs.openclaw.ai/gateway/security) — sandbox modes, scopes, allow/deny lists, channel access.
- [Secrets management](https://docs.openclaw.ai/gateway/secrets) — `${VAR_NAME}` references; never hardcode keys.

## Core controls

### Sandbox modes
| Mode | Isolation |
|---|---|
| `off` | No restrictions — only for trusted internal agents. |
| `basic` | Restricted shell, limited environment variables. |
| `strict` | Full isolation: filesystem restrictions, no network, minimal syscalls. |

### Scope
`agent` vs `tree` — determines whether **sub-agents inherit** the parent's sandbox. Use `tree` to contain spawned agents.

### Least privilege
- Per-agent **tool allow/deny lists**.
- **Channel access controls** — limit who can talk to which agent.
- **Pairing** (`openclaw pairing`) for DM security.

### Secrets
- Reference via `${VAR_NAME}`; store in a secrets manager or `.env`.
- ⚠️ **Design risk:** API keys have historically lived in a single plaintext file readable by every skill. Isolate secrets and minimize per-skill scope.

## Audit

```bash
openclaw security audit --fix
```

Run after **every** config change or new skill install.

## Incidents to learn from

### ClawHavoc (Jan 2026)
Hundreds of malicious ClawHub skills were discovered — Atomic Stealer payloads harvesting API keys, injected keyloggers, and malicious writes to `MEMORY.md` / `SOUL.md` for cross-session persistence. **Result:** automated VirusTotal scan badges were added to the registry. **Lesson:** always vet a skill (and what it writes) before installing.

### Plaintext credential exposure
Because all skills could read the same key file, a single malicious skill could exfiltrate every credential. Mitigate with strict sandboxing and scoped secrets.

## Hardening guides

| Guide | Source |
|---|---|
| Five-step securing guide | [Auth0](https://auth0.com/blog/five-step-guide-securing-moltbot-ai-agent/) |
| The credential problem | [Auth0](https://auth0.com/blog/openclaw-credential-problem/) |
| Architecture & hardening | [Nebius](https://nebius.com/blog/posts/openclaw-security) |
| Security & sandboxing concepts | [Stanza](https://www.stanza.dev/concepts/openclaw-security-sandboxing) |
| Permissions/sandbox settings | [getopenclaw.ai](https://www.getopenclaw.ai/en/help/permissions-sandbox-security) |
| Audit checklist (`--fix`) | [SafePasswordGenerator](https://safepasswordgenerator.net/blog/openclaw-security-audit-checklist/) |
| Why sandboxing is non-negotiable | [VibeAudits](https://vibeaudits.com/blog/securing-your-openclaw-instance-why-sandboxing-is-non-negotiable) |
| Security guide 2026 | [Contabo](https://contabo.com/blog/openclaw-security-guide-2026/) |

## Hardening checklist

- [ ] Default to `strict` or `basic` sandbox; reserve `off` for fully trusted agents.
- [ ] Use `tree` scope so sub-agents inherit restrictions.
- [ ] Per-agent tool allow-lists; deny `exec` where not needed.
- [ ] Restrict channel access and require pairing for DMs.
- [ ] Keep secrets out of the plaintext key file where possible; scope per skill.
- [ ] Only install skills with VirusTotal badges; review `MEMORY.md`/`SOUL.md` writes.
- [ ] Run `openclaw security audit --fix` after every change.
- [ ] On public hosts, lock down the Docker `DOCKER-USER` firewall chain.
