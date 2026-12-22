---
name: reporting
description: "Set up analytics and emailed reports for the app: web analytics, recording where each signup came from, a daily signup email and a monthly traffic and signups report. Use when the user asks about analytics, tracking signups, traffic reports or attribution."
---

# Reporting

Two emails to the owner: a short one every day and a fuller one each month. No
dashboards. Read `../launch/references/cloudflare.md` if the app runs on Cloudflare;
on other hosts, use that host's equivalents.

## 1. Web analytics

- If the site is on Cloudflare, turn on Web Analytics for the domain (automatic when
  the site is proxied; otherwise add the beacon script to every page). Show the user
  the setting first.
- If the site already uses another analytics tool, keep it and use it for the
  monthly report instead.

## 2. Record where each signup came from

- First check for an existing column (e.g. `signup_source`). If there is one, keep it
  and add only what's missing.
- On first visit, store `utm_source`, `utm_medium`, `utm_campaign`, the referrer and
  the landing page in a first-party cookie. Save them with the new user at signup, in
  the app's own database and migration style.
- Work out one **source** per signup:
  - the `utm_source` if there is one (growth loops and posts carry them);
  - otherwise from the referrer: `google`, `bing`, `chatgpt`, `perplexity`, `claude`,
    `gemini`, `linkedin`, `x`, `reddit`, `hacker-news`, or the referring domain;
  - otherwise `direct`.
- Group AI assistants (chatgpt.com, perplexity.ai, claude.ai, gemini.google.com,
  copilot.microsoft.com) as **AI search** in reports.
- If the app has workspaces or teams, count a signup when a new workspace is created,
  not when a teammate joins one.

## 3. Daily email

Sent **every day**, including days with no signups, at a set morning hour. Use a
scheduled job the app already has if there is one (on Cloudflare, a cron trigger on
the app's Worker). Send it the way the app already sends email. If the app sends no
email, ask the user how they want to receive it.

Contents, short and plain:
- Signups yesterday, and the 7-day daily average.
- Signups by source.
- The newest 5 signups: name or email, source, landing page.

Subject line with the number, e.g. "Sponsor Trove: 4 signups yesterday".

## 4. Monthly email

Sent on the 1st, covering the month before, compared with the month before that:
- **Traffic:** visits, top pages, top referrers, countries, from the analytics tool
  (on Cloudflare, the GraphQL Analytics API; it needs an API token with Analytics read,
  stored as a secret: add creating it to `YOUR-TODO.md`).
- **Signups:** total, by source, and conversion rate (signups ÷ visits).
- **Content:** the landing pages signups started on, so the user sees which use-case,
  comparison and guide pages bring people in.
- **AI search:** visits and signups from AI assistants.
- **Growth loops:** signups from each `utm_source` the virality skill set up.

## 5. Check, then show

- Send a test of each email to the owner and confirm the numbers match the database.
- Show the user the test emails. Ask "Look good?"

## Keeping it updated

Run by the `update` skill when the app changes.
- When a new growth loop or campaign adds a `utm_source`, make sure it shows up in
  both emails.
- If the signup flow changes, check that the source is still saved.
