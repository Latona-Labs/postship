---
name: brief
description: "Write marketing/brief.md, the one product brief every other Postship skill reads. Reads the codebase first, then asks the user only what the code can't answer. Use when starting marketing for an app, or when the user says the product, audience or pricing has changed."
---

# Brief

The brief is the single source of truth for every other Postship skill. Get it right
once so the user never has to explain the app again.

## 1. Read the repo first

Before asking anything, find out what you can:
- README, package manifest (name, description), docs
- routes and pages: what can a user actually do?
- signup and auth flow, pricing or plan code, Stripe products
- existing landing page copy, `<title>` and meta tags
- the domain, from config, CNAME files or deploy settings

## 2. Check for an existing website

The user may already have started the marketing site, or have a finished one.
- **In the repo:** look for marketing pages (homepage, landing, about, pricing, blog,
  FAQ) and pull their headlines, copy, pricing and claims.
- **Live:** find the domain (brief, config, custom domains, README) and fetch the
  homepage and the pages it links to: about, pricing, features, blog, FAQ. Fetch as plain
  HTML; if the text is missing, note that the site may render only in the browser
  (the `aeo-basics` skill will need this).
- Use the site's copy as a strong source for the brief: it's how the user already
  describes the app. Where the site and the code disagree (e.g. a feature on the site
  that isn't in the code), ask.
- Record what exists under **Existing website** in the brief, so the `website` skill
  improves it instead of starting over.

Write down what you found and how sure you are of each part.

## 3. Ask the three questions that matter

Ask these three, all in one message. They feed almost every other skill, so always ask
them, even when you have a guess:

1. **Why did you build this?** What happened that made you want it, who you built it
   for, and why you care. Ask for it in their own words; a few rough sentences is fine.
   This becomes the story page, launch posts and welcome email. Keep their wording.
2. **Who is it for?** Offer your guess and ask them to sharpen it. Be specific:
   "freelance designers", not "creators".
3. **What problem does it solve?** What were those people doing before, and what was
   annoying or costly about it?

Don't ask about the rest. Infer it, and mark anything you're unsure of
`(inferred)` so the user can correct it when they read the brief:
- **The result:** from what the app does for the person.
- **Alternatives:** search the web for competing products and the usual workaround
  (spreadsheets, email, a bigger tool). List 2–3 with how this app differs.
- **Pricing:** from plan or billing code, or the existing site. If there's none, write
  "free / not decided".
- **Tone:** from the existing site and the audience. Default to plain and friendly.

## 4. Write marketing/brief.md

Use exactly these headings so other skills can find what they need:

```markdown
# <App name> brief

## One-liner
<under 12 words>

## Why we built it
<the user's own words, lightly tidied; don't add details they didn't say>

## Who it's for
<primary audience, and a secondary one if there is one>

## The problem
<what they did before and why it hurt>

## What it does
<3–5 key features, each in a sentence>

## The result
<what changes for the user>

## Alternatives
<competitor or current workaround → how this app is different>

## Pricing
<free tier, plans, trial>

## Tone
<1–2 lines, plus 3 words to avoid>

## Existing website
<URL, pages that exist, what's live vs. only in the repo, anything that looks
unfinished; "none" if there's no site yet>

## Facts
- URL:
- Signup URL:
- Support/contact email:
- Company or owner name (for legal pages):
- Country/state (for legal pages):
- Stack: <framework, hosting, database, auth, email provider>
  (record what the app uses; don't recommend changes)
- Data collected: <what personal data the app stores, and which third parties get it>
```

The **Facts** section matters: the legal, reporting and email skills depend on it.
Anything you couldn't confirm, mark `TODO: confirm`.

## 5. Confirm

Show the user the one-liner, audience and alternatives, and ask if they're right.
Update the file with their answer.

## Keeping it updated

Run by the `update` skill when the app changes.
- Update the brief when the audience, problem, pricing, alternatives or **Facts**
  change (new third-party service, new kind of data collected). Never rewrite
  **Why we built it** without the user.
