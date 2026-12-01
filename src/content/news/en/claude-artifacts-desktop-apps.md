---
title: "Claude artifacts can now be installed as Mac and Windows apps"
slug: "claude-artifacts-desktop-apps"
date: 2026-11-25
lang: en
description: "On Nov. 24, Anthropic began rolling out Install as app in beta: a Claude artifact can get its own window and icon on a Mac or Windows PC."
image: "/images/news/claude-artifacts-desktop-apps.webp"
imageAlt: "On a light wooden desk, a small machine steps out of a paper sketch and becomes a solid object inside its own colorful window frame."
sources:
  - title: "Install an artifact as an app (Claude Help Center)"
    url: "https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app"
  - title: "Anthropic rolls out “Install as app” on Mac and PC (The Verge)"
    url: "https://www.theverge.com/ai-artificial-intelligence/1041882/anthropic-artifact-desktop-apps-mac-windows"
translationKey: "claude-artifacts-desktop-apps"
tags:
  - news
  - anthropic
  - claude
cta: scan
draft: false
---

On Nov. 24, Anthropic began rolling out a beta feature called Install as app. According to the [Claude help center](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app), an artifact Claude builds for you can be installed on a Mac or Windows PC as an app with its own window and icon. [The Verge](https://www.theverge.com/ai-artificial-intelligence/1041882/anthropic-artifact-desktop-apps-mac-windows) described it as individual app installation on the desktop.

You need Claude for Mac or Claude for Windows, version 6.28899.0 or later. The feature is rolling out on Free, Pro, Max, Ultra, Team, and Enterprise plans. It is not available on Linux, the web, or mobile. To open an installed app, you have to be online and signed in to Claude Desktop.

It is still the same artifact, not a standalone file you can copy to a USB drive and take elsewhere. If you or another editor changes the artifact, the app changes too. "Add to Dock" or "Add to Home Screen" in a browser only adds a shortcut. It does not include the desktop features below.

## How install and permissions work

Anthropic's examples start in chat: a Pomodoro timer that lives in the menu bar, a reminder to stretch every hour, or a small Windows app that renames photos in a folder by date. Then, in the main Claude Desktop window, you open the artifact, choose Install as app from the title menu or a right-click, and confirm. Claude asks you to confirm installation no matter which path you take, the company says, including if the artifact builds its own install button.

On a Mac, the app lands in a Claude Apps folder inside Applications in your home folder. You can keep it in the Dock and find it in Spotlight. On Windows, it appears in the Start menu under Claude Apps, and optionally as a desktop shortcut.

By default, an app can work much as it would in a browser tab. Separately, and only if you allow it, it can show notifications, intercept keyboard shortcuts, float over other windows, or add a macOS menu bar item or a Windows tray icon. The broadest permission is "full access to this computer": run programs and read, change, or delete files without asking each time. The help article is blunt. Only allow that if you trust everyone who wrote the app. Anthropic does not review apps before you install them.

An "Allow" covers one version of the app. After any update, including your own edits, Claude asks again. If an app loads code from another site, that code can change without a new prompt. On Free, Pro, Max, and Ultra plans, Claude generally will not let an app request full access if someone other than you wrote part of it.

On Team plans, the feature is on by default, but full computer access stays off until an admin enables it. On Enterprise, the whole feature is off until an owner turns it on in organization settings. Artifacts made from templates such as Docs, Slides, or Sheets cannot be installed, and neither can legacy artifacts or live artifacts from Claude Cowork. The feature is not available to organizations with HIPAA-ready configurations. Building an app, and any requests the app makes to Claude, count toward your plan's usage limits.

## What to try this week

If you already have a current Claude Desktop build, the cautious test is a small tool that does not need full access: a timer, a reminder, or a local file helper. Install it, see how it behaves in its own window, and only then decide whether it needs notifications or file access. If it will read or change files on disk, be clear about who else can edit it, and do not grant full access just in case.

A window on the desktop does not finish the job if other people will use what you built. Sign-in, data handling, and a careful launch still sit with you.

If you have an app like that and the last mile is where you are stuck, we help fix and launch sites and apps built with AI. You can start on our [services page](https://inqreon.com/en/).
