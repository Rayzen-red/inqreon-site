---
title: "Mistral's new Vibe harness lifts Nano from 31 to 42 on coding"
slug: "mistral-vibe-harness-coding-agent"
date: 2026-12-25
lang: en
description: "Mistral released a better harness for its Vibe coding agent. It says Mistral 5 Nano rose from 31 to 42 and Flash from 43 to 47 on the Coding Agent Index."
image: "/images/news/mistral-vibe-harness-coding-agent.webp"
imageAlt: "A glowing orange engine core inside an intricate chrome and copper mechanical frame, sending orange and blue light beams across a dark background."
sources:
  - title: "Mistral AI on X: a better harness for Vibe (December 24, 2026)"
    url: "https://x.com/MistralAI/status/2136113685974421903"
  - title: "GitHub: mistralai/mistral-vibe releases"
    url: "https://github.com/mistralai/mistral-vibe/releases"
  - title: "AlphaSignal: Mistral's Vibe jumps 11 benchmark points without touching the model (December 24, 2026)"
    url: "https://alphasignal.ai/news/mistral-s-vibe-jumps-11-benchmark-points-without-touching-the-model"
translationKey: "mistral-vibe-harness-coding-agent"
tags:
  - news
  - mistral
  - coding-agents
cta: scan
draft: false
---

On December 24, 2026, Mistral AI released what it called "a better harness for Vibe," its coding agent, one week after launching the Mistral 5 models. According to Mistral, the update raised Mistral 5 Nano from 31 to 42 and Mistral 5 Flash from 43 to 47 on the Artificial Analysis Coding Agent Index.

The interesting part is what did not change. Mistral announced the gains as a harness update, not a new model. The harness is the software around a model: the instructions, tools, and the loop that decides what the agent does next, how it uses the terminal, and how it recovers from errors.

## What Mistral reported

Mistral's post was short. It joked about "coding agents who won't get the holidays off" and listed two scores on the Artificial Analysis Coding Agent Index:

- Mistral 5 Nano: 31 → 42
- Mistral 5 Flash: 43 → 47

Nano gained 11 points, Flash gained 4. These are Mistral's own reported numbers. We did not run the benchmark ourselves.

AlphaSignal notes that the Coding Agent Index evaluates the whole agent system, the model together with its harness, across three benchmarks: FrontierCode-AA 2.0, Terminal-Bench 4.1 and SWE-Atlas-QnA-AA. Because the harness is part of what gets measured, better task planning, tool use and error recovery can move the score even when the model stays the same.

## Safety fixes landed around the same time

Mistral's open-source Vibe repository on GitHub shows release v3.2.9, dated December 23. Its notes do not describe the benchmark gains, but they list changes to how the agent handles commands and files. For example:

- allowlisted `git diff`, `git log` and `git show` commands now ask before reading a sensitive file such as `.env` or a file outside the working directory;
- with the experimental target runtime and Smart Approve, a call held for a protected file or a write outside the writable folders asks every time, and "Allow for this session" no longer covers it later;
- a `/goal` keeps working through long tasks instead of stopping as blocked after a few automatic turns that only report progress.

These notes show the direction of recent Vibe work, but Mistral did not say which changes produced the new scores.

## What to take from this

If you compared coding agents last week and ruled out a smaller model because of a low score, that score may already be out of date. The tool around the model can change results quickly, and the same model can behave differently in two different agents.

It also cuts the other way. A strong model inside a weak setup can still produce broken builds, loose permissions or exposed secrets. If your project was built with Lovable, Bolt, Cursor or v0 and something fails at sign-in, payments or deployment, the problem is often in the setup around the generated code. We help fix and launch AI-built sites and apps. You can start on our [services page](https://inqreon.com/en/).
