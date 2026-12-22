---
name: virality
description: "Find the places in the app where people who don't use it yet see it (shared links, public pages, exports, emails, invites) and suggest growth loops for them, such as \"Powered by\" links, invites, templates and free tools. Builds only what the user approves. Use when the user asks about growth hacks, virality, referrals, word of mouth or \"Powered by\" links."
---

# Virality

The cheapest users come from the app itself: every time someone outside the app sees
something made with it. This skill finds those moments and suggests small, honest
ways to turn them into signups.

This step touches the product, so it **suggests first and builds only what the user
approves**.

## 1. Find where outsiders see the app

Read the code for every place a non-user sees something made with the app:
- **Shared links and public pages:** share links, public profiles, booking pages,
  published documents, status pages, forms.
- **Embeds:** widgets, badges, iframes on other people's sites.
- **Exports and files:** PDFs, images, reports, CSVs someone sends on.
- **Emails sent to non-users:** invites, notifications, receipts, anything sent on a
  user's behalf.
- **Collaboration:** inviting teammates, guests, clients or reviewers.
- **What users make that others would want:** templates, setups, workflows.

For example, a sponsorship CRM that shares trackable decks: every prospect who opens a
deck is a sponsorship buyer, and many also sell sponsorships themselves.

## 2. Suggest growth loops

For each place, suggest what fits. Common ones:

| Loop | Where it fits |
|---|---|
| **"Powered by <App>" link**, small and tasteful | shared links, public pages, embeds, forms |
| **Footer line on exports**, e.g. "Made with <App>" | PDFs, images, reports |
| **A line in emails** sent to non-users, e.g. "Sent with <App>" | notifications, invites, receipts |
| **Better invites**: invite teammates during onboarding, and when a user shares something | collaboration |
| **Guest-to-user**: let someone who received something start their own in one click | share links, public pages |
| **Public templates**: a gallery of templates users can copy, each a page that can rank | apps where users build things |
| **A free tool**: a small calculator, generator or checker for the audience, on the site | any app; also a strong SEO page |

Rules for every suggestion:
- **No referral credit or affiliate programs.** They need payouts, fraud checks and
  tracking that aren't worth it for a small app. Don't suggest them.
- Honest and easy to ignore. No dark patterns: no forced sharing, no fake scarcity,
  no spamming a user's contacts, no sending anything without the user's action.
- "Powered by" links can be removed on paid plans if the app has them; say so.
- Respect the user's customers: a branding line must never get in the way of what
  they're sharing.
- Every link carries UTM tags (e.g. `utm_source=powered-by&utm_medium=share-link`)
  so `reporting` can count the signups each loop brings.

## 3. Get approval

**It's fine to find nothing.** Many apps have no natural place where outsiders see
them (a personal tool, a private dashboard). Don't force a loop that would feel like
spam or clutter the product. If nothing fits, say so in one line, tick the step and
move on.

Otherwise, show the user a short ranked list, best first: each loop, where it goes, what it
looks like (a sentence or a quick mockup), effort (small / medium / large) and why it
should work for this app. Ask which to build. Build only those.

## 4. Build the approved ones

- Add them in the app's existing style and framework, as small as possible.
- If the app has plans, make "Powered by" removal a paid-plan setting only if the user
  agreed.
- Signup from a loop link should land on a page that makes sense for that visitor
  (e.g. "Make your own sponsorship deck like this one"), using `messaging.md`.
- Check each one in the browser, then show the user screenshots. Ask "Look good?"

## Keeping it updated

Run by the `update` skill when the app changes.
- When a new feature lets users share, publish, export or invite, suggest the loop
  that fits it, and build it once the user approves.
- Make sure new loop links carry UTM tags.
