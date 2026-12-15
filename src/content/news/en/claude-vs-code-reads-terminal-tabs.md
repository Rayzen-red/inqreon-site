---
title: "Claude in VS Code can now read your terminal and open tabs"
slug: "claude-vs-code-reads-terminal-tabs"
date: 2026-12-14
lang: en
description: "Anthropic's VS Code extension can answer questions about recent terminal commands, their output and open files, so you can skip pasting errors. Permissions can limit it."
image: "/images/news/claude-vscode-terminal.webp"
imageAlt: "A cozy developer desk at night with a glowing green terminal-shaped lantern and a small paper-craft owl perched on a lamp, reading the screen."
sources:
  - title: "Ask about your VS Code terminal (Claude changelog, Dec. 13)"
    url: "https://claude.com/changelog/vs-code-reads-terminal-and-tabs"
translationKey: "claude-vscode-terminal"
tags:
  - news
  - claude
  - vs-code
cta: scan
draft: false
---

On Dec. 13, Anthropic added a small feature to the Claude extension for VS Code that will save you a lot of copy and paste. According to the [Claude changelog](https://claude.com/changelog/vs-code-reads-terminal-and-tabs), you can now ask Claude about recent commands you ran in the integrated terminal, along with their output, and about which files you have open in tabs.

## What changed

Before, if a build broke, you copied the error from the terminal, pasted it into the chat panel and added context. Now, per Anthropic, you can type something like "why did my build fail?" and Claude can look at the terminal output itself. It can also see which files you have open, which helps when the question is about the code you are staring at.

## What it asks before it looks

Anthropic ties this to your permission mode. In Auto (the default), Plan or Bypass permissions mode, Claude might not ask before a lookup. In Manual or Accept edits mode, it asks first. With permission rules, you can make Claude ask for approval before every lookup in any mode, or turn off access to recent terminal commands, open tabs, or both.

The feature is not available in some setups, including when you use third-party providers or have telemetry turned off.

## One thing worth thinking about

Terminal output is where secrets leak. A failed deploy, a debug print or an environment dump can show an API key, a database URL or a token. Pasting an error by hand at least forced you to look at it first. If Claude reads the terminal on its own, then anything that was printed there is something it can see. That is our observation, not a claim from Anthropic's note, and the note does not say what happens to the data beyond the permission controls.

A sensible setup for most people: leave it on for ordinary projects and keep the permission rules strict on anything that touches production. Before you start a session in a project with real credentials, clear the terminal, and keep secrets in environment files that are not printed.

## Why it helps if you build with AI

The most common trouble with sites built with AI tools is not writing code but debugging it: a build fails, a deploy hangs, a dependency breaks. Reading the actual terminal output makes the first diagnosis faster, and that is useful whether you use Claude Code, Cursor or another editor. It will not replace knowing what to check next, such as environment variables, redirect URLs or database permissions.

If your AI-built site still fails at the build or deploy step after a few rounds, we can help get it launched. You can start on our [services page](https://inqreon.com/en/).
