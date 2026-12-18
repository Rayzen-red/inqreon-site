---
title: "Perplexity launches Perplexity for Engineering to rival Cursor"
slug: "perplexity-for-engineering-coding-agent"
date: 2026-12-18
lang: en
description: "Perplexity launched Perplexity for Engineering on Mac and CLI with mid-task model switching, remote Linux machines, and imports from Claude Code, Codex, and Cursor."
image: "/images/news/perplexity-for-engineering.webp"
imageAlt: "An open laptop sending glowing teal, gold, and cobalt light tracks through a glass-and-brass prism switchyard toward distant illuminated server towers at dusk."
sources:
  - title: "SiliconANGLE: Perplexity moves into vibe coding with its rival to Claude Code and Cursor (Dec. 17, 2026)"
    url: "https://siliconangle.com/2026/12/17/perplexity-moves-into-vibe-coding-with-its-rival-to-claude-code-and-cursor/"
  - title: "9to5Mac: Perplexity's Mac app gets the AI coding agent its own engineers use (Dec. 17, 2026)"
    url: "https://9to5mac.com/2026/12/17/perplexity-for-engineering-mac-ai-coding-agent/"
  - title: "Perplexity on X: Introducing Perplexity for Engineering (Dec. 17, 2026)"
    url: "https://x.com/perplexity_ai/status/2133618067162960125"
translationKey: "perplexity-for-engineering"
tags:
  - news
  - perplexity
  - vibe-coding
cta: scan
draft: false
---

On Dec. 17, Perplexity released Perplexity for Engineering, a multi-model AI coding agent aimed squarely at Cursor, Claude Code, and OpenAI's Codex. It is live now in the Perplexity Mac app and via the Perplexity CLI on macOS and Linux for Pro, Max, and Enterprise subscribers. Windows and browser versions are planned next.

Unlike single-vendor coding tools, Perplexity built the workspace around switching models without losing context. You can change frontier models mid-task or pair two models together so one writes code while the second acts as a reviewer. To lower switching friction, the tool imports existing SSH configs along with MCP servers, skills, and sessions from Claude Code, Codex, and Cursor.

## Agents that keep running when you close your laptop

The core feature is Connected Devices, which links a laptop, desktop workstation, and remote Linux or GPU servers into one workspace. Tasks run on Perplexity's rewritten Code Mode framework and can be delegated to persistent agents called Teammates.

In practice, that means you can kick off a build or refactor from a MacBook, close the lid, and let the agent finish on a remote Linux machine, then review the result from the web or Slack on a phone. For teams, Shared Projects expose live repository state across colleagues and multiple Teammates under one model-agnostic budget.

## Benchmarks and internal adoption numbers

Perplexity is leaning heavily on its own usage data to make the case. CEO Aravind Srinivas wrote on X that the company held back the public launch until its own developers moved over voluntarily; by the first week of December, 80% of Perplexity's pull requests were coming through Perplexity for Engineering.

According to Srinivas, the company saw merged pull requests rise 3.7x, security incidents drop 11%, and code revert rates fall more than 55% over the last three months. Perplexity also told 9to5Mac that this was the internal system behind CobbleDB, its search database, where two engineers worked with hundreds of coding agents to build the core in two months.

On benchmarks — numbers reported by Perplexity and not independently tested here — Perplexity CLI ranked first on the Artificial Analysis Coding Agent Index v2.1 with a score of 60.2, using Gemini 4 Carbon on high paired with Claude Opus 5.5 on max as a critic.

## What this changes for vibe-coders and small teams

Two things stand out if you build software with AI tools today. First, model lock-in is cracking: pairing one model to write code and a different model to review it used to require custom scripts or juggling two editors. Second, moving agents off your laptop onto remote machines makes long-running refactors and test suites practical even on a thin client.

The flip side is speed without guardrails. More pull requests per week only help if authentication, payments, and database rules are actually verified before shipping. Faster agents can also multiply subtle configuration mistakes across an entire repo in minutes.

If you are building or migrating a project across Cursor, Claude Code, Lovable, Bolt, or v0 and want an outside look at what is fragile before launch, [we can start with a check of your app](https://inqreon.com/en/).
