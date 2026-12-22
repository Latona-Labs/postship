# If the app runs on Cloudflare

Postship doesn't decide how an app is built. This file only helps with the marketing
steps when the app happens to run on Cloudflare. On any other host, use that host's
equivalents.

## Find out what the app already has

- `wrangler.jsonc` / `wrangler.json` / `wrangler.toml` → run commands with **Wrangler**.
  No Wrangler config → use the **`cf` CLI**.
- Read the config for what the app is connected to: database (`d1_databases`), storage,
  email sending (`send_email`), scheduled jobs (`triggers.crons`), static files (`assets`).
- Read the database structure (migrations folder) to find where users and signups live.
- Note it all under **Stack** in `marketing/brief.md`, in the app's own names.

When a marketing step needs code (a signup-source column, a scheduled report, an
email), add it the way the app already does things, in the app's own style.

## Cloudflare features useful for marketing

| Marketing need | Cloudflare feature |
|---|---|
| Traffic analytics | Web Analytics (no cookies; automatic if the site is proxied) |
| Traffic numbers for reports | GraphQL Analytics API |
| A `hello@` / `support@` address | Email Routing, forwarding to the owner's inbox |
| Spam protection on a new form | Turnstile |
| Search Console verification | A DNS TXT record |

## Things that commonly go wrong

- **AI crawlers blocked.** Cloudflare can block AI bots for the whole domain (AI Crawl
  Control / "Block AI bots", Bot Fight Mode). Check this before blaming the site.
- **Pages with no text for crawlers.** If the site only renders in the browser,
  crawlers see an empty page. Flag it to the user and suggest pre-rendering the
  marketing pages; don't re-architect the app without asking.
- **Email landing in spam.** Sending email needs SPF, DKIM and DMARC records on the domain.

## Before any change to the user's Cloudflare account

Changes to DNS, domain settings, email setup and deploys affect a live site. Show the
user the exact command or setting first and get a yes.
