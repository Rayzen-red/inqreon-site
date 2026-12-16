---
title: "Hackers use a Vite dev server flaw to steal Claude Code logins"
slug: "vite-flaw-ai-coding-logins"
date: 2026-12-16
lang: en
description: "A critical Vite bug is being used to backdoor dev servers left open to the network. The first thing the implant grabs: Claude Code, Codex, and Gemini CLI credentials."
image: "/images/news/vite-flaw-ai-coding-logins.webp"
imageAlt: "A wire-made hand reaches out of a glowing doorway beside a laptop and pulls away a ring of golden keys."
sources:
  - title: "DevOps.com: Attackers use a critical Vite flaw to steal Claude Code and Codex logins (Dec. 15, 2026)"
    url: "https://devops.com/attackers-use-a-critical-vite-flaw-to-steal-claude-code-and-codex-logins"
  - title: "Infosecurity Magazine: Vite flaw exploited to steal AI coding tool logins (Dec. 14, 2026)"
    url: "https://www.infosecurity-magazine.com/news/vite-flaw-ai-coding-tool-logins/"
  - title: "Help Net Security: Vite dev server vulnerability exploited (Dec. 15, 2026)"
    url: "https://www.helpnetsecurity.com/2026/12/15/cve-2026-140097-vite-dev-server-vulnerability-exploited/"
translationKey: "vite-flaw-ai-coding-logins"
tags:
  - news
  - security
  - vite
cta: scan
draft: false
---

Attackers are exploiting a critical bug in Vite, the JavaScript build tool behind a huge number of modern web projects, to plant a backdoor on developers' machines. According to threat intelligence firm Lupovis, the implant goes for logins to AI coding tools first: Claude Code, OpenAI Codex, Google Antigravity, and Gemini CLI. If you run a Vite dev server that other devices can reach, this one is worth ten minutes today.

## The bug and the one condition that matters

The flaw is tracked as CVE-2026-140097 and rated 9.1 on CVSS 4.0, [DevOps.com reports](https://devops.com/attackers-use-a-critical-vite-flaw-to-steal-claude-code-and-codex-logins). Vite's dev server builds some modules from text in the request URL without escaping it. An attacker can use that to read files outside the project or run code inside the Node process, with the developer's own permissions.

There is a catch, and it is the useful part. The server has to be reachable over the network. That happens when you start it with the `--host` flag or set `server.host` in the config, which people often do to test on a phone, work inside a container, or code on a remote VM. A dev server bound to localhost is not exposed this way.

Affected versions start at Vite 4.0.0. Fixes shipped in 6.4.6, 7.3.8, 8.1.7, 8.2.5, and 8.3.7, plus vite-plus 1.5.1. There is no patched 4.x or 5.x release, so projects on those lines need to move up.

## What the backdoor takes, in order

The Vite team published its advisory on Nov. 10. CISA added the bug to its list of actively exploited vulnerabilities on Dec. 11. Lupovis says a new attack kit hit its sensors on Dec. 12, less than a day later, and that a separate implant family has used the same bug since Nov. 15. [Help Net Security](https://www.helpnetsecurity.com/2026/12/15/cve-2026-140097-vite-dev-server-vulnerability-exploited/) adds that VulnCheck saw related activity as early as Dec. 1.

Once inside, the new implant hides in the dev server and runs commands sent to a hidden path ending in `/_sw_rpc`. It ignores Ctrl+C, tries to get root through passwordless sudo or the Docker socket, adds the attacker's SSH key, and sends back the victim's private key.

Then it collects. AI coding tool credentials come first, including Claude Code's files and its macOS Keychain entry and Codex's `auth.json`. After that come `.env` files, AWS, Kubernetes, and gcloud credentials, and Supabase, Firebase, and Cloudflare Workers configs.

[Infosecurity Magazine](https://www.infosecurity-magazine.com/news/vite-flaw-ai-coding-tool-logins/) notes that Lupovis traced the traffic to 48 addresses in 20 countries and reported no confirmed victims. Nobody has published a count of hacked servers.

## Why AI logins are the prize now

A stolen coding-agent login is not just a password. That agent can read your repo, run terminal commands, and reach cloud accounts. Whoever holds the token inherits that reach. The same logic applies to the Supabase or Firebase keys sitting in a typical `.env` file for an app built with an AI assistant.

## What to check this week

1. Open `package.json` and check the Vite version. If it is below the fixed releases above, upgrade and restart the dev server.
2. Stop exposing dev servers to the network. Use localhost, or put remote access behind a VPN or an authenticating proxy.
3. Look in web logs for POST requests to `/_sw_rpc`. Lupovis has published detection rules.
4. If a server was hit, assume every secret on that machine is gone. Kill the process with `kill -9`, remove unknown SSH keys, and rotate AI tool sessions, cloud keys, database passwords, and Git tokens.

This is a dev-time bug, not a flaw in deployed sites. But the keys it steals are often the same ones your live app runs on.

If your app was built with Lovable, Bolt, Cursor, or v0 and you are not sure which keys sit where, or whether an old dev setup left something open, [we can start with a check of the app](https://inqreon.com/en/).
