# Webflow SEO Copilot

A collection of AI-powered SEO and AEO (Answer Engine Optimization) skills for Claude Code. Designed for Webflow sites but works with any CMS.

## Skills

| Skill | Command | Description |
|-------|---------|-------------|
| **Audit (Quick)** | `/audit {url}` | Pre-sale SEO/AEO maturity assessment from public URL |
| **Audit (Deep)** | `/audit:deep` | Post-sale audit with GSC + Webflow data |
| **Click Recovery** | `/click-recovery` | Find high-impression, low-CTR pages and fix meta tags |
| **Refresh Content** | `/refresh-content {url}` | Update outdated content with current facts/stats |
| **Keywords Opportunity** | `/keywords-opportunity` | Find striking distance keywords and content gaps |
| **Weekly Report** | `/weekly-report` | Week-over-week performance tracking |
| **Monthly Report** | `/monthly-report` | Month-over-month analysis with recommendations |
| **AEO Optimize** | `/aeo-optimize {url}` | Optimize pages for AI search (ChatGPT, Perplexity, Copilot) |
| **CMS Collection Setup** | `/cms-collection-setup` | Review or create SEO-optimized CMS collections |
| **Write Blog** | `/write-blog` | Create SEO/AEO-optimized blog content |
| **Topic Map** | `/topic-map` | Plan content clusters and pillar pages |
| **AI Visibility** | `/ai-visibility` | Track brand mentions in AI search engines |
| **AEO Onboard** | `/aeo-onboard {url}` | Bootstrap a brand for AEO tracking |
| **Getting Started** | `/getting-started` | First-time setup and configuration |

## Prerequisites

### Required MCP Servers

- **Google Search Console MCP** - [Installation](https://github.com/sofianbettayeb/gsc-mcp-server)
- **Webflow MCP** - [Documentation](https://developers.webflow.com/mcp/reference/overview)

### Optional MCP Servers

- **Bing Webmaster MCP** - For Bing/Edge data and AI search visibility (Bing powers Copilot, ChatGPT Browse)
- **Keywords Everywhere MCP** - [Installation](https://github.com/hithereiamaliff/mcp-keywords-everywhere)
- **PageSpeed MCP** - For Core Web Vitals data

## Installation

1. Clone this repository
2. Copy `CLAUDE.md` to `~/.claude/CLAUDE.md`
3. Copy skill folders to your Claude Code plugins directory
4. Configure your MCP servers

## Configuration

Copy `references/example-config.json` to `~/.claude/seo-copilot-config.json` and customize:

```json
{
  "business": {
    "name": "Your Company",
    "domain": "example.com"
  },
  "brandVoice": {
    "tone": "professional",
    "avoid": ["jargon", "buzzwords"]
  },
  "seo": {
    "metaTitleFormat": "- Your Brand",
    "primaryKeywords": ["keyword1", "keyword2"]
  }
}
```

## Maturity Model

Skills use a 5-level maturity model:

| Level | Name | Description |
|-------|------|-------------|
| 1 | Keywords | Basic keyword targeting |
| 2 | Answers | Content answers questions (FAQs, intent matching) |
| 3 | Structure | Topic clusters, internal linking, schema |
| 4 | Pillar | Authority on core topics, AI citations |
| 5 | Authority | Programmatic AEO, entity recognition |

## License

MIT
