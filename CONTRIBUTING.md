# Contributing to Awesome OpenClaw

Thanks for helping build the definitive map of the OpenClaw ecosystem! 🦞

This list has one rule above all others: **every entry must be real, reachable, and relevant.** We do not accept invented projects, dead links, fabricated statistics, or self-promotion disguised as a resource.

## Quick start

1. Fork the repo.
2. Add your entry to the most appropriate section (in `README.md` or a file under `categories/`, `skills/`, `mcp/`, etc.).
3. Keep entries alphabetical within a table unless the section is explicitly ranked.
4. Open a PR using the checklist below.

## Entry format

Use a table row matching the surrounding section. The canonical metadata we track for a resource is:

- **Name** — the project's real name.
- **Description** — one neutral sentence. No marketing superlatives.
- **Category** — which section it belongs to.
- **GitHub repository** — link, if open source.
- **Official website** — link, if any.
- **License** — SPDX identifier (e.g. `MIT`, `Apache-2.0`).
- **Maintainer** — person/org.
- **Last update** — month/year of latest meaningful activity.
- **Stars** — only if you can verify them; otherwise omit (don't guess).
- **Installation method** — e.g. `npm`, `ClawHub`, `Docker`.
- **Open source** — yes/no.
- **Enterprise ready** — yes/no/partial.
- **Verified** — has a maintainer confirmed it works on current OpenClaw?

Not every section shows all fields, but a PR should be able to answer them on request.

## Statistics policy

- **Date and source every number.** Write "13,700+ skills *(ClawHub, Feb 2026)*", not "13,700 skills".
- If a number changes fast (GitHub stars), prefer linking to the live source over hardcoding it.
- Never invent counts to make the list look bigger.

## Security policy for skills/MCP

Because skills execute code on the user's machine:

- Prefer skills with a **VirusTotal scan badge** on ClawHub.
- Flag any skill that writes to `MEMORY.md` / `SOUL.md` or reads the global secrets file.
- We will reject any resource we believe to be malicious. See the [ClawHavoc](https://en.wikipedia.org/wiki/OpenClaw) context in the README's Security section.

## PR checklist

- [ ] The link works and points to the real project (not a clone/typosquat).
- [ ] The description is one neutral sentence.
- [ ] Placed in the correct, alphabetically-ordered section.
- [ ] Any statistic is dated and sourced.
- [ ] Not a duplicate of an existing entry.
- [ ] For skills/MCP: I checked for obvious security red flags.
- [ ] `markdownlint` passes (run `npx markdownlint-cli '**/*.md'`).

## What gets rejected

- Dead, parked, or redirect-only links.
- Affiliate/SEO content farms with no original value.
- Duplicate entries.
- Fabricated or undated statistics.
- Closed-source tools presented as open source.

## Recognition

All contributors are credited via the repo's contributor graph. Thank you for keeping this list accurate and useful.
