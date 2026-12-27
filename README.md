# Label & DocuForge MCP Server — Offline ZPL Thermal Labels, GS1-128 & AcroForm PDF

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/maffiay/label-docuforge-mcp)
[![M8ven Score](https://m8ven.ai/badge/mcp/maffiay-label-docuforge-mcp-fmssa8?v=2549546badd64f0e9b71b1badad6e2a2)](https://m8ven.ai/mcp/maffiay-label-docuforge-mcp-fmssa8?s=readme)

Hosted Streamable HTTP MCP Server powered by [Apify](https://apify.com/recallradar-hq/label-docuforge-zpl-pdf) (`$5/month` free Apify credits included).

## Hosted MCP Endpoint

```
https://mcp.apify.com/?actors=recallradar-hq/label-docuforge-zpl-pdf
```

## Available MCP Tools

1. **`render_zpl_labels`** — Compile Zebra ZPL II (`^XA/^XZ`, `^FO/^FT`, `^A0/^AD`, `^GB`, `^BC`, `^BQ`, `^BX`, `^GF`, `^FR`, `^PQ`) into 203/300 DPI PNGs and merged 4×6/4×8/2×1 printable PDFs 100% offline in memory (zero Labelary 429 rate limits, zero PII leaks).
2. **`generate_gs1_carton_label`** — Strict GS1 Mod-10 check digit validation for `(00)` SSCC-18 and `(01)` GTIN-14 plus `(10)` Lot, `(17)` Expiry, `(21)` Serial. Outputs Vector SVG, PNG, Zebra `.zpl`, GS1 Digital Link QR, and 4×6 PDF.
3. **`inspect_pdf_form`** — Free field-discovery hook (`0` document compilation charges) inspecting any fillable AcroForm PDF and generating JSON/CSV fill templates.
4. **`batch_fill_pdf_form`** — Batch-fill text fields, checkboxes, dropdowns, and radio groups from JSON or CSV rows with tamper-proof `flatten: true` locking.

## Connect Claude Desktop / Cursor / Windsurf

See [`mcp-client-configs/claude-and-cursor.json`](./mcp-client-configs/claude-and-cursor.json).

## Free n8n Cloud Workflows

Import directly from `n8n-templates/`:
- `02-edi-856-to-zpl-warehouse-pipeline.json` — Enterprise 31-node dual-meter pipeline chaining EDI Supply-Chain Bridge (X12 856 parse, SSCC-18 audit & S3 quarantine) + Label & DocuForge (`rawBinary=true` 4×6 PDF render), parallel Google Drive & AWS S3 archival, Slack manifest & `Error Trigger`.
- `shopify-erp-zpl-batch-to-4x6-pdf-warehouse-print.json`
- `csv-webhook-batch-commercial-invoice-gs1-carton-labels.json`
- `edi-856-asn-to-gs1-128-zpl-carton-labels.json`

## Free Live Browser Tools & Related MCP Servers by RecallRadar HQ

- **Free Browser Tools Hub (Zero Login, HTTPS)**: https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/
  - [OutboundArmor Email Gateway Checker](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/) · [Polymarket vs. Kalshi Arbitrage Calculator](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/polymarket-kalshi-arbitrage/) · [GEO/AEO & `llms.txt` Auditor](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/geo-aeo-llms-auditor/) · [2026–2027 LLM API & GPU Cost Calculator](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/llm-gpu-cost-calculator/) · [Local Dev Tools Hub](https://maffiay.github.io/outbound-armor-b2b-domain-kyb-mcp/tools/dev-tools-hub/)
- **All Live Apify MCP Actors (`recallradar-hq`)**: [Apify Storefront](https://apify.com/recallradar-hq) · [EDI Supply-Chain Bridge](https://apify.com/recallradar-hq/edi-supply-chain-bridge) · [RecallRadar FDA/CPSC](https://apify.com/recallradar-hq/recall-radar-us-gov-monitor) · [OutboundArmor KYB](https://apify.com/recallradar-hq/outbound-armor-domain-kyb-probe)
