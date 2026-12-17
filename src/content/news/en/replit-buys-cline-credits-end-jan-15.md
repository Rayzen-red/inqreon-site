---
title: "Replit buys Cline, and Cline accounts shut down on Jan. 15"
slug: "replit-buys-cline-credits-end-jan-15"
date: 2026-12-17
lang: en
description: "Replit acquired the open-source coding agent Cline. The extension stays free, but Cline credits, ClinePass, and sign-in end Jan. 15. What to switch before then."
image: "/images/news/replit-acquires-cline.webp"
imageAlt: "On a sunlit beach, a coral-orange hermit crab climbs out of a small pale shell into a large glossy cobalt-blue one."
sources:
  - title: "Replit: Replit acquires Cline to accelerate enterprise AI software development (Dec. 16, 2026)"
    url: "https://replit.com/news/replit-acquires-cline"
  - title: "Cline: Cline is joining Replit (Dec. 16, 2026)"
    url: "https://cline.bot/announcement"
  - title: "i10X News: Cline credits end January 15 after Replit buys the AI coding agent (Dec. 16, 2026)"
    url: "https://i10x.ai/news/replit-acquires-cline-credits-clinepass-end-january-15-what-users-do"
translationKey: "replit-acquires-cline"
tags:
  - news
  - replit
  - vibe-coding
cta: scan
draft: false
---

Replit announced on Dec. 16 that it has acquired Cline, the company behind the open-source AI coding agent that runs inside VS Code, JetBrains, the terminal, and a desktop app. The code stays open. The paid side does not. New Cline sign-ups are already closed, and Cline credits and ClinePass stop working on Jan. 15, 2027. If you code with Cline through a Cline account, you have about four weeks to pick a new model provider.

## What Replit is buying

Replit calls this its fourth and largest acquisition. In its [press release](https://replit.com/news/replit-acquires-cline), the company says Cline has more than 15 million downloads and over 100,000 daily active users, with engineering teams at Samsung, SAP, and Oracle among them. The whole Cline team, led by founder Saoud Rizwan, joins Replit right away. The price wasn't disclosed.

The logic is about where agents run. Replit is a cloud platform: you build and host apps there. Cline runs on the developer's own machine and talks to whatever model the team allows. Replit says Cline's on-premises technology will complement its recently launched Cloud Agents and give enterprises "even more control over where their agents run and which models power them."

Replit also highlights one technical claim. In an internal Terminal-Bench 2.1 run, changes to Cline's agent harness alone lifted an open-weight model's score from 77.5% to 88.8%. That's Cline's own measurement, not an independent test. It does explain what Replit is paying for: the layer that decides how a model uses tools, manages context, and recovers from errors.

## What changes for Cline users, and when

Cline's [own announcement](https://cline.bot/announcement) spells out the timeline:

- As of Dec. 16, new account sign-ups are closed.
- Cline provider and ClinePass subscriptions won't auto-renew. Existing credits and subscriptions work until Jan. 15, 2027.
- There's a refund policy page in the user dashboard, and ClinePass users get a coupon for one free month of Replit Pro.
- Enterprise customers will be contacted separately.
- User data will be deleted over the 60 days after the announcement, except where retention is legally required.

[i10X News](https://i10x.ai/news/replit-acquires-cline-credits-clinepass-end-january-15-what-users-do), which went through Cline's migration docs, adds useful detail. Cline Cloud tasks are already deprecated. After Jan. 15, sign-in and the account dashboard stop, and connectors in Cline Desktop such as Gmail stop too. Your local task history, rules, settings, MCP servers, and saved API keys live on your machine and aren't affected.

One trap is easy to miss. According to i10X, older versions of the extension don't know about the shutdown, so after Jan. 15 their requests through Cline credits will simply fail with no explanation. The current release shows the end date and walks you through picking a provider.

## What to do before Jan. 15

1. Update the extension. i10X lists 4.1.29 as the current version on the day of the deal. Besides the migration prompt, it asks before starting in a folder you haven't marked as trusted, since a folder's rules, skills, and hooks load automatically.
2. Use up or refund your credits. They work until Jan. 15.
3. Choose a provider now. Cline's guide names OpenRouter, Vercel AI Gateway, or a local model through Ollama or LM Studio. You can also paste in your own key from Anthropic, OpenAI, or Google.
4. Move any cloud work local. Cloud tasks are already gone from the apps.

If you switch to your own API keys, treat them like production secrets. Keep them out of project folders that get committed, set spending limits with the provider, and rotate any key that ever landed in a repo or a shared chat.

## The bigger pattern

Open source kept the Cline client alive. It didn't keep the account business alive. The money was in reselling model access, and that part is closing. The lesson for anyone building with AI tools: keep your agent and your model provider as two separate choices, so losing one doesn't stop your work.

Nothing here breaks apps you've already shipped. But if your project was built with Cline, Lovable, Bolt, Cursor, or v0 and you're moving keys and providers around anyway, it's a good moment to see what else is exposed. [We can start with a check of the app](https://inqreon.com/en/).
