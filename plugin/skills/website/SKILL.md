---
name: website
description: "Build or improve the app's marketing site: homepage, product page, pricing, about/story page, blog and contact page, using the brief and messaging. Use when the user wants a landing page, homepage, marketing site, about page or blog."
---

# Website

A standard, clean SaaS marketing site. Nothing exotic: clear copy, one obvious call to
action, fast pages. Reads `marketing/brief.md` and `marketing/messaging.md` and uses
their wording; don't write new messaging here.

## Before you start

- If the brief's **Existing website** section lists a site, improve and fill in that
  site. Don't rebuild pages that already exist unless the user asks.
- Build in the app's existing framework, styling and design. If there's no marketing
  site yet, add the pages to the app the same way its other pages are built.
- Don't change how the app is built. If the site renders only in the browser, tell the
  user crawlers won't see the text and suggest a fix; don't make it without a yes.

## Pages

**Homepage**, in this order:
1. Hero: tagline as the headline, short description below, signup button, and a
   screenshot or short demo of the real app.
2. The problem, in the audience's words.
3. Value props (3), from `messaging.md`.
4. How it works (3 steps).
5. Features → benefits.
6. Social proof only if real (testimonials, logos, numbers the user gave you). Never
   invent any; leave the section out instead.
7. Pricing summary, linking to the pricing page.
8. FAQ, from `messaging.md`.
9. A final call to action.

**Product / features page:** each main feature with a screenshot and what it does for
the user.

**Pricing page:** plans from the brief. If pricing is "free / not decided", skip the
page and say so on the homepage.

**About / story page**, built from the brief's **Why we built it**:
- Lead with the moment or problem that made the user build it, in their own words.
- Then who it's for, what it does about that problem, and who made it.
- First person, plain and short. Don't invent details, milestones or team members.
- If the story is thin, ask the user one or two follow-up questions rather than padding it.

**Blog:** an index page and a post template. Posts as markdown files in the repo unless
the app already has a CMS. The `content-marketing` skill writes the posts.

**Contact page:** if the app already has a contact form, use it. If not, show the
support email from the brief. Only add a form that sends email if the user wants one.
On Cloudflare, see `../launch/references/cloudflare.md` for a free support@ address
and spam protection.

**Footer:** links to the about, pricing, blog, contact, privacy and terms pages.

## Rules

- Every signup button goes to the signup URL in the brief, and keeps any `utm_`
  parameters from the current page.
- Screenshots come from the real app. If you can't capture them, leave a clearly
  marked placeholder and add "add screenshots" to `YOUR-TODO.md`.
- Works on mobile; readable text sizes; good contrast.
- Leave meta tags, sitemap and structured data to `seo-basics`.

## Check, then show

Open each page in a browser at desktop and mobile widths and fix anything broken.
Then show the user screenshots of the homepage and say which pages you added or
changed. Ask "Look good?" and apply any feedback.

## Keeping it updated

Run by the `update` skill when the app changes.
- **Big feature:** add it to the product page with a screenshot. If it would change
  why someone signs up, update the homepage too: a value prop, the features section, and
  the hero only if it's now the main reason to use the app.
- **Small feature:** add a line to the product page if there's a natural place; otherwise
  leave it to the changelog.
- **Pricing change:** update the pricing page, the homepage pricing section and the FAQ.
- **Removed feature:** take it off every page and screenshot.
- Retake screenshots that show a screen that has changed noticeably.
