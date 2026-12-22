---
name: update
description: "Keep the app's marketing in step with the product. After features ship, pricing changes or a new service is added, update the product page, homepage, legal pages, llms.txt and messaging, and draft an announcement. Use when the user says they shipped something, asks to \"update the site\" or \"sync marketing\", or after finishing a user-facing feature in a repo that has a marketing/ folder."
---

# Update

The site is drafted once and then kept current by the agent. This skill finds what
changed in the app since the last update and changes the marketing to match.

## 1. Find what changed

- Read `marketing/CHECKLIST.md` for the commit of the last update (`Last synced:`).
  If there isn't one, use the commit when `marketing/` was created.
- Read the commits and diff since then. Also read any feature the user just described.
- Ignore internal changes: refactors, fixes, tests, styling, dependencies.

## 2. Sort each change

| Kind of change | What it affects |
|---|---|
| **Big feature** (a new thing users will notice and would choose the app for) | product page, homepage, messaging, announcement post, llms.txt |
| **Small feature or improvement** | product page if it fits there; changelog |
| **Pricing or plan change** | pricing page, homepage pricing, FAQ, brief, messaging |
| **New or removed third-party service** that handles user data (analytics, AI, email, payments, storage) | privacy policy, subprocessors page, brief Facts |
| **New kind of personal data collected**, or data used in a new way | privacy policy, brief Facts |
| **Change in who it's for** or what it does | brief, messaging, then the pages that use them |
| **Removed feature** | every page, FAQ and post that mentions it |

When unsure if a feature is "big": would it go in the hero or a launch post? If not, it's small.

## 3. Make the updates

Use each skill's **Keeping it updated** section:
- `brief` and `product-marketing` first, if the change affects them.
- `website`: product page, homepage, pricing.
- `legal`: privacy, terms, subprocessors.
- `content-marketing`: announcement post and changelog entry.
- `aeo-basics`: `llms.txt` and `llms-full.txt`.
- `seo-basics`: sitemap, if pages were added.

Keep each page's existing style; change only what the update needs.

## 4. Record and show

- Set `Last synced: <commit>` in `CHECKLIST.md` and add a dated line to
  `marketing/changelog.md`.
- Show the user a short list: what changed in the app, and which pages and drafts you
  updated. Legal changes get their own line, so they're never missed.
- Ask "Look good?" Draft announcement posts aren't published; posting is the user's.
