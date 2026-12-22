---
name: email
description: "Write and set up a welcome email and a short onboarding email series for new signups, sent based on what each user has or hasn't done. Use when the user asks about welcome emails, onboarding emails, drip campaigns or lifecycle email."
---

# Email

A welcome email and a short onboarding series that gets each new user to the point
where the app is useful to them. Onboarding only: no newsletters or promotions.
Reads `marketing/brief.md` and `marketing/messaging.md`.

## 1. Write the emails

Copy goes in `marketing/email/`, one markdown file per email.
- **Welcome**, sent right after signup: a thank-you, the one thing to do first, and
  one link. Can include a line of the founder's why from the brief.
- **Onboarding**, 3–4 emails over about two weeks, each asking for one action that
  gets the user closer to value: finish setup, use the main feature, invite a
  teammate (if the app has teams), and a check-in asking how it's going.
- Pick the actions from what the app actually does: the steps a user must take before
  the app pays off.

Writing rules:
- Plain text style, short, from a real person (the founder from the brief), with a
  reply-to that reaches them.
- One call to action per email, linking straight to the right screen in the app.
- No hype words; the audience's own words from `messaging.md`.
- Every email has an unsubscribe link, plus the sender's postal address where the
  owner's country requires it.

## 2. Send them

- Use whatever the app already sends email with. If it already has onboarding emails,
  improve those rather than adding new ones.
- If the app sends no email yet, ask the user before adding a provider. On Cloudflare,
  see `../launch/references/cloudflare.md`.
- **Triggered by behaviour:** each onboarding email goes out only if the user hasn't
  done its action yet. Once they've done it, skip that email; once they've done them
  all, the series ends.
- Keep a record of which email each user got, so none goes out twice.
- Honour unsubscribes, and never email users who unsubscribed.
- Check SPF, DKIM and DMARC on the sending domain.

## 3. Check, then show

- Send each email to the owner as a test and check it on a phone and on desktop, and
  that every link works.
- Show the user the series as a short list (email, when it sends, what it asks for)
  with the welcome email in full. Ask "Look good?"

## Keeping it updated

Run by the `update` skill when the app changes.
- If a big feature changes what a new user should do first, update the welcome email
  and the onboarding step it affects.
- If a screen an email links to moves or is renamed, fix the link and wording.
