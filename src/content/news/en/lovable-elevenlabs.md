---
title: "Lovable adds ElevenLabs speech and music, no API key needed"
slug: "lovable-elevenlabs"
date: 2026-11-26
lang: en
description: "On Nov. 25, Lovable added four ElevenLabs speech and music models. You do not need your own ElevenLabs account or API key, but a workspace admin has to enable it first."
image: "/images/news/lovable-elevenlabs.webp"
imageAlt: "On a sunlit desk, dense coral and indigo ribbons of sound spill out of an app window, one vibrating like a string."
sources:
  - title: "Lovable changelog (November 25, 2026)"
    url: "https://docs.lovable.dev/changelog"
translationKey: "lovable-elevenlabs"
tags:
  - news
  - lovable
  - elevenlabs
cta: scan
draft: false
---

On Nov. 25, Lovable's [changelog](https://docs.lovable.dev/changelog) said apps built on the platform can now use four ElevenLabs models for speech and music, with no separate ElevenLabs account or API key. For people who already assemble products in Lovable, this is a practical change, not just another model announcement.

The four models are named in the note. Eleven v3 is for expressive narration, such as dialogue in a story. Eleven Multilingual v2 is for natural-sounding narration across languages. Eleven Flash v2.5 is for fast responses, such as reading a short reply aloud. Eleven Music v2 is for music the app can start playing while the track is still being composed.

## What has to be switched on first

The changelog entry does not mean voice will work on every project automatically. Workspace admins and owners enable ElevenLabs first, in Connectors or when Lovable asks in the project chat. Once it is on, Lovable uses it for new speech and music features unless you name another model. You can ask for a specific model, or describe what you want and let Lovable pick.

There is also a hard limit: ElevenLabs is not available while EU inference is enabled. If the workspace is running in that mode, this connector will not work until that setting is turned off.

Lovable charges workspace credits each time the app generates ElevenLabs speech or music, as AI gateway usage. The note does not promise unlimited voice on top of a plan, and it does not spell out how many credits a minute of speech or a single track will use.

For many builders, that is the point: you do not have to open a second vendor account, store an API key, or watch a separate ElevenLabs bill. The workspace pays in Lovable credits. The other side of that convenience is that the cost may be harder to predict than in a standalone voice tool, so it is worth testing on short clips before you put speech on every page.

## What to try this week

If you are already building a Lovable app where voice would help, a spoken walkthrough of a plan, a short audio instruction, or a bed of music on a promo page, start by checking that the connector is on and that EU inference is not. Then ask for one short line of speech and one short music clip, and listen to them in the draft before you put them in front of users.

Voice that appears after a single prompt is easy to add and just as easy to leave half-finished. You still need to decide which language the app speaks first, what a person hears if generation fails, and whether test runs will burn through credits. If the app also has sign-in or payments, a voice layer does not replace a check of those parts.

If your Lovable draft already talks or plays music, but sign-in, payments, or the deploy still need a careful pass, we help get those apps to launch. You can start on our [services page](https://inqreon.com/en/).
