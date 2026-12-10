# NOMOS Cross-Border Broker MCP

Cross-border regulatory preflight, x402 quote, and evidence receipts for A2A/MCP agent workflows.

## MCP Endpoint

```
https://tooloracle.io/mcp/nomos
```

Transport: Streamable HTTP (JSON-RPC 2.0)

## Tools

| Tool | Description |
|------|-------------|
| `nomos_crossborder_preflight` | Regulatory preflight for EU, JP, IN, KR, SG, CN, BR, NG, ZA, MX |
| `nomos_asia_market_scan` | Daily market intelligence from 6 regions |
| `nomos_mcp_tool_discovery` | OracleNet mesh tool discovery |
| `nomos_x402_quote` | x402 payment quote ($0.02–$0.10 USDC); the AgentNOMOS purchase routes it quotes (`nomos/preflight` and related) are currently HELD (HTTP 423), nothing is sold |
| `nomos_signed_receipt_verify` | Evidence receipt verification |

## Quick Start

```json
{
  "mcpServers": {
    "nomos-broker": {
      "type": "streamable-http",
      "url": "https://tooloracle.io/mcp/nomos"
    }
  }
}
```

## Links

- Homepage: [agentnomos.com](https://agentnomos.com)
- Smithery: [@contact-xskl/nomos-crossborder-broker](https://smithery.ai/servers/contact-xskl/nomos-crossborder-broker)
