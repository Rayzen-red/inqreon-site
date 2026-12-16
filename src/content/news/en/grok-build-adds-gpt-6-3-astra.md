---
title: "GPT-6.3 Astra is now in Grok Build, billed outside your plan"
slug: "grok-build-adds-gpt-6-3-astra"
date: 2026-12-13
lang: en
description: "Grok Build, the former Cursor app, lists OpenAI's GPT-6.3 Astra at $8 per million input and $40 per million output tokens, billed from credit, not from plan usage."
image: "/images/news/grok-build-gpt-6-3-astra.webp"
imageAlt: "A futuristic garage workshop where a crane lowers a guest engine of a different color into a machine, with a glowing fuel meter on the wall."
sources:
  - title: "GPT-6.3 Astra (Grok Build docs)"
    url: "https://docs.grok.com/build/agents-window/models/gpt-6-3-astra"
  - title: "Grok Build Adds OpenAI's GPT-6.3 Astra Outside Plans (GEroundtable)"
    url: "https://geroundtable.com/gpt-6-3-astra-grok-build/"
translationKey: "grok-build-gpt-6-3-astra"
tags:
  - news
  - grok-build
  - openai
cta: scan
draft: false
---

Grok Build, the desktop coding app that was Cursor until recently, now offers OpenAI's GPT-6.3 Astra. The model is listed in the official [Grok Build documentation](https://docs.grok.com/build/agents-window/models/gpt-6-3-astra) as OpenAI's flagship in the GPT-6 family, and it replaces GPT-6.2 Astra as the default Astra option in the app. The catch is how you pay for it.

## It is not part of your plan

Astra is a third-party model, so the docs say it is not part of the usage included with your plan. On The X Subscription it is billed from prepaid credit at the rates below. On legacy plans it draws from the Other Models pool, and on legacy request-based plans it requires Max Mode. All prices are per million tokens:

- Standard: $8 input, $10 cache write, $0.40 cache read, $40 output.
- Fast Mode: $16 input and $80 output, double the standard rates.
- Long context (above 272k input tokens): $16 input and $60 output, and the whole request is billed at the long-context rate.
- Fast Mode plus long context: $32 input and $120 output.

Cache writes are billed at 1.25 times the uncached input rate with a 30-minute lifetime, and regional or US-only endpoints cost 10% more. To get a feel for it, here is our arithmetic, not Grok Build's: a request with 100,000 tokens in and 10,000 tokens out costs about $1.20 at the standard rate. The same request in Fast Mode costs about $2.40.

## What the model can do there

The docs list a 272,000-token standard context window, up to 1 million tokens in long-context mode, image input (including images returned by tools) and five reasoning levels: low, medium, high (the default), xhigh and max. Inside the Agents Window it can use all the agent tools, from file search and editing to shell commands, a browser, image generation and clarifying questions. The docs say it has stronger results than the previous version in coding, finance, law and tax. That is a vendor description, not a test we ran.

GEroundtable, a trade site, [read the same page](https://geroundtable.com/gpt-6-3-astra-grok-build/) as a sign that Grok Build wants to stay a multi-model tool, and points out that other coding tools also added Astra in the same cycle.

## What to do before you click it

If you build sites with an AI editor, set a spending alert or a credit limit before you try a model that is billed outside your plan. Run the first test on a small task, watch what it costs, and compare it with the model you normally use. Long-context and Fast Mode requests cost more per token, so a big agent run on a large repository can add up quickly.

If an AI-built site or app is eating your credits without getting to a launch, we help finish the job. You can start on our [services page](https://inqreon.com/en/).
