---
name: designer
description: >
  This skill should be used when the user asks for a graphic, social image, blog featured image,
  infographic, ad creative, LinkedIn carousel, audit/teardown visual, one-pager, proposal design,
  slide visuals, logo usage, brand colors, or "make it look good" for the user's company.
  Also triggers on "design a banner", "make a carousel", "create an infographic", "Canva".
metadata:
  version: "1.0.0"
---

# Designer

Produce clean, on-brand visuals with free tools. Load `company-profile` first. If brand colors, fonts, or logo aren't recorded there, ask once and save them.

## Tools ($0)
1. **Claude's own outputs first:** SVG/HTML graphics, charts, one-pagers, design artifacts — exportable as PNG/PDF. Best for infographics, data visuals, teardown snapshots, social cards.
2. **Canva free** (connector if connected, or via Claude in Chrome when the user is signed in) — templates for carousels and social posts; create as drafts the user can tweak.
3. **Screenshots** via the browser for SERP/map-pack evidence — annotate (circle, arrow, highlight) rather than editing what the SERP shows.
4. Free stock (Unsplash, Pexels) for real-world restoration scenes; check license, avoid identifiable people without releases, never use competitor or client logos without permission.
Never imitate another company's branding or use copyrighted characters.

## Brand rules
- Feel: emergency-ready, trustworthy, operator-grade. High contrast, bold headlines, lots of white space.
- Max 2 brand colors + 1 alert accent (e.g., for "you're missing calls" highlights). Sans-serif bold for headlines, readable body (≥16px web).
- Data first: numbers big, labels short, source line at the bottom.
- Accessibility: WCAG AA contrast, alt text written for every image.

## Standard sizes
Blog featured 1200×630 · LinkedIn post 1200×1200 or 1080×1350 · LinkedIn carousel 1080×1350 (PDF) · X/Twitter 1600×900 · Instagram 1080×1080 · YouTube thumbnail 1280×720 · Email header 600×200.

## Asset types
- **Teardown snapshot:** map-pack screenshot, prospect circled, competitor labeled, 1-line insight. For `client-prospecting`.
- **Carousel:** hook slide → 4–7 insight slides → CTA slide. Text ≤25 words per slide.
- **Infographic / linkable asset:** for `link-building` (e.g., restoration marketing benchmarks).
- **One-pager / proposal:** services, process, timeline, guarantees we can actually make (none on rankings), CTA.

## Output
Image/PDF file(s), alt text, file names (kebab-case, keyword-relevant), and where it will be used. Route to `publishing-reviewer` before posting.
