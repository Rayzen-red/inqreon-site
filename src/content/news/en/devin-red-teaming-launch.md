---
title: "Cognition launches Devin Red Teaming: AI agents that attack your app"
slug: "devin-red-teaming-launch"
date: 2026-12-08
lang: en
description: "Cognition's Devin Red Teaming sends AI agents at a live app, proves each hole on video and opens fix pull requests. One full test is free through January 2027."
image: "/images/news/devin-red-teaming.webp"
imageAlt: "A steel fox made of brushed metal circles a glass vault at night and tests the window latches one by one under red and cyan light."
sources:
  - title: "Introducing Devin Red Teaming (Cognition)"
    url: "https://devin.ai/blog/red-teaming"
  - title: "Exclusive: Cognition turns AI hacking into a business (Axios)"
    url: "https://www.axios.com/2026/12/07/cognition-ai-hacking-business"
translationKey: "devin-red-teaming"
tags:
  - news
  - security
  - devin
cta: scan
draft: false
---

On Dec. 7, Cognition, the company behind the Devin coding agent, launched [Devin Red Teaming](https://devin.ai/blog/red-teaming): a swarm of AI agents that attacks your live app the way a real intruder would, then proposes the fix. The company says one full test of an organization's attack surface is free through January 2027.

The pitch comes with a warning. Cognition says CISA and the UK's NCSC recently warned that attackers using agent frameworks like ARTEX are not inventing new tricks, only running old ones much faster. Axios [reports](https://www.axios.com/2026/12/07/cognition-ai-hacking-business) that the AI-enabled attacks many security teams feared are now arriving, and that some recent ones were suspected against well-known targets.

## How a scan runs

Cognition describes six steps. You register the systems you own, and the Devin team verifies ownership. Scans can then reach only those hosts, and the network blocks anything out of scope. Agents map subdomains, ports and routes, and tie each live host to the repository behind it. They hunt in parallel, testing for things like authorization bypasses, injection and business-logic flaws, with test accounts at different privilege levels if you supply them.

Each finding comes with a video of the exploit, steps to reproduce it and the files it traces back to. Devin then opens a pull request with a fix and retests the live target. You can schedule repeat scans as you ship new code.

## What to keep in mind

This is a vendor launch, and the customer quotes in the announcement are Cognition's own selection. Axios adds some outside detail: Cognition employees oversee the attacks, customers approve targets in advance and never touch the underlying models, and the head of security products, Jack Cable, says the service found hundreds of vulnerabilities through bug bounty programs in a couple of weeks of testing. He named Adobe, Coinbase and Uber among companies that paid bounties. Cognition also says it tested with a small group of customers, including Parallel, Pylon and Gumloop. Nobody outside the company has published an independent evaluation yet.

For anyone with an app built in Lovable, Bolt, Cursor or v0, the useful part is the list of what gets tested: broken access control, injection, flows that work but let one user see another's data. Those are exactly the gaps that generated apps tend to ship with, and an attacker's agent will check them in minutes. You do not need this product to start. You can open your own app in a private window, create two test accounts, and try to read one account's data from the other.

If you would rather have someone else do that check before launch, we review and fix sites and apps built with AI tools. You can start on our [services page](https://inqreon.com/en/).
