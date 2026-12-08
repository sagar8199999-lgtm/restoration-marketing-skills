# Restoration Marketing Skills for Claude

**A complete AI marketing team for water, fire, mold and storm restoration companies, and for the agencies that market them.** 11 specialist skills plus an independent reviewer agent that checks every page, post and email before it goes live. Built to work on a **$0 tool budget**.

Built and maintained by [Restoration SEO Company](https://restorationseocompany.com/), a restoration-only SEO and AI-search agency.

---

## The team

| Role | What it does | Try asking |
|---|---|---|
| **Company Profile** | Shared brain: your offer, voice, CTAs and the claims you're allowed to make | "Set up my company" |
| **Campaign Lead** | Runs the whole team: weekly plan, pipeline, reporting | "Run marketing this week" |
| **SEO Strategist** | Keyword research, SERP clustering, content briefs, audits, calendars | "Content brief for water damage restoration [city]" |
| **Competitor Intel** | SERP and AI-answer teardowns, gap scorecards, a battle plan to outrank | "Why does X outrank us for mold remediation?" |
| **AI Search / GEO** | 0–100 GEO score, ChatGPT/Perplexity/AI Overview prompt tests, llms.txt, AI-crawler check | "Are we cited in ChatGPT?" |
| **Link Building** | White-hat backlink engine: scored prospects, pitches, linkable assets, tracker | "Build backlinks this month" |
| **Content Writer** | Service pages, industry pages, guides, case studies, LinkedIn posts | "Write our fire damage page for Austin" |
| **Web Developer** | Pages, JSON-LD schema, Core Web Vitals, technical SEO, CRO pass | "Add schema and fix page speed" |
| **Designer** | Social cards, carousels, infographics, teardown visuals, one-pagers | "Make a carousel from this post" |
| **Client Prospecting** | Finds and mini-audits restoration companies (for agencies) | "Find 10 prospects in Tulsa" |
| **Email Outreach** | Few, personal, CAN-SPAM-compliant emails and follow-ups (drafts only) | "Write the first email to this prospect" |
| **Publishing Reviewer** (agent) | Independent fact, SEO, brand, originality and compliance check → PASS / FIX / BLOCK | Runs before anything ships |

## Why it's different
- **Restoration-specific.** Map pack, LSAs, insurance/TPA work, emergency intent, storm seasons.
- **Nothing ships unchecked.** A separate reviewer agent verifies links, sources, schema, titles and claims.
- **No invented proof.** Missing stats become `[PROOF NEEDED]`, so you never publish fake results.
- **$0 stack.** Google Search Console, Keyword Planner, Trends, PageSpeed Insights, Rich Results Test, Bing Webmaster Tools, Ahrefs Webmaster Tools (free), Canva free, and Claude in Chrome.
- **Safe by default.** Pages and emails stay as drafts until you approve. White-hat links only.

It combines the strongest patterns from popular open-source marketing and SEO skill packs (shared marketing context, SERP-based clustering, weighted GEO scoring, citability passages, llms.txt, scored link prospecting, CRO checklists, and "every fix says how to verify it") and tunes them for restoration.

## Install

**Claude Code** (one step, v2.1.275+)
```
/plugin install restoration-marketing-skills --marketplace sagar8199999-lgtm/restoration-marketing-skills
```
Older versions:
```
/plugin marketplace add sagar8199999-lgtm/restoration-marketing-skills
/plugin install restoration-marketing-skills
```

**Claude app (plugins)**: download this repo as a ZIP, rename it to `.plugin`, and open it in Claude. Or upload individual skill folders under Settings → Skills.

**Manual**: copy `skills/*` into `~/.claude/skills/` and `agents/*` into `~/.claude/agents/`.

Then say: **"Set up my company"** and the Company Profile skill will interview you and save your profile to `./marketing/profile.md` in your project, so it survives plugin updates.

## Structure
```
.claude-plugin/        plugin + marketplace manifests
agents/                publishing-reviewer
skills/
  company-profile/     shared brain + claims policy
  campaign-lead/       orchestrator
  seo-strategist/      + free toolkit, keyword map
  competitor-intel/    + teardown log
  ai-search-geo/       + llms.txt template
  link-building/       + tactics & pitch templates
  content-writer/      + page templates
  web-developer/       + schema templates
  designer/
  client-prospecting/  + prospect sheet & scoring
  email-outreach/      + email templates
```

## Want it done for you?
These skills are how we work. If you're a restoration contractor and would rather have it done for you, with **one contractor per market** and **month-to-month** terms, [check if your territory is open](https://restorationseocompany.com/) or get a free audit.

## Contributing
Issues and PRs welcome: new restoration-specific templates, better free-tool workflows, and real-world fixes.

## License
MIT. See [LICENSE](LICENSE).
