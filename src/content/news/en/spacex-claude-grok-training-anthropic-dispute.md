---
title: "SpaceX trained Grok on Claude responses, New York Times reports"
slug: "spacex-claude-grok-training-anthropic-dispute"
date: 2026-12-31
lang: en
description: "The New York Times says SpaceX used Claude to improve Grok, briefly costing Tesla and SpaceX access. Elon Musk disputes parts of the report."
image: "/images/news/spacex-claude-grok-training-anthropic-dispute.webp"
imageAlt: "A large glowing orange sphere being poured into a second purple sphere by a mechanical funnel, with a red barrier cutting across the stream."
sources:
  - title: "Electrek: Tesla lost access to Claude after SpaceX used it to train Grok"
    url: "https://electrek.co/2026/12/30/tesla-claude-access-spacex-grok-training/"
  - title: "SiliconANGLE: Report on SpaceX suspending employees' access to Anthropic models"
    url: "https://siliconangle.com/2026/12/30/report-spacex-suspended-employees-access-to-anthropic-models-over-ai-distillation/"
  - title: "Elon Musk's response on X"
    url: "https://x.com/elonmusk/status/2138338069463912780"
  - title: "Anthropic: Commercial Terms of Service"
    url: "https://www.anthropic.com/legal/commercial-terms"
translationKey: "spacex-claude-grok-training-anthropic-dispute"
tags:
  - news
  - anthropic
  - xai
cta: scan
draft: false
---

The New York Times reported on December 30 that SpaceX used Anthropic's Claude to improve its own AI model, Grok, leading both SpaceX and Tesla to lose access to Claude for several days in November. Elon Musk disputed the newspaper's account that same day. The episode briefly affected Tesla employees as well, even though the report centers on SpaceX.

## What The Times reported

SpaceX owns Grok after merging with xAI, Musk's AI company, in February. According to the Times report, as summarized by [SiliconANGLE](https://siliconangle.com/2026/12/30/report-spacex-suspended-employees-access-to-anthropic-models-over-ai-distillation/), xAI staff began using Claude to improve Grok more than a year ago. The practice is called distillation: researchers send prompts to one model and use its answers as training data for another.

Anthropic detected the activity and blocked it, the Times sources said. SpaceX employees then found other ways back in, including personal accounts and third-party services, according to [Electrek's account](https://electrek.co/2026/12/30/tesla-claude-access-spacex-grok-training/) of the report. In November, Anthropic executives learned how widespread the use was. The Times says hundreds of SpaceX employees had used Claude across several AI training projects.

After Anthropic contacted SpaceX leadership, SpaceX suspended its employees' access to Claude. Tesla employees lost access too, although the report doesn't accuse them of doing anything improper. Electrek says Tesla got Claude back a few days later. It adds that SpaceX engineers working on Grok's training remain permanently cut off and that Anthropic can now audit SpaceX's use of its models.

## Musk gives a different version

In a [post on X](https://x.com/elonmusk/status/2138338069463912780), Musk accused The Times of publishing half-truths and lies. He said Grok is trained on about 130 trillion tokens and dismissed the Claude material as a tiny number of Anthropic coding examples that made no difference to the result.

He also rejected the idea that Anthropic cut his companies off. According to Musk, he personally stopped SpaceX and Tesla from using Anthropic's products during a dispute over what he called "tainted data." He argued that no AI company should gain ownership of customer data just because its software processed that data. Musk said the dispute was resolved quickly, that he restored access within a few days, and that Tesla signed a long-term agreement with Anthropic last week.

Neither report says the business relationship between the companies ended. They're still closely tied: Anthropic pays SpaceX to rent computing power, according to both Electrek and SiliconANGLE. The Times contacted SpaceX and Tesla for comment and received no response, Electrek reports, and Anthropic declined to comment.

## Where the line is for ordinary users

Anthropic's [commercial terms](https://www.anthropic.com/legal/commercial-terms) prohibit customers from using its services to build a competing product, including training competing AI models, unless Anthropic expressly approves it. The same section says the customer owns its inputs and the outputs, subject to compliance with the terms. Those are the commercial terms for business customers; individual users have a separate agreement.

That distinction matters if you're building an app with Lovable, Bolt, Cursor, or v0. Asking Claude to write code for your website is ordinary use. Collecting a large set of its answers to train your own model is a different matter, and it's worth reading the provider's rules before saving model outputs for that purpose.

The Tesla interruption is also a reminder to know which services your project would stop working without. If one AI API goes down or your account gets suspended, you should know whether you can switch providers or at least turn off the affected feature cleanly.

If your AI-built app depends on several external services and you want to check what happens when one of them fails, you can start with a review at [Inqreon](https://inqreon.com/en/).
