---
title: "Self-hosted Vercel eve flaw allows unauthenticated RCE"
slug: "vercel-eve-self-hosted-unauthenticated-rce"
date: 2026-12-23
lang: en
description: "Aikido Security detailed an unauthenticated workflow and RCE flaw in self-hosted Vercel eve 0.7.0–0.82.0. Upgrade to 0.83.0 or block the internal route."
image: "/images/news/vercel-eve-self-hosted-unauthenticated-rce.webp"
imageAlt: "A dark obsidian glass server monolith with glowing cyan workflow circuits inside, its side glass door standing ajar as sharp crimson lightning threads slip into the core."
sources:
  - title: "Aikido Security: Unauthenticated remote code execution in self-hosted eve, Vercel's AI agent framework (December 22, 2026)"
    url: "https://www.aikido.dev/blog/vercel-eve-rce-vulnerability"
translationKey: "vercel-eve-self-hosted-unauthenticated-rce"
tags:
  - news
  - security
  - vibe-coding
cta: scan
draft: false
---

On December 22, 2026, Aikido Security published technical details of an unauthenticated remote code execution flaw in self-hosted deployments of `eve`, Vercel's framework for durable AI agents. Tracked as `AIKIDO-2026-77675` and Vercel advisory `GHSA-jhmh-wq24-gp3p`, the bug affects `eve` versions `0.7.0` through `0.82.0` when teams run their own server with `eve start` and expose an internal workflow route to the network.

If you host your `eve` app on Vercel's managed platform or only run `eve dev` locally, you are not affected. For everyone self-hosting on a VPS, cloud VM, or container behind a reverse proxy, this is an urgent patch.

## How an internal route became an open door

`eve` compiles an AI agent into a web server paired with a durable workflow engine so long-running tasks can survive restarts. Under the hood, the framework coordinates those steps by sending HTTP messages back to its own server at `/.well-known/workflow/v1/flow`.

According to Aikido Security, `eve` serves that internal route on the same network listener as the rest of your app. In affected self-hosted builds using the default local Workflow backend, the handler validated the message headers and JSON structure, but never checked who actually sent the request.

That gap bypassed whatever login or authentication you placed on your own application routes. Anyone able to reach `/.well-known/workflow/v1/flow` over the internet or an internal network could forge workflow messages, trigger any registered workflow with input they chose, or disrupt active runs—with no account and no file on disk.

To escalate from forged workflows to full remote code execution, Aikido notes one extra prerequisite: an attacker-controlled code file must already sit on the server's disk. When it does, the forged workflow message points `eve` to that file path, and the framework imports it directly into its main Node process. In Aikido's tests on versions `0.7.0`, `0.71.0`, and `0.82.0`, the imported code ran outside any sandbox with the full privileges, credentials, and data access of the server process.

## Why many self-hosted setups exposed the path

What makes this bug easy to hit in real deployments is how reverse proxies were configured. Aikido points out that earlier versions of `eve`'s own deployment guide recommended forwarding `/.well-known/workflow/` through your proxy. Vercel's December 18 advisory tells teams who followed that setup to treat the endpoint as exposed.

Aikido shared its reproduction with Vercel on December 8, 2026. Vercel had already shipped the fix in `eve 0.83.0` back on October 23, 2026, and published `GHSA-jhmh-wq24-gp3p` following Aikido's disclosure. Because the fix landed quietly before the advisory, many teams running older `0.x` builds never realized their self-hosted agent server was wide open.

## How to check and fix your server today

First, check your installed version with `npm ls eve`. If you are anywhere from `0.7.0` to `0.82.0`, upgrade immediately and rebuild:

- Run `npm install eve@0.83.0 && npm run build` (or any newer release), then restart the service and keep workflow queue authentication enabled.
- If you cannot upgrade right away, block external requests to `/.well-known/workflow/` at your reverse proxy (for example, returning `403` in nginx) and make sure the underlying app port is not reachable directly from untrusted networks, since `eve` listens on all interfaces by default.
- Test the fix from outside the server by sending an empty `POST` to `/.well-known/workflow/v1/flow`. Aikido notes that a `400` response means the route is still reachable and unpatched, while `401` or `403` confirms the fix or block is active.
- Inspect `.workflow-data` in your project directory for unfamiliar runs. If anything looks suspicious, treat the host as compromised and rotate every credential the `eve` process could read.

Self-hosted AI apps often fail at the seams between generated code, internal framework routes, and proxy rules. If you are shipping an AI-built product and want a thorough check of its authentication, endpoints, and deployment setup before customers rely on it, you can start on our [services page](https://inqreon.com/en/).
