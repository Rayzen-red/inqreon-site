---
title: "Anthropic says Claude has written 100% of Claude Code for a year"
slug: "anthropic-says-claude-writes-100-percent-of-claude-code"
date: 2026-12-21
lang: en
description: "On Lex Fridman’s podcast, Claude Code lead Boris Cherny said Claude writes all of the tool’s code and automated checks handle review, merges, and security scans."
image: "/images/news/claude-writes-100-percent-claude-code.webp"
imageAlt: "A futuristic glass-and-gold architectural tower assembling itself from floating luminous blocks above a dark drafting table with glowing cyan light trails."
sources:
  - title: "Lex Fridman Podcast #507: Anthropic, Claude, Claude Code, AI Agents & the Future of Programming (December 20, 2026)"
    url: "https://www.youtube.com/watch?v=Ghu6Od2nCuA"
  - title: "PJFP: Boris Cherny and Katelyn Lesse on Lex Fridman: Claude Writes Claude Code (December 20, 2026)"
    url: "https://pjfp.com/boris-cherny-katelyn-lesse-lex-fridman-claude-code/"
translationKey: "claude-writes-100-percent-claude-code"
tags:
  - news
  - anthropic
  - vibe-coding
cta: scan
draft: false
---

Boris Cherny, the creator and lead of Claude Code at Anthropic, said on Lex Fridman Podcast #507 (published December 20, 2026) that Claude has written 100% of Claude Code’s codebase for roughly a year. Speaking alongside Katelyn Lesse, who leads Claude platform engineering at Anthropic, Cherny added that he stopped reading the code himself about six months ago—and that his long-term goal is to make Claude Code itself unnecessary.

For founders and developers building with AI agents, the interview offers a rare look behind the curtain: what actually changes inside an engineering org when models write all the code, and what guardrails have to exist before anyone can safely stop reading diffs line by line.

## Automated reviews, fewer custom wrappers

According to Cherny and Lesse, code review, merge decisions, and security and privacy scans at Anthropic are now fully automated, with maintenance and performance tuning close behind. Cherny said Anthropic’s code volume has grown roughly tenfold since the start of 2026 (noting he did not recall the exact number), while production incidents are “way down.”

In one example, Cherny mentioned mumbling a feature idea to his bot at night, forgetting about it, and seeing the feature live in the next day’s internal employee build after other Claude instances reviewed it, ran security and privacy checks, and approved the merge. He estimates one engineer at Anthropic now covers the output of 10 to 100 engineers from a couple of years ago, while Lesse said a five-person team can juggle 10 to 20 roadmap projects at once.

The team also keeps shrinking the scaffolding around the model. When Opus 5 launched, they deleted about 80% of Claude Code’s system prompt, and Opus 5.5 removed even more. Features like custom subagent files, plan mode, and a vector database for code search were dropped because plain `grep` over text files worked better.

## Rewriting live systems across languages

One of the sharpest claims in the conversation is that switching programming languages has become far cheaper. Lesse’s team migrated Anthropic’s Messages API—the path every Claude token passes through—to Rust while it was serving live traffic, even though nobody on the team had written Rust before. She reported roughly 70% lower CPU usage, 80% less memory, and 20% lower latency.

Cherny described the reverse move: having Claude port Claude Code’s Rust dependencies back to TypeScript and profile them until the fuzzy file search ran 80% to 90% faster than the original Rust version. Both also pushed back against blindly stacking agent swarms, saying multiple agents mostly buy speed (such as compressing a long migration into a day), while a single agent pushed to try harder often reaches similar quality unless a problem is too broad for one context window.

## Why most teams cannot copy “stop reading the code” yet

Cherny’s workflow works inside Anthropic because of the safety infrastructure Lesse described: four layers spanning model alignment, real-time classifiers, sandbox and network guardrails, and offline monitoring with kill switches. Automated bug, security, and privacy checks are continuously updated from past incidents and only replace human review once they outperform humans.

Most startups and solo founders shipping vibe-coded products do not have that four-layer safety net. When an AI agent writes 100% of a web app without automated security gates, auth flaws, exposed secrets, and broken edge cases go straight to users. If your product was built in Claude Code, Cursor, Lovable, Bolt, or v0 and you want real engineering verification before scaling traffic, [you can start with a check of your app](https://inqreon.com/en/) to catch the risks your AI workflow missed.
