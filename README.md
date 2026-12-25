# Postship

**You shipped your app. Now put the marketing on autopilot.**

Postship is a free, open-source Claude Code plugin for solo builders and indie hackers
who ship apps fast. Your coding agent builds your website, SEO, AI search, onboarding
emails and analytics, then keeps them current every time you ship.

Website: [postship.ai](https://postship.ai)

Point your coding agent at your app's repo and
say **"set up marketing for this app"**. It reads your code and your site, asks you
three questions, writes one product brief, and works through messaging, the website,
content pages, SEO, AI-search visibility, analytics, email and legal pages, using that
brief every time.

After that, every time you ship a feature, change pricing or add a service, Postship
updates the site, legal pages and `llms.txt`, and drafts the announcement.

## Install (Claude Code)

In Claude Code:

```
/plugin marketplace add Latona-Labs/postship
/plugin install postship@postship
```

## Install (GitHub Copilot CLI)

In your terminal:

```
copilot plugin marketplace add Latona-Labs/postship
copilot plugin install postship@postship
```

Then open Copilot in your app's repo and say "set up marketing for this app".

## Install (Codex)

In your terminal:

```
codex plugin marketplace add Latona-Labs/postship
codex plugin add postship@postship
```

## Use it

Open a Claude Code session in your app's repo and run:

```
/postship:launch
```

Or just say "set up marketing for this app". It reads the repo and your live site,
asks three questions (why you built it, who it's for, what problem it solves), then
works through each step and shows you the result before moving on. Progress lives in
`marketing/CHECKLIST.md`, and anything only you can do goes in `marketing/YOUR-TODO.md`.

After you ship something new, run `/postship:update` or say "update the marketing".

## What it does

| Skill | What you get |
|---|---|
| `launch` | Runs the whole thing in order and tracks progress in `marketing/CHECKLIST.md` |
| `brief` | `marketing/brief.md`: who it's for, the problem, alternatives, pricing and facts |
| `product-marketing` | Taglines, value props, feature → benefit copy |
| `website` | Homepage, features, pricing, story page, blog, contact page |
| `content-marketing` | Use-case pages per audience, comparison pages, buyer's guides, how-tos, templates, launch post |
| `seo-basics` | Meta tags, social share images, sitemap, robots.txt, structured data, Search Console |
| `aeo-basics` | Pages readable without JavaScript, `llms.txt`, checks as GPTBot and ClaudeBot |
| `virality` | "Powered by" links and other built-in growth loops |
| `reporting` | Web analytics, daily signup summary, monthly traffic report |
| `email` | Welcome email and a short onboarding series |
| `legal` | Privacy policy, terms and subprocessors pages |
| `update` | Keeps all of the above current as the app changes |

## Keeps itself up to date

After the first run, Postship adds a short note to your app's `CLAUDE.md`
(or `AGENTS.md`). From then
on, when your agent ships a feature, changes pricing or adds a service that touches
user data, it updates the product page, homepage, privacy policy, subprocessors list
and `llms.txt`, and drafts the announcement post.

## What it won't do

It never posts, emails or signs up for anything as you. Anything that needs your
account goes into `marketing/YOUR-TODO.md` with exact steps and ready-to-paste copy.

## License

MIT. See [LICENSE](LICENSE).
