---
title: "Manifold open-sources Chicane to trap AI attackers in web decoys"
slug: "manifold-open-sources-chicane-ai-attack-decoy"
date: 2026-12-20
lang: en
description: "Manifold released Chicane under Apache 2.0, a deception proxy that feeds AI hacking agents fake pages and API keys before requests ever reach your real app."
image: "/images/news/manifold-chicane-web-decoy-ai-attacks.webp"
imageAlt: "A glowing neon crimson and amber metallic labyrinth trapping geometric obsidian mechanical wasps inside a hall of mirrors while a calm cyan glass citadel stands untouched in the distance."
sources:
  - title: "Manifold Security: Manifold Open-Sources Chicane to Help Defend Against AI-Powered Attacks (Dec. 17, 2026)"
    url: "https://www.manifold.security/blog/chicane-open-source-web-decoy"
  - title: "GitHub: manifold-security/chicane"
    url: "https://github.com/manifold-security/chicane"
translationKey: "manifold-chicane-web-decoy-ai-attacks"
tags:
  - news
  - security
  - vibe-coding
cta: scan
draft: false
---

Manifold Security has open-sourced Chicane, a free Apache 2.0 deception proxy built to defend websites and APIs against autonomous AI hacking agents. Announced on Dec. 17, 2026 by CTO and co-founder Oleksandr Yaremchuk, Chicane sits in front of your application and diverts suspicious probes into realistic fake pages, simulated database writes, and traceable decoy keys so the requests never touch your real backend.

For anyone running a public web app, the release highlights an uncomfortable shift: standard "403 Forbidden" errors no longer stop automated attackers the way they used to.

## Why ordinary rejections help AI attackers

When an attacker points autonomous agents at a site, those agents fan out in parallel — probing admin routes, hidden files, and API endpoints simultaneously. Every server response becomes feedback. A denial tells the agent to pivot elsewhere; an error message leaks structure.

Manifold points to a recent real-world wake-up call: in December 2026, Maryland took its unemployment benefits portal offline and Governor Wes Moore declared a state of emergency over what he described as coordinated, AI-driven attacks. Shutting down a live service protects data, but locks out real users.

Chicane takes its name from the tight bends on a racetrack that force drivers to slow down. Instead of simply blocking a suspicious request, Chicane matches incoming traffic against YAML rules and answers on your app's behalf — serving fictional records, returning fake "Changes saved" confirmations, or handing out a unique fake API key that lets defenders trace any later reuse back to the exact session.

## What Manifold's tests showed

Manifold tested Chicane using Strix, an open-source penetration testing tool, against a deliberately vulnerable website with two AI models. When Chicane only logged traffic, both models found a way in. When Manifold turned on the decoys and repeated the runs, neither model broke through:

- **Claude Mythos 5.2:** requests reaching the real test site dropped from 4,707 to 27.
- **GLM 5.3:** requests reaching the real test site dropped from 288 to 120.

Manifold notes that each comparison reflects a single pair of runs, models had different budgets, and autonomous agents take varying paths on every attempt. In a separate seven-day live traffic test across two subdomains, Chicane inspected 177,019 requests and recorded 701 decoy hits, mostly from automated scanners.

## How teams can deploy it safely

Chicane is written in Go and runs as a standalone reverse proxy, alongside Envoy, or via forward authentication with NGINX and Traefik. Because rules live in YAML files, teams can review them in code review and roll them out in three stages:

1. **Observe:** log matching traffic while your real app still responds, ensuring internal monitors are not caught.
2. **Shadow:** let Chicane simulate responses on a narrow rule and verify against your app logs that nothing reached the backend.
3. **Verify:** confirm legitimate visitors see normal behavior while automated probes stay trapped in the decoy.

## Decoys do not replace fixing real bugs

Manifold is explicit about one crucial limit: Chicane is an extra defense layer, not a substitute for real access controls and timely patches. If an attacker — human or AI — finds an exposed database policy, a hardcoded secret, or an unprotected endpoint on a route your decoy rules do not cover, the breach still happens.

That matters especially for sites assembled quickly with Lovable, Bolt, Cursor, or v0, where default auth rules and public API routes are often the first things automated scanners test. If you want to find and close real exposure gaps in your AI-built app before bots find them first, [we can start with a check of your app](https://inqreon.com/en/).
