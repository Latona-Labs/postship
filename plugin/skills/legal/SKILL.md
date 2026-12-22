---
name: legal
description: "Add and maintain privacy policy, terms of service and subprocessors pages based on what the app actually collects and which services it uses. Use when the user asks for a privacy policy, terms, legal pages or cookie notice."
---

# Legal

Privacy policy, terms and subprocessors pages written from what the app actually does.
Reads the **Facts** section of `marketing/brief.md`, then checks the code itself.

## Steps
1. Check the code for the personal data the app collects and the third parties it
   sends data to (hosting, analytics, payments, email, auth, AI APIs, storage).
2. Write `/privacy` and `/terms` pages in plain language, built from those facts: what's
   collected, why, who receives it, how long it's kept, how to export or delete it,
   and the contact for privacy questions. No sections for things the app doesn't do.
3. Write a `/subprocessors` page: a table of each third party, what it does for the
   app, what data it gets, and where it's based. The privacy policy links to it.
4. Put a "Last updated" date on all three pages.
5. Link them from the footer and the signup form.
6. Add to `YOUR-TODO.md`: these are templates, not legal advice; have them reviewed
   if the app handles payments, health data, children's data or EU users at scale.

## Terms of service: protect the owner

Most apps using this are self-serve (sign up, try it, maybe pay). The terms exist to
protect the person running the app, not to be balanced. Write them firmly in the
owner's favour, in plain language, and include:

- **As is, no warranties.** The service is provided "as is" and "as available", with
  no promise it will be error-free, uninterrupted, secure or fit for any purpose. No
  uptime commitment or SLA.
- **Limitation of liability.** No liability for indirect, incidental, special,
  consequential or punitive damages, or lost profits, revenue, data or goodwill. Total
  liability capped at the greater of what the user paid in the previous 12 months or
  $100 (or $0 for free users where allowed).
- **Indemnity.** The user covers the owner for claims arising from their content,
  their use of the service, or breaking the terms.
- **The user's responsibility.** They own and are responsible for their content and
  for keeping their own copies. The owner isn't liable for lost data.
- **AI output** (if the app uses AI): may be wrong; the user checks it before relying
  on it.
- **Beta and free features** come with no commitments and can change or end anytime.
- **The owner's rights:** change, suspend or discontinue the service or any feature;
  change prices with notice; suspend or close accounts that break the terms or put the
  service at risk; update the terms, with continued use meaning acceptance.
- **Payments** (if paid): fees are non-refundable except where the law requires;
  subscriptions renew until cancelled, with the renewal and how to cancel stated
  clearly (auto-renewal laws require this).
- **Licences:** the owner gets a limited licence to the user's content only to run the
  service; the owner may use feedback freely; the owner keeps all rights in the app.
- **Acceptable use:** no illegal use, abuse, scraping, reverse engineering, reselling,
  overloading the service, or using it to build a competing product.
- **Disputes:** governed by the law of the owner's state or country (from the brief),
  in its courts. Add individual arbitration and a class-action waiver if the owner is
  in the US and wants it (ask once).
- **Standard clauses:** entire agreement, severability, no waiver, the owner may assign
  the agreement (e.g. if the app is sold), the user may not.

Two limits, because overreaching terms can be thrown out entirely:
- Don't claim to exclude what the law doesn't allow to be excluded (e.g. liability for
  fraud, or consumer rights in the EU and UK). Use "to the maximum extent permitted by
  law" and keep the severability clause.
- The **privacy policy** is different: it must describe accurately what the app does.
  Never make it vaguer or more generous to the owner than the truth.

## Special cases
- **Cookies:** add a cookie banner only if the app or site sets non-essential cookies
  (advertising, cross-site tracking). Login cookies and cookie-free analytics don't need one.
- **Google data:** if the app requests sensitive or restricted Google scopes (Gmail,
  Drive, Calendar, Contacts…), the privacy policy must include Google's Limited Use
  disclosure. Check the OAuth scopes in the code. Plain "Sign in with Google" (openid,
  email, profile) only needs the usual statement of what data you get and how it's used.
- **AI providers:** if user content is sent to an AI model (e.g. Anthropic, OpenAI),
  say so: what is sent, why, and whether the provider may keep it.
- **Cloudflare:** list it as a subprocessor (hosting, CDN, analytics, email, storage,
  whichever the app uses). Web Analytics sets no cookies, so it doesn't need a cookie
  banner on its own.

## Keeping it updated

Run by the `update` skill when the app changes.
- **Check every update for legal changes:** a new third-party service that receives
  user data, a removed one, a new kind of personal data collected, data used in a new
  way (e.g. sent to an AI model), or a new country or audience (e.g. EU users, children).
- Update the privacy policy and the subprocessors page, and change the
  "Last updated" date on each page you change.
- For a new subprocessor or a new use of data, add a line to `YOUR-TODO.md`: check
  whether existing users need to be told before it takes effect.
- Never weaken a promise in the privacy policy (e.g. "we never sell your data")
  without the user's explicit yes.
