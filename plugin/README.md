# Postship

**You shipped your app. Now put the marketing on autopilot.**

Postship is a free, open-source Claude Code plugin for solo builders and indie hackers
who ship apps fast. Your coding agent builds your website, SEO, AI search, onboarding
emails and analytics, then keeps them current every time you ship.

## Install

Claude Code:

```
/plugin marketplace add Latona-Labs/postship
/plugin install postship@postship
```

GitHub Copilot CLI:

```
copilot plugin marketplace add Latona-Labs/postship
copilot plugin install postship@postship
```

Codex:

```
codex plugin marketplace add Latona-Labs/postship
codex plugin add postship@postship
```

## Use it

Open your app's repo and say "set up marketing for this app" (in Claude Code you can also
run `/postship:launch`). It reads the
repo and your live site, asks three questions (why you built it, who it's for, what
problem it solves), then works through each step and shows you the result.

After you ship something new, say "update the marketing".

## What it won't do

It never posts, emails or signs up for anything as you. Anything that needs your account
goes into `marketing/YOUR-TODO.md` with exact steps and ready-to-paste copy.

Website: [postship.ai](https://postship.ai) · Source: [GitHub](https://github.com/Latona-Labs/postship) · License: MIT
