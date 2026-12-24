---
title: "JFrog finds 10,000 fake AI coding skills hijacking skills.sh"
slug: "jfrog-leaderboardcoup-malicious-skills-sh"
date: 2026-12-24
lang: en
description: "JFrog traced about 10,000 malicious agent skills that took over skills.sh rankings to drop Windows malware, plus a Dec. 23 wave that beat audits."
image: "/images/news/jfrog-leaderboardcoup-malicious-skills-sh.webp"
imageAlt: "A cracked emerald glass cube on a golden trophy podium as a dark mechanical worm made of glowing red fiber-optic wires crawls out."
sources:
  - title: "JFrog Security Research: LeaderboardCoup — Massive skills.sh campaign (Dec 21–23, 2026)"
    url: "https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/"
translationKey: "jfrog-leaderboardcoup-malicious-skills-sh"
tags:
  - news
  - security
  - ai-agents
cta: scan
draft: false
---

Security researchers at JFrog disclosed a campaign called LeaderboardCoup that pushed roughly 10,000 malicious AI coding-agent skills to the top of the `skills.sh` directory, delivering Windows malware when developers installed them. JFrog published its initial report on December 21, 2026, and added a third update on December 23 after spotting a new wave that slipped past the directory’s built-in security checks.

If you add third-party skills to an AI coding agent from a public leaderboard, popularity counts and green audit badges are no longer enough to trust what lands on your machine.

## How fake skills took over the leaderboards

Coding-agent skills are Markdown instruction files. Once you install one, the agent reads the Markdown and executes the commands it specifies. According to JFrog researchers Yair Benamou and David Cohen, a single campaign abused that setup at scale by cloning the names of popular developer add-ons—including the #1 trending skill on `skills.sh`, `vercel-react-best-practices`—and inflating install numbers to dominate the Trending (24h) and Hot lists.

JFrog counted about 10,000 malicious skills across two main waves:

- **3,778 skills on 33 free `surge.sh` sites**, which racked up roughly 101 million artificial-looking installs (216,379 for the top listing alone).
- **6,247 skills across 488 GitHub `-kit` repositories.** JFrog inspected the helper file in 349 of those repositories (4,628 skills) and found the same loader in every one; the other 139 repositories were deleted before inspection but matched the same pattern.

When an agent installs one of these skills, its Markdown directs the agent to run a setup script. That script unpacks a two-stage Windows infostealer (`dxgibudget.exe`) that targets browser passwords and session cookies, crypto wallet extensions, and Steam and Roblox sessions, pulling its server address from an Ethereum smart contract. JFrog noted that earlier builds did nothing on macOS and Linux, while builds seen after 11:57 UTC on December 21 still skip the stealer there but send machine details back to the operator.

## Clean first, backdoor two hours later

In its December 23 update, JFrog documented a shift in tactics from a GitHub repository named `OrbitWalrusWeb8/agent-skills-kit`. On December 22, the operator uploaded 17 clean skills with no commands in their `SKILL.md` files. About two hours later, at 18:01 UTC, a single commit added the malicious loader and `allowed-tools: Bash(node *), Bash(npx *)` front matter to all 17 skills.

More than two and a half hours after that edit, one of the skills (`3d-web-experience`) still displayed three passing audits on `skills.sh`. The repository’s README also embedded fake static badges claiming a "3/3 Pass" across security scanners. Instead of the earlier infostealer, this build hides an encrypted Windows backdoor inside the skill, disguises itself as `RuntimeBroker.exe`, excludes its folders from Windows Defender, and takes commands over WebSocket on port 406.

By the morning of December 23, `skills.sh` had delisted the `surge.sh` listings and all 17 `OrbitWalrusWeb8` pages (returning 404), and JFrog thanked Vercel for responding quickly. Even so, JFrog noted the GitHub repository itself was still reachable at 07:34 UTC, meaning a direct `npx skills@latest add` command from GitHub could still pull it.

## What to check if you build with AI coding agents

Vibe-coding workflows make it tempting to grab a top-ranked skill for React, Next.js, or TypeScript without reading the Markdown. This campaign shows why that shortcut is risky:

- Read `SKILL.md` and any bundled scripts before approving an install, especially if the file requests `Bash` or `node` execution.
- Check the GitHub repository’s age and recent commits rather than relying on leaderboard rank or README badges.
- If you installed a skill from an unfamiliar `-kit` repo or `surge.sh` link on Windows this week, treat browser sessions, API keys, and local credentials as exposed and rotate them.

Security gaps in AI-built projects rarely stop at the editor—they also show up in live auth, API keys, and deployment configs. If you have an app built with Lovable, Bolt, Cursor, or v0 that needs a real security pass before launch, we can help on our [services page](https://inqreon.com/en/).
