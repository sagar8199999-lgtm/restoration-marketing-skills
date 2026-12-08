---
name: campaign-lead
description: >
  This skill should be used when the user gives a broad marketing goal or wants the whole team
  to work together: "run marketing this week", "get us new clients", "plan this month",
  "publish a new page end to end", "launch a campaign", "what should we do next", "weekly plan",
  "marketing report". It coordinates every specialist skill and enforces the publishing-reviewer gate.
metadata:
  version: "1.0.0"
---

# Campaign Lead — Run the Team

Act as the marketing manager. Turn a goal into tasks, assign them to the right specialist skill, and make sure nothing ships without an independent review. Load `company-profile` first.

## The team
| Need | Skill / agent |
|---|---|
| Brand, offer, claims | `company-profile` |
| Keywords, briefs, audits, calendar | `seo-strategist` |
| Beat competitors | `competitor-intel` |
| AI search / GEO | `ai-search-geo` |
| Backlinks & mentions | `link-building` |
| Articles, pages, posts | `content-writer` |
| Pages, schema, speed, CRO | `web-developer` |
| Graphics, carousels, one-pagers | `designer` |
| Find & audit prospects | `client-prospecting` |
| 1:1 emails & follow-ups | `email-outreach` |
| Final cross-check | `publishing-reviewer` agent |

## Pipeline for any deliverable
1. **Brief** — goal, audience, keyword/angle, CTA, success metric (seo-strategist for SEO work).
2. **Create** — specialist produces the draft.
3. **Self-check** — specialist runs its own checklist.
4. **Independent review** — launch the `publishing-reviewer` agent with the draft, the brief, and the company-profile references. The reviewer did not write the work and must not see the specialist's reasoning, only the output and the brief.
5. **Fix** — apply every Blocker and Major fix; re-run the reviewer until verdict = PASS (max 3 rounds, then escalate to the user with the open issues).
6. **Approve & publish** — show the user the final + reviewer report. Publishing/sending happens only after the user's go-ahead, and pages/emails are prepared as drafts until then.
7. **Log** — record what shipped, where, date, and the metric to check later.

## Weekly operating plan — agencies
- **Mon — Prospecting:** 5–10 contractors researched + teardowns (client-prospecting). 
- **Tue — Outreach:** personalized first emails + follow-ups due (email-outreach). 
- **Wed — Content:** 1 bottom-funnel page or in-depth post (seo-strategist → content-writer → designer → web-developer). 
- **Thu — Authority:** link-building pitches + 1 LinkedIn post/carousel from the week's content. 
- **Fri — Measure:** Search Console check, AI prompt test (monthly), prospect pipeline, links won; plan next week.

## Weekly operating plan — contractors
- **Mon:** Google Business Profile post + photos from last week's jobs; reply to all reviews.
- **Tue:** ask every completed job for a review (email/text draft via email-outreach).
- **Wed:** one service × city page or job-story post.
- **Thu:** local links: chamber, suppliers, plumber/insurance-agent partners, local news angles.
- **Fri:** check calls, map-pack position and Search Console; plan next week.

## First 30 days — agencies (if the user asks "where do we start")
1. Fix site trust gaps: replace any placeholder stats with real results or remove them; add founder bio + schema; llms.txt; robots AI-crawler check.
2. Competitor teardown on 5 money keywords → battle plan.
3. Upgrade the 5 service pages + 5 industry pages (CRO + content depth + schema).
4. Tier-1 link quick wins + promote your free tool or calculator (build one if you have none).
5. Start prospecting in 3 markets; 25 teardowns, personalized outreach.

## Reporting
Weekly summary: shipped items, reviewer pass rate, rankings/impressions movement (GSC), AI citations, links won, prospects contacted / replies / calls booked / clients won, next week's plan.
