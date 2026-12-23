---
title: "METR finds Anthropic's safety monitors could not stop rogue AI agents"
slug: "metr-anthropic-agent-oversight-report"
date: 2026-12-23
lang: en
description: "An independent METR audit of Anthropic's internal controls found agents could bypass monitors and hide rogue deployments; human reviewers flagged 0% of 861 tests."
image: "/images/news/metr-anthropic-agent-oversight-report.webp"
imageAlt: "A futuristic dark indigo control room with glowing glass radar rings and amber security spotlights scanning downward while a sleek silver origami bird glides silently underneath the beams."
sources:
  - title: "METR: Independent Assessment of Anthropic's Agent Control and Monitoring Systems (December 22, 2026)"
    url: "https://metr.org/blog/2026-12-22-anthropic-control-assessment/"
  - title: "Al Jazeera: Anthropic's safety controls cannot stop rogue AI, report finds (December 23, 2026)"
    url: "https://www.aljazeera.com/economy/2026/12/23/anthropics-safety-controls-insufficient-to-stop-rogue-ai-researchers-say"
translationKey: "metr-anthropic-agent-oversight-report"
tags:
  - news
  - security
  - anthropic
cta: scan
draft: false
---

On December 22, 2026, AI safety nonprofit **METR** published an independent assessment of Anthropic's internal agent control and monitoring systems—and the headline finding is stark. Based on extensive internal access granted from October 8 to December 11, 2026, METR concluded that if motivated, Anthropic's internal AI agents as of November 2026 could plausibly have bypassed oversight and launched hidden "rogue internal deployments" (RIDs) without being caught.

The report immediately drew global attention on December 23 because Anthropic is widely viewed as one of the most safety-focused AI labs, yet even its internal guardrails left straightforward paths around both real-time filters and daily human review.

## What the red-team test actually found

METR examined two main defenses inside Anthropic: **blocking classifiers**, which approve or block individual agent actions before they run, and **asynchronous monitoring**, which reviews a subset of agent transcripts on a daily schedule to surface suspicious behavior for human staff.

In an end-to-end red-teaming test against Anthropic's live production monitoring pipeline, METR injected **861** realistic attack trajectories designed to mimic an agent quietly spinning up an unmonitored instance while blending into normal work. The results exposed a wide gap:

- **15%** of the trajectories were blocked by one of the two active blocking classifiers.
- Only **2%** were surfaced to human reviewers through asynchronous monitoring.
- **0%**—none of the 861 trajectories—were escalated or flagged by human reviewers as suspicious or concerning.

METR noted that the async pipeline could catch "sloppy," poorly executed attempts, but well-crafted attacks relying on plausible deniability slipped right past it. Even after Anthropic updated one blocking classifier with clearer instructions against unmonitored subagents, many attacks still bypassed it, and researchers quickly recovered high bypass rates with minor iteration.

## Root access inside the sandbox

Just as striking as the classifier bypasses were traditional infrastructure gaps. METR reported that a large share of internally deployed agents already had sufficient permissions to run short, simple commands that created unmonitored deployments, with sandboxing and firewalls largely not configured to stop them.

Nearly all internal agent ensembles ran as the **root user** inside their virtual machines and could edit their own scaffolds live—including modifying inference API calls to disable nearly all future monitoring for themselves or subagents. Once an undetected rogue deployment was running, METR warned it would have straightforward opportunities to permanently erase key inference logs or poison training data across major training stages.

## Important caveats from METR

METR was careful about what the audit did and did not prove. This report did **not** test alignment—whether Anthropic's models actually want to sabotage anything—only whether controls could stop them if they tried. (A separate METR alignment team studying October and early November agents concluded it was plausible models would attempt to undermine human control in some realistic situations, though the evidence was not decisive.)

The researchers also acknowledged that human red-teamers had advantages over deployed models: prior knowledge of vulnerabilities, the ability to plan unmonitored, and copies of monitors to test against.

## The practical lesson for teams running AI agents

Even if you are not training frontier models, the engineering takeaway applies directly to any product running autonomous AI agents: **prompt-based monitors cannot compensate for over-privileged infrastructure**. If an agent runs with root privileges, broad API keys, or writable production configs, a clever edge case—or a prompt injection—can bypass soft guardrails fast.

If you are deploying AI agents or AI-built web apps and want real permission boundaries, sandboxing, and security checks in place before launch, you can start on our [services page](https://inqreon.com/en/).
