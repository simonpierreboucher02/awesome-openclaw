# OpenClaw Deployments

[← Back to main list](../README.md)

OpenClaw is **local-first**, but your config and memory are portable — start on a Raspberry Pi and move to a VPS without losing state. Your two key directories:

- `~/.openclaw` — config, memory, and API keys.
- `~/openclaw/workspace` — files the agent can access.

## Choose a strategy (decision tree)

```mermaid
flowchart TD
    Q1{"Need 24/7 + cron?"} -- no --> LOCAL["Local global install<br/>(quick trial)"]
    Q1 -- yes --> Q2{"Own hardware at home?"}
    Q2 -- "yes, low power" --> PI["Raspberry Pi"]
    Q2 -- "yes, want voice/local models" --> MAC["Mac mini / Studio"]
    Q2 -- no --> Q3{"Reproducible fleet?"}
    Q3 -- yes --> IAC["NixOS / Ansible"]
    Q3 -- no --> VPS["VPS + Docker"]
```

## Gateway as a long-running service

Cron and channel connections only work while the Gateway runs — so production deployments run it as a managed service.

```mermaid
graph TD
    subgraph Host["Host (Pi / VPS / Mac)"]
      SVC["Service manager<br/>launchd · systemd · Docker restart=always"] --> GW["openclaw gateway (18789)"]
      GW --> CV["Canvas (18793)"]
      GW --> CRON["Cron scheduler"]
      GW --> CH["Channel connections"]
    end
    STATE["~/.openclaw + ~/openclaw/workspace"] --- GW
```

## Strategies

### Local (macOS / Linux)
Global install via `npm` / `pnpm` / `bun`, then run as a daemon via `launchd` (macOS) or `systemd` (Linux). Native **Talk Mode** (voice) on macOS/iOS/Android. → [docs](https://docs.openclaw.ai)

### Docker (recommended for servers)
`docker-setup.sh` uses Docker Compose v2 + the project `docker-compose.yml`. Needs Docker Desktop/Engine and ≥2 GB RAM for image build. Harden network exposure (review `DOCKER-USER` firewall policy) on public hosts.
- Official: [docs.openclaw.ai/install/docker](https://docs.openclaw.ai/install/docker)
- [Running OpenClaw in Docker — Simon Willison](https://til.simonwillison.net/llms/openclaw-docker)
- [Deploy with Docker — Cybernews](https://cybernews.com/best-web-hosting/how-to-deploy-openclaw-with-docker/)

```mermaid
graph LR
    subgraph Compose["docker compose"]
      C["openclaw container<br/>gateway + runtime"]
    end
    V1["~/.openclaw (volume)"] --- C
    V2["~/openclaw/workspace (volume)"] --- C
    FW["DOCKER-USER firewall chain"] --> C
    C -. expose with care .-> NET["host network / reverse proxy"]
```

> Mounting config/workspace as **volumes** keeps state outside the container, so upgrades = pull a new image and restart.

### Raspberry Pi
Most popular 24/7 self-host: low power, silent, reliable. Flash Raspberry Pi OS Lite (64-bit). → [self-hosting guide](https://openclawn.com/self-hosting-openclaw-installation-guide/)

### VPS / dedicated server
Move from Pi to VPS as load grows. Harden the network; pair with a [dashboard](../categories/dashboards.md). → [Hostinger guide](https://www.hostinger.com/tutorials/how-to-set-up-openclaw)

### NixOS
Declarative deploys with `nix-openclaw` + `clawdinators` modules. → [nix-openclaw](https://github.com/openclaw/nix-openclaw)

### Ansible
Hardened, repeatable provisioning. → [openclaw-ansible](https://github.com/openclaw/openclaw-ansible)

### .NET runtime (community)
Self-hosted gateway + agent runtime in .NET, NativeAOT-friendly. → [clawdotnet/openclaw.net](https://github.com/clawdotnet/openclaw.net)

## Decision guide

| If you want… | Choose |
|---|---|
| Always-on home agent, cheap | Raspberry Pi |
| Voice + local models | Mac mini / Mac Studio |
| Remote access, scalable | VPS + Docker |
| Reproducible fleet | NixOS or Ansible |
| Quick trial | Local global install |

## Migrating between hosts

Because all state lives in two directories, migration is a copy.

```mermaid
flowchart LR
    A["Stop Gateway on old host"] --> B["Copy ~/.openclaw + ~/openclaw/workspace"]
    B --> C["Install OpenClaw on new host"]
    C --> D["Restore the two directories"]
    D --> E["openclaw doctor"]
    E --> F["openclaw gateway (as a service)"]
```

## Further reading
- [OpenClaw Self-Hosting Guide](https://openclawai.io/hosting/self-host/)
- [Security guide 2026 — Contabo](https://contabo.com/blog/openclaw-security-guide-2026/)
