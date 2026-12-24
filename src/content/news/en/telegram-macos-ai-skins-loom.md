---
title: "Telegram lets AI agents design skins for its Mac app"
slug: "telegram-macos-ai-skins-loom"
date: 2026-12-25
lang: en
description: "Telegram's macOS app can connect Claude Code, Codex and other AI agents over MCP to build custom skins. The feature is still in development, with no release date."
image: "/images/news/telegram-macos-ai-skins-loom.webp"
imageAlt: "A laptop on a dark reflective table showing a chat window that changes from rounded blue bubbles to bold square violet bubbles, with floating glass interface panels around it."
sources:
  - title: "Telegram for macOS on GitHub: Loom Developer CLI and MCP (loom branch)"
    url: "https://github.com/TelegramMessenger/telegram-macos/blob/loom/docs/loom/tools/loom-dev-mcp.md"
  - title: "Telegram for macOS on GitHub: skin architecture, agents and live editing (loom branch)"
    url: "https://github.com/TelegramMessenger/telegram-macos/blob/loom/docs/loom/skins/architecture.md"
  - title: "Telegram for macOS on GitHub: loom branch"
    url: "https://github.com/TelegramMessenger/telegram-macos/tree/loom"
  - title: "Telegram for macOS on GitHub: contributing guide"
    url: "https://github.com/TelegramMessenger/telegram-macos/blob/loom/CONTRIBUTING.md"
  - title: "Durov's Code: Telegram prepares AI-generated skins for its Mac app (December 23, 2026)"
    url: "https://durovscode.com/telegram-mac-ai-skins-loom-claude-codex"
translationKey: "telegram-macos-ai-skins-loom"
tags:
  - news
  - telegram
  - ai-agents
cta: scan
draft: false
---

Telegram is building custom skins for its macOS app, and AI agents such as Claude Code and Codex can design them. The details come from documentation in the public `loom` branch of Telegram's macOS repository on GitHub, which tech outlets began covering on December 22 and 23, 2026. It is not a finished feature for everyone yet, and Telegram has not announced a release date.

If you use AI coding tools, this is a small but telling example of where they are heading. Instead of writing code for a developer, an agent edits the look of an app you use every day, live, while you watch.

## What a skin can change

A skin restyles the whole app at once: colors, spacing, message bubble shapes, lists, window layouts, menus and even animation timing. According to Telegram's documentation, it does this without touching the logic of any screen.

That is possible because Telegram rewrote almost all of its Mac interface in Loom, its own declarative interface language. Loom separates how a screen is laid out from the platform code that draws it. The same separation is what lets Telegram plan a cross-platform version of the client later.

A skin is a source-only package with the `.tgskin` extension. Inside are separate files for colors, spacing values, icons and custom versions of interface parts such as bubbles or alert buttons. Telegram already ships an official skin styled like Telegram Desktop, which shows how one engine can carry different looks.

## How an AI agent connects

The Mac app can act as an MCP server. MCP, the Model Context Protocol, is the standard way AI tools plug into outside apps. Telegram's executable serves MCP directly, so Claude Desktop, Claude Code, Codex or another MCP client can talk to the running app.

Access is off by default. You turn on **Allow AI Tools** in Settings, under General, then Connect AI Tools. The first tool call asks you in Telegram to choose Allow, Always Allow or Don't Allow. The bridge works in Debug builds and in the version downloaded directly from Telegram's site, but not in the Mac App Store build.

For skins, the documentation lists fourteen `loom_skin_*` tools. With them an agent can:

- start a draft from a template, such as the desktop base or the Telegram Desktop style;
- look up which interface parts it is allowed to redesign;
- change colors and spacing, or write a new shape for bubbles and other components;
- check the draft for errors, with the line and column of each problem;
- apply the draft live in every open window, and take day and night screenshots;
- export the result, or reset the app to the skin you had chosen.

The docs include a sample request: "Make Telegram look like a desktop app with violet accents and square message bubbles." The agent builds it step by step, previews it in the live app, and you decide whether to keep it.

## Limits worth knowing

Some screens stay out of reach. Sign-in, passcode, proxy, recovery, payments, wallet, privacy screens and confirmation alerts are locked, and a skin cannot change them. An agent never signs a skin, and a draft made by an agent is treated as an ordinary imported skin, not an official one.

Availability is the other limit. A code change on December 21 removed a restriction that kept skins in Debug builds only, which allows them in wider releases. Telegram has not confirmed which installed versions include them.

## Telegram opened Loom to outside contributors

On the same day, the Telegram macOS team invited developers to contribute to the public `loom` branch. The goal is to remove the remaining dependencies on Apple's technologies so the interface can run on other platforms. The team posted instructions written for AI agents as well as people: read the contributing guide, pick a task, comment on it, and send a pull request to `loom`. It also welcomed fixes to the Telegram Desktop-style skin.

The contributing guide adds a rule dated December 24: each person may have only one open pull request at a time, until it is merged or closed.

## What this means if you build with AI

The pattern here is familiar from Lovable, Bolt, Cursor and v0: you describe a result in plain words, and an agent changes a working product while you review. Telegram added guardrails around that loop, including a switch that is off by default, an approval prompt on the first call, and screens the agent cannot touch. Those are the same questions worth asking of any AI-built app before launch: who can connect, what needs approval, and what stays locked.

If your site or app was built with Lovable, Bolt, Cursor or v0 and still breaks on sign-in, payments or deployment, we help fix it and get it launched. You can start on our [services page](https://inqreon.com/en/).
