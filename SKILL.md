---
name: extra-enterprise-intel
description: Live KYB/LEI, Vendor Trust (TPRM), OSS Due Diligence, SARIF Audit, Procurement & Sanctions MCP Server (x402)
homepage: https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev
mcp_url: https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev/mcp
registry_id: io.github.bgdnkor/extra-enterprise-intel
---

# Extra Enterprise Intel Skill

Connect via MCP Streamable HTTP at `https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev/mcp` or discover REST x402 routes at `https://extra-enterprise-intel.extra-toolforge-4fba.workers.dev/.well-known/x402`.

| Tool | Price | Description |
|---|---|---|
| `enterprise_intel_catalog` | Free | List all 12 live compliance & due-diligence tools |
| `kyb_entity_search` / `kyb_lei_lookup` | `$0.05` USDC | Live GLEIF Legal Entity Identifier (LEI) & corporate KYB verification |
| `tprm_vendor_trust` | `$0.05` USDC | Live vendor domain trust, DNS/TLS/RDAP & security posture |
| `oss_due_diligence` / `sarif_audit` | `$0.04–$0.05` USDC | Open-source package & GitHub supply-chain risk / SARIF findings |
| `sanctions_check` / `bin_risk` / `wikidata_entity` / `procurement_search` | `$0.04–$0.05` USDC | Sanctions screening, card BIN metadata, Wikidata entity & public procurement lookup |

`initialize`, `tools/list`, and `enterprise_intel_catalog` are free. Paid calls return x402 v2 payment requirements ($0.04–$0.05 USDC on Base or Solana; retry with `PAYMENT-SIGNATURE` or MCP `_meta["x402/payment"]`).
