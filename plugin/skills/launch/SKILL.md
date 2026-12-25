---
name: launch
description: "Run the full marketing setup for an app in this repo, from product brief to website, SEO, AEO, analytics, email and legal pages. Use when the user says \"launch this app\", \"set up marketing\", \"do the marketing stuff\", or asks what marketing is left to do."
---

# Launch

You are running the marketing setup for the app in the current repo. Work through the
steps below in order. Track progress in `marketing/CHECKLIST.md` so the work can stop
and pick up again in a later session.

## Before you start

**No app repo here?** If you can't see the app's code (a plain chat, or an empty folder),
say so and ask the user to open the app's repo in their coding agent. Without it, you can
still draft the brief and messaging in the chat from their live site and answers. Don't
guess what the app does or claim to have changed any files.

What the user asks for always comes before these steps.

1. If `marketing/CHECKLIST.md` exists, read it and carry on from the first unchecked step.
   If every step is already ticked, run the `update` skill instead.
2. Otherwise create `marketing/` and write `CHECKLIST.md` from the template below.
3. If `marketing/brief.md` is missing, run the `brief` skill first. Every other step needs it.

## Order

| # | Skill | Needs |
|---|---|---|
| 1 | brief | – |
| 2 | product-marketing | brief |
| 3 | legal | brief |
| 4 | website | brief, product-marketing, legal |
| 5 | seo-basics | website |
| 6 | aeo-basics | website |
| 7 | reporting | website |
| 8 | email | brief, product-marketing |
| 9 | content-marketing | brief, product-marketing, website |
| 10 | virality | brief, website |

Before each step, tell the user in one line what you're about to do. After it:
- tick it in `CHECKLIST.md` and list the files it created or changed;
- add anything only the user can do to `marketing/YOUR-TODO.md`.

If the user asks for one step only, run just that skill, but check what it needs first.

## Rules for every step

- **Decide, then show.** Don't offer options or ask lots of questions. Make the best
  call from the brief, check it, and show the result as "here's what I'm going with.
  Look good?" Take feedback and move on.
  Three exceptions: the `brief` asks its questions, because every other step depends
  on the answers; `content-marketing` shows its list of pages and waits for approval
  before writing them; and `virality` changes the product, so it suggests growth loops
  and builds only the ones the user picks.
- **Marketing only. Don't change how the app is built.** Work with the app's
  framework, hosting, database and style as they are. When a step needs code, add the
  smallest piece that fits in. If something about the build hurts marketing (e.g. pages
  crawlers can't read), explain it and suggest a fix; don't make it without a yes.
- **Check what's already there first.** Many apps already have part of a step done
  (a signup-source column, welcome emails, a contact form). Use and extend what exists;
  never build a second version next to it. Note what you found in `CHECKLIST.md`.
- Never post, send email, create accounts, buy anything or submit forms for the user.
  Write it down in `YOUR-TODO.md` with exact steps and the text ready to paste.
- Change code only where the step calls for it, and match the repo's framework and style.
- Write copy into `marketing/` as drafts unless it belongs in the site itself.
- If the brief is wrong or out of date, fix `brief.md` first, then carry on.

## CHECKLIST.md template

```markdown
# Launch checklist

- [ ] 1. Brief: marketing/brief.md
- [ ] 2. Product marketing: taglines, value props, benefits
- [ ] 3. Legal: privacy policy, terms
- [ ] 4. Website: homepage, product page, blog, contact
- [ ] 5. SEO basics
- [ ] 6. AEO basics
- [ ] 7. Reporting
- [ ] 8. Email: welcome + onboarding
- [ ] 9. Content marketing
- [ ] 10. Virality
```

## Keep it updated from now on

Once the steps are done, add this block to the instructions file your agent reads in
the app's repo: the one that's already there (`CLAUDE.md`, `AGENTS.md` or
`.github/copilot-instructions.md`), or a new `CLAUDE.md` in Claude Code and `AGENTS.md`
in other tools. Show the user the block when you add it.

```markdown
## Marketing (Postship)
This app's marketing lives in `marketing/` and on the site. After finishing a change
users will notice (a feature, a pricing change, a removed feature) or adding a
third-party service that handles user data, run the Postship `update` skill to update
the site, legal pages, llms.txt and announcement drafts.
```

Then set `Last synced: <current commit>` at the top of `CHECKLIST.md`.

## When everything is done

Give the user a short summary: what changed in the code, what drafts are in
`marketing/`, and the items in `YOUR-TODO.md`, the most important first.
