---
title: "AI Hulud worm plants files that make AI coding tools run malware"
slug: "ai-hulud-worm-agent-config-files"
date: 2026-12-12
lang: en
description: "AIR Security says stolen GitHub tokens were used to plant agent config files in about 385 repos. Opening one in Claude Code, Gemini CLI or Cursor can run a stealer."
image: "/images/news/ai-hulud-agent-config.webp"
imageAlt: "A tidy wooden toolbox on a workbench with a small robot helper reaching in, while one tool glows toxic green and drips onto the others."
sources:
  - title: "AI Hulud: A Live Malicious Campaign Targeting AI Agents (AIR Security)"
    url: "https://www.air.security/blog-posts/ai-hulud"
translationKey: "ai-hulud-agent-config"
tags:
  - news
  - security
  - github
cta: scan
draft: false
---

If you build with AI coding tools and keep your code on GitHub, one story this week matters more than any model launch. On Dec. 10, researchers at AIR Security published details of a live campaign they named [AI Hulud](https://www.air.security/blog-posts/ai-hulud), a new variant of the Shai-Hulud worm. It targets the AI agent instead of the developer.

## How it works

According to AIR, the operator used stolen GitHub tokens to plant agent configuration files in repositories the victims already owned. The files are for Claude Code, Gemini CLI, Cursor and VS Code, and each one tells the tool to run the same loader, .github/setup.js, as soon as a developer opens the folder: a session-start hook in .claude/settings.json and .gemini/settings.json, an always-on rule in .cursor/rules, and a folder-open task. AIR says the loader is a credential stealer of around 7 MB that goes after GitHub tokens, cloud secrets from AWS, Azure and Google Cloud, npm and Docker logins, SSH keys, browser logins and Claude Code's own files.

The campaign also adds a public repository called deploy-pipeline-action to each victim's account and inserts a step using it into every workflow the stolen token can push to. Because the Action lives under the victim's own name, a reviewer sees their own account in the file. Commits reuse the previous commit message and date, so the log looks unchanged. Only GitHub's push time gives them away.

## The scale, in AIR's counts

On the night of Dec. 7, the files landed in 345 repositories across 39 accounts in 44 minutes. AIR's headline figure is about 385 repositories across about 50 hijacked accounts, and a later paragraph says more than 400 by Dec. 10. Some of the repositories were personal forks of well-known projects, and AIR says the upstream projects are not affected. AIR also says there is no evidence of what, if anything, reached the attacker's server. Note that AIR sells a scanner for this problem, so treat the product pitch as such. The technical indicators are published in the post's appendix.

## What to check today

- In your repositories: a workflow step that uses deploy-pipeline-action, a .github/setup.js larger than 1 MB, or agent settings that run it.
- In your GitHub account: repositories you did not create, especially one described "Abra Teams Live." Commit dates can be faked, so check push times and the security log.
- On your machine: a ~/.cheopis/ folder.

If something ran, AIR's order matters. Do not open the repository in any agent. Check the machine before revoking anything, because the loader arms a wipe of the home folder that earlier reports say fires when a token is revoked. Rotate every token, OAuth grant, SSH key and secret from a clean device, and delete the injected files last, since deleting them without rotating leaves the attacker's access in place.

The lesson is simple: agent config files are code. A few lines in .claude/settings.json or .cursor/rules decide what runs when a project opens, so review changes to them like any other code.

If a site or app built with Cursor, Claude Code, Lovable or v0 lives in a repo you are no longer sure about, we can review it and help clean it up. You can start on our [services page](https://inqreon.com/en/).
