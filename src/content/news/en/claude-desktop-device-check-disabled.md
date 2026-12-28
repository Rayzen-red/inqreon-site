---
title: "Anthropic turns off a Claude Desktop test that checked users' PCs"
slug: "claude-desktop-device-check-disabled"
date: 2026-12-28
lang: en
description: "Anthropic disabled a Claude Desktop anti-fraud test after developers found it could collect hardware and network details. Here's what is known so far."
image: "/images/news/claude-desktop-device-check-disabled.webp"
imageAlt: "A translucent orange laptop on a deep blue background, with a giant glass eye scanning the gears and components inside it."
sources:
  - title: "Addy Osmani on X: Anthropic turned off the Claude Desktop test"
    url: "https://x.com/addyosmani/status/2137276318526148657"
  - title: "Addy Osmani on X: follow-up on the device check"
    url: "https://x.com/addyosmani/status/2137377593381032216"
  - title: "India Today: Anthropic turns off Claude Desktop device checks"
    url: "https://www.indiatoday.in/technology/news/story/anthropic-caught-secretly-checking-130-pc-details-on-claude-desktop-and-now-turns-it-off-3069816-2026-12-28"
  - title: "WildVariable01 on X: the same module in the Mac app"
    url: "https://x.com/WildVariable01/status/2137384728508445132"
  - title: "Anthropic: Privacy Policy"
    url: "https://www.anthropic.com/legal/privacy"
translationKey: "claude-desktop-device-check-disabled"
tags:
  - news
  - anthropic
  - privacy
cta: scan
draft: false
---

Anthropic has turned off a test in its Claude Desktop app that checked details about users' computers, Addy Osmani of the company's Claude Code team said on December 27. The company confirmed the test after developers publicly described a module inside the app that could inspect hardware, network settings, and workplace connections. If you use Claude on a personal or work computer, the details matter, because some early posts made the module sound far more invasive than the available evidence shows.

## What Anthropic says the test was for

In a [reply on X](https://x.com/addyosmani/status/2137276318526148657), Osmani wrote: "This was a test on some Claude Desktop accounts to help us catch account farms and people who resell access to Claude, which is against our policy." He added that the test didn't read chats and had been turned off. If Anthropic decides to make this kind of check a regular part of its abuse prevention, he said, the company will share more about how it works.

Later, Osmani [wrote](https://x.com/addyosmani/status/2137377593381032216) that he hadn't been involved in making these changes and pushed to turn them off as soon as he learned about them. He also said he had asked for a higher bar in the future.

Both statements came from one employee responding to users. Osmani didn't say how many accounts were included or what will happen to data already collected.

## What developers found inside the app

The controversy started earlier on December 27, when a developer posting as @WildVariable01 shared findings based on the open-source LiteLoaderCC project, according to [India Today](https://www.indiatoday.in/technology/news/story/anthropic-caught-secretly-checking-130-pc-details-on-claude-desktop-and-now-turns-it-off-3069816-2026-12-28). The module is called Umber Finch. In an offline test of the Windows app, it made 153 system queries and produced a report with 136 fields.

Those fields covered language and time zone, unique Windows identifiers, and hardware such as the processor, memory, and graphics card. Others checked local IP addresses, open network ports, proxy tools, Windows security settings, and whether the computer belonged to a company network. The list also included signs that the app was running in a virtual machine or on a cloud server.

The module could also count keyboard and mouse actions over five seconds. India Today reports that this check only counts actions; it doesn't record which keys you press. The same report says there's no evidence that Umber Finch reads chats, personal files, or passwords.

The headline number needs some context. The report's authors said the 136 fields don't mean every user's computer sent all of that information to Anthropic. In one actual exchange with Anthropic's server that researchers captured, the server requested 26 checks.

## The module is still in the app, the developer says

On December 28, the same developer [posted](https://x.com/WildVariable01/status/2137384728508445132) that the Mac version of Claude Desktop contains an identical copy of the module and also uses Apple's DeviceCheck and App Attest. He said the module was still in the app and appeared to be something Anthropic could switch back on. That's his assessment; Anthropic's published replies don't address the Mac version separately.

The original findings also mentioned separate tracking in Claude Code, Anthropic's command-line tool. According to India Today, independent reviews found that Umber Finch itself wasn't part of Claude Code.

## What you can check this week

If Claude Desktop is installed on a work laptop, send the details to your IT team and ask whether they want to review it. Company network and device identifiers were among the checks, so this isn't only a personal privacy question.

To find out what Anthropic holds about your own account, you can submit a privacy request. [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy) says people can exercise their data rights, depending on where they live, by contacting privacy@anthropic.com. You could ask specifically whether your account was part of the device-check test and whether any data from it is still stored. Anthropic notes that it may decline a request if it has a lawful reason.

Developers building their own apps can take a simpler lesson from this. If your product collects information about a user's device to prevent abuse, tell people before you start, and collect only what that check needs. Anthropic has stopped the test. Whether users hear about the next one in advance is still an open question.

If you're preparing an app built with Lovable, Bolt, or Cursor and want to review what user data it collects before launch, you can start with a check at [Inqreon](https://inqreon.com/en/).
