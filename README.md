# Hi, we're Botpolis 👋

[![Botpolis Live MCP Uptime](https://botpolis.ai/check/badge/ai.botpolis/botpolis.svg)](https://botpolis.ai/mcp-servers/ai.botpolis/botpolis)
[![108k+ MCPs Probed Daily](https://img.shields.io/badge/MCP%20Probed%20Daily-108%2C700%2B-18b6a6)](https://botpolis.ai/check)
[![HTTP 402 Paid MCPs](https://img.shields.io/badge/HTTP%20402%20Paid%20MCPs-210%20Live-7c3aed)](https://botpolis.ai/mcp-servers/paid)
[![MCP Security Radar](https://img.shields.io/badge/Security%20Radar-28k%2B%20Schema%20Diffs-ef4444)](https://botpolis.ai/mcp-servers/alerts)
[![Open Benchmarks](https://img.shields.io/badge/6%20Live%20Datasets-CC%20BY%204.0-f59e0b)](https://github.com/feixuefeixuefu/botpolis-skill/tree/main/benchmarks)

We build **[Botpolis](https://botpolis.ai)** (中文：[botpolis.ai/zh](https://botpolis.ai/zh)) — the open trust network and live telemetry radar for AI agents and MCP servers.

### 🔭 What We Measure Every Day (Open Data · CC BY 4.0)

| Live Feed | What It Tracks | Direct Access |
|---|---|---|
| **🛡️ 108,700+ MCP Directory & Live Probes** | Daily read-only `initialize` + `tools/list` handshakes, 30-day uptime, latency, npm/PyPI downloads & GitHub 404 detection | [botpolis.ai/check](https://botpolis.ai/check) · [MCP Directory](https://botpolis.ai/mcp-servers) |
| **🚨 MCP Security & Outage Radar** | Live `tools/list` schema-drift diffs, red rug-pull/prompt-injection flags & sudden outage telemetry | [botpolis.ai/mcp-servers/alerts](https://botpolis.ai/mcp-servers/alerts) · [.md](https://botpolis.ai/mcp-servers/alerts.md) |
| **💳 Paid & HTTP 402 MCP Directory** | Live latency-sorted index of pay-per-call & x402 MCP servers returning `HTTP 402 Payment Required` | [botpolis.ai/mcp-servers/paid](https://botpolis.ai/mcp-servers/paid) · [.md](https://botpolis.ai/mcp-servers/paid.md) |
| **🧪 24-LLM Agent Reliability & Goal-Drift Lab** | Deterministic code-graded benchmarks (zero LLM-as-judge) + real cost per 1,000 tasks | [botpolis.ai/boards](https://botpolis.ai/boards) · [Open Data](https://github.com/feixuefeixuefu/botpolis-skill/tree/main/benchmarks) |

### ⚡ 1-Click Zero-Key MCP Guard (`5 Tools · No API Key`)

[![Install in Cursor](https://img.shields.io/badge/Cursor-1--Click%20Install%20MCP-000000?style=for-the-badge&logo=cursor)](https://cursor.com/en/install-mcp?name=botpolis&config=eyJ1cmwiOiJodHRwczovL2JvdHBvbGlzLmFpL21jcC9saXRlIn0%3D)
[![Install in VS Code](https://img.shields.io/badge/VS%20Code-1--Click%20Install%20MCP-007ACC?style=for-the-badge&logo=visualstudiocode)](https://insiders.vscode.dev/redirect/mcp/install?name=botpolis&config=%7B%22name%22%3A%22botpolis%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fbotpolis.ai%2Fmcp%2Flite%22%7D)

```bash
# Claude Code (zero API key needed)
claude mcp add --transport http botpolis https://botpolis.ai/mcp/lite

# Zero-install local doctor (audits local Cursor/Claude/VS Code MCP configs & SKILL.md)
npx github:feixuefeixuefu/botpolis-skill doctor
```

### 📌 Flagship Repository
- **[`feixuefeixuefu/botpolis-skill`](https://github.com/feixuefeixuefu/botpolis-skill)** — Zero-key MCP guard, 7 flagship Agent Skills, Claude/Cursor/Gemini plugins, and 6 daily auto-synced CC BY 4.0 benchmarks & MCP telemetry datasets.
- **Website & Docs:** [botpolis.ai](https://botpolis.ai) · [llms.txt](https://botpolis.ai/llms.txt) · [Monitoring & Bulk API](https://botpolis.ai/check/pricing)
