# Apify Zero-Browser B2B Data, Compliance & GEO Templates (n8n + MCP + Clay)

Fast, zero-browser API Actors built purely on **HTTP, DNS-over-HTTPS (DoH), IANA RDAP, and official government/registry APIs** — averaging **~`$0.06` per 1,000 results in platform compute** with <3s execution times and **Limited Permissions**.

All **10 n8n workflows** in `./templates/` are pre-configured with native **n8n Data Tables** (automatic upsert deduplication), retry logic, and digest summaries — including **1 flagship multi-stage B2B qualification pipeline**, **5 daily scheduled delta monitors**, and **4 interactive n8n Form web apps**.

---

## Flagship Multi-Stage Pipeline & 9-Actor Portfolio Templates

| # | Actor & Use Case | Price / 1k | Apify Store | Ready n8n Template |
|---|---|---|---|---|
| 10 | **Flagship: B2B Outbound, KYB & GEO AI Engine** (Trust + GEO + EU KYB + Gemini AI + Gmail Draft + Google Sheets + Slack + Error Trigger) | `$2.00 + $3.00 + $5.00` | [Domain Trust](https://apify.com/sviat-boilo-tools/domain-trust-profiler) + [AI-Readiness](https://apify.com/sviat-boilo-tools/ai-readiness-auditor) + [EU KYB](https://apify.com/sviat-boilo-tools/eu-kyb-compliance-screener) | [`10-b2b-lead-trust-geo-pipeline.json`](./templates/10-b2b-lead-trust-geo-pipeline.json) *(29-Node AI + CRM System)* |
| 1 | **Public Tenders Monitor** (EU TED, UK Find a Tender & Ukraine Prozorro) | `$5.00` | [Open Actor](https://apify.com/sviat-boilo-tools/public-tenders-monitor) | [`01-public-tenders-monitor.json`](./templates/01-public-tenders-monitor.json) |
| 2 | **EU New Company Registrations Feed** (Norway Brønnøysund, Finland PRH & GLEIF) | `$4.00` | [Open Actor](https://apify.com/sviat-boilo-tools/eu-new-companies-feed) | [`02-eu-new-companies-feed.json`](./templates/02-eu-new-companies-feed.json) |
| 3 | **Remote Tech Jobs Feed** (Himalayas, RemoteOK, Remotive, Arbeitnow & Jobicy) | `$2.00` | [Open Actor](https://apify.com/sviat-boilo-tools/remote-tech-jobs-feed) | [`03-remote-tech-jobs-feed.json`](./templates/03-remote-tech-jobs-feed.json) |
| 4 | **SEC EDGAR Newly Funded Startups** (Form D + Greenhouse/Lever/Ashby Hiring) | `$15.00` | [Open Actor](https://apify.com/sviat-boilo-tools/sec-funded-startups) | [`04-sec-funded-startups.json`](./templates/04-sec-funded-startups.json) |
| 5 | **Package Release & CVE Security Radar** (npm, PyPI, Crates.io, Go + OSV.dev) | `$2.00` | [Open Actor](https://apify.com/sviat-boilo-tools/package-release-cve-radar) | [`05-package-release-cve-radar.json`](./templates/05-package-release-cve-radar.json) |
| 6 | **Domain Trust & Cold Email Deliverability** (MX, SPF, DMARC, RDAP age, SaaS DNS) | `$2.00` | [Open Actor](https://apify.com/sviat-boilo-tools/domain-trust-profiler) | [`06-domain-trust-profiler.json`](./templates/06-domain-trust-profiler.json) *(Web Form)* |
| 7 | **AI-Readiness (`llms.txt`) & GEO Auditor** (AI Bot `robots.txt` + Schema.org) | `$3.00` | [Open Actor](https://apify.com/sviat-boilo-tools/ai-readiness-auditor) | [`07-ai-readiness-geo-auditor.json`](./templates/07-ai-readiness-geo-auditor.json) *(Web Form)* |
| 8 | **EU KYB & Compliance Screener** (EU VIES VAT + GLEIF LEI + OFAC/UN Sanctions) | `$5.00` | [Open Actor](https://apify.com/sviat-boilo-tools/eu-kyb-compliance-screener) | [`08-eu-kyb-compliance-screener.json`](./templates/08-eu-kyb-compliance-screener.json) *(Web Form)* |
| 9 | **Shopify Store Gap Profiler** (SKUs, Pricing, 30+ Apps, Pixels & Outreach Hook) | `$5.00` | [Open Actor](https://apify.com/sviat-boilo-tools/shopify-store-gap-profiler) | [`09-shopify-store-gap-profiler.json`](./templates/09-shopify-store-gap-profiler.json) *(Web Form)* |

---

## Quick Start: n8n (3 Steps)

1. **Import any workflow** from [`./templates/`](./templates/) into your n8n instance (`Workflow → Import from file`).
2. **Create one Custom Auth (`httpTemplatedCustomAuth`) credential** in n8n with your [Apify API Token](https://console.apify.com/account/integrations):
   ```json
   {
     "headers": {
       "Authorization": "Bearer YOUR_APIFY_TOKEN"
     }
   }
   ```
   and attach it to the HTTP Request node.
3. **Create a matching n8n Data Table** (columns match the node schema shown in the Upsert node), select it in the Data Table node, and click **Publish / Activate**.

---

## Quick Start: MCP Server (Claude Desktop, Cursor, Windsurf)

Connect any or all of these Actors directly as live tools inside AI coding assistants and agents using Apify's hosted MCP endpoint:

```json
{
  "mcpServers": {
    "apify-b2b-suite": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com/?actors=sviat-boilo-tools/domain-trust-profiler,sviat-boilo-tools/ai-readiness-auditor,sviat-boilo-tools/eu-kyb-compliance-screener,sviat-boilo-tools/shopify-store-gap-profiler,sviat-boilo-tools/sec-funded-startups,sviat-boilo-tools/eu-new-companies-feed,sviat-boilo-tools/public-tenders-monitor,sviat-boilo-tools/remote-tech-jobs-feed,sviat-boilo-tools/package-release-cve-radar",
        "--header",
        "Authorization: Bearer YOUR_APIFY_TOKEN"
      ]
    }
  }
}
```

---

## Quick Start: Clay HTTP API Enrichment

All Actors support Apify's synchronous dataset endpoint for direct **Clay HTTP API** column enrichment:

- **Method:** `POST`
- **Endpoint:** `https://api.apify.com/v2/acts/Sviat-boilo-tools~<actor-slug>/run-sync-get-dataset-items`
- **Headers:**
  - `Authorization: Bearer YOUR_APIFY_TOKEN`
  - `Content-Type: application/json`
- **Example Body (`domain-trust-profiler`):**
  ```json
  {
    "domains": ["{{Company Domain}}"],
    "includeRdap": true,
    "includeSubdomains": false
  }
  ```

---

## License

MIT — see [`LICENSE`](./LICENSE).
