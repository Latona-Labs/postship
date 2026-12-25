---
name: product-marketing
description: "Write the app's core messaging from marketing/brief.md: tagline, value props, feature-to-benefit copy, how it works, FAQ and descriptions. Use when the user wants messaging, positioning, a tagline, or copy to reuse across the site, emails and launch content."
---

# Product marketing

Turn the brief into the core wording every other skill reuses, so the site, emails and
posts all say the same thing. Reads `marketing/brief.md`. Writes `marketing/messaging.md`.

**Make the calls yourself.** Don't ask questions up front and don't offer options.
Write one version, check it, and show it to the user as "here's what I'm going with."

## 1. Write marketing/messaging.md

```markdown
# <App name> messaging

## Tagline
<one line, under 8 words>

## Positioning
For <who> who <problem>, <App> is a <category> that <result>.
Unlike <main alternative>, it <key difference>.

## Value props
1. **<headline>**: <one supporting sentence>
2. ...
3. ...

## Features → benefits
| Feature | What the user gets |
|---|---|

## How it works
1. <step>
2. <step>
3. <step>

## FAQ
<5–8 real objections, answered plainly: price, data/privacy, "why not just use
<alternative>", switching effort, cancelling, who it's not for>

## Descriptions
- **Short** (under 160 characters, for bios and meta descriptions):
- **Medium** (2–3 sentences, for directories and app stores):
- **Long** (one paragraph):

## Words
- Use: <the words the audience uses for their problem>
- Avoid: <jargon and hype to keep out>
```

Writing rules:
- Specific over clever. Say what it does and who it's for; a stranger should get it.
- Use the audience's own words for their problem (from the brief and the existing site).
- Every claim must be true of the app as built. No invented numbers, customers or
  features.
- No hype words: revolutionize, seamless, unlock, supercharge, game-changing,
  effortless, cutting-edge, "the future of". No filler three-item lists.

## 2. Check it

Before showing anything, check the tagline and value props:
- **Cold read.** Give only the tagline, positioning and value props to a subagent with
  no other context (no subagents? Read them yourself as if you'd never seen the app),
  and ask: what does this product do, who is it for, and what's confusing? If the answer doesn't match the brief, rewrite and check again.
- **True to the app.** Every feature and claim exists in the code or the live site.
- **Fits the brief.** Tone matches; it's clearly different from the alternatives.
- **No hype words** from the list above.

## 3. Show it

Show the user the tagline, positioning and the three value props, plus one line on
what the cold read understood. Then ask one question: "Look good?" Apply any feedback
to `messaging.md` and move on. Don't ask about the other sections unless the user does.

## Keeping it updated

Run by the `update` skill when the app changes.
- Update `messaging.md` only when a change affects positioning: a big feature, a new
  audience, a pricing change, or a removed feature. Add the feature to the benefits
  table; revise value props only if the big feature is now one of the top three reasons
  to use the app.
- Keep the tagline unless the app's main purpose changed. If you change it, say so
  clearly to the user.
