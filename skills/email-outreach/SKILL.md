---
name: email-outreach
description: >
  This skill should be used when the user wants to write or send a small number of personalized
  emails — cold outreach to a restoration contractor, follow-ups, replies to prospects, audit
  delivery emails, proposal emails, client check-ins, referral or testimonial requests. Trigger
  phrases: "email this prospect", "write a follow-up", "draft outreach", "reply to this lead",
  "send the teardown", "ask for a review". Not for bulk newsletters or mass blasts.
metadata:
  version: "1.0.0"
---

# Email Outreach — Few, Personal, High-Reply

Write 1:1 emails that a busy restoration owner would actually answer. Load `company-profile` and its claims policy first. Volume is deliberately low (a handful per day) to protect the domain's sender reputation and keep every email genuinely personal.

## Sending (free)
- If the **Gmail connector** is connected, create **drafts** only. Never send automatically. The user reviews and hits Send after the `publishing-reviewer` passes it.
- Otherwise output the email ready to paste, or use Claude in Chrome to place it as a draft in the user's webmail when they're signed in — still no auto-send.
- Track every email in the prospect Sheet (status + date).

## Before writing, confirm
- Recipient name, company, city, and the specific finding (from `client-prospecting` teardown or the user).
- A physical mailing address for the footer (CAN-SPAM). Ask once if missing; don't invent one.
- The market isn't already exclusive to a client.

## Email rules
- **Subject:** 2–6 words, lowercase-feel, specific, not clickbait. e.g. "water damage rankings in Tulsa", "[Company] map pack". Never fake "Re:"/"Fwd:".
- **Length:** 50–120 words for cold email. One idea, one ask.
- **Structure:** personal observation (a real finding about *their* business) → why it costs them (calls/jobs) → credibility in one line → low-friction ask (a 15-min call, or "want me to send the 3-minute video teardown?").
- Plain text feel, no images/attachments in first email, max 1 link. Sign as {your name}, {your company}, plus opt-out line ("Not a fit? Reply 'no' and I won't follow up.") and mailing address.
- No invented results or guarantees. Use `[PROOF NEEDED]` if the user wants to cite a result they haven't supplied.

## Sequence (max 3 touches, then stop)
1. Day 0 — finding + ask
2. Day 3–4 — new value: second finding or the quick win they can do themselves
3. Day 8–10 — short break-up: "Should I close the file on [city]?" plus an exclusivity line only if it is true in profile.md.
Replies get a human-feeling response within the same tone; booked calls get a confirmation with agenda.

Templates and variations: `references/email-templates.md`.

## Other email types
Audit delivery · proposal follow-up · onboarding welcome · monthly client check-in summary · review/testimonial request (only ask, never write it for them) · referral ask · win-back.

## Output
For each email: To, Subject, Body, planned send date, which finding it's based on, and status to record. Then route to `publishing-reviewer`.
