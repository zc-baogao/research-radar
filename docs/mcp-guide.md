# Research Radar Public MCP Server Guide

- **Endpoint**: `https://zc-baogao.com/mcp`
- **Transport**: Stateless Streamable HTTP (JSON-RPC 2.0, compatible with MCP `2025-03-26` / `2025-11-25`)
- **Authentication**: None (public read-only, rate-limited per caller)
- **Health Check**: `GET https://zc-baogao.com/mcp-health`

---

## 1. Health Check

```bash
curl -s https://zc-baogao.com/mcp-health
# {"status": "ok", "service": "research-radar", "version": "1.0.0"}
```

## 2. Initialize & List Tools

```bash
curl -s -X POST https://zc-baogao.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}}}'

curl -s -X POST https://zc-baogao.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list"}'
```

## 3. Example Tool Calls

### Search Reports (`search_reports`)

```bash
curl -s -X POST https://zc-baogao.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search_reports","arguments":{"query":"光模块","limit":3}}}'
```

### Company Consensus & Earnings Forecasts (`get_company_consensus_and_forecasts`)

```bash
curl -s -X POST https://zc-baogao.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"get_company_consensus_and_forecasts","arguments":{"stock":"600519.SH"}}}'
```

### Report Detail (`get_report_detail`)

```bash
curl -s -X POST https://zc-baogao.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"get_report_detail","arguments":{"report_id":49417}}}'
```

### Market Research Highlights (`get_market_research_highlights`)

```bash
curl -s -X POST https://zc-baogao.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":6,"method":"tools/call","params":{"name":"get_market_research_highlights","arguments":{"category":"company_focus","limit":5}}}'
```

## 4. Usage & Rate Limits

- Read-only queries return canonical `https://zc-baogao.com/...` URLs for attribution and verification.
- Soft rate limit: 60 requests / 60 seconds per source (salted in-memory digest, no raw IP persisted).
- Privacy & legal terms: https://zc-baogao.com/legal.html
