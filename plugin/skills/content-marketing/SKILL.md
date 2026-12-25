---
name: content-marketing
description: "Plan and write the app's full content library: a use-case page for every audience, comparison pages for every alternative, buyer's guides, how-to guides, templates, a launch blog post and a LinkedIn launch post. Use when the user wants content, guides, \"X vs Y\" pages, use-case or \"for\" pages, templates, or a launch announcement."
---

# Content marketing

Plan the whole content library, get the user's approval on the list, then write it.
There's no target number: cover every segment, alternative and topic that's real for
this app, and don't pad. Reads `marketing/brief.md`, `marketing/messaging.md` and the site's existing pages.

## 1. Plan the content map

Write `marketing/content-plan.md` before writing any page.

**Segments.** List every specific kind of customer the app serves. Start from the
brief's audience, then research the market for the real sub-types. Be granular: a
sponsorship CRM serves conferences, trade shows, galas, golf tournaments, races,
festivals, youth sports, podcasts, newsletters, associations and more, not just "events
and media". Include a segment only if the app genuinely fits it.

**Alternatives.** Every option a buyer might compare against, in four groups:
- **Workarounds:** spreadsheets, email, Notion, Airtable, doing it by hand.
- **Direct competitors:** tools built for the same job (search the web).
- **Big general tools** people stretch to fit: HubSpot, Salesforce and similar.
- **Point tools** that cover one part of the job (e.g. DocSend for deck tracking).

**Topics.** The questions the audience searches for around the problem: "what is a
<category>", "how to <job>", "what to include in <thing they make>", "<thing> template".

Then lay out the pages:

| Page type | URL | How many |
|---|---|---|
| Use-case page | `/for/<segment>` | one per segment |
| Segment how-to guide | `/guides/how-to-<job>-for-<segment>` | one per segment |
| Segment template | `/guides/<segment>-<thing>-template` | one per segment, if the job involves a document |
| Comparison page | `/vs/<alternative>` | one per alternative |
| Category guides | `/guides/what-is-a-<category>`, `/guides/best-<category>`, `/guides/free-<category>` | one each |
| Competitor alternatives | `/guides/<competitor>-alternative` | one per well-known competitor |
| How-to guides | `/guides/<topic>` | one per core job or question |
| General templates | `/guides/<thing>-template` | one per thing the audience makes |
| Launch post | `/blog/introducing-<app>` | one |

Match URLs to the site's existing pattern if it already has one. Leave out pages the
site already has.

## 2. Get approval

This step always waits for the user. Show the plan as three short lists, one line per
page (title and URL):
- **Use-case pages**, with the guide and template for each segment
- **Comparison pages**
- **Guides** (buyer's guides, how-tos, templates)

Plus the launch post and LinkedIn draft. Ask the user to approve it, or to add,
remove or rename pages. Update `content-plan.md` with their answer, and write only
what they approved.

## 3. Write the pages

Write every approved page. If you can run subagents, split the work across them by page
type or segment, each given the brief, messaging, content plan and one finished example
page of its type, so every page matches. If not, write the pages one type at a time. Keep each page 600–1,400 words.

### Use-case page (`/for/<segment>`)
1. Small label ("For galas and fundraising events"), then an H1 promising the outcome
   in the segment's terms.
2. Intro: how this segment does the job, in their language.
3. Segment knowledge that proves you understand them, e.g. what they sell, who buys,
   their calendar or process. This is the part that makes the page worth reading.
4. How the app helps: 3–4 features, each re-explained for this segment, with 3 short
   bullets.
5. FAQ with 3–5 segment-specific questions, including what the app does *not* do and
   how to move from their current tool.
6. Links to the segment's how-to guide and template, then a signup call to action.

### Comparison page (`/vs/<alternative>`)
1. H1 that states the difference in one line ("A sponsorship CRM that doesn't need a
   RevOps team").
2. Say plainly what the alternative is good at. Fair, never mocking.
3. Where it falls short *for this audience*: 3 specific points.
4. What you get with the app instead: features mapped to those points.
5. Cost: the alternative's list price next to the app's, citing the source page, with
   "check their site for current pricing".
6. How to switch (import, migration help), then a call to action.

### Buyer's guides ("best", "alternatives", "free")
- "Updated <date>" at the top. Name the year in the title.
- List real options, including the app (first is fine), each with "best for…", who
  it's not for, and price. Be honest about where others are better: credibility is the
  point. End with "How to choose" and an FAQ.

### How-to guides
- Open with the real answer in the first paragraph. Practical, specific steps the
  reader can use without the app.
- Mention the app once, where it naturally helps, plus the closing call to action.

### Templates
- A copyable template with `[brackets]` to fill in, an example, and tips for this
  segment. Then a call to action tied to what the app does with that document.

### Launch blog post
- First person, from the founder, dated. Sections: what it is, **why I built it**
  (from the brief, in their words), what it does (one short section per main feature),
  pricing, call to action.

### LinkedIn launch post
- Draft in `marketing/posts/linkedin-launch.md`. First person, short paragraphs, the
  why-I-built-it story first, one link. The user posts it.

## 4. Rules for every page

- Only real features. Every claim about the app must be true of the code as built.
- Facts about competitors (features, prices) come from their own sites, checked now,
  with the date. No guessing.
- No made-up customers, quotes, stats or results.
- Each page has a unique title and meta description, and links to related pages: a
  use-case page links to its guide and template and back again.
- Add every page to the sitemap, and to `llms.txt` / `llms-full.txt` if they exist.
- Write in the audience's words from `messaging.md`; no hype words.

## 5. Check, then show

- Check a sample from each page type in the browser, and check every internal link works.
- Read 3 random pages cold (with a subagent if you have them) and flag anything generic, wrong for the
  segment, or repeated word-for-word across pages.
- Show the user links to one example of each page type and the LinkedIn draft, and
  say which pages were written. Ask "Look good?"

## Keeping it updated

Run by the `update` skill when the app changes.
- **Big feature:** draft an announcement blog post and a LinkedIn post in
  `marketing/posts/`, using the app's real screens. Publish the blog post on the site
  only if the user says so; never post to social media. Add the feature to the use-case
  and comparison pages where it matters.
- **Every user-facing change:** add an entry to the changelog page if the site has one.
- Update guides and comparison pages that are now wrong (a feature an alternative had
  that the app now has, a removed feature, a changed price).
- **Every few months:** recheck competitor prices and features, refresh the
  "best" and "alternatives" guides, and update their "Updated" dates and years.
- **New segment or competitor:** suggest its pages and write them once the user approves.
