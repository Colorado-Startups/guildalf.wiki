# Guildalf (`Colorado-Startups/guildalf`)

Open-source gamified founder community platform built inside three ecosystems (**GitHub + Cloudflare Edge + AI Desktop MCP**).

**Live Forum:** [`https://community.coloradostartups.org`](https://community.coloradostartups.org) | **Project Board:** [Board `#30`](https://github.com/orgs/Colorado-Startups/projects/30)

## Architecture

```mermaid
flowchart LR
  GH["GitHub Webhooks (+25 Sparks)"] --> W["Cloudflare Worker (SSR + API + /mcp)"]
  W --> D1["Cloudflare D1 (Halls, Topics, Tiers, Sparks)"]
  W --> R2["Cloudflare R2 (Media Storage)"]
  EM["Cloudflare Email Routing"] --> W
  W --> MCP["Streamable HTTP /mcp -> AI Desktop Apps"]
```

## Progression & Karma Model (Decision 131)

| Tier | Name | Milestone Band | Peer Hall | Public Display |
| --- | --- | --- | --- | --- |
| `L0` | Trailhead | `$0 to $10K` | `l0-trailhead` | Tier crest only |
| `L1` | Foothills | `$10K to $200K` | `l1-foothills` | Tier crest only |
| `L2` | Basecamp | `$200K to $1M` | `l2-basecamp` | Tier crest only |
| `L3` | Timberline | `$1M to $10M` | `l3-timberline` | Tier crest only |
| `L4` | Alpine | `$10M to $100M` | `l4-alpine` | Tier crest only |
| `L5` | 14er | `$100M+ / Exit` | `l5-14er` | Tier crest only |

| Signal | Sparks (30d Rolling) | Protection |
| --- | --- | --- |
| Merged OSS PR | `+25` | HMAC-SHA256 verified GitHub webhook |
| Colorado Region Check-In | `+20` | HMAC-SHA256 verified Events webhook |
| Accepted Solution | `+15` | One award per topic |
| Peer Kudos | `+10` | Max `3/day` per giver, `1/week` per pair, self blocked |
| Welcome Newcomer | `+5` | Diminishes to `+2` after 5/day, capped at 10/day |

## Repository Links & Tracking

| Resource | Link |
| --- | --- |
| Live Community | [`https://community.coloradostartups.org`](https://community.coloradostartups.org) |
| Remote MCP Endpoint | [`https://community.coloradostartups.org/mcp`](https://community.coloradostartups.org/mcp) |
| Roadmap & Cards | [Project Board `#30`](https://github.com/orgs/Colorado-Startups/projects/30) |
| Shipped PRs | [`PR #4`](https://github.com/Colorado-Startups/guildalf/pull/4) (`v0.2.0` Worker/D1/R2/MCP) · [`PR #6`](https://github.com/Colorado-Startups/guildalf/pull/6) (`HEAD` routes) · [`PR #8`](https://github.com/Colorado-Startups/guildalf/pull/8) (Cloudflare Web Analytics CSP) · [`PR #11`](https://github.com/Colorado-Startups/guildalf/pull/11) (`61c760b`, Worker `/cdn-cgi/rum` handler & Decision 134 unification) |
| Open Issues | [`#5`](https://github.com/Colorado-Startups/guildalf/issues/5) (OAuth & webhook secrets) · [`#12`](https://github.com/Colorado-Startups/guildalf/issues/12) ([Ecosystem Alignment](Ecosystem-Alignment)) |
| Closed Issues | `#1` (initial spec) · `#2` (VPS replaced by Cloudflare `#4`) · `#3` (`/mcp` + 30d Sparks) · [`#7`](https://github.com/Colorado-Startups/guildalf/issues/7) (CSP fixed in `PR #8`) · [`#9`](https://github.com/Colorado-Startups/guildalf/issues/9) (`PR #11` Worker handler shipped; Cloudflare edge still intercepts `/cdn-cgi/rum` before Worker with `404`) · [`#10`](https://github.com/Colorado-Startups/guildalf/issues/10) (`HEAD` support fixed in `PR #6`) |
| Keeper Identity | Unified under **Guildalf** across [`Colorado-Startups/brand@v5.3.2`](https://github.com/Colorado-Startups/brand/releases/tag/v5.3.2), [`Colorado-Startups/website#251`](https://github.com/Colorado-Startups/website/pull/251), and [`Colorado-Startups/website-private#896`](https://github.com/Colorado-Startups/website-private/pull/896) (`$0` spend) |
| Colorado Startups Hub | [`https://coloradostartups.org/community/`](https://coloradostartups.org/community/) |
