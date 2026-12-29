---
title: "OpenAI adds live iPhone and iPad app previews to Codex Cloud"
slug: "openai-codex-cloud-ios-previews"
date: 2026-12-29
lang: en
description: "Codex Cloud now lets ChatGPT Plus, Pro, and Business users build and preview iPhone and iPad apps without setting up Xcode."
image: "/images/news/openai-codex-cloud-ios-previews.webp"
imageAlt: "A giant glowing orange smartphone bursting with colorful crystal-like shards into an electric blue sky."
sources:
  - title: "OpenAI Developers on X: Build and preview iPhone apps in Codex Cloud"
    url: "https://x.com/OpenAIDevs/status/2137619257206976604"
  - title: "OpenAI Developers on X: Supported devices and plans"
    url: "https://x.com/OpenAIDevs/status/2137619269257191865"
  - title: "OpenAI Help Center: Using Codex Cloud"
    url: "https://help.openai.com/en/articles/20001545-using-codex-cloud"
  - title: "TestingCatalog: OpenAI adds iPhone and iPad app previews to Codex Cloud"
    url: "https://www.testingcatalog.com/openai-adds-iphone-and-ipad-app-previews-to-codex-cloud/"
translationKey: "openai-codex-cloud-ios-previews"
tags:
  - news
  - openai
  - codex
cta: scan
draft: false
---
OpenAI added live previews for iPhone and iPad apps to Codex Cloud on December 28, so you can build and try an iOS app without setting up Xcode first. The feature is available on ChatGPT Plus, Pro, and Business, and it works on a computer or a phone. You can describe an app and start tapping through it from the phone in your pocket.

## Who gets the preview, and where to start

In its [announcement on X](https://x.com/OpenAIDevs/status/2137619257206976604), OpenAI Developers said users can describe the iOS app they want, interact with a live preview next to the chat, and keep making changes as they go. A [follow-up post](https://x.com/OpenAIDevs/status/2137619269257191865) confirmed that the previews cover both iPhone and iPad apps.

Free accounts aren't on the list. According to the [OpenAI Help Center](https://help.openai.com/en/articles/20001545-using-codex-cloud), you need Codex Cloud access on Plus, Pro, or Business. In a managed workspace, an administrator controls whether you have that access. If you can't find the cloud controls, OpenAI suggests checking that you're signed in to the right account and workspace.

There's one step that still needs a computer or the web version. A cloud environment holds the project's repositories, tools, dependencies, and access settings, and OpenAI says you create and publish it on desktop or the web. After that, you can use the same environment from supported mobile devices and continue a task across devices. Cloud tasks also keep running when your computer goes to sleep.

## How to try an app from your phone

Pick a published cloud environment, describe the app in a new task, and ask Codex to show you a preview. Once it's open, try the controls and tell Codex what to change. If you started on a computer and want to continue on your phone, sign in with the account that owns the environment and open the private link from the chat.

A small project is a good first test. Think of a habit tracker with two screens, or a calculator with a few buttons. You can tap every button yourself and see whether the layout holds together before you add more screens. That's easier than judging an app from a written description of its code.

## What still requires a Mac

The private link doesn't install anything on your phone. OpenAI says you'll still need a Mac with Xcode to build, sign, and install the native app. Android and Apple Watch previews aren't supported either.

As [TestingCatalog reported](https://www.testingcatalog.com/openai-adds-iphone-and-ipad-app-previews-to-codex-cloud/), Anton Panasenko, who works on Codex, replied to questions on X that Android support was coming soon. Asked about TestFlight, exporting an Xcode project, and publishing to the App Store, he gave similar short answers without dates. For now, treat the new feature as a way to test an idea.

Keep a copy of anything you want to preserve. OpenAI recommends committing important work to source control. Returning to the original task lets you continue it, while starting a new task creates a separate workspace and won't recover another task's uncommitted changes. The help page also says saved virtual machine state is recoverable, by default, for up to seven days after the last start of a turn or task resume.

If your future customers use Android, ask yourself early whether this prototype answers the questions you have. Testing the basic flow on an iPhone can still help you decide which screens to build, but you'll need another way to see how the app behaves on Android.

Before you invite anyone to use a finished app, go beyond the screens that look good in the preview. Check sign-in, stored data, and payments on the installed version. OpenAI itself tells users to review changes and test results before using the work.

If your AI-built app is ready for its first users and you want a second look at how it handles their data, you can start with a check at [Inqreon](https://inqreon.com/en/).
