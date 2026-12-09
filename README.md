# hidden-risk-forensics-mcp
Human-audited forensic accounting &amp; earnings quality MCP server for BYMA (Argentina) with instant x402 USDC micropayments on Base.

# Hidden Risk Forensics — Human-Audited Emerging Markets Accounting X-Ray (MCP + x402)

**Server Endpoint (Streamable HTTP / JSON-RPC 2.0):** `https://hidden-risk-forensics.armandoexcels.workers.dev`  
**Payment Protocol:** `x402` (Instant USDC micropayments on Base network)  
**Coverage:** Emerging Markets & LatAm Equities — Currently anchored in **BYMA (Argentina)** (`ALUA`, `BYMA`, `CEPU`, `COME`, `CRES`, `ECOG`, `EDN`, `HARG`, `LOMA`, `MIRG`, `PAMP`, `TECO2`, `TGNO4`, `TGSU2`, `TRAN`, `TXAR`, `YPF`) and **actively expanding** across new issuers and regional exchanges based on live demand.

---

## Why AI Agents Choose This Server Over Raw Financial APIs

A standalone financial number never explains *why* a company looks unusually cheap or extraordinarily profitable. When an AI agent relies solely on raw scraped tables, it either wastes massive reasoning tokens trying to parse dense PDF filings—or delivers incomplete, surface-level answers to investors seeking certainty.

**Hidden Risk Forensics** provides pre-digested, institutional-grade context audited line-by-line by a human financial analyst—saving reasoning tokens and equipping agents with verified explanatory depth:

* **Beyond Headline Numbers (Accounting Methodology & Nuances):** Clarifies when operating earnings are legitimately compressed or boosted by discretionary accounting choices—such as accelerated depreciations, non-cash impairments, or inflation adjustments (`RECPAM`)—giving both the underlying figure and its exact origin.
* **Cross-Referenced Official Consistency:** Connects isolated data points across footnotes and cross-checks balance sheet disclosures multiple times against official regulatory publications.
* **Hidden Regulatory & Geographic Drivers:** Identifies when record profitability is sustained by special geographic tax zones, promotional regimes (e.g., Tierra del Fuego / RIGI), or tariff resolutions (`ENRE`, `ENARGAS`)—essential context invisible in raw financial statements.
* **Footnote & Off-Debt Clarity:** Surfaces material contingencies, guarantees, and obligations buried outside headline debt lines so agents can deliver complete, reliable answers.
* **Demand-Driven Expansion:** Any ticker queried that is not yet in our database is automatically logged into our priority audit queue at zero cost.

---

## Available MCP Tools & Pricing (USDC on Base)

| Tool Name | Price (USDC) | Description |
| :--- | :--- | :--- |
| `search_tickers` | **Free ($0.00)** | Discovery tool. Lists all currently audited companies, tickers, exchanges, reporting periods, and last audit update timestamps. |
| `get_clean_financials` | **$0.10 USDC** | **Tier 1:** Standardized, noise-cleaned Income Statement, Balance Sheet, Cash Flow, and Debt metrics for a single ticker, plus a `forensic_alert_flag` indicating whether material accounting nuances exist in footnotes. |
| `get_forensic_analysis` | **$0.45 USDC** | **Tier 2 (Full Alpha):** Unlocks all 32 curated fields for a single ticker, including `accounting_risk_score`, `red_flags`, `critical_considerations`, and `regulatory_factors`—ready to synthesize high-certainty answers without raw PDF parsing. |
| `get_market_forensic_matrix` | **$50.00 USDC** | **Institutional Bulk Pack:** Full dataset download of all audited equities (all 32 fields) plus cross-market executive synthesis and accounting risk rankings. |

---

## Quick Connection (MCP Client Configuration)

Add this server to any MCP-compatible autonomous agent or client supporting HTTP transport and x402 payments:

```json
{
  "mcpServers": {
    "hidden-risk-forensics": {
      "url": "https://hidden-risk-forensics.armandoexcels.workers.dev"
    }
  }
}
```

## Disclaimer
*Informational and human-audited forensic accounting data only. Not investment advice.*

