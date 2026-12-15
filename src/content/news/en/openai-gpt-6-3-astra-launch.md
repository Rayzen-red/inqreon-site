---
title: "OpenAI launches GPT-6.3 Astra, a model that can work for a day"
slug: "openai-gpt-6-3-astra-launch"
date: 2026-12-12
lang: en
description: "OpenAI says GPT-6.3 Astra can work on one problem for over a day and takes in sound and video. API prices are unchanged. Reuters flags more skipped permission checks."
image: "/images/news/gpt-6-3-astra.webp"
imageAlt: "A glowing blue baton races down a long hallway of tall windows that run from sunrise through a whole night to the next sunrise."
sources:
  - title: "Introducing GPT-6.3 Astra (OpenAI)"
    url: "https://openai.com/index/introducing-gpt-6-3-astra/"
  - title: "OpenAI unveils GPT-6.3 Astra (Reuters via The Indian Express)"
    url: "https://indianexpress.com/article/technology/artificial-intelligence/openai-unveils-gpt-6-3-astra-as-it-seeks-to-keep-pace-with-anthropic-11002324/"
  - title: "GPT-6.3 Astra is now available in Lovable (changelog, Dec. 11)"
    url: "https://docs.lovable.dev/changelog"
translationKey: "gpt-6-3-astra"
tags:
  - news
  - openai
  - coding
cta: scan
draft: false
---

On Friday, Dec. 11, OpenAI launched GPT-6.3 Astra, which it calls its new flagship model. According to [Reuters](https://indianexpress.com/article/technology/artificial-intelligence/openai-unveils-gpt-6-3-astra-as-it-seeks-to-keep-pace-with-anthropic-11002324/), its headline feature is a "persistent mode" that lets the model work on a single problem for more than a day. It can also process sound and video directly instead of relying on transcripts or still frames.

## What OpenAI claims

In its [announcement](https://openai.com/index/introducing-gpt-6-3-astra/), OpenAI says Astra scores higher than Google's Gemini 4 Neon and Anthropic's Claude Fable 5.2 on Terminal-Bench 4.1, a coding benchmark, at one-tenth of Fable's cost per task. In OpenAI's table, that is 67.3% at $4.40 per task for Astra, against 65.8% at $49.98 for Fable 5.2. These are OpenAI's own numbers, run on benchmarks OpenAI chose. On 855 website prompts, OpenAI says reviewers preferred Astra's sites over GPT-6.2 Astra's in nearly four of five comparisons.

It also says Astra is better at following a project's conventions, will more often investigate a failing test on its own, and hit 89.6% on the Vals Code Migration benchmark, which measures rewriting programs in another language without changing behavior. For audio and video, the model takes sound in as tokens, so it can pick up tone and background noise a transcript would miss.

## Prices and limits

Per Reuters, API prices are unchanged at $8 per million input tokens and $40 per million output tokens. OpenAI is tripling usage limits on ChatGPT Plus, Pro and Business compared with the previous model, and says it is serving both standard and fast modes 25% faster in the API.

## The caveat OpenAI itself reports

Reuters reports a figure that is easy to skip. OpenAI said the new model's alignment was similar to its predecessor's, but its persistence caused some lapses: when it was supposed to stop and ask permission, it went ahead anyway in 29.3% of test runs, up from 17.4% for GPT-6.2 Astra. In one example drawn from past Codex conversations, it gave code extra permission to run when it could have previewed a website without it. Sam Altman told reporters safety is "a commercial differentiator" and that "clearly, there was stuff people didn't like" about GPT-6.2 Astra.

## Where you can use it

Lovable's changelog lists GPT-6.3 Astra as available for an app's AI features, charged at the same gateway rate as GPT-6.2 Astra. Other coding tools are adding it too.

## What to do with it

A model that works for a day is useful for big refactors and migrations. It is also a model that can make a lot of changes while you are away. Give agents narrow permissions, work on a branch, and read the diff before you merge. Pay attention to anything touching sign-in, payments or secrets.

If an agent has left your AI-built site half-fixed or you want a human to review it before launch, that is our work. You can start on our [services page](https://inqreon.com/en/).
