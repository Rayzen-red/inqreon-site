---
title: "Google opens official MCP access to Gmail, Drive, Docs, and Sheets"
slug: "google-workspace-mcp"
date: 2026-11-27
lang: en
description: "On Nov. 24, Google made Workspace MCP servers and an official CLI generally available. The Standard tier includes up to 5,000 requests a day per product, at no cost."
image: "/images/news/google-workspace-mcp.webp"
imageAlt: "In a bright office, eight vividly colored plugs click into a clean white socket board on the wall at the same time."
sources:
  - title: "Simplifying agent access while keeping organizations in control (Google Workspace Updates)"
    url: "https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html"
  - title: "Usage tiers and quotas for Google Workspace APIs and MCP servers (Google for Developers)"
    url: "https://developers.google.com/workspace/guides/quota-usage-tiers"
  - title: "Configure the Google Workspace MCP servers (Google for Developers)"
    url: "https://developers.google.com/workspace/guides/configure-mcp-servers"
translationKey: "google-workspace-mcp"
tags:
  - news
  - google
  - agents
cta: scan
draft: false
---

On Nov. 24, Google said its [Workspace MCP servers and official command-line tool](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html) are generally available. Cloud and web-based agents can now connect to mail, files, and documents through Google-hosted tools, instead of a custom wrapper around the REST APIs. For developers, the company says, that simplifies access. For organizations, it creates a single place to control it.

On the Standard tier, [Google's documentation](https://developers.google.com/workspace/guides/quota-usage-tiers) sets a cap of 5,000 requests per day, per project, per product across the generally available MCP servers. No Google Cloud billing account or credit card is required for that tier. Some MCP tools count as more than one request, because they make multiple API calls underneath.

## What is available, and what changes later

Eight servers are generally available: Gmail, Drive, Docs, Sheets, Slides, Calendar, Chat, and Tasks. Keep, Google says, is coming later. A People API server is also documented, and Classroom and Universal Search remain in a developer preview. The Workspace CLI is meant for agents that run in a terminal, a virtual machine, or a containerized sandbox.

Google also emphasizes human confirmation for sensitive actions. The blog post says routine steps such as creating a draft can stay simple, while admins can set rules that require a person to confirm actions like reading external files or sharing data. For sending email through the Gmail MCP server, Google's developer documentation describes just such an approval prompt. That does not mean every agent action in Workspace now requires a click. It depends on the action and on the admin's settings.

At the same time, Google is introducing two usage tiers. Standard is free, with published limits. Scaled is for projects that need more. Technical enforcement of a new rule for AI agents begins on Feb. 1, 2027, according to the [official timeline](https://developers.google.com/workspace/guides/quota-usage-tiers): agents and similar tools will have to reach Workspace data through the MCP servers or the CLI, not by calling the REST APIs directly. On April 1, 2027, Google starts enforcing the standard limits and Scaled-tier billing more strictly. Projects that already have higher quotas, and that have not been moved to Scaled or marked as internal, will fall back to Standard limits.

Google says more than 99% of active developers currently stay within the Standard tier and will keep using the APIs at no extra cost. The tools are available to all Google Workspace customers and developers. The rollout, the blog says, should reach everyone in about two weeks for the servers, the CLI, admin confirmation rules, and the usage dashboard.

## What to do if an agent already touches mail and docs

If you connect Claude, ChatGPT, Antigravity, or your own agent to Gmail and Drive, the practical step this week is to check whether that access already goes through the official MCP servers or the CLI, rather than a direct API call. There is time before February, but this is not a change to leave until the last day. It is also worth checking that confirmation is on before an agent sends mail or shares a file, and whether the project is already close to the 5,000-request daily cap.

An official connector does not finish the product. An agent that can read mail and edit spreadsheets still has to stay inside the permissions you meant to grant, and any site or internal console you build around that still needs a careful sign-in and deploy.

If that agent workflow is almost ready and the last-mile checks are where you are stuck, you can start on our [services page](https://inqreon.com/en/).
