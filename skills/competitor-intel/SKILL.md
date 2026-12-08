---
name: competitor-intel
description: >
  This skill should be used when the user asks to "check competitors", "how do we outrank X",
  "competitor analysis", "who ranks for restoration SEO", "what are other restoration agencies doing",
  "find content gaps", "steal their keywords", or wants a battle plan to beat the agencies or contractors
  that currently rank for their money keywords.
metadata:
  version: "1.0.0"
---

# Competitor Intel — Outrank the Agencies

Find exactly why competing agencies rank and build a plan to beat them, using only free tools (web search + Claude in Chrome). Load `company-profile` first.

## Competitors
List them in the company profile (`Competitors to watch`). If empty, discover them: whoever holds the top 10 organic spots, the map pack and AI-assistant answers for the money keywords. Expect a mix of generalist agencies with restoration landing pages (easiest to beat on depth and specificity) and restoration/home-services specialists. Log teardowns with `references/teardown-log.md`.

## Process
1. **Pick 5–10 money keywords** (from `seo-strategist` keyword map), e.g. "restoration seo", "water damage seo", "seo for restoration companies", "restoration marketing agency", "LSA for restoration".
2. **Snapshot each SERP** in the browser: top 10 organic URLs, map pack, ads, PAA questions, AI Overview citations. Also ask ChatGPT/Perplexity "best SEO agency for restoration companies" and note who is named.
3. **Teardown each top URL:** title, H1, H2 outline, word count, schema, internal links, author/E-E-A-T signals, proof (case studies, numbers, reviews), offer and CTA, page speed (PageSpeed Insights), last-updated date, `site:` page count for their restoration cluster.
4. **Find gaps** — score our page vs. theirs on: depth, restoration specificity, proof, freshness, speed, schema, internal-link cluster size, AI-citation presence, offer strength.
5. **Battle plan** — for each keyword: the page we need (new or upgrade), the angle that beats them, missing subtopics, links to earn, and expected difficulty. Prioritize keywords where top results are generalist pages, thin, or outdated.

## Angles that beat generalist competitors
- Your differentiators from profile.md, stated concretely.
- Restoration-only depth: LSA dispute handling, TPA/insurance work, storm surge playbooks, after-hours call handling.
- Free tools (graders, calculators) and original data as linkable assets.
- Founder-led expertise and real credentials as E-E-A-T.

## Rules
- Never copy their copy, structure verbatim, or make claims about them you can't verify. Compare by category, not by attacking named firms in public content.
- Date every snapshot; rankings change.

## Output
A doc with: SERP snapshot table, competitor teardown table, gap scorecard, prioritized battle plan (top 10 actions), and briefs requested from `seo-strategist`. Send through `publishing-reviewer` if any of it will be published.
