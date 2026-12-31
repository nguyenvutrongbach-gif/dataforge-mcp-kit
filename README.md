# DataForge Automation Suite — Apify MCP & Cloud API Toolkit

5 deterministic, ultra-lean (`512–1024 MB`) **Pay-Per-Event** Cloud APIs & **Model Context Protocol (MCP)** tools on Apify Store (`b123bg`) — **3× to 25× lower cost** than incumbents, zero monthly subscription, and `$0` billing on unreachable URLs, 404 career boards, and scanned PDF pages.

- **Interactive Browser Sandboxes & Free n8n Templates:** https://dataforge-tools.pages.dev/
- **Direct Downloadable n8n Blueprints:** https://dataforge-tools.pages.dev/templates
- **Official Apify Store Profile (5 Actors + 50 SEO Tasks):** https://apify.com/b123bg
- **Turnkey AI Search (GEO) & Technical SEO Audit Service:** https://dataforge-tools.pages.dev/audit-service
- **SitePulse Open Agentic Auditor & Community OAW Toolkit (MIT):** https://sitepulse-agentic.pages.dev/ ([GitHub](https://github.com/nguyenvutrongbach-gif/sitepulse-agentic))

---

## Included Tools

| Tool | Apify Actor | Pricing | Key Capabilities |
|---|---|---|---|
| **Dataset Merge & Dedup v0.3** | `b123bg/dataset-merge-dedup` | `$0.04 / 1K rows` | Merge datasets + Google Sheets/CSV URLs (~30K rows/sec), CRM suppression lists, `_domain` / `_companySlug` merge, E.164 phones, 260+ burner email detection, Free Excel CSV/JSONL. |
| **Tech Stack, SSL & DMARC v1.2** | `b123bg/website-tech-stack-detector` | `$1.00 / 1K sites` | 370+ web/AI/SaaS technologies, OWASP security headers (A–F), TLS/SSL expiry days, MX/SPF-10/DKIM/DMARC/MTA-STS/BIMI deliverability score, B2B/ATS contacts, Free CSV. |
| **10-ATS Career Jobs v1.2** | `b123bg/ats-career-jobs-scraper` | `$0.80 / 1K jobs` | Official public JSON job APIs across Workday, Greenhouse, Ashby, Lever, SmartRecruiters, Recruitee, Workable, Rippling, Pinpoint & Breezy + 158 tech boards, USD salaries, seniority & skills. |
| **Website SEO, CWV & GEO v0.3** | `b123bg/website-health-audit` | `$2.50 / 1K pages` | 55+ SEO/hreflang/Core Web Vitals HTML checks, Lighthouse v5 (mobile+desktop), broken links, WCAG, OWASP headers, 20 AI crawlers + `/llms.txt`, Free `PAGES_CSV`, `ISSUES_CSV` & HTML report. |
| **PDF to Markdown & RAG v0.3** | `b123bg/pdf-to-markdown` | `$0.002/PDF + $0.50/1K pages` | 2-column reading order, GFM tables + Free `TABLES_CSV` & `SEARCH_HITS_CSV`, page-cited keyword search, LLM context-window fit matrix, 10 share-link rewriters & contextual RAG chunks. |

## Quick MCP Setup (Claude Desktop, Cursor, Windsurf)

```json
{
  "mcpServers": {
    "dataforge-apify-suite": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "b123bg/dataset-merge-dedup,b123bg/website-tech-stack-detector,b123bg/ats-career-jobs-scraper,b123bg/website-health-audit,b123bg/pdf-to-markdown"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```
