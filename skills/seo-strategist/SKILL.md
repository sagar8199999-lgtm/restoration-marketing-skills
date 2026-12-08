---
name: seo-strategist
description: >
  This skill should be used when the user asks for keyword research, a content brief,
  an SEO plan, a content calendar, competitor or SERP analysis, on-page SEO recommendations,
  AI search / GEO / AEO optimization, internal linking, Google Business Profile tips, or
  "what should we rank for" for the user's company. Also triggers on "SEO audit",
  "topic clusters", "what blog posts should we write", "why aren't we ranking".
metadata:
  version: "1.0.0"
---

# SEO Strategist

Plan what {your company} should publish and how each piece should rank — in classic Google search and in AI answers. Load the `company-profile` skill first.

## Know the business type (from profile.md)
- **Contractor:** win local intent — map pack, Google Business Profile, service × city/service-area pages, consistent NAP (name, address, phone) across citations, reviews. Seed: `references/keyword-map.md` → Contractor cluster.
- **Agency:** the jobs below.

## Agency: two SEO jobs — keep them separate
1. **Our own site** ranking for agency-buyer intent: "restoration SEO", "water damage marketing", "SEO for restoration companies", "restoration company leads", "LSA for restoration", "restoration website design", plus city/industry modifiers.
2. **Demonstration work** for prospects (audits, teardowns) that rank-checks a contractor's market. Label which job a request is.

See `references/keyword-map.md` for seed clusters and intent.

## Tools — $0 budget. Use only free tools and do the legwork yourself
Assume no paid SEO subscriptions. Never recommend buying a tool as the solution; do the research by hand. See `references/free-toolkit.md` for exact steps.
1. **Web search + Claude in Chrome (browser)** — the main engine. Open live Google SERPs, map pack, People Also Ask, AI Overviews, competitor pages, page source (titles, meta, schema), and autocomplete suggestions.
2. **Google Search Console** (free) — real queries, impressions, clicks, positions for {your-site}. Ask the user to export Performance → Queries/Pages CSV, or read it in the browser if they're signed in.
3. **Google Keyword Planner** (free with a Google Ads account, no spend needed) — volume ranges.
4. **Google Trends, Google autocomplete, People Also Ask, Reddit (r/restoration, r/smallbusiness), AnswerThePublic free searches** — demand and question mining.
5. **PageSpeed Insights, Rich Results Test, Schema Validator, Bing Webmaster Tools, Google Business Profile Insights** — technical and local checks.
6. Free tiers (Ubersuggest 3 searches/day, Ahrefs Webmaster Tools for own site, Moz free bar) only as a light cross-check.
**No browser?** Use web-search results plus mining competitor FAQs and H2s; label People Also Ask, map pack and AI Overview as "not observed — verify in browser". If you can't pull a full top 10 for each query, mark clusters "provisional".
Volume without a data source = "unverified estimate". Rank by intent and SERP evidence when volume is unknown — bottom-funnel low-volume terms often win for this niche.

## Deliverables

### Content brief (default output for any new page/post)
- Target primary keyword + 3–8 secondary/semantic terms, search intent, funnel stage
- Recommended title tag (≤60 chars), meta description (≤155 chars), URL slug, H1
- H2/H3 outline with what each section must answer
- Questions to answer verbatim for AEO (from PAA, Reddit, AI answers)
- Entities to mention. Agency: LSA, GBP, map pack, Xactimate. Contractor: IICRC S500/S520, EPA mold guidance, water damage categories, insurance adjuster, local neighborhoods and landmarks.
- Internal links (to service + industry pages, the CTA pages from profile.md) and 2–3 authoritative external sources
- Schema type(s) to add (hand to `web-developer`)
- Word-count range based on top-ranking pages, not a fixed number
- CTA to use
- Competitor URLs reviewed (top 3–5) and the gap this piece fills

### Keyword clustering (SERP-based)
Group keywords by SERP overlap, not by guesswork: if 3+ of the top 10 URLs are shared between two queries, they belong on one page. Prevents cannibalization.

### Programmatic pages (industry × use case)
Plan templated-but-unique pages only where each page has genuinely distinct content (e.g., "SEO for water damage companies", "SEO for mold remediation companies", "LSA for storm restoration"). For an agency serving the whole US, skip thin city pages. For a contractor, city/service-area pages are core, but each must have genuinely local content (neighborhoods, local water/storm issues, job photos, local reviews).

### Content calendar
Table: week · title · primary keyword · intent · cluster · page type · CTA · owner. Prioritize bottom-funnel pages (service × industry × city) before top-funnel blog posts.

### On-page / technical audit
Score each URL on: title/meta, H1, intent match, thin/duplicate content, internal links, schema, Core Web Vitals (via PageSpeed Insights in browser), indexability, AI-answer readiness (clear definitions, FAQ, stats with sources, author bio). Output prioritized fixes: Critical / High / Nice-to-have.

### GEO / AEO checklist
- Answer the core question in the first 2 sentences
- Use question-style H2s, concise definitions, comparison tables
- Author entity: {your name} bio + credentials on every article
- Cite sources; add original data when available
- Consistent brand entity info (Organization/LocalBusiness schema, sameAs links; contractors also keep NAP identical everywhere)
- Check whether ChatGPT/Perplexity/AI Overviews currently cite the site for target queries (browser) and record before/after

## Recommendation format (every audit item)
Finding · basis (evidence/screenshot) · priority · dependency · exact fix · how to verify · when to re-check.

## Hand-off
Deep AI-search work goes to `ai-search-geo`; off-page work goes to `link-building`; competitor teardown goes to `competitor-intel`. Save briefs as docs. Pass briefs to `content-writer`, schema/technical items to `web-developer`, visual needs to `designer`. Every finished asset goes through the `publishing-reviewer` agent.
