---
title: "Anthropic moved its Messages API from Python to Rust"
slug: "anthropic-api-rust"
date: 2026-11-26
lang: en
description: "On Nov. 25, Anthropic described moving its Messages API from Python to Rust. It says the service uses about 70% less CPU per request and starts replies about 20% sooner."
image: "/images/news/anthropic-api-rust.webp"
imageAlt: "On a bright factory line, copper pipes are swapped for brushed steel while the conveyor keeps moving."
sources:
  - title: "Migrating our Messages API to Rust (Anthropic)"
    url: "https://www.anthropic.com/research/migrating-api-to-rust"
translationKey: "anthropic-api-rust"
tags:
  - news
  - anthropic
  - claude
cta: scan
draft: false
---

On Nov. 25, Anthropic published a [research post](https://www.anthropic.com/research/migrating-api-to-rust) on how it migrated its main customer API, the Messages API, from Python to Rust. The company says the Rust service uses about 70% less CPU per request and cuts median time to first token by about 20%. It also says the service never went offline, and feature development was not frozen for the move.

The date on the post is easy to misread. Anthropic says public traffic moved to Rust in September 2026. This is an account of a migration that already shipped, not a new API launch this week.

The Messages API is the main way customers reach Claude, and the way Anthropic's own apps, including Claude Code and Cowork, reach it too. From early 2024 to fall 2026, the company says traffic grew roughly 1,800 times. The service was written in Python in 2023. By the time every request had to be validated, tokenized, screened by safety classifiers, and broken into a stream of tokens, Python's overhead had become hard to ignore.

## Writing the code was the easy part

Anthropic first rewrote only the code that parses a model's output in Rust and called it from Python. That cut CPU use by about 8% to 10%, but each token of a reply then crossed the language boundary three times, and the company says the gains did not justify the added complexity. A full rewrite had long looked too risky. In 2024, the post recalls, one engineer shut down the debate with, "We are not rewriting the API in go or rust!"

By May 2026, Anthropic says, Claude was writing more than 80% of the code the company merged. Claude produced a first version of the API's core request path in Rust in about a week. Verification became the bottleneck. The Python API kept changing while the migration was underway. Claude's replies to the same request are not deterministic, so a difference in output did not necessarily mean a bug. And the company could not read customer requests, so it could not easily see where the two versions diverged.

Ordinary tests were not enough either. The existing suite of about 700 integration tests was tightly coupled to the Python implementation. When tests were ported alongside the code, an audit found more than 100 weakened assertions: a passing test sometimes meant the test had been changed.

The way through was to treat the live system as the verifier. Anthropic shadowed production traffic onto the Rust service, spotted differences, built checkpoints and fingerprints so one bug could be told from another, and dispatched agents to reproduce and fix those differences. Engineers started inside the loop, running Claude themselves, and later spent more of their time writing the rules and checks the agents worked within.

## What to take from it

The 70% and 20% figures are Anthropic's, with sampling caveats: CPU from one region, memory across production, and time to first token from customers' Claude Code requests over a shorter period. You cannot get the same result by asking Claude to rewrite a service and hoping for the best. The company spent months defining what "parity" with the old API actually meant.

If you are moving a live site or backend that was itself built with AI, that is the useful lesson. Generating a new version is no longer the hard part. The hard part is deciding in advance how you will know the behavior did not drift: tests, a comparison against the old service on real flows, and a check of sign-in, payments, and the deploy while users are still on the previous address.

If a migration like that is already underway and the last-mile checks are where you are stuck, we help get sites and apps built with AI to a launch you can trust. You can start on our [services page](https://inqreon.com/en/).
