---
id: OPS-MCP-001
title: MCP Stack — The 3 MCPs Every Agency Needs
tags: [mcp, tools, meta-ads, firecrawl, playwright, setup]
date: 2026-06-04
related: [OPS-FRM-001, MKT-ADS-001]
---

# MCP Stack — The 3 Core MCPs

MCPs (Model Context Protocol servers) give Claude the ability to act in external tools. Without them, Claude can think but can't DO anything outside the chat.

---

## The 3 MCPs

### 1. Meta Ads MCP (installed)
**What it does:** Pull live ad performance data, audit campaigns, build new campaigns — all without opening Ads Manager.

Real data example: "your CPA on Campaign X is $42, target is $30, here's what to kill and what to scale."

```json
{
  "meta-ads": {
    "command": "npx",
    "args": ["-y", "@meta/ads-mcp-server"],
    "env": { "META_ACCESS_TOKEN": "your-token-here" }
  }
}
```
Token expires every 60 days. Re-auth: `meta-ads-mcp auth`

---

### 2. Firecrawl MCP
**What it does:** Scrape any website at scale. Returns clean markdown for research, copy, or competitive analysis. VOC research in minutes instead of days.

```json
{
  "firecrawl": {
    "command": "npx",
    "args": ["-y", "firecrawl-mcp"],
    "env": { "FIRECRAWL_API_KEY": "fc-xxxxxxxxxxxxx" }
  }
}
```
Free tier: 500 pages/month. Get key at firecrawl.dev.

---

### 3. Playwright MCP
**What it does:** Controls a real browser. Use for sites that block HTTP scraping, logging into Meta Ad Library, taking screenshot proof for client reports.

```json
{
  "playwright": {
    "command": "npx",
    "args": ["-y", "@playwright/mcp"]
  }
}
```
Install: `npm install -g @playwright/mcp && npx playwright install chromium`

---

## Power Combo Example

Meta Ads + Firecrawl + Playwright:
> "Find competitors in Meta Ad Library for 'cold plunge'. Pull their top 5 ads. Scrape their landing pages. Screenshot their checkout flow. Compare to our client."

That's a $5K research project, done in 10 minutes.

---

## Common Issues

- MCP not showing: restart Claude after editing settings.json
- Meta auth error: token expires every 60 days, re-auth with `meta-ads-mcp auth`
- Playwright won't open: `npx playwright install chromium`

---

## Bonus MCPs Worth Knowing

| MCP | Use Case |
|-----|----------|
| Chroma | Custom vector memory/knowledge |
| Google Drive | Client deliverables in Drive |
| Slack | Team communications |
| Notion | Client project tracking |
| Stripe | Revenue tracking |
