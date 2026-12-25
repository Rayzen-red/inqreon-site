---
title: "Tencent releases open-weight Hy4.1 flash with 1M context"
slug: "tencent-hy4-1-flash-open-weights"
date: 2026-12-25
lang: en
description: "Tencent released open weights for Hy4.1 flash on December 24. The 220B model activates about 12B parameters per token and adds 1M context and computer use."
image: "/images/news/tencent-hy4-1-flash-open-weights.webp"
imageAlt: "A dark faceted crystal prism hovering above a reflective stone surface, splitting a sharp cyan-and-gold beam into glowing emerald and amber ribbons."
sources:
  - title: "Tencent Hy4.1 flash Model Card on Hugging Face"
    url: "https://huggingface.co/tencent/Hy4.1-flash"
  - title: "Tencent Hy4.1 flash License on Hugging Face"
    url: "https://huggingface.co/tencent/Hy4.1-flash/blob/main/LICENSE"
translationKey: "tencent-hy4-1-flash-open-weights"
tags:
  - news
  - tencent
  - open-weights
cta: scan
draft: false
---

Tencent released open weights for Hy4.1 flash and a 4-bit quantized version (Hy4.1 flash-INT4) on December 24, 2026, publishing both on Hugging Face, ModelScope, and AtomGit. The company calls it its most cost-effective Hy model so far and kept API pricing at the same level as the previous Hy4 flash release.

If you build software or run document-heavy workflows with AI, the headline is the ratio of total capacity to active compute. According to the Hugging Face model card, Hy4.1 flash carries 220 billion total parameters — including 63.5 billion in learned n-gram "Engram" lookup tables — while activating roughly 12 billion parameters per token (11.3B for text and 0.43B for vision). It handles text and images natively and supports a context window up to 1,048,576 tokens.

## What changed since Hy4 flash

Tencent says the jump comes from both architecture tweaks and scaled-up post-training. Under the hood, Hy4.1 flash interleaves sparse attention and sliding-window attention at a 1:3 ratio, routes each token through 16 of 512 latent experts plus one shared expert, and bundles a built-in 0.85B speculative drafter (DFly2.1) that reuses the main model's KV cache for faster long-context generation.

On the training side, Tencent put its WorkBuddy agent harness directly into the reinforcement-learning loop. The company reports noticeably stronger performance on everyday office work — editing slides, handling documents, and working with spreadsheets — compared with Hy4 flash. Alongside the flash release, Tencent also rolled out an update to its flagship Hy4 model aimed at cutting overthinking and reducing wasted tokens, with no change to Hy4 pricing.

## Frontend code and computer use

Two areas stand out for product builders:

- **Single-prompt frontends:** Tencent says Hy4.1 flash is substantially better than Hy4 flash at turning a single prompt into a working interface, and even beats the larger Hy4 flagship on SVGs, 2D animations, Code2Img, and visual layout tasks.
- **Computer use:** Computer use powered by Hy4.1 flash is now live in WorkBuddy. On OSWorld 2.1, Tencent reports a 74.9% task success rate, up 6.8 points from Hy4 flash. That score comes from Tencent's own model card and has not yet been independently reproduced.

Tencent is candid about where computer use still struggles. Everyday steps like web navigation, form filling, and organizing files work well, while coordinating across multiple apps or specialized professional tools remains a work in progress.

## Practical caveats before you adopt it

Two details matter if you plan to self-host or ship Hy4.1 flash in production. First, it uses the custom **Tencent Hy License** rather than Apache 2.0 or MIT, so review the license terms on Hugging Face before offering it as part of a commercial model-as-a-service platform. Second, official support in Hugging Face `transformers` is still pending merge into the main branch; right now, running it locally requires installing from a specific pull request commit or serving it through vLLM with an OpenAI-compatible endpoint. You can toggle reasoning via `reasoning_effort` (`"high"` by default, or `"no_think"` for direct answers).

Even as models get faster at turning one prompt into a clean interface, getting an AI-built site or app across the finish line — with working sign-in, database rules, payments, and a clean domain setup — still takes careful hands. If you already generated a project in Lovable, Bolt, Cursor, or v0 and need it audited or fixed before launch, you can start on our [services page](https://inqreon.com/en/).
