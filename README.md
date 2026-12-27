# 研报雷达 · Research Radar（公开文档与 MCP 接入指南）

[![Research Radar MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.zc-baogao/research-radar/badges/score.svg)](https://glama.ai/mcp/connectors/com.zc-baogao/research-radar)

**研报雷达（[https://zc-baogao.com](https://zc-baogao.com)）** 是由 **上海掌橙信息技术有限责任公司** 运营的中国 A 股公开卖方研报检索、机构评级共识与机构盈利预测追踪平台。

本仓库仅包含研报雷达的**公开产品说明、数据统计口径方法论、以及免鉴权只读 MCP Server 接入文档**（不含后端业务源码或私有数据）。

- 🌐 **官方网站**：https://zc-baogao.com
- 🔌 **公开 MCP 端点（Streamable HTTP）**：`https://zc-baogao.com/mcp`
- ❤️ **健康检查**：https://zc-baogao.com/mcp-health
- 🧭 **官方 MCP Registry**：[`com.zc-baogao/research-radar`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.zc-baogao/research-radar)
- 🦙 **Glama 认证主页**：[glama.ai/mcp/connectors/com.zc-baogao/research-radar](https://glama.ai/mcp/connectors/com.zc-baogao/research-radar)
- 📄 **AI 发现清单**：https://zc-baogao.com/llms.txt
- ⚖️ **隐私与法律声明**：https://zc-baogao.com/legal.html#privacy
- 📘 **English Documentation**：[README.en.md](./README.en.md)
- 🤝 **同主体姊妹站**：[主线罗盘 · Mainline Compass](https://www.ai-gupiao.com/)（A 股市场主线识别、产业链拆解与公开证据验证）

---

## 核心公开页面入口

| 维度 | 规范入口 | 说明 |
| --- | --- | --- |
| **最新研报** | https://zc-baogao.com/latest.html | 按发布日期查看最新收录的公开机构研报 |
| **盈利预测调整** | https://zc-baogao.com/forecast-changes.html | 追踪同机构盈利预测上调与下调明细 |
| **目标价调整与分歧** | https://zc-baogao.com/target-changes.html | 查看同机构目标价变化及多机构目标价分歧 |
| **近 30 日高频公司** | https://zc-baogao.com/company-focus.html | 近期获机构高频覆盖的上市公司列表 |
| **近 30 日行业热点** | https://zc-baogao.com/industry-hotspots.html | 近期卖方研究重点聚焦行业分布 |
| **公司研报与盈利预测** | `https://zc-baogao.com/company.html?stock=600519.SH` | 单公司机构观点证据、180 天共识与分期盈利预测 |
| **研报检索** | `https://zc-baogao.com/reports.html?q=半导体` | 按公司、代码、行业、机构与关键词检索 |

---

## 快速接入公开只读 MCP Server（免鉴权）

研报雷达提供无状态、免鉴权的 **Streamable HTTP** 公开只读 MCP 服务，支持 Claude Desktop、Cursor、ChatGPT、Windsurf、Dify 等客户端直接挂载。

### 客户端配置示例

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

### 公开只读工具清单（4 个）

| 工具名 | Title | 核心用途 |
| --- | --- | --- |
| `search_reports` | Search A-Share Research Reports | 按关键词、股票代码/名称、行业或机构检索公开研报（1–10 条） |
| `get_report_detail` | Get Research Report Summary | 按 `report_id` 获取单篇研报结构化摘要、评级、目标价与来源链接 |
| `get_company_consensus_and_forecasts` | Get Company Consensus and Earnings Forecasts | 查询上市公司近 180 天一致评级、目标价中位数/四分位及各预测期盈利预测统计 |
| `get_market_research_highlights` | Get Recent Research Hotspots and Revisions | 获取最新收录、近 30 日高频公司、行业热点与活跃机构榜单 |

更多 `curl` 调用示例与返回字段说明见：[docs/mcp-guide.md](./docs/mcp-guide.md)。

---

## 数据口径与服务边界

- 详细统计窗口、盈利预测口径与元数据匹配规则见：[docs/methodology.md](./docs/methodology.md) 与官网 [数据与方法](https://zc-baogao.com/data-methodology.html)。
- 隐私与法律声明：[https://zc-baogao.com/legal.html](https://zc-baogao.com/legal.html)。
- **免责声明**：本站及 MCP 服务返回的所有信息仅用于研究与信息检索参考，不构成任何证券投资建议、买卖依据或收益承诺；研报版权归原作者及发布机构所有。
