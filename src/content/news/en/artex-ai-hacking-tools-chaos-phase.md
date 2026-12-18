---
title: "AI hacking tool Artex pushes cybersecurity into a 'chaos phase'"
slug: "artex-ai-hacking-tools-chaos-phase"
date: 2026-12-18
lang: en
description: "BBC reports that AI tool Artex and copycat frameworks let attackers trigger 120,000 automated actions from 166 prompts, cutting hack times from weeks to hours."
image: "/images/news/artex-ai-hacking-chaos-phase.webp"
imageAlt: "A mechanical crimson-and-blue octopus rising from dark water, its eight steel tentacles simultaneously probing glowing golden vault doors on a lighthouse under a stormy sky."
sources:
  - title: "BBC News: 'Chaos phase of cyber-security is here' - how one AI tool is supercharging hacking (Dec. 18, 2026)"
    url: "https://www.bbc.co.uk/news/articles/cm879zv1v791o"
  - title: "Google Cloud Threat Intelligence: ARTEX and Friends: Enter Agentic Offensive Frameworks (Oct. 30, 2026)"
    url: "https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks"
translationKey: "artex-ai-hacking-chaos-phase"
tags:
  - news
  - security
  - ai-agents
cta: scan
draft: false
---

On Dec. 18, BBC News reported that a global wave of cyberattacks since Nov. 1 is being accelerated by an open AI hacking tool called Artex and dozens of copycats now grouped as Agentic Offensive Frameworks (AOFs). Security researchers say these tools let low-skilled attackers turn ordinary chatbots into persistent, round-the-clock intrusion agents.

Artex first appeared online in July 2026 from a developer using the handle Autumn-27, originally framed as a testing tool for defenders. After attacks on South Korean banks were linked to it, the creator pulled the repository offline in October, and the creator's employer moved it behind a paywall with abuse checks. Working copies and forks remained freely available, and Google Cloud's Threat Intelligence team had already warned in October about threat actors weaponizing Artex-style frameworks.

## 166 prompts, 120,000 automated actions

What changed is not a brand-new exploit class, researchers told the BBC, but speed and persistence. Snehal Antani, CEO of cybersecurity firm Horizon3, said his company saw a clear jump in attack volume and velocity over the past 30 days, with work that once took a skilled attacker days or weeks now happening in hours. One UK incident responder compared defending against Artex to "having a punch up with an octopus," because agents test multiple potential flaws on a server at the same time.

Exposed folders left online by careless operators gave researchers a look inside real campaigns. Security firm Have I Been Squatted analyzed one attacker's chat logs with Artex connected to DeepSeek and Claude: 166 short instructions triggered more than 120,000 automated actions, day and night, telling the agents to hunt for "high and critical vulnerabilities only" and "miss nothing." According to the BBC, those logs showed targeting across three countries and stolen private data and passwords from a Japanese university.

## Not every breach is AI, but the gap is widening

The BBC report is careful not to blame AI for every headline. Some victims — including major government agencies, transport firms, and medical groups hit since November — label incidents "AI-enabled" even when attackers only used chatbots for research or translation, and some breaches involved plain human hacking of poorly protected systems.

Still, Xbow CEO Oege de Moor — whose company recently used AI to find a major Google Chrome flaw for a $250,000 bounty — called the current moment the "chaos phase of cyber-security": too much vulnerable software, cheap offensive automation, and teams that cannot patch as fast as agents probe.

## Why this matters if you shipped an AI-built app

Automated frameworks do not care whether a site belongs to a bank or a five-day-old startup. They scan for whatever is exposed: unpatched dependencies, missing access rules, leaked API keys, weak login flows, and open admin routes. Apps assembled quickly with Lovable, Bolt, Cursor, or v0 often ship with default settings that work fine in a demo and fail the moment an automated scanner arrives.

Defenders interviewed by the BBC repeat the unglamorous basics: patch systems, enforce multi-factor authentication, lock down sensitive endpoints, and monitor for automated probing.

If your site or app was built with AI coding tools and has never had a real security check, waiting until an automated scanner finds the weak spot is a bad bet. [We can start with a check of your app](https://inqreon.com/en/).
