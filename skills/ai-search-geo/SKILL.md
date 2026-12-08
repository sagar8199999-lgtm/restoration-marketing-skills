---
name: ai-search-geo
description: >
  This skill should be used when the user asks about AI search, GEO (generative engine optimization),
  AEO (answer engine optimization), "show up in ChatGPT", "get cited by Perplexity", Google AI Overviews,
  llms.txt, AI crawlers in robots.txt, AI visibility audit, citability, or brand mentions for AI —
  for the user's site or a prospect's restoration site.
metadata:
  version: "1.0.0"
---

# AI Search / GEO Specialist

Make the brand the one AI assistants name and cite. If the user is an agency, this skill also produces client-ready GEO audits. Free tools only. Load `company-profile` first.

## GEO score (0–100) — weighted
| Area | Weight | What to check |
|---|---|---|
| AI citability | 25% | Self-contained answer passages (~130–170 words) that answer one question directly with facts; question-style H2s; definitions; tables |
| Brand authority & mentions | 20% | Mentions on Reddit, YouTube, LinkedIn, podcasts, industry sites, review/agency directories; consistency of brand facts |
| Content quality / E-E-A-T | 20% | Named expert author with bio and credentials, first-hand experience, sources, freshness dates |
| Technical access | 15% | Server-rendered HTML (content visible without JS), speed, HTTPS, no blocks on key pages |
| Structured data | 10% | Organization (+sameAs), Person, Article, Service, FAQPage, SoftwareApplication for tools |
| Platform optimization | 10% | Presence where each engine pulls from (Bing index for ChatGPT/Copilot; Google index for AI Overviews; Reddit/forums for Perplexity) |
Show the score with the evidence for each area and what moves it.

## Audit steps (free)
1. **Live prompt test:** ask ChatGPT, Perplexity, Gemini, Copilot and Google (AI Overview) 10 buyer prompts, e.g. "best SEO company for restoration contractors", "how do water damage companies get more leads", "is LSA worth it for restoration". Record: are we named? cited (with link)? who is? Repeat monthly in the same sheet.
2. **AI crawler access:** open `/robots.txt`; confirm GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended, Bingbot, Applebot-Extended aren't blocked (unless the user chooses to block training-only bots). Recommend explicitly.
3. **llms.txt:** read the whole `/llms.txt` (not just the top) before judging it; if missing, generate one (see `references/llms-txt-template.md`) — hand to `web-developer`.
4. **Citability pass:** for each key page, rewrite or add answer blocks: question H2 → 1–2 sentence direct answer → supporting facts/numbers with sources → short list/table.
5. **Entity consistency:** identical brand name, founder name, description, and services across site, LinkedIn, directories, GBP, Crunchbase. Organization schema `sameAs` lists them.
6. **Bing:** verify in Bing Webmaster Tools, submit sitemap, use IndexNow if the CMS supports it — Bing feeds several AI assistants.
7. **Mentions plan:** coordinate with `link-building` for genuine Reddit/YouTube/podcast/LinkedIn presence.

## Output
GEO scorecard + prompt-test table + prioritized fixes (each with: basis, dependency, how to verify, expected time to see change). For prospects, produce a 1-page version for `client-prospecting`/`email-outreach`.
