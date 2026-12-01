---
title: "MAGI-2 from Sand.ai makes 30-second 1080p video with sound"
slug: "sand-ai-magi-2"
date: 2026-11-26
lang: en
description: "On Nov. 24, Sand.ai released MAGI-2, which it says can generate up to 30 seconds of 1080p, 25 fps video with native audio, including lip-synced speech."
image: "/images/news/sand-ai-magi-2.webp"
imageAlt: "A vivid film strip unspools in midair and becomes one short scene, with water in a glass trembling as if at a sound."
sources:
  - title: "MAGI-2: A 480B Frontier Video Generation Model (Sand.ai)"
    url: "https://sand.ai/blog/magi-2/"
  - title: "Model & Pricing (Sand AI Platform)"
    url: "https://platform.sand.ai/docs/model-pricing/"
translationKey: "sand-ai-magi-2"
tags:
  - news
  - video
  - sand-ai
cta: scan
draft: false
---

On Nov. 24, Sand.ai launched [MAGI-2](https://sand.ai/blog/magi-2/), the full version of its video generation model. The company says the model can produce up to 30 seconds of 1080p video at 25 frames a second, with sound generated in the same pass: dialogue with lip sync, foley, ambient sound, and music. That is closer to a short finished clip than to a silent draft that still needs a separate soundtrack.

Under the hood, Sand.ai describes a 480-billion-parameter model with about 28 billion parameters active at once. The August MAGI-2 Preview was smaller: about 114 billion total parameters and about 6 billion active. The company also says pretraining data grew roughly threefold, to 4 trillion tokens.

## What Sand.ai says the model can do

Besides text, MAGI-2 can take multiple references in one request: up to 20 media items, including as many as 10 images, 5 videos, and 5 audio clips. The company also highlights precise timeline and shot-cut control, and the ability to edit an existing video in place. It says the model supports six aspect ratios.

The blog post walks through demos: a continuous 30-second take that moves through several painting styles, a character and several locations held in place by reference images, and cuts placed on a timeline. Those are the company's own showcases, not a blind comparison.

Sand.ai also publishes its own 4-task average on Artificial Analysis Video Arena v2.1: 1,150.3 Elo, up 151.8 points from the Preview's 998.5. Those are the company's figures on that arena leaderboard. The post does not offer an independent head-to-head with Veo or Sora, so it is not evidence that MAGI-2 beats either of them.

The company lists limits of its own. Extreme high-speed motion can still produce trajectory or continuity artifacts. Medium- and wide-shot 2D animation can look overly smooth in fine local motion. Complex soundscapes, it says, still have room for richer layering and more physical realism. Sand.ai says it will open-source MAGI-2 and publish a technical report; that had not happened at the time of the announcement.

The model is already available through Sand.ai's platform. The company's [pricing page](https://platform.sand.ai/docs/model-pricing/) lists magi-2 at $0.08 per second in 1080p, which comes to $2.40 for a 30-second clip. The same page warns that account top-up is not supported for the time being.

## What to try this week

If you make short clips for a site or an app, the useful test is the combined picture-and-sound pass: one scene with speech and ambient noise, no longer than 30 seconds, checking whether lip sync holds and whether fast motion stays stable. Clips longer than half a minute are outside this announcement; you would have to stitch them and watch the cuts yourself.

A finished file is not a finished block on a page. The clip still has to be embedded, compressed, captioned, and checked on a phone and on a slow connection. If you are assembling that page in Lovable, Bolt, or v0 and the last mile is where you are stuck, you can start on our [services page](https://inqreon.com/en/).
