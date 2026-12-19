---
title: "OpenAI launches GPT-Live-1.2 with live video and screen sharing"
slug: "openai-gpt-live-1-2-full-duplex-video"
date: 2026-12-19
lang: en
description: "GPT-Live-1.2 listens, speaks, and sees camera or phone screen feeds at the same time in ChatGPT and the OpenAI API, adding 15 voices and WebRTC Instant Connect."
image: "/images/news/openai-gpt-live-1-2-video.webp"
imageAlt: "A suspended crystal optical lens in dark space simultaneously emitting luminous turquoise and gold soundwave ribbons on one side and drawing a coral-violet light beam from a floating glass frame on the other."
sources:
  - title: "OpenAI: Introducing GPT-Live-1.2 with full-duplex video (Dec. 18, 2026)"
    url: "https://openai.com/index/introducing-gpt-live-1-2/"
  - title: "OpenAI Developer Community: Introducing GPT-Live-1.2 with full-duplex video (Dec. 18, 2026)"
    url: "https://community.openai.com/t/introducing-gpt-live-1-2-with-full-duplex-video/1439661"
translationKey: "openai-gpt-live-1-2-video"
tags:
  - news
  - openai
  - voice-ai
cta: scan
draft: false
---

On Dec. 18, OpenAI released GPT-Live-1.2, a voice model that listens, speaks, and processes live video at the same time. Instead of waiting for you to stop talking or upload a snapshot, it continuously watches your camera or shared phone screen during a voice call and decides when to chime in.

It is rolling out now in ChatGPT and Codex, and developers can wire the same full-duplex video capability into custom apps through the OpenAI API.

## What changed inside ChatGPT

Earlier GPT-Live models introduced full-duplex audio — hearing and speaking simultaneously so conversations felt less like walkie-talkies. GPT-Live-1.2 extends that architecture to live video frames.

On iOS and Android, you can start a voice session and tap the video icon to show ChatGPT what is in front of you — troubleshooting a broken appliance, translating street signs, or getting step-by-step guidance while assembling something. You can also open the `+` menu and share your phone screen to walk through an unfamiliar app or form. OpenAI says the camera stays off unless you turn live video on.

OpenAI also added 15 new voices in ChatGPT (including UK, Indian, Australian, and Irish English, Egyptian Arabic, Mandarin, Spanish, and Turkish), bringing the total to 41 voices across 11 languages. According to OpenAI's release post, the model tied for first or scored highest on 4 of 5 video benchmarks and scored highest on 4 of 5 voice benchmarks, though we have not tested those numbers independently.

## Who gets live video — and who does not

Not every plan gets the full feature set:

- **Plus, Pro, Business, and Enterprise:** GPT-Live-1.2 is now the default voice model in ChatGPT and Codex, including live camera video and phone screen sharing on iOS and Android. OpenAI notes that turning on video does not burn through usage allowances any faster for Plus, Pro, and Business users.
- **Free and Go:** Users get `GPT-Live-1.2 Quip` as the default voice model in ChatGPT — upgraded voice intelligence over GPT-Live-1.1, without the paid live video and screen-sharing rollout.

## What developers get in the API

For builders, the API release is where things get interesting. GPT-Live-1.2 ships in the OpenAI API with full-duplex video and 10 new voices (40 total). Two developer controls stand out:

- **`speech_eagerness`:** lets you tune how quickly the model jumps in versus waiting for a user to pause and think.
- **WebRTC `Instant Connect`:** lets a web app pre-negotiate a WebRTC session in the background so a live call starts without an extra HTTP round trip when the user clicks connect.

OpenAI shared early partner figures in its announcement: HubSpot reported GPT-Live-1.2 delegated 79 of 80 spoken requests to its Breeze CRM agent; Fin saw roughly 20% better answer reliability compared to GPT-Live-1.1; and Sable reported 94% accurate timing when triggering live browser actions during calls. Be My Eyes is also testing the model for real-time visual assistance for blind and low-vision users.

## The catch when wiring real-time AI into your app

Adding live voice, camera feeds, and WebRTC to a product built quickly with AI coding tools is rarely a one-prompt job. Real-time APIs bring strict token security rules — exposing an API key in browser code can drain a billing balance in minutes — along with flaky mobile permissions and dropped WebRTC sessions.

If you are building a web app with Lovable, Bolt, Cursor, or v0 and plan to connect real-time voice or video APIs, it pays to check your key handling, auth, and edge cases before opening it to users. [We can start with a check of your app](https://inqreon.com/en/).
