---
name: company-profile
description: >
  This skill should be used before any marketing work for a restoration marketing agency or
  restoration contractor — writing, SEO, emails, design, web pages, link building or reviews.
  Trigger phrases: "our brand", "our voice", "set up my company", "what do we offer",
  "write like us", "what claims can we make". Every other skill in this pack loads it first.
metadata:
  version: "1.0.0"
---

# Company Profile — the shared brain

## Where the profile lives
The user's filled profile is saved **in their own workspace**, not inside the plugin (plugin files are replaced on every update). Look for it in this order:
1. `./marketing/profile.md` in the current project
2. `~/.claude/restoration-marketing/profile.md`
If neither exists, copy the blank template `references/profile.md` to `./marketing/profile.md` (or the home path if there is no project folder) and run First run. Every skill and the reviewer read "profile.md" from that location. Always load `references/claims-policy.md` from the plugin as well.

`{…}` tokens in any skill (e.g., `{your company}`, `{your-site}`, `{your name}`) mean the matching value from profile.md.

## First run
If no filled profile exists, interview the user (one short round of questions) and fill it in. Ask the business type first (agency or contractor); then the required fields for that type (marked **required** in the template). Fetch their website to pre-fill what you can; if it can't be fetched, skip pre-fill and say so. Mark anything the user doesn't know as `UNKNOWN — ask later`. The profile is complete once every required field is filled; don't re-interview because optional fields are UNKNOWN.

## Rules every skill follows
1. **Know the audience.** Agencies sell to restoration contractors (owners who answer 2 a.m. emergency calls and hate wasted ad spend). Contractors sell to homeowners, property managers and adjusters in a crisis. Write for the right one.
2. **Voice:** direct, confident, plain-spoken. Short sentences. No agency fluff ("unlock", "elevate", "in today's digital landscape").
3. **Never invent results.** No made-up percentages, client names, case studies, testimonials, rankings or revenue. Missing proof becomes `[PROOF NEEDED: …]` and is flagged.
4. **Use the CTAs and contact details exactly as recorded** in the profile (use the E.164 phone for schema and tel: links, the display phone for page text). Never invent a phone number or address.
5. **Nothing publishes on one pair of eyes.** Hand every deliverable to the `publishing-reviewer` agent first (see `campaign-lead`).
