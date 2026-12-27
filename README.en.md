# Research Radar (研报雷达) — Public Documentation & MCP Server

[![Research Radar MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.zc-baogao/research-radar/badges/score.svg)](https://glama.ai/mcp/connectors/com.zc-baogao/research-radar)

**Research Radar ([https://zc-baogao.com](https://zc-baogao.com))** is a public China A-share sell-side research report search, broker consensus rating/target price, and institutional earnings forecast platform operated by **Shanghai Zhangcheng Information Technology Co., Ltd.**

This repository hosts public documentation, methodology references, and connection guides for the **no-auth, read-only Streamable HTTP MCP Server** (no proprietary backend source code or private data).

- 🌐 **Website**: https://zc-baogao.com
- 🔌 **Public MCP Endpoint (Streamable HTTP)**: `https://zc-baogao.com/mcp`
- ❤️ **Health Check**: https://zc-baogao.com/mcp-health
- 🧭 **Official MCP Registry**: [`com.zc-baogao/research-radar`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.zc-baogao/research-radar)
- 🦙 **Glama Verified Listing**: [glama.ai/mcp/connectors/com.zc-baogao/research-radar](https://glama.ai/mcp/connectors/com.zc-baogao/research-radar)
- 📄 **AI Discovery (`llms.txt`)**: https://zc-baogao.com/llms.txt
- ⚖️ **Legal & Privacy**: https://zc-baogao.com/legal.html#privacy
- 📘 **中文文档**: [README.md](./README.md)
- 🤝 **Sister Platform**: [Mainline Compass (www.ai-gupiao.com)](https://www.ai-gupiao.com/) — China A-share market mainline identification, industry chain breakdown, and public evidence verification.

---

## Quick Start: Connect the Public MCP Server

```json
{
  "mcpServers": {
    "research-radar": {
      "type": "streamable-http",
      "url": "https://zc-baogao.com/mcp"
    }
  }
}
```

### Available Read-Only Tools

| Tool Name | Title | Description |
| --- | --- | --- |
| `search_reports` | Search A-Share Research Reports | Search public China A-share broker reports by keyword, stock code/name, industry, or institution (1–10 results). |
| `get_report_detail` | Get Research Report Summary | Retrieve structured summary preview, rating, target price, and canonical/source URLs for a report by `report_id`. |
| `get_company_consensus_and_forecasts` | Get Company Consensus and Earnings Forecasts | Fetch 180-day broker consensus rating, median/P25–P75 target price, and institutional earnings forecasts (revenue, net profit, EPS) by source period. |
| `get_market_research_highlights` | Get Recent Research Hotspots and Revisions | Inspect latest ingested reports, 30-day most-covered companies, hot industries, or active brokerage institutions. |

See [docs/mcp-guide.md](./docs/mcp-guide.md) for `curl` examples and [docs/methodology.md](./docs/methodology.md) for statistical methodology.

---

## Disclaimer

All data returned by Research Radar and its public MCP server is compiled from public brokerage reports and Tushare `report_rc` for informational and research purposes only. Nothing constitutes investment advice. Original report copyrights belong to their respective authors and brokerage institutions.
