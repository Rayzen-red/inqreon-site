---
title: "Codex can now test apps in a cloud browser and desktop"
slug: "openai-codex-cloud-browser-desktop"
date: 2026-11-30
lang: en
description: "OpenAI says Codex Cloud can use a browser and desktop to test an app and reproduce bugs. You can watch the screen, take over, open a private preview, or connect over SSH."
image: "/images/news/openai-codex-cloud-browser-desktop.webp"
imageAlt: "At peach-and-steel-blue dawn, a glass room floats above a city, with an empty desk and a glowing browser window inside, and no people, logos, or readable text."
sources:
  - title: "OpenAI Developers announcement on Codex Cloud browser and desktop (X)"
    url: "https://x.com/OpenAIDevs/status/2127535412822659537"
  - title: "Browser documentation, including Codex Cloud browser and computer use (OpenAI)"
    url: "https://learn.chatgpt.com/docs/browser"
  - title: "Cloud environments for Codex Cloud (OpenAI)"
    url: "https://learn.chatgpt.com/docs/environments/cloud-environments"
  - title: "OpenAI lets Codex use a browser and desktop in Codex Cloud (ORIENS)"
    url: "https://ai-oriens.com/en/news/openai-codex-cloud-browser-desktop/"
translationKey: "openai-codex-cloud-browser-desktop"
tags:
  - news
  - openai
  - codex
cta: scan
draft: false
---

On Nov. 30, OpenAI's developer account said Codex can now use a browser and a desktop inside Codex Cloud, the company's cloud coding environment. The uses it named were building and testing features and reproducing bugs. You can try the app yourself through a private preview link or connect over SSH, and you can start in the default environment without a repository, or in an environment that uses a GitHub or GitLab repo.

The useful change is not that Codex writes more code. It is that the same agent can open the thing it just built and click through it, while your own computer stays free.

## What the official docs say you can do

OpenAI's [browser documentation](https://learn.chatgpt.com/docs/browser) draws a clear line. In a Codex Cloud task that has Browser Use access, you can ask Codex to open a URL, interact with the page, and check the result in the cloud browser. If Computer Use is available to that task, you can also ask it to work with apps on the cloud computer. Both tools run in the cloud. You do not need to install Playwright to use them.

The docs give a concrete example: start your app on port 3000, open it on the cloud machine, turn on email reminders, reload the page, and check that the setting persists. If Desktop appears in the task's side panel, you can open it and watch Codex work. "Take over" lets you use the mouse and keyboard yourself. "Return control" hands the session back.

To open the app in your own browser, you use a private HTTP preview. OpenAI's documentation, as summarized in a close read of the official pages by [ORIENS](https://ai-oriens.com/en/news/openai-codex-cloud-browser-desktop/), says you ask Codex to start the server and report the port, then open that port to get a private HTTPS link that only you can access. Removing the port blocks new requests. If SSH access is enabled, the desktop app can add a profile to your local SSH configuration so a terminal or an editor can connect to the cloud workspace. The docs warn that turning SSH off may leave existing connections active.

For repeatable tests, you can still ask Codex to run Playwright in headless mode. Those runs do not use Browser Use or Computer Use, and you have to install Playwright and its browsers in the cloud environment yourself.

## What is not promised

The same documentation is explicit about limits. Browser Use and Computer Use "aren't available in every cloud task." Access to the Desktop viewer can vary by app version and by workspace. HTTP previews are qualified with "if available." The official pages reviewed for this article do not say which ChatGPT plans get these features, or what they cost. Some secondary write-ups have described the updates as available on Plus, Pro, and Business. That is not what the official docs say about Browser Use and Computer Use themselves.

You can start a task in the default environment without choosing a repository, which is handy for a script and sample data. From a project in the desktop app, that default environment can automatically use GitHub.com repositories associated with the project. It does not automatically include GitLab repositories. To pick a GitLab.com repo in the repository picker, you create a reusable environment on the web or in the desktop app.

Cloud tasks can keep running while your computer is asleep. That is the difference between this and watching a local Codex session from your phone: the work is on OpenAI's machine, not on yours.

## What to try if you already use Codex

If the features appear in your workspace, the honest test is a real user path, not a unit test that already passed. Ask Codex to start the app, sign in or toggle a setting, and show you the result in the desktop view or a private preview. Then take over and try the same steps yourself. An agent that can reproduce a bug is still not a substitute for checking payments, permissions, and a deploy that real customers will hit.

If you have a site or an app that was built with AI and you want that last stretch reviewed before you trust it, we help fix and launch those projects. You can start on our [services page](https://inqreon.com/en/).
