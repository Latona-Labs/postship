---
name: seo-basics
description: "Set up and check technical SEO for the app's site: titles and meta descriptions, social share images (Open Graph images for link previews), canonical URLs, sitemap.xml, robots.txt, structured data and Google Search Console. Use when the user asks about SEO, link previews, sitemaps, getting indexed, or after pages are added."
---

# SEO basics

The technical groundwork so search engines can find, understand and show every page,
and links look good when shared. No keyword stuffing; the content skills write the copy.

## 1. Audit what's there

Fetch every page in the sitemap (or crawl from the homepage) as plain HTML and record,
for each: title, meta description, canonical, Open Graph and Twitter tags, structured
data, number of H1s, and `lang`. Also fetch `robots.txt` and `sitemap.xml`, and check
`www` vs. bare domain and `http` vs. `https`. Fix only what's missing or wrong.

## 2. Fix every page

**Title:** unique, under 60 characters, the page's main topic first. Homepage:
`<App>: <tagline>`. Other pages: `<Page topic> | <App>`, or the guide's headline alone.

**Meta description:** unique, 120–160 characters (longer gets cut off in results),
says what the reader gets from the page. Use the short description from `messaging.md`
for the homepage.

**Canonical:** every page has a self-referencing canonical with the final URL (https,
one host, consistent trailing slash).

**Open Graph and Twitter:** `og:title`, `og:description`, `og:url`, `og:image`
(1200×630), `og:type` (`website` for pages, `article` for blog posts and guides), and
`twitter:card` = `summary_large_image`.

**Social share images (OG images):** the picture shown when a page is shared on
LinkedIn, X, Slack, iMessage and so on. One per page, generated from a single template: the page title on the
brand's colors and logo, so each shared link shows what it's about. Generate them at
build time, or with a route that renders the image. If that isn't practical in this
app, use one good default image and tell the user.

**Headings:** exactly one H1 per page; headings in order.

**Images:** every meaningful image has `alt` text; screenshots are compressed.

## 3. Structured data (JSON-LD)

| Page | Type |
|---|---|
| Homepage | `Organization` (name, legal name, logo, URL, contact email) + `WebSite` + `SoftwareApplication` (name, category, price from the brief) |
| Blog posts | `BlogPosting` (headline, description, author, date published and modified, image) |
| Guides | `Article` (same fields) |
| Pages with an FAQ section | `FAQPage`, using the questions exactly as shown on the page |
| Every page except the homepage | `BreadcrumbList` |

Only describe what's visible on the page. Never add ratings or reviews that aren't real.
Validate each type with a schema validator.

## 4. Sitemap and robots.txt

- `sitemap.xml` lists every public page with `<lastmod>`, and is generated from the
  site's pages so new pages are added automatically. Leave out login, signup and app
  pages.
- `robots.txt` allows public pages, blocks private paths (API, app, invite and reset
  links, shared documents) and points to the sitemap.
- Private and app pages also get `<meta name="robots" content="noindex">`.

## 5. One URL per page

- Redirect `www` to the bare domain (or the reverse) and `http` to `https`, with 301s.
- Pick trailing slash or not, and redirect the other.
- On Cloudflare, use a redirect rule; see `../launch/references/cloudflare.md`.
- A real 404 page that returns status 404.

## 6. Google Search Console and Bing

Verifying needs the user's own accounts, so add these to `YOUR-TODO.md` with exact steps:
- Add the domain in Google Search Console as a **Domain** property. If the domain's DNS
  is on Cloudflare, offer to add the TXT record once the user pastes the value, and get
  a yes first.
- Submit `sitemap.xml`.
- Import the site into Bing Webmaster Tools from Search Console (one click), which also
  covers DuckDuckGo and the AI tools that use Bing's index.

## 7. Check, then show

- Re-run the audit from step 1 and confirm every page passes.
- Check social share images: open a few with an Open Graph preview tool and confirm
  each page shows its own image, title and description.
- Show the user a short before/after table (pages fixed, per issue) and what's in
  `YOUR-TODO.md`. Ask "Look good?"

## Keeping it updated

Run by the `update` skill when the app changes.
- When pages are added or removed: confirm they appear in (or leave) the sitemap, and
  give new pages a title, description, canonical, social share image and structured data.
- When a page's main content changes: update its description and `<lastmod>`.
- When the price changes: update the `SoftwareApplication` price.
