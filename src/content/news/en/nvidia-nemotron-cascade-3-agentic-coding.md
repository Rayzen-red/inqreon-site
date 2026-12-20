---
title: "NVIDIA releases 30B Cascade-3 open model for agentic coding"
slug: "nvidia-nemotron-cascade-3-agentic-coding"
date: 2026-12-20
lang: en
description: "NVIDIA published Nemotron-Labs Cascade-3 on Hugging Face: a 30B MoE coding model with 3B active parameters, a 1M context window, and Claude Code support."
image: "/images/news/nvidia-nemotron-cascade-3-coding-model.webp"
imageAlt: "A dark obsidian precision turbine core hovering over a matte workbench, with three blazing neon-lime blades ignited inside a ring of thirty dormant fins projecting a luminous crystal cascade."
sources:
  - title: "Hugging Face: nvidia/Nemotron-Labs-Cascade-3-30B-A3B"
    url: "https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B"
  - title: "AI.info: NVIDIA releases 30B Cascade-3 model for agentic coding (Dec. 19, 2026)"
    url: "https://ai.info/news/nvidia-nemotron-labs-cascade-3-30b-model"
translationKey: "nvidia-nemotron-cascade-3-coding-model"
tags:
  - news
  - vibe-coding
  - models
cta: scan
draft: false
---

NVIDIA has published Nemotron-Labs Cascade-3 on Hugging Face, an open-weights mixture-of-experts model built specifically for autonomous coding agents. Released on Dec. 19, 2026, the model carries 31.58 billion total parameters while activating roughly 3 billion parameters per token, paired with a 1,048,576-token context limit.

For developers experimenting with self-hosted coding workflows, the release shows a clear trend: instead of building one giant generalist model, labs are tuning sparse specialists designed to stay fast inside multi-turn tool loops.

## Built for long repositories and coding harnesses

Cascade-3 uses a 52-layer hybrid architecture combining 23 Mamba state-space layers, 23 mixture-of-experts layers (128 routed experts with six selected per token plus one shared expert), and six attention layers. Post-training started from NVIDIA's `Nemotron-3-Nano-30B-A3B-Base-BF16` checkpoint.

According to NVIDIA's model card, the team built nearly 1 million agentic-coding environments and tasks covering software engineering, terminal workflows, front-end coding, cybersecurity, and 3D creation, training the model with Cascade RL and on-policy distillation.

Out of the box, NVIDIA lists compatibility with four coding harnesses:

- Claude Code
- OpenCode
- OpenHands
- mini-swe-agent

The quick-start guide uses vLLM 0.25.1 or newer to serve the checkpoint on a single GPU behind an OpenAI-compatible endpoint, with NVIDIA listing H100, H200, and GB200 among its tested hardware.

## Strong coding numbers, clear trade-offs

In NVIDIA's own published benchmark table, Cascade-3 holds its ground well on interactive coding and command-line work:

- **Terminal Bench 2.1:** 85.3 (compared with 85.7 for Qwen4 35B-A3B and 73.0 for Qwen3.8 27B)
- **SWE Verified:** 75.7
- **SWE Multilingual:** 73.1
- **DeepSWE v1.1:** 55.4 (trailing Qwen4 35B-A3B at 61.8)
- **SWE Pro V2:** 95.3 overall (and 79.2 on the Hard subset)

These are NVIDIA's reported evaluation figures rather than independent third-party tests, and they come with an obvious trade-off. On Humanity's Last Exam (HLE) without tools, Cascade-3 scores 15.4 — roughly half of Qwen3.8 27B's 30.0. Spending a 3B active parameter budget almost entirely on coding and terminal loops makes the model sharp inside an IDE or shell, not a general-knowledge encyclopedia.

## License and deployment caveats

Two practical details matter before you drop Cascade-3 into a production workflow. First, it ships under the **OpenMDW License Agreement 1.1**, not Apache 2.0 or MIT, so commercial teams should run it past legal review rather than assuming standard open-source terms. Second, while it serves on a single GPU, NVIDIA's listed test setups are data-center cards (H100, H200, GB200) rather than consumer laptops, and the default chat template runs in thinking mode, retaining prior reasoning across turns unless you configure it to strip older traces.

## What this means if you ship AI-built apps

Faster, cheaper coding models make it easier than ever to generate entire web apps and front-end features in an afternoon. The catch has not changed: a high benchmark score on terminal tasks does not guarantee that your finished app has safe database rules, clean error handling, or working payment flows.

If you are building with Claude Code, Cursor, Lovable, Bolt, or v0 and want a human engineering check before real customers hit your site, [we can start with a check of your app](https://inqreon.com/en/) and show you exactly what needs fixing before launch.
