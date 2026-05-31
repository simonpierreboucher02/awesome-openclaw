# OpenClaw Deployments

[← Back to main list](../README.md)

OpenClaw is **local-first**, but your config and memory are portable — start on a Raspberry Pi and move to a VPS without losing state. Your two key directories:

- `~/.openclaw` — config, memory, and API keys.
- `~/openclaw/workspace` — files the agent can access.

## Strategies

### Local (macOS / Linux)
Global install via `npm` / `pnpm` / `bun`, then run as a daemon via `launchd` (macOS) or `systemd` (Linux). Native **Talk Mode** (voice) on macOS/iOS/Android. → [docs](https://docs.openclaw.ai)

### Docker (recommended for servers)
`docker-setup.sh` uses Docker Compose v2 + the project `docker-compose.yml`. Needs Docker Desktop/Engine and ≥2 GB RAM for image build. Harden network exposure (review `DOCKER-USER` firewall policy) on public hosts.
- Official: [docs.openclaw.ai/install/docker](https://docs.openclaw.ai/install/docker)
- [Running OpenClaw in Docker — Simon Willison](https://til.simonwillison.net/llms/openclaw-docker)
- [Deploy with Docker — Cybernews](https://cybernews.com/best-web-hosting/how-to-deploy-openclaw-with-docker/)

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

## Further reading
- [OpenClaw Self-Hosting Guide](https://openclawai.io/hosting/self-host/)
- [Security guide 2026 — Contabo](https://contabo.com/blog/openclaw-security-guide-2026/)
