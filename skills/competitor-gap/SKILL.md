---
name: competitor-gap
version: "1.0"
description: |
  Compare your content against a competitor to find semantic gaps, missing entities, and uncovered sub-topics.
  Use this skill when a competitor outranks you for a keyword, when planning a content refresh, when auditing existing articles, or when you need to understand why another page ranks higher.
  Triggers: competitor gap, content gap, why does X rank higher, competitor analysis, what am I missing, content comparison, gap analysis, competitor outranks me.
  Requires: WebFetch. Optional: GSC MCP (for your page's query data), Keywords Everywhere (for volume context).
  Workflow: Input → Fetch → Analyze → Gap Report → Action Plan.
  Command: /competitor-gap
---

# Competitor Gap Analysis

Find what a competitor covers that you don't. This skill compares your page against a competing page for a specific keyword and surfaces semantic gaps, missing entities, uncovered sub-topics, and structural differences.

**When to use this skill:**
- A competitor outranks you for a target keyword
- You're planning a content refresh and want to know what to add
- You're auditing an existing article before `/refresh-content`
- You want to understand why another page ranks higher
- Pre-write research: what do top results cover that you should include?

**What this skill does NOT do:**
- Rewrite your content (use `/refresh-content` or `/aeo-optimize` for that)
- Create new content (use `/write-blog` for that)
- Analyze technical SEO differences (use `/audit` for that)

---

## Prerequisites

- **Required**: WebFetch (to fetch both pages)
- **Optional**: [GSC MCP](https://github.com/sofianbettayeb/gsc-mcp-server) — to pull your page's current ranking queries
- **Optional**: [Keywords Everywhere MCP](https://github.com/hithereiamaliff/mcp-keywords-everywhere) — to validate which gaps have search volume
- **Optional**: [Webflow MCP](https://developers.webflow.com/mcp/reference/overview) — to read your page from CMS directly

See CLAUDE.md for standard MCP discovery, config loading, and abort guard.

---

## Workflow Overview

```
INPUT → FETCH → ANALYZE → GAP REPORT → ACTION PLAN
```

---

## Phase 0: Setup

### 0.1 MCP Discovery

Search for available tools:
- **WebFetch** (required): always available
- **GSC MCP** (optional): for query data on your page
- **Keywords Everywhere** (optional): for volume validation
- **Webflow MCP** (optional): for CMS content access

### 0.2 Load Config

Load `.claude/seo-copilot-config.json` if it exists. Extract:
- `business.name` — to identify branded content
- `seo.competitors` — to contextualize competitor
- `audience.primary` — to frame recommendations

### 0.3 Activity Log Check

Check `.claude/reports/{domain}/activity-log.md`:
- Note any recent `/refresh-content` or `/aeo-optimize` runs on your page
- Note any prior `/competitor-gap` runs on the same comparison

---

## Phase 1: Input Collection

Ask the user for:

1. **Your page URL** (required)
   - The page you want to improve

2. **Competitor page URL** (required)
   - The page that outranks you or that you want to compare against

3. **Target keyword** (required)
   - The keyword you're competing for
   - Used to contextualize the analysis

4. **Analysis depth** (optional, default: standard)
   - **Quick**: Heading and topic-level comparison only
   - **Standard**: Full semantic analysis with entity extraction
   - **Deep**: Standard + GSC query analysis + KE volume validation

---

## Phase 2: Fetch Content

### 2.1 Fetch Your Page

- Use WebFetch to retrieve full HTML
- If Webflow MCP available and page is CMS item, also fetch raw CMS content
- Extract:
  - Title and H1
  - All headings (H2, H3, H4) with hierarchy
  - Body text (strip nav, footer, sidebar)
  - Word count
  - Internal links
  - External links
  - Schema markup types
  - FAQ section (if present)
  - Tables and lists

### 2.2 Fetch Competitor Page

- Use WebFetch to retrieve full HTML
- Extract same elements as your page
- Note: we're analyzing public content only

### 2.3 Fetch Query Data (if GSC available)

For your page URL, pull:
- All queries with impressions in last 90 days
- Position, impressions, CTR for each
- This shows what you already rank for — gaps are topics NOT in this list

---

## Phase 3: Analyze Gaps

### 3.1 Structural Comparison

| Element | Your Page | Competitor | Gap? |
|---------|-----------|------------|------|
| Word count | X | Y | Competitor has Z% more/less |
| H2 sections | N | M | Competitor covers M topics vs your N |
| H3 sub-sections | N | M | Depth comparison |
| FAQ questions | N | M | FAQ coverage |
| Tables | N | M | Data presentation |
| Internal links | N | M | Internal linking depth |
| External citations | N | M | Authority signals |
| Schema types | [list] | [list] | Missing schema |

### 3.2 Topic Coverage Analysis

Extract the semantic topics from each page:

**Your page topics** (derived from H2s and key paragraphs):
- Topic 1
- Topic 2
- ...

**Competitor topics** (derived from H2s and key paragraphs):
- Topic A
- Topic B
- ...

**Gap analysis:**
- Topics competitor covers that you don't
- Topics you cover that competitor doesn't (your differentiators)
- Topics both cover but competitor goes deeper

### 3.3 Entity Extraction

Extract named entities from both pages:

| Entity Type | Your Page | Competitor | Gap |
|-------------|-----------|------------|-----|
| Tools/Products mentioned | [list] | [list] | Missing: [list] |
| People/Authors cited | [list] | [list] | Missing: [list] |
| Companies/Brands | [list] | [list] | Missing: [list] |
| Statistics/Data points | [count] | [count] | Competitor has X more |
| Dates/Timeframes | [list] | [list] | Freshness comparison |

### 3.4 Question Coverage

Extract questions addressed by each page (from H2/H3 headings, FAQ sections, PAA-style content):

**Questions competitor answers that you don't:**
- Question 1
- Question 2
- ...

These are direct content gaps — users searching these questions won't find answers on your page.

### 3.5 Depth Analysis

For each shared topic, compare depth:

| Shared Topic | Your Coverage | Competitor Coverage | Verdict |
|--------------|---------------|---------------------|---------|
| [Topic] | [X words, Y subsections] | [X words, Y subsections] | Competitor deeper / You're deeper / Similar |

### 3.6 Volume Validation (if KE available)

For each identified gap topic:
- Fetch related keyword volume from Keywords Everywhere
- Prioritize gaps that have search demand

| Gap Topic | Related Keywords | Monthly Volume | Priority |
|-----------|------------------|----------------|----------|
| [gap] | [keywords] | [volume] | High/Medium/Low |

---

## Phase 4: Gap Report

Output a structured report:

```markdown
# Competitor Gap Analysis

**Your page:** [URL]
**Competitor:** [URL]
**Target keyword:** [keyword]
**Analysis depth:** [quick/standard/deep]
**Date:** YYYY-MM-DD

---

## Executive Summary

[2-3 sentences: What's the main finding? Is the competitor significantly ahead, slightly ahead, or are you competitive? What's the single biggest gap?]

---

## Structural Comparison

[Table from 3.1]

**Key insight:** [One sentence on structural differences that matter]

---

## Content Gaps (Topics Competitor Covers That You Don't)

| # | Gap Topic | Why It Matters | Search Volume | Priority |
|---|-----------|----------------|---------------|----------|
| 1 | [topic] | [relevance to keyword] | [volume or N/A] | High |
| 2 | [topic] | [relevance] | [volume] | Medium |
| ... | ... | ... | ... | ... |

---

## Missing Entities

[List of tools, products, people, data points the competitor mentions that you don't]

**Most important to add:**
1. [Entity] — [why]
2. [Entity] — [why]
3. [Entity] — [why]

---

## Questions You Don't Answer

[List from 3.4]

**Recommended FAQ additions:**
1. [Question] — [suggested answer angle]
2. [Question] — [suggested answer angle]

---

## Your Differentiators (Keep These)

[Topics or angles you cover that competitor doesn't — these are your unique value]

---

## Depth Gaps

[Topics where competitor goes deeper — if you cover it, but not as thoroughly]

---

## Schema & Structure Gaps

- Missing schema types: [list]
- Structural improvements: [list]

---

## Action Plan

Based on this analysis, here's the recommended action plan:

### Must Add (High priority gaps with volume)
1. [Action item]
2. [Action item]

### Should Add (Medium priority)
1. [Action item]
2. [Action item]

### Consider Adding (Nice to have)
1. [Action item]

### Next Steps
- Run `/refresh-content [your URL]` to implement these gaps
- Run `/aeo-optimize [your URL]` after refresh to optimize for AI search
- Re-run `/competitor-gap` after updates to verify you've closed the gaps
```

---

## Phase 5: Save & Log

### 5.1 Save Report

Save to `./{domain}/reports/competitor-gap-{your-slug}-vs-{competitor-slug}-YYYY-MM-DD.md`

### 5.2 Activity Log

Append to `./{domain}/reports/activity-log.md`:

```
| YYYY-MM-DD | /competitor-gap | Compared [your page] vs [competitor]. Found [N] topic gaps, [M] missing entities. Top gap: [description]. |
```

---

## Integration with Other Skills

| After finding gaps... | Use |
|-----------------------|-----|
| Implement content gaps | `/refresh-content [URL]` |
| Optimize for AI search | `/aeo-optimize [URL]` |
| Create new content for gap topic | `/write-blog` |
| Check if gaps have volume | `/keywords-opportunity:discover` |
| Full site gap analysis | `/audit:deep` then `/competitor-gap` on key pages |

---

## Error Handling

| Error | Action |
|-------|--------|
| Your page URL not accessible | Stop: "Could not fetch your page. Check the URL is correct and publicly accessible." |
| Competitor URL not accessible | Stop: "Could not fetch competitor page. Check the URL is correct." |
| Competitor is paywalled | Warn: "Competitor page appears to be paywalled. Analysis limited to accessible content." |
| No significant gaps found | Report: "Your page covers similar ground to the competitor. Focus on depth, freshness, or differentiation rather than topic gaps." |
| KE unavailable | Continue without volume data, note in report |
| GSC unavailable | Continue without query data, note in report |
