# Extra Enterprise Intel

> Live KYB/LEI, Vendor Trust (TPRM), OSS Due Diligence, SARIF Audit, Procurement & Sanctions MCP Server (x402)

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.bgdnkor/extra--enterprise--intel-blue)](https://registry.modelcontextprotocol.io/v0/servers?search=extra-enterprise-intel)
[![x402 Protocol](https://img.shields.io/badge/x402-v2%20USDC%20(Base%20%2F%20Solana)-green)](https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev/.well-known/x402)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

No account, no API key, no signup. Connect any MCP client directly to the hosted Streamable HTTP endpoint or call the REST API with [x402](https://www.x402.org) USDC micropayments on Base or Solana.

## Hosted Endpoint

- **MCP (Streamable HTTP):** `https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev/mcp`
- **x402 Discovery:** `https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev/.well-known/x402`
- **Agent Docs (`llms.txt`):** `https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev/llms.txt`
- **Official MCP Registry ID:** `io.github.bgdnkor/extra-enterprise-intel`

## Quick Connect (Claude Desktop / Cursor / MCP Clients)

```json
{
  "mcpServers": {
    "extra-enterprise-intel": {
      "type": "http",
      "url": "https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev/mcp"
    }
  }
}
```

## Tools & Pricing

| Tool | Price | Description |
|---|---|---|
| `enterprise_intel_catalog` | Free | List all 12 live compliance & due-diligence tools |
| `kyb_entity_search` / `kyb_lei_lookup` | `$0.05` USDC | Live GLEIF Legal Entity Identifier (LEI) & corporate KYB verification |
| `tprm_vendor_trust` | `$0.05` USDC | Live vendor domain trust, DNS/TLS/RDAP & security posture |
| `oss_due_diligence` / `sarif_audit` | `$0.04–$0.05` USDC | Open-source package & GitHub supply-chain risk / SARIF findings |
| `sanctions_check` / `bin_risk` / `wikidata_entity` / `procurement_search` | `$0.04–$0.05` USDC | Sanctions screening, card BIN metadata, Wikidata entity & public procurement lookup |

`initialize`, `tools/list`, and `enterprise_intel_catalog` are free. Paid calls return x402 v2 payment requirements ($0.04–$0.05 USDC on Base or Solana; retry with `PAYMENT-SIGNATURE` or MCP `_meta["x402/payment"]`).

## Verify Live (`curl`)

```bash
curl -s https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## License

MIT
