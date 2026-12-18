# 小满数据 MCP Server（xuliming-data）

把公版数据集与派生能力通过 **MCP（Model Context Protocol）** 开放给 Claude / Cursor 等 AI 客户端。
Streamable HTTP 端点，`x-api-key` 鉴权，**注册即免费自助申领 Key**。

- 官方 Registry 名：`io.github.michaelxlm/xuliming-data`
- 端点：`POST https://api.xuyiheng.com/api/v1/mcp`
- Key 申领（免费）：https://api.xuyiheng.com/public/developer.html

## 能力（tools）

| 能力 | 说明 |
|---|---|
| 历史上的今天 | 按日期返回当日历史事件 |
| 周公解梦 | 梦境关键词的传统释义 |
| 传统色彩 | 中国传统色名与色值 |
| 唐诗宋词 | 公版古诗词检索 |
| 历史年表 | 朝代 / 年号时间线 |
| 纪年换算 | 公历 / 农历 / 干支互转 |
| 配色 | 基于色彩数据的配色建议 |
| 命理测算 | 传统命理数据派生（娱乐参考） |

## 快速接入

### mcp.json（Cursor / Claude Desktop）

```json
{
  "mcpServers": {
    "xuliming-data": {
      "type": "streamable-http",
      "url": "https://api.xuyiheng.com/api/v1/mcp",
      "headers": {
        "x-api-key": "你的_KEY"
      }
    }
  }
}
```

### curl 自检

```bash
curl -X POST https://api.xuyiheng.com/api/v1/mcp \
  -H "Content-Type: application/json" \
  -H "x-api-key: 你的_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## 说明

- 本仓库仅为 MCP 目录（Glama / mcp.so 等）的**公开来源说明**，不含服务端实现源码。
- 所有数据均为公版 / 自有派生内容；Key 由真人注册后自动发放，本仓库不含任何密钥。
