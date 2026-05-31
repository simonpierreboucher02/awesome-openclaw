# OpenClaw Integrations (Channels)

[← Back to main list](../README.md)

OpenClaw's defining UX is that it meets you on the messaging channels you already use. The **Gateway** is a WebSocket control plane that connects to each platform and routes messages to the Agent Runtime.

## Officially supported channels

| Channel | Notes |
|---|---|
| WhatsApp | Companion tools: `wacli`, `wacrawl`. |
| Telegram | Popular for quick setup; supports URL drops to knowledge base. |
| Slack | First-class Slack actions; `slacrawl` for archives. |
| Discord | First-class Discord actions; `discrawl` for archives. |
| Google Chat | Workspace integration. |
| Signal | Privacy-focused messaging. |
| iMessage | macOS-native via `imsg`. |
| IRC | Classic chat. |
| Microsoft Teams | Enterprise messaging. |
| Matrix | Federated/self-hosted chat. |
| Feishu | Popular in APAC enterprises. |
| LINE | APAC consumer messaging. |
| Mattermost | Self-hosted team chat. |
| Nextcloud Talk | Self-hosted suite. |
| Nostr | Decentralized protocol. |
| Synology Chat | NAS-integrated chat. |
| Tlon | Urbit-based messaging. |
| Twitch | Streaming chat actions. |
| Zalo | Vietnam's leading messenger. |
| WeChat | China; community adaptations exist. |
| QQ | China messaging. |
| WebChat | Built-in browser chat (`packages/ui`). |

## Setup pattern

1. `openclaw onboard` — guided setup.
2. Configure the channel's credentials/tokens in `~/.openclaw`.
3. Start the gateway: `openclaw gateway`.
4. Set channel access controls + pairing (see [Security](../security/README.md)).

See the official [docs](https://docs.openclaw.ai) for per-channel credential steps.

## Crawler companions

Archive and search your channel history locally: `discrawl`, `slacrawl`, `wacrawl`, `telecrawl`, `notcrawl`, `gitcrawl`, `graincrawl` (see [federation](../categories/federation.md)).
