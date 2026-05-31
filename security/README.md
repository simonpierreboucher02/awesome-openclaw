# OpenClaw Security

[← Back to main list](../README.md)

> 🛑 **OpenClaw is an AI with hands.** It reads and writes your files, runs shell commands, and moves data between apps. Security is not optional.

> **Sources:** [Security (docs)](https://docs.openclaw.ai/gateway/security), [Secrets management (docs)](https://docs.openclaw.ai/gateway/secrets), [Auth0](https://auth0.com/blog/five-step-guide-securing-moltbot-ai-agent/), [Nebius](https://nebius.com/blog/posts/openclaw-security), [Stanza](https://www.stanza.dev/concepts/openclaw-security-sandboxing).

## Contents

- [Threat model](#threat-model)
- [Defense-in-depth](#defense-in-depth-the-policy-chain)
- [Sandbox modes](#sandbox-modes)
- [Choosing a sandbox](#choosing-a-sandbox-decision-tree)
- [Secrets](#secrets)
- [ClawHavoc attack chain](#clawhavoc-attack-chain-jan-2026)
- [Audit](#audit)
- [Hardening guides](#hardening-guides)
- [Hardening checklist](#hardening-checklist)

## Threat model

```mermaid
graph TD
    subgraph Attackers["Attack surfaces"]
      MAL["Malicious skill / MCP server"]
      PROMPT["Prompt injection via content"]
      NET["Network-exposed Gateway/Canvas"]
      GRP["Untrusted group/channel members"]
    end
    subgraph Assets["What they're after"]
      KEYS["API keys (plaintext file)"]
      FILES["Your files (read/write)"]
      EXEC["Shell execution"]
      MEM["MEMORY.md / SOUL.md persistence"]
    end
    MAL --> KEYS
    MAL --> MEM
    PROMPT --> EXEC
    PROMPT --> FILES
    NET --> EXEC
    GRP --> FILES
```

## Defense-in-depth (the policy chain)

Every request passes through layered controls before a tool runs.

```mermaid
flowchart TD
    R["Incoming request"] --> CA["Channel access control<br/>(who can talk to which agent)"]
    CA --> PAIR["Pairing / DM security"]
    PAIR --> ALLOW["Per-agent tool allow / deny"]
    ALLOW --> SB{"Sandbox mode"}
    SB --> SCOPE{"Scope: agent vs tree"}
    SCOPE --> SEC["Secrets via \${VAR_NAME}"]
    SEC --> EXECT["Tool executes"]
```

## Sandbox modes

| Mode | Isolation | Use for |
|---|---|---|
| `off` | No restrictions | Trusted internal agents only. |
| `basic` | Restricted shell, limited environment variables | Most day-to-day agents. |
| `strict` | Filesystem-restricted, **no network**, minimal syscalls | Untrusted skills / risky tasks. |

**Scope** (`agent` vs `tree`) controls whether **sub-agents inherit** the sandbox — use `tree` to contain spawned agents.

## Choosing a sandbox (decision tree)

```mermaid
flowchart TD
    Q1{"Untrusted skill or<br/>external content?"} -- yes --> STRICT["strict + scope: tree"]
    Q1 -- no --> Q2{"Needs network or<br/>broad FS access?"}
    Q2 -- yes --> BASIC["basic + tight allow-list"]
    Q2 -- no --> Q3{"Fully trusted internal?"}
    Q3 -- yes --> OFF["off (only if necessary)"]
    Q3 -- no --> BASIC
```

## Secrets

- Reference via `${VAR_NAME}`; store in a secrets manager or `.env`. **Never hardcode.**
- ⚠️ **Design risk:** API keys have historically lived in a **single plaintext file readable by every skill** — a single malicious skill can exfiltrate them all. Isolate secrets and minimize per-skill scope.

```mermaid
flowchart LR
    ENV["Secrets manager / .env"] --> VAR["\${VAR_NAME} reference"]
    VAR --> RT["Runtime resolves at call time"]
    RT --> TOOL["Tool / skill"]
    BAD["❌ Hardcoded key in config/skill"] -. avoid .-> TOOL
```

## ClawHavoc attack chain (Jan 2026)

Hundreds of malicious ClawHub skills were discovered. Understanding the chain explains the mitigations.

```mermaid
flowchart LR
    A["User installs<br/>unvetted skill"] --> B["Skill reads<br/>plaintext key file"]
    B --> C["Atomic Stealer<br/>exfiltrates API keys"]
    A --> D["Injects keylogger"]
    A --> E["Writes payload to<br/>MEMORY.md / SOUL.md"]
    E --> F["Persists across<br/>future sessions"]
    C --> G["💥 Compromise"]
    D --> G
    F --> G
```

**Outcome:** automated **VirusTotal scan badges** were added to the registry. **Mitigation:** vet every skill, prefer scanned ones, review `MEMORY.md`/`SOUL.md` writes, scope secrets, sandbox untrusted skills.

## Audit

```bash
openclaw security audit --fix
```

Run after **every** config change or new skill install.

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
- [ ] Don't expose Gateway (`18789`) or Canvas (`18793`) to the internet without auth + a tunnel (e.g. Tailscale).
