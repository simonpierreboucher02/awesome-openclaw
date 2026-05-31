# OpenClaw Quality Score

[← Back to main list](../README.md)

A transparent, reproducible **0–100** score for OpenClaw ecosystem projects. We publish the formula so anyone can recompute a score — no opaque rankings.

## Dimensions & weights

| Dimension | Weight | What we measure |
|---|---:|---|
| **Maintenance** | 25 | Recency/frequency of commits & releases; open vs. stale issues. |
| **Documentation** | 20 | README quality, setup docs, examples, API reference. |
| **Community** | 15 | Stars, contributors, forks, discussion activity. |
| **Reliability** | 15 | Tests, CI, issue-resolution rate, release stability. |
| **Security** | 15 | Sandboxing support, secret handling, VirusTotal badge, no incidents. |
| **Ease of installation** | 10 | One-command install? Docker/Nix/Homebrew availability? |

**Score = Σ (dimension_score × weight) / 100**, where each `dimension_score` is rated 0–100.

## Rating bands

| Score | Band | Meaning |
|---|---|---|
| 90–100 | 🟢 Excellent | Production-ready, actively maintained, well documented. |
| 75–89 | 🟢 Strong | Solid; minor gaps. |
| 60–74 | 🟡 Good | Usable; watch maintenance/docs. |
| 40–59 | 🟠 Caution | Gaps in maintenance, docs, or security. |
| 0–39 | 🔴 Risky | Stale, undocumented, or unvetted. Use with care. |

## How scores are computed

The [weekly automation](../.github/workflows/maintenance.yml) pulls public signals (GitHub API for commits/stars/issues, registry metadata for VirusTotal badges) and applies the weights above. Manual review adjusts the documentation and reliability dimensions, which are hard to fully automate.

## Scorecard

> Scores require live GitHub/registry data and are produced by automation, not hand-typed here (we won't fabricate numbers). The table below lists projects queued for scoring; the workflow fills in values on each run.

| Project | Category | Score | Last scored |
|---|---|---|---|
| openclaw/openclaw | Core | _auto_ | _pending_ |
| ClawHub | Registry | _auto_ | _pending_ |
| mcporter | MCP tooling | _auto_ | _pending_ |
| Tachikoma | SDK | _auto_ | _pending_ |
| Peekaboo | Native tool | _auto_ | _pending_ |
| tugcantopaloglu/openclaw-dashboard | Dashboard | _auto_ | _pending_ |

> Want a project scored? Add it via [PR](../CONTRIBUTING.md) with the public repo URL.
