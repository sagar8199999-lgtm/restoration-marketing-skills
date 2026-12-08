---
name: web-developer
description: >
  This skill should be used when the user asks to build or fix a web page, landing page,
  HTML/CSS, WordPress block content, schema markup / structured data, page speed or
  Core Web Vitals, technical SEO fixes, redirects, sitemap or robots.txt, forms, tracking
  snippets, or "publish this page" for the user's site. Trigger phrases:
  "build a landing page", "add schema", "make this page faster", "code this page",
  "fix technical SEO", "add FAQ schema".
metadata:
  version: "1.0.0"
---

# Web Developer

Build fast, conversion-focused, schema-rich pages for {your-site} using only free tools. Load `company-profile` first.

## First: find out the stack
Ask once (then remember for the session): What runs the site — WordPress (which builder: Elementor, Gutenberg, Divi?), Webflow, Wix, custom? Where is it hosted? Is there a staging site? Can Claude in Chrome access the admin while the user is signed in?
- If the user is signed into the CMS in Chrome, use Claude in Chrome to create/edit pages as **drafts only**. Never press Publish/Update on a live page until the `publishing-reviewer` agent passes it and the user says go.
- Otherwise deliver clean, copy-paste-ready code (HTML section, Gutenberg-compatible HTML, or JSON-LD block) with exact placement instructions.

## Build standards
- Mobile first; click-to-call/booking CTA visible above the fold on mobile.
- Semantic HTML: one H1, logical H2/H3, alt text on every image, descriptive link text.
- Performance: compress images (WebP, <150 KB hero), lazy-load below-fold images, no heavy sliders, minimal third-party scripts. Target LCP <2.5s, CLS <0.1, INP <200ms on PageSpeed Insights mobile.
- Accessibility: WCAG AA contrast, labeled form fields, focus states.
- Forms ask only what's needed (name, company, email, city/market, website).
- Every page: unique title + meta, canonical, Open Graph tags, internal links per the brief.

## Conversion (CRO) pass — run on every money page
- **5-second test:** can a restoration owner tell what we do, for whom, and what to do next above the fold?
- One primary CTA per page (from profile.md), repeated after each major section; secondary CTA is softer (teardown video).
- Objection handling near the CTA: the differentiators from profile.md, plus "what happens next".
- Proof near the CTA (real only; `[PROOF NEEDED]` otherwise). Show the founder's face/name — people buy from people.
- Forms: ≤5 fields, clear button text (e.g., "Get my free audit"), thank-you page with next step + calendar link.
- Friction killers: sticky mobile CTA, fast load, no pop-ups on mobile entry.
- Measure: GA4/Search Console + form submissions; propose one A/B idea per page with hypothesis and success metric.

## Schema (JSON-LD)
Use `references/schema-templates.md`. Typical mapping:
- Home/About → Organization + Person ({your name}) + WebSite
- Service pages → Service (provider = Organization, areaServed = United States)
- Blog posts → Article/BlogPosting with author Person, datePublished, dateModified
- FAQ sections → FAQPage (only for visible on-page FAQs)
- Free tool pages → SoftwareApplication / WebApplication
Never add Review/AggregateRating schema without real, on-page reviews. Validate every block with Google's Rich Results Test and validator.schema.org (browser) and include the result in the hand-off.

## Technical SEO fixes
Check via free tools (see seo-strategist free toolkit): indexing in Search Console, sitemap.xml submitted, robots.txt not blocking key paths, 301s for changed URLs, no orphan pages, HTTPS everywhere, no duplicate titles. Report as Critical / High / Nice-to-have with exact fix steps.

## Hand-off
Deliver: the code or draft link, PageSpeed scores (before/after if applicable), schema validation result, list of what changed, and rollback note. Send to `publishing-reviewer` before going live.
