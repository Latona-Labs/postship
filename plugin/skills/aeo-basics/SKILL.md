---
name: aeo-basics
description: "Make the app's site easy for AI assistants (ChatGPT, Claude, Perplexity, Google AI) to read, understand and recommend: pages readable without JavaScript, AI crawlers allowed, llms.txt and llms-full.txt, clear facts and answers, and where to get listed. Use when the user asks about AEO, GEO, AI search, or ChatGPT or Claude finding or recommending the app."
---

# AEO basics

AI assistants answer questions like "what's the best <category> for <audience>?" by
reading the web. This skill makes sure they can read the site, that the facts they
pick up are right, and that the pages answer the questions people ask them.

## 1. Can AI crawlers read the site?

For the homepage and a sample of each page type (use-case, comparison, guide, blog):
- Request the page's raw HTML once as each of these crawlers, by setting the user
  agent: **GPTBot, OAI-SearchBot, ClaudeBot, Claude-SearchBot and PerplexityBot**.
  Only read the response.
- Each must return **200** with the page's real text in the HTML. Compare the word count
  with what a browser shows. Almost no text means the page only renders in the browser:
  explain it to the user and suggest pre-rendering the marketing pages; don't change
  how the app is built without a yes.
- A 403, a challenge page or a redirect means something is blocking bots. On
  Cloudflare, check AI Crawl Control / "Block AI bots" and Bot Fight Mode (see
  `../launch/references/cloudflare.md`), and show the user the setting before changing it.
- Check `robots.txt` doesn't block these crawlers. Default: allow them all on public
  pages. If the user wants to block training but stay in AI search, block GPTBot,
  ClaudeBot and Google-Extended (a `robots.txt` name for Google's AI use, not a separate
  crawler) and keep the search crawlers allowed.

## 2. llms.txt and llms-full.txt

**`/llms.txt`**: a markdown map of the site for AI assistants:
```markdown
# <App>

> <one-line description from messaging.md>

<A short paragraph: what it is, who it's for, the main features, pricing, who
makes it (company and founder), with a link to the story page.>

## Product
- [Home](<url>): <what's on it>
- [Pricing](<url>): ...
- [Our story](<url>): ...

## Use cases
- [<title>](<url>): <meta description>

## Comparisons
## Guides
## Blog
```
One line per page, grouped like the site, using each page's title and meta description.

**`/llms-full.txt`**: the full text of the key pages (homepage, pricing, story, each
use-case and comparison page) as clean markdown, so an assistant can read the whole
site in one file. Leave out navigation, footers and repeated calls to action.

Generate both from the site's pages, so new pages are included automatically. Serve
them as `text/plain` or `text/markdown`, and link `llms.txt` from `robots.txt` with a
comment.

## 3. Make the facts easy to get right

AI assistants repeat what they read, so the core facts must be clear and the same
everywhere: name, one-line description, category, audience, pricing, company, founder.
- Check the homepage, story page, `llms.txt`, structured data and social bios say the
  same thing. Fix any page that disagrees.
- Pricing and "free plan / free trial" stated in plain text, not only in a graphic.
- The story page says who built it and why, with the founder's real name and background
  from the brief.

## 4. Answer the questions people ask AI

- The pages from `content-marketing` (best-of guides, comparisons, "what is a
  <category>", use cases) are the pages AI assistants quote. Check each opens with a
  direct answer in its first paragraph, and uses clear headings phrased like questions.
- FAQ sections in plain HTML text (not hidden behind JavaScript-only accordions), with
  `FAQPage` structured data from `seo-basics`.
- Guides show an "Updated <date>"; assistants prefer recent sources.

## 5. Get listed

Being mentioned on other sites matters as much as the site itself. Add to `YOUR-TODO.md`
the few directories, review sites and communities that fit the app's category, with
ready-to-paste descriptions from `messaging.md`. Never sign up or post for the user.

Don't search to see whether AI assistants mention the app. It has usually just shipped,
so it won't show up yet.

## 6. Show

Show the user: crawler results (pass/fail per bot), the `llms.txt` you wrote or
changed, any facts you fixed, and where to get listed. Ask
"Look good?"

## Keeping it updated

Run by the `update` skill when the app changes.
- Regenerate `llms.txt` and `llms-full.txt` when pages are added or their main text
  changes.
- When pricing, features or the one-liner change, update the facts everywhere in step 3.
