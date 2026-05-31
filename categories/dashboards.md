# OpenClaw Dashboards & Monitoring

[← Back to main list](../README.md)

Watch sessions, costs, memory, cron jobs, and health. **All of these are community-built — none are officially endorsed or maintained by the OpenClaw team.**

| Tool | Highlights | Link |
|---|---|---|
| **OpenClaw Dashboard** (tugcantopaloglu) | Secure real-time dashboard; auth + **TOTP MFA**, cost tracking, live feed, memory browser, system health. | [repo](https://github.com/tugcantopaloglu/openclaw-dashboard) |
| **openclaw-dashboard** (mudrii) | Zero-dependency "command center"; bot status, gateway uptime, sessions, **per-model cost breakdown**, token usage, cron, sub-agent activity, cost trends. | [repo](https://github.com/mudrii/openclaw-dashboard) |
| **Mission Control** | Most popular; **Kanban** board (7 stages) over WebSocket for live task dispatch. | [overview](https://www.bitdoze.com/best-openclaw-dashboards/) |
| **Control UI** | Built-in gateway dashboard (`packages/ui`). | [docs](https://docs.openclaw.ai) |

## Also mentioned by the community

LobsterBoard · AI Maestro · Clawe · Clawtrol · VidClaw · Clawd Control · Claw Dashboard.

## Roundups & comparisons

- [Best OpenClaw Monitoring & Dashboard Tools (2026) — ClawKit](https://getclawkit.com/blog/openclaw-monitoring-dashboards)
- [Best OpenClaw Command Centers & Dashboards (2026) — Bitdoze](https://www.bitdoze.com/best-openclaw-dashboards/)
- [How I Built a Real-Time Monitoring Dashboard — DEV](https://dev.to/flik2002/how-i-built-a-real-time-monitoring-dashboard-for-openclaw-agents-32m9)

## Tips

- Expose dashboards over the network **only** behind auth/MFA (or a tunnel like Tailscale Serve).
- Use a dashboard's cost view to catch runaway token usage early.
