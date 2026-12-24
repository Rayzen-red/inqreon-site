---
title: "Vercel AI Gateway adds beta batch processing at 50% off"
slug: "vercel-ai-gateway-batch-processing"
date: 2026-12-24
lang: en
description: "Vercel launched beta batch processing on AI Gateway on Dec. 22: asynchronous LLM jobs at provider batch rates with zero markup, but no ZDR."
image: "/images/news/vercel-ai-gateway-batch-processing.webp"
imageAlt: "Translucent pink, gold, and cyan glass capsules flowing in parallel lanes through a dark prism gate and emerging as neat luminous light bars."
sources:
  - title: "Vercel Changelog: Batch processing now available in beta on AI Gateway (December 22, 2026)"
    url: "https://vercel.com/changelog/batch-processing-now-available-on-ai-gateway"
  - title: "Vercel Docs: AI Gateway Batch Processing"
    url: "https://vercel.com/docs/ai-gateway/models-and-providers/batch-processing"
translationKey: "vercel-ai-gateway-batch-processing"
tags:
  - news
  - vercel
  - ai-tools
cta: scan
draft: false
---

On December 22, 2026, Vercel launched beta batch processing on AI Gateway, letting teams submit bulk asynchronous text-generation jobs at each model provider’s discounted batch rate with zero Vercel markup. For most supported models, that means 50% off standard token prices in exchange for a 24-hour completion window.

If your app runs background LLM tasks—evaluations, content classification, moderation, translation, or bulk data extraction—you can cut token spend without stitching together separate provider billing dashboards.

## Four API formats, one gateway

Instead of forcing teams to rewrite existing pipelines, Vercel supports four entry points under the same pricing and 24-hour window:

- **Vercel AI SDK:** new `experimental_startBatch`, `experimental_getBatchStatus`, and `experimental_getBatchResults` functions in the `ai` package, working across all batch-capable models.
- **OpenAI Batch API (Chat Completions and Responses):** existing `openai` client code works by swapping `baseURL` to AI Gateway and uploading a JSONL file.
- **Anthropic Message Batches API:** accepts requests directly in the start call and supports regional inference where available.

Spend from batch jobs is tracked alongside live synchronous traffic using your existing API key budgets and team-level Bring Your Own Key (BYOK) settings. Every request inside a single batch must target one model, and results can arrive out of order, so your code has to match outputs back using `id` or `custom_id`.

For multi-step background pipelines, Vercel also showed how to pair AI Gateway batches with Vercel Workflows: create a webhook, pass its URL to `startBatch`, and verify the completion callback with `verifyGatewayWebhook` instead of keeping a polling loop alive.

## The privacy and beta caveats you should read first

Vercel notes that AI Gateway streams batch jobs straight to each upstream provider without storing prompts or responses on Vercel’s servers. However, there is an important compliance catch: because upstream providers hold batch inputs and outputs until results are fetched or expire, **batch processing does not qualify for Zero Data Retention (ZDR) or Audited ZDR**. If either setting is active on your account, Vercel rejects batch submissions immediately.

A few other practical limits apply right now:

- The feature is in beta, and the AI SDK functions carry the `experimental_` prefix, meaning signatures can still change in minor releases.
- Batch jobs are built for offline text tasks, not interactive chat—results can take up to 24 hours.

## What this means if you ship AI apps on Vercel

A lot of early AI products burn through model budgets by running synchronous calls for jobs no user is waiting on—tagging sign-ups, summarizing feedback, or scoring leads. Moving those jobs onto a batch queue is one of the fastest ways to trim operating costs without changing models.

Just make sure your app’s webhook endpoint actually verifies callbacks, handles out-of-order results safely, and does not accidentally send regulated customer data to a non-ZDR queue. If you built an AI web app with v0, Cursor, Lovable, or Bolt and need help wiring up production APIs, webhooks, and security checks before launch, reach out via our [services page](https://inqreon.com/en/).
