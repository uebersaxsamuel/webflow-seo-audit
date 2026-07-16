# Changelog

All notable changes to Webflow SEO Copilot skills are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)

---

## [1.1.0] - 2026-07-16

### Added
- **New skill**: `/competitor-gap` — Compare your content against competitors to find semantic gaps, missing entities, and uncovered sub-topics
- **AI Answer Risk classification** in `/keywords-opportunity` — Classify queries by zero-click risk (HIGH/MEDIUM/LOW) to prioritize defensible keywords
- **E-E-A-T Scoring Rubric** in `/audit:deep` — Structured rubric with point-based scoring for Experience, Expertise, Authoritativeness, Trustworthiness
- **SERP Analysis phase** in `/write-blog` — Mandatory analysis of top-ranking content before outlining (word count, format, PAA questions, AI Overviews)
- **Source Credibility Filter** in `/write-blog` — Credibility classification for external sources (High → Very Low) with guidance on which to use/avoid
- **Platform-Specific AEO Rules** in `/aeo-optimize` — Distinct optimization guidance for Google AI Overviews, Perplexity/ChatGPT, and Microsoft Copilot

### Changed
- **Schema detection warning** in `/audit` and `/audit:deep` — WebFetch cannot reliably detect JS-injected JSON-LD; now warns instead of false-failing

---

## [1.0.0] - 2026-07-16

### Added
- Initial release of 14 SEO/AEO skills
- **Audit skills**: `/audit`, `/audit:deep`
- **CTR & content**: `/click-recovery`, `/refresh-content`, `/write-blog`
- **Keyword research**: `/keywords-opportunity`
- **Reporting**: `/weekly-report`, `/monthly-report`
- **AEO**: `/aeo-optimize`, `/aeo-onboard`, `/ai-visibility`
- **Structure**: `/cms-collection-setup`, `/topic-map`
- **Setup**: `/getting-started`
- Bing Webmaster MCP support across all relevant skills
- Shared conventions in `CLAUDE.md`
- Example config for OnApply in `references/example-config.json`
