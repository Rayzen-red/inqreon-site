---
title: "OpenAI opens gated access to GPT-6.2 Cyber and Voyager's GPT-Ada"
slug: "openai-gpt-6-2-cyber-and-voyager"
date: 2026-12-22
lang: en
description: "OpenAI launched GPT-6.2 Cyber for vetted Daybreak defenders and introduced Voyager with GPT-Ada for select partners including AMD, Shopify, and Epic Games."
image: "/images/news/openai-gpt-6-2-cyber-and-voyager.webp"
imageAlt: "A heavy armored circular vault door cracked open in a midnight indigo chamber, revealing a glowing cyan processor core while golden beams seal microscopic fractures."
sources:
  - title: "OpenAI: Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak (December 21, 2026)"
    url: "https://openai.com/index/introducing-gpt-6-2-cyber/"
  - title: "OpenAI: Introducing OpenAI Voyager (December 21, 2026)"
    url: "https://openai.com/index/voyager/"
translationKey: "openai-gpt-6-2-cyber-and-voyager"
tags:
  - news
  - openai
  - security
cta: scan
draft: false
---

On December 21, 2026, OpenAI announced two gated rollouts that put its strongest internal models into the hands of select companies rather than the public. The first is **GPT-6.2 Cyber**, a specialized cybersecurity model available through OpenAI's vetted Daybreak program. The second is **OpenAI Voyager**, a partnership track starting with an internal model called **GPT-Ada** for chip design, kernel optimization, and large-scale software engineering.

Neither model is showing up in a standard ChatGPT dropdown today. Together, the two launches mark a clear shift in how frontier labs ship their highest-impact models: vetted enterprise access first, broad public release later.

## GPT-6.2 Cyber: finding exploits and patching binaries directly

OpenAI describes GPT-6.2 Cyber as its strongest model yet for discovering exploits, writing patches, and red-teaming its own fixes to see if they can be bypassed. One capability stands out for security teams: OpenAI says the model can analyze and patch compiled software and firmware binaries directly, without needing source code, and test those fixes on physical hardware or emulators it builds itself.

In OpenAI's own testing on ExploitBench Plus — a benchmark that tests whether a model can turn a known vulnerability into arbitrary code execution inside Chrome's renderer — GPT-6.2 Cyber succeeded in **82.7%** of cases. OpenAI compares that to 63.5% for Gemini Titanium and 36.5% for Mythos 5.2, adding that GPT-6.2 Cyber used more than five times fewer output tokens than Gemini Titanium. Those figures come from OpenAI's internal evaluation.

OpenAI also shared several examples from a few weeks of internal testing with minimal human prompting:

- OpenAI president Greg Brockman used GPT-6.2 Cyber to find exploitable vulnerability chains in a popular operating system and a hardware security device, as well as remote bugs in a router (whose firmware the model patched directly) and a current-software smartphone.
- Internal testers found flaws letting attackers on a guest Wi-Fi network reach root access on enterprise wireless access points, and remote bugs allowing unauthenticated root command execution on enterprise firewalls.

OpenAI says it is working with maintainers to fix those vulnerabilities before disclosure.

## Who gets access to Daybreak and Voyager

Access to **GPT-6.2 Cyber** is restricted to select vetted customers in **Daybreak Red**, including deployment through Amazon Bedrock. All Daybreak Red members also get access to **GPT-6.3 Astra** with fewer refusals for authorized defensive tasks like patching zero-days, while retaining blocks on certain offensive work. OpenAI is simultaneously inviting more individuals and companies into **Daybreak Blue** to test GPT-6 Astra and GPT-6.1 Sol with reduced refusals. Even for approved users, OpenAI says it tightened account security and added automated controls that block high-risk activity.

Separately, **OpenAI Voyager** pairs organizations directly with OpenAI's emerging internal models. Early partners named by OpenAI include **AMD, Shopify, Higgsfield, Epic Games, and Diode Computers**. Its first model, **GPT-Ada**, has already been used inside OpenAI on heavily optimized software — including a case OpenAI cites where a single engineer built an internal JavaScript engine in two days that is now being prepared for production.

## What this means if you ship web apps today

You cannot sign up and immediately call GPT-6.2 Cyber or GPT-Ada from an indie project, though security teams can apply for Daybreak and enterprises can inquire about Voyager. The immediate takeaway is the pace of automated vulnerability discovery: models are no longer just flagging textbook SQL injection in source code; they are chaining bugs across compiled binaries and firmware with minimal guidance.

That raises the bar for ordinary web apps and AI-built products too. If your team shipped a site quickly with an AI builder and has not audited authentication, permissions, or exposed endpoints yet, waiting until after launch is getting riskier every quarter. If you want a thorough pre-launch security and launch check for an AI-built site or app, you can start on our [services page](https://inqreon.com/en/).
