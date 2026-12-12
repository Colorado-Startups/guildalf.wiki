# Guildalf Ecosystem Alignment

> Visual alignment blueprint for [`Colorado-Startups/guildalf`](https://github.com/Colorado-Startups/guildalf) ([Issue #12](https://github.com/Colorado-Startups/guildalf/issues/12) | [Project Board #30](https://github.com/orgs/Colorado-Startups/projects/30)).

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#EBF5FE","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  AI["AI Desktop 13-Surface MCP<br/>1 SKILL.md + org.coloradostartups/guildalf"] <--> GH["Repo Template + Workers Builds<br/>product.lock + bump.yml"]
  GH <--> CF["Cloudflare Room & /mcp<br/>$0 Free Workers · Linux Apache-2.0 OSS"]
```

## Language Simplification

| Metric | Value |
|---|---|
| Measured today | `TS 79.8%, JS 20.2%` |
| Target stack | `TypeScript 100% (Node 24 native .ts)` |
| Action | Migrate remaining 20.2% untyped JS into strict Node 24 `.ts` with `tsc --noEmit`. |

## Distribution & OSS Scope

| Pillar | Standard |
|---|---|
| License & Distribution | Public `Apache-2.0`; free self-install for Linux and all community builders (`$0`) |
| Public Repo Guardrail | Zero commercial store pricing or purchase flows in `Colorado-Startups/guildalf` |
| All-AI Policy | Lifted ChatGPT/Codex & Grok Build exclusions; PRC-hosted model ban remains enforced |

## 13-Surface Unified MCP Packager

OpenAI (`ChatGPT`/`Codex`) and SpaceX/xAI (`Grok Build`, ex-Cursor) exclusions are lifted across the portfolio while keeping the China-hosted model ban. One canonical `SKILL.md` (`agentskills.io`) + `server.json` emits all 13 surfaces:

| # | Tier | Surface | Packaging / Config |
|---:|---|---|---|
| `1` | Top 7 Code/Cowork | OpenAI ChatGPT / Codex | `.codex/config.toml` + `chatgpt-app.json` + `skills/` |
| `2` | Top 7 Code/Cowork | Claude Desktop / Cowork | `.claude-plugin` + `skills/` + Custom Connector OAuth |
| `3` | Top 7 Code/Cowork | Microsoft 365 Copilot | Copilot declarative agent ZIP + HTTP MCP |
| `4` | Top 7 Code/Cowork | Antigravity Desktop | `plugin.json` + `mcp_config.json` + `rules/AGENTS.md` + `skills/` |
| `5` | Top 7 Code/Cowork | Devin Desktop | `mcp_config.json` (`transport: "http"`) + `skills/` |
| `6` | Top 7 Code/Cowork | OpenCode Desktop | `package.json` + `opencode.json` + `skills/` |
| `7` | Top 7 Code/Cowork | Grok Build (ex-Cursor) | `mcp.json` + `skills/` |
| `8` | Bonus Local | LM Studio | `lmstudio/mcp.json` |
| `9` | Bonus Local | AnythingLLM | `anythingllm_mcp_servers.json` |
| `10` | Bonus Local | Goose Desktop | `goose/config.yaml` (`streamable_http`) |
| `11` | Bonus Local | Zed Desktop | `extension.toml` + flat `context_servers` |
| `12` | Bonus Local | GitHub / VS Code Copilot CLI | `mcp-config.json` (`type: "http"`) |
| `13` | Enterprise & Registry | Official MCP Registry + Enterprise OAuth | `server.json` + Gemini Enterprise & Harvey OAuth 2.1 |
