---
title: "New York's RAISE Act now requires AI firms to report incidents"
slug: "new-york-raise-act-ai-incident-reporting"
date: 2027-01-02
lang: en
description: "Since January 1, developers of frontier AI models in New York must report critical safety incidents within 72 hours. Here's what changes for users."
image: "/images/news/new-york-raise-act-ai-incident-reporting.webp"
imageAlt: "A giant bronze alarm bell hangs beside a glowing orange mechanical brain inside a glass case, under a deep blue sky."
sources:
  - title: "New York DFS: RAISE Act now in effect"
    url: "https://www.dfs.ny.gov/reports_and_publications/press_releases/pr20270101"
  - title: "New York DFS: Information for frontier developers"
    url: "https://www.dfs.ny.gov/digit/Frontier-Developers"
  - title: "New York DFS: AI safety and public reporting"
    url: "https://www.dfs.ny.gov/digit/public-reporting"
  - title: "Governor Kathy Hochul on the RAISE Act"
    url: "https://x.com/GovKathyHochul/status/2139073824171700706"
translationKey: "new-york-raise-act-ai-incident-reporting"
tags:
  - news
  - ai-regulation
  - safety
cta: scan
draft: false
---

New York's Responsible AI Safety and Education (RAISE) Act took effect on January 1, requiring developers of the most powerful AI models to tell the state about critical safety incidents within 72 hours. Ordinary people can now use the state's portal to report suspected incidents, though the rules cover only a narrow set of serious cases.

Governor Kathy Hochul [named several companies](https://x.com/GovKathyHochul/status/2139073824171700706) affected by the law, including Google, Microsoft, OpenAI, Anthropic and SpaceX. These companies appear on the list of registered large frontier developers that the [New York Department of Financial Services (DFS) published](https://www.dfs.ny.gov/reports_and_publications/press_releases/pr20270101) on January 1.

## Which AI companies have to comply

The law applies to frontier AI developers operating in New York. According to [DFS guidance for developers](https://www.dfs.ny.gov/digit/Frontier-Developers), a frontier model is a foundation model trained with more than 10^26 operations, counting fine-tuning and other major later changes. A frontier developer is anyone who trained such a model or initiated its training.

Large frontier developers have extra duties. The state puts a developer in that category if its annual gross revenue, together with that of its affiliates, exceeded a set threshold in the previous calendar year.

Every covered developer must report critical incidents to DIGIT, the digital innovation office within DFS. If an incident creates an immediate risk of death or serious physical injury, the developer has 24 hours to notify the appropriate authorities. Before or when it releases a new or substantially modified frontier model, it also has to publish a transparency report describing the model's intended uses, supported languages and restrictions.

Large developers must additionally register with the state, publish their safety frameworks and send DIGIT quarterly assessments of catastrophic risks.

## What counts as a critical incident

DFS [defines four types of critical safety incident](https://www.dfs.ny.gov/digit/public-reporting):

- Unauthorized access to, modification of or theft of model weights that results in death or bodily injury.
- Harm caused when a catastrophic risk becomes reality.
- Loss of control over a frontier model that causes death or bodily injury.
- A model deceiving its developer to get around controls or monitoring, outside an evaluation designed to provoke that behavior, when this shows a materially higher catastrophic risk.

The same page says the definition doesn't include every AI error, malfunction or consumer complaint. A chatbot that gives you a wrong answer, or a billing problem with your subscription, still belongs with the company that runs the service.

## How to report a serious incident

If you're affected by one of these incidents or know about one, you can file a report through the RAISE Portal. You'll need to sign in with an NY.gov ID. The state asks for the date, a short description, the developer and model involved, an explanation of why the event qualifies, and any supporting documents.

DIGIT is scheduled to publish its first annual report summarizing incidents on January 2, 2028. Until then, the most immediate public record will be the transparency reports and safety frameworks that developers publish when they release new models. If you build an app in Lovable, Bolt or another tool on top of someone else's model, those reports are a useful place to check the model's intended uses and restrictions before choosing it. Your own app still needs its own checks for sign-in, permissions and data storage.

Planning to launch an AI-built app for real users? You can start with [a review from Inqreon](https://inqreon.com/en/) to check the parts of the app you're responsible for.
