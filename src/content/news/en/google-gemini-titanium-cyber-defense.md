---
title: "Google's Gemini Titanium hunts security bugs, only for vetted teams"
slug: "google-gemini-titanium-cyber-defense"
date: 2026-12-17
lang: en
description: "Google's new cyber model found 140 unknown Chromium bugs and helped five researchers report 100+ zero-days in 48 hours. Here's who gets it and what it means for your app."
image: "/images/news/gemini-titanium-cyber-model.webp"
imageAlt: "A giant titanium lens floats over a neon-cyan city at night, revealing glowing red cracks hidden in the streets below."
sources:
  - title: "Google: Advancing frontier cyber defense with Gemini Titanium (Dec. 16, 2026)"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/"
  - title: "CNBC: Google launches its most powerful cyber AI model (Dec. 16, 2026)"
    url: "https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html"
  - title: "SiliconANGLE: Google launches Gemini Titanium cybersecurity model (Dec. 16, 2026)"
    url: "https://siliconangle.com/2026/12/16/google-launches-gemini-titanium-cybersecurity-model-and-two-new-gemini-live-voice-models/"
translationKey: "gemini-titanium-cyber-model"
tags:
  - news
  - google
  - security
cta: scan
draft: false
---

On Dec. 16, Google released Gemini Titanium, a model built to find software vulnerabilities, check whether they can be exploited, and write the patches. You can't sign up for it. Direct access goes only to vetted partners. Still, the numbers Google published say a lot about how fast bugs are about to surface, and that touches anyone who ships a web app.

## What Google says Titanium found

The headline results come from Google's own teams. Chrome's security group ran Titanium inside CodeMender, Google's agent for finding and patching bugs, against the Chromium codebase. According to [Google's announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/), it found five times more verified vulnerabilities than competing models in its class, including 140 that nobody knew about. Google also says its patches beat other leading models in over 97% of cases.

Outside testers got a short window. Five security researchers and research groups had the model for 48 hours. Google says that what was meant to be a routine feedback session ended with more than 100 zero-days reported on critical systems across the internet. Those findings are going through responsible disclosure, so the details aren't public yet.

The Wiz example is the one web developers should read twice. Wiz, the cloud security company Google bought for $32 billion, tested Titanium inside Red Agent, its AI penetration tester, on targets that had authorized the work. Google says the model found a buried route in a JavaScript file, chained it through an internal proxy allowlist bypass, and reached cloud access without logging in. It took 15 minutes. Earlier agents had spent more than 370 hours on the same target without a critical finding. [CNBC](https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html) adds a second Wiz data point: Titanium found new flaws in 10 hours in a codebase where Gemini 4 Neon had stopped finding anything after 400-plus hours.

These are vendor-reported results. Nobody outside Google and its partners has rerun them.

## Who can actually use it

Access runs through Fairwind Beacon, a new, stricter tier of Google's cyber defense program. Google says it is reserved for critical infrastructure operators, allied governments, and authorized red-team and security research firms that pass extra review. Partners that tested it include CrowdStrike, Palo Alto Networks, Chainguard, Fortinet, SentinelOne, and Zscaler.

Everyone else gets it secondhand, through products. Wiz is rolling Titanium into Red Agent, including swarms of agents for web app pentesting. CodeMender access for Beacon partners is due in the coming weeks. Google says it is working on ways to offer the model beyond Beacon through those two agents, without a date. A DeepMind executive told CNBC there are no plans to make it a mainstream Gemini model.

Chainguard CEO Dan Lorenc summed up the mood in a statement Google shared: Titanium is the best model his company has tried, and "the bad news is that we all now have a lot more bugs to fix in everything we've scanned."

## Why a model you can't use still matters to you

Google frames the launch as a response to attackers who already use agents to chain exploits. [SiliconANGLE](https://siliconangle.com/2026/12/16/google-launches-gemini-titanium-cybersecurity-model-and-two-new-gemini-live-voice-models/) notes that OpenAI and Anthropic also keep their strongest cyber models behind vetting. The defensive side is getting faster. So is the other side.

For a small team, that changes the math. The Wiz case wasn't an exotic memory bug. It was a forgotten route in front-end code plus a permissive proxy rule, the kind of thing that piles up in any app that grew fast. Apps built with Lovable, Bolt, Cursor, or v0 often grow exactly that way: routes added in one prompt and never removed, keys that ended up in the browser bundle, database rules that were "fine for the demo."

A few things are worth doing this week:

1. Open your production JavaScript bundle and search it for API routes, admin paths, and anything that looks like a key. If a route is there, assume someone will find it.
2. Test your database rules with two accounts. User A should not be able to read or change User B's rows.
3. Remove endpoints you no longer use instead of hiding them.
4. Check proxy and CORS allowlists for wildcards you added while debugging.

Titanium itself won't scan your app anytime soon. Tools built on models like it will reach attackers and defenders on roughly the same schedule, and the bugs they find first are the ones that are easy to find.

If your app was put together with an AI builder and you'd like to know what a scanner would see before someone else looks, [you can start with a check of the app](https://inqreon.com/en/).
