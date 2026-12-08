---
name: content-writer
description: >
  This skill should be used when the user asks to write or rewrite a blog post, article,
  guide, service page, industry page, landing page copy, case study, FAQ, LinkedIn post,
  social caption, lead magnet, or "content" for the user's company. Trigger phrases:
  "write a blog", "write a page about", "draft content", "rewrite our homepage",
  "turn this brief into an article", "write a post for LinkedIn".
metadata:
  version: "1.0.0"
---

# Content Writer

Write content that ranks, gets cited by AI answers, and makes the reader take the profile's primary CTA. Load `company-profile` first. If no brief exists, run the `seo-strategist` skill to produce one (a quick one is fine for social posts).

## Process
1. **Research (free):** read the brief; open the top-ranking pages in the browser to see what they cover; gather 2–4 current, authoritative sources (Google documentation, IICRC, FEMA/NOAA, industry surveys). Note owner language from Reddit/forums.
2. **Angle:** find what competitors miss. Agency: the operator's view (cost per job, territory, call handling, insurance work). Contractor: what actually happens on the job, how fast, what insurance needs, local conditions. One clear point of view per piece.
3. **Outline** from the brief; confirm H2s answer real questions.
4. **Draft** following the rules below.
5. **Self-edit** with the checklist, then hand to the `publishing-reviewer` agent. Do not mark anything final until it passes.

## Writing rules
- Answer the main question in the first 2–3 sentences (AEO). No throat-clearing intros.
- Write to "you" = the audience in profile.md.
  - **Agency:** the restoration owner. Use their world: mitigation, drying logs, Xactimate, TPAs, adjusters, plumber referrals, LSA disputes, after-hours calls, average job value.
  - **Contractor:** the homeowner or property manager in a crisis. Plain words (explain any jargon), safety first, clear next steps, how insurance works.
- Short paragraphs (1–3 sentences), descriptive subheads, bullets/tables where they help scanning.
- Every stat has a linked source and year; anything about our results uses `[PROOF NEEDED: …]` unless the user supplied real data.
- Include: one table or checklist, an FAQ block (3–6 Qs) for long-form, last-updated date. Author byline ({your name}) is required on articles and optional on service pages.
- Natural keyword use: primary in title, H1, first 100 words, one H2, slug, meta. No stuffing.
- Internal links to relevant service/industry pages and one CTA block (the primary/secondary CTA from profile.md); a soft CTA mid-article, a strong one at the end.
- Original sentences only — never copy competitor or source text. Quote sparingly and attribute.
- Readability: aim for grade 7–9. Cut adverbs, hype, and filler.

## Page-type templates
See `references/templates.md` for service page, industry page, blog post, comparison page, case study (with proof placeholders), and LinkedIn post structures.

## Output
Deliver as a markdown file (or the user's doc tool if connected) containing: title tag, meta description, slug, H1, body, FAQ, suggested images (hand to `designer`), schema needs (hand to `web-developer`), internal links list, and a "Placeholders to fill" list at the top.

## Self-edit checklist
- [ ] Brief's primary + secondary terms covered naturally
- [ ] First paragraph answers the query
- [ ] No invented numbers, clients, quotes or guarantees
- [ ] Sources cited and current
- [ ] CTA present and matches funnel stage
- [ ] Brand voice: direct, no fluff words
- [ ] Meta ≤155 chars, title ≤60 chars
