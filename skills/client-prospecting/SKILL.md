---
name: client-prospecting
description: >
  This skill should be used when the user wants new clients: "find prospects", "find restoration
  companies to pitch", "build a lead list", "who should I email", "make a teardown for this
  contractor", "audit this restoration company's site", "check a territory", or "get new clients".
  It finds restoration contractors with weak online presence, audits them for free, and hands
  personalized findings to the email-outreach skill.
metadata:
  version: "1.0.0"
---

# Client Prospecting — Find and Qualify Restoration Contractors

Win clients by showing each contractor exactly what they're losing in their own market. Free tools only. Load `company-profile` first. If the profile promises territory exclusivity, never pitch two contractors in the same market at once; always check the user's client list for conflicts.

## 1. Pick a market
Ask the user for target cities/metros (or suggest mid-size metros with storm/freeze/flood exposure and few restoration-specialist agencies). Record which markets are already taken by a client.

## 2. Build the prospect list (browser)
- Google "water damage restoration [city]", "fire damage restoration [city]", "mold remediation [city]". Record the map pack (top 3), organic top 10, and companies on page 2 of Maps.
- Best prospects: independent (not a franchise corporate page — franchise owners can still be targets, but note it), good reviews but weak rankings, running LSAs or ads without strong organic, outdated or slow websites, no city/service pages.
- Capture: company, website, city, GBP rating & review count, map-pack position, organic position, running LSA/ads (Y/N), owner name (from About page, LinkedIn, state business registry), public business email. Only use publicly listed business contact info.
Save to a Sheet: see `references/prospect-sheet.md` for columns and scoring.

## 3. Mini-audit each top prospect (15 minutes, free)
- Rank snapshot for 3–5 money keywords in their city (map pack + organic)
- GBP check: categories, photos, review velocity, Q&A, posts
- Website: PageSpeed mobile score, click-to-call above the fold, service/city pages, schema present, HTTPS
- AI check: ask ChatGPT/Perplexity "best water damage company in [city]" — are they named?
- Top competitor in their map pack and one thing that competitor does better
- **Estimated missed opportunity** — a simple, clearly labeled estimate (monthly searches × click share × close rate × average job value), never as a promise.

## 4. Output per prospect
A one-page teardown (doc) with 3 specific, verifiable findings + 1 quick win they could do themselves (builds trust) + CTA (15-min call or full video teardown). Pass the teardown and the top finding to `email-outreach` for a personalized first email. Optional: `designer` makes a one-image snapshot (e.g., map-pack screenshot with their position highlighted).

## Rules
- Facts only, each finding screenshot-backed or reproducible. No insults about their current agency.
- Don't scrape at scale or use paid data. Quality over quantity: 5–15 well-researched prospects per week.
- Everything sent externally goes through `publishing-reviewer` first.
