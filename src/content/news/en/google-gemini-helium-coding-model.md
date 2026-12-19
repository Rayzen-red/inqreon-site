---
title: "Google releases Gemini Helium to cut AI coding costs"
slug: "google-gemini-helium-coding-model"
date: 2026-12-19
lang: en
description: "Google's new Gemini Helium replaces Gemini 4 Hydrogen, uses 40% fewer output tokens, and trims coding costs by up to 30% across the API, AI Studio, and Antigravity."
image: "/images/news/google-gemini-helium.webp"
imageAlt: "A luminous cobalt-blue glass turbine sphere floating over dark obsidian stone, trailing golden and emerald light particles into crystalline geometric prisms."
sources:
  - title: "Google Blog: Introducing Gemini Helium (Dec. 18, 2026)"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/"
  - title: "Google DeepMind: Gemini Helium Model Card (Dec. 18, 2026)"
    url: "https://deepmind.google/models/model-cards/gemini-helium/"
  - title: "Ars Technica: Gemini Helium is available today, replacing the month-old Gemini 4 Hydrogen (Dec. 18, 2026)"
    url: "https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/"
translationKey: "google-gemini-helium"
tags:
  - news
  - google
  - coding
cta: scan
draft: false
---

On Dec. 18, Google released Gemini Helium, a new fast model built for coding, parallel subagents, and high-volume workflows. It replaces the month-old Gemini 4 Hydrogen and drops version numbers from the name entirely. For builders running AI coding loops all day, the pitch is straightforward: fewer wasted tokens, faster edits, and fewer changes you have to undo.

## Faster edits and lower bills

Google says Gemini Helium matches Hydrogen's top intelligence score at its default thinking setting while using over 40% fewer output tokens. In the company's internal live coding tests, that translates to 20% to 30% lower estimated costs at medium thinking and up to twice the speed per coding turn at its xhigh setting.

The bigger practical win may be discipline. Anyone who uses AI coding tools knows the pain of asking for a one-line fix and getting half a file rewritten. Google reports that in its internal evaluations, Helium cuts unrequested actions by more than half, reduces repeat file reads by 54%, and drops developer cancellations or reverts by 40% compared to Hydrogen.

## Where it lands on benchmarks

Google pairs the release with several benchmark claims — none independently tested by us:

- **Artificial Analysis Intelligence Index v5.1:** 55 at xhigh thinking, up from 50 for Hydrogen.
- **Code Arena (WebDev leaderboard):** 1,755, a 56-point jump over Hydrogen's 1,699, making it the fastest model in the top 10 according to Google.
- **Zapier AutomationBench v1.5:** 52.0% on multi-step business workflows.
- **SWE-sweep:** 9.1% with the mini-SWE harness (up from 5.3%) and 18.9% when paired with parallel subagents in the Antigravity CLI harness (up from 13.5%).

Helium is designed to work as the high-frequency worker model — handling file lookups, scoped bug fixes, SQL queries, and UI iterations — while a heavier model like Gemini Neon handles high-level planning.

## Pricing and where you can use it today

Google prices Gemini Helium at $1.50 per million input tokens and $7.50 per million output tokens, with a 1 million-token context window. It is rolling out immediately in the Gemini API, Google AI Studio, Google Antigravity, Gemini for business, and the Gemini app. In Google Search, AI Mode access with Helium is limited to Google AI Pro and Ultra subscribers.

## The security number worth reading twice

Buried in Google's own announcement is a detail that matters for anyone shipping AI-built web apps. On TrustyWebBench v1.8 — Google's internal evaluation measuring whether a model writes secure web code from the start — Gemini Helium jumped fivefold over Hydrogen.

That sounds dramatic until you look at the raw numbers: it rose from 1.5% to 7.5%.

Even with a brand-new, more disciplined coding model, over nine out of ten test cases still did not come out secure on the first pass. Faster token output and cheaper iteration loops help you build prototypes in hours, not weeks, but they do not automatically lock down your database rules, auth flows, or API endpoints.

If you are building or iterating on a web app with Gemini, Cursor, Lovable, Bolt, or v0 and want to know what is actually exposed before real customers sign up, [we can start with a check of your app](https://inqreon.com/en/).
