---
title: "OpenAI says Codex sent code changes despite disabled analytics"
slug: "openai-codex-analytics-code-upload"
date: 2027-01-01
lang: en
description: "OpenAI confirmed a bug introduced in June that sent local Git changes to its servers even after users turned analytics off. Deletion is still underway."
image: "/images/news/openai-codex-analytics-code-upload.webp"
imageAlt: "A turquoise padlock closes a giant glass filing cabinet while glowing orange pages escape through an open side vent into a pink cloud."
sources:
  - title: "Thibault Sottiaux of OpenAI on the Codex analytics bug"
    url: "https://x.com/thsottiaux/status/2138705110570336332"
  - title: "Thibault Sottiaux answers questions about collected data"
    url: "https://x.com/thsottiaux/status/2138708920264990785"
  - title: "Thibault Sottiaux update on deletion, January 1"
    url: "https://x.com/thsottiaux/status/2138880616880095266"
  - title: "GitHub: Codex issue 71902"
    url: "https://github.com/openai/codex/issues/71902"
  - title: "OpenAI: Codex configuration reference"
    url: "https://developers.openai.com/codex/config-reference"
  - title: "OpenAI Help Center: How your data is used to improve model performance"
    url: "https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance"
translationKey: "openai-codex-analytics-code-upload"
tags:
  - news
  - openai
  - privacy
cta: scan
draft: false
---

OpenAI confirmed on December 31 that a bug in its Codex app had sent users' local code changes to OpenAI servers even when analytics was turned off. The bug dates back to June. OpenAI says it has disabled the feature, but as of this morning it was still deleting the data.

The confirmation came from Thibault Sottiaux, who leads Codex at OpenAI, in a [post on X](https://x.com/thsottiaux/status/2138705110570336332). He explained that Git diffs, records of what changed in a project's files, followed a separate path from the rest of the app's analytics and skipped the privacy checks. According to Sottiaux, the data sat unused after it reached OpenAI's servers.

## What the original report showed

A user reported the problem on [GitHub](https://github.com/openai/codex/issues/71902) earlier that day after testing the desktop app in a disposable environment. With both local analytics and ChatGPT's model-training setting turned off, Codex still sent changes from files that already existed before the task began, as well as a file the user created manually between tasks. A file excluded through Git's ignore rules wasn't included in that test.

The user also planted fake credentials in those files. Those made-up values appeared unchanged in the analytics requests, which means a real password or API key left in a changed project file could have been sent the same way. The tester ran the live experiments on Linux and said the relevant code matched the macOS version.

## Turning off training was a separate setting

Sottiaux said OpenAI continued to honor users' choice not to have their data used for model training, because it enforces that choice on its servers. [OpenAI's help center](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance) describes that opt-out as the "Improve the model for everyone" setting in ChatGPT. The separate [Codex analytics setting](https://developers.openai.com/codex/config-reference) controls usage metrics.

So a user who disabled both still had code changes uploaded for analytics, even if OpenAI says it didn't train models on them.

## Deletion will take longer than first promised

In a [follow-up on December 31](https://x.com/thsottiaux/status/2138708920264990785), Sottiaux said the data had been stored without processing and that deletion would finish that day. He also said OpenAI wouldn't be able to tell individual users what had been collected from their computers, because it wouldn't retain information about the deleted data.

Early on January 1 (UTC), Sottiaux [posted an update](https://x.com/thsottiaux/status/2138880616880095266): batch deletion had started, and at the current pace he estimated it would take five days. He said the team was looking for ways to speed it up.

OpenAI has also deployed a server-side change that discards these events. Sottiaux promised to rebuild the handling of these settings, audit for other similar problems, and publish a list of the analytics OpenAI intends to collect when users enable it. His posts don't say how many users were affected or name a specific fixed app version.

## What to check in your own projects

If you used the Codex desktop app with private or client code since June, review which files had uncommitted changes in those working folders. Don't assume an instruction asking the agent to leave other files alone kept them out of analytics; in the reported test, that instruction didn't stop the upload.

If you find passwords or API keys in project files that could have been included, replacing them is a reasonable precaution, especially when the code belongs to a client. Keep secrets out of the working files you hand to an AI agent in the first place. Since OpenAI says it can't provide an individual record, your own files are the main thing you can inspect.

If you've built an app with an AI coding tool and want to check where its keys and user data could leak, you can start with [a review from Inqreon](https://inqreon.com/en/).
