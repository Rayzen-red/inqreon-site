---
title: "Karpathy built a Civilization-style U.S. map with Claude in 7 hours"
slug: "karpathy-usaciv"
date: 2026-11-27
lang: en
description: "On Nov. 26, Andrej Karpathy posted a Civilization-style map of the United States that Claude Opus 5.5 built in about 7 hours and 45,000 lines of code. It is already live."
image: "/images/news/karpathy-usaciv.webp"
imageAlt: "A huge board-game map of green and terracotta hexes, with tiny cities and rivers, is spread across a sunlit attic floor."
sources:
  - title: "I asked Claude to populate a Civilization-style game map with real data from the US (Andrej Karpathy on X)"
    url: "https://x.com/karpathy/status/2125779541952246039"
  - title: "USACiv (Karpathy)"
    url: "https://karpathy.ai/usaciv/"
  - title: "franceciv (Mathieu Astruc)"
    url: "https://mathieuastruc.com/franceciv/"
translationKey: "karpathy-usaciv"
tags:
  - news
  - claude
  - anthropic
cta: scan
draft: false
---

On Nov. 26, Andrej Karpathy [wrote on X](https://x.com/karpathy/status/2125779541952246039) that he had asked Claude to populate a Civilization-style game map with real data from the United States. Opus 5.5, he said, downloaded and parsed the public data, and "7 hours and 45K lines of code later... it works." The result is live at [karpathy.ai/usaciv](https://karpathy.ai/usaciv/).

This is not an Anthropic product launch, and it is not a full strategy game you can play through. Karpathy wrote that he was not exactly sure where he was going with it, but that it is "really fun to browse and play with," and that it could possibly be expanded or built into a game.

## What the model actually assembled

Karpathy lists 31 sources, including the Census Bureau, BEA, BLS, EIA, NOAA, USGS, the Defense Department, the National Park Service, FAA, FEMA, and the CDC. Elevation, land cover, GDP, jobs, power plants, mines, ports, airports, bases, parks, universities, freight flows, and disaster history were all reconciled onto one hex grid with 25-kilometer cells.

The data was then translated into Civilization language. Gold yield is GDP. A city's districts follow its real industry specializations: San Jose, he writes, gets a Campus, and Detroit is "Motor city." Its citizens are the real workforce: "1 in 4 San Jose workers are engineers, coders or scientists, against 1 in 14 nationally." Wonders are chosen by published rules, such as national parks by visitor numbers and universities by R&D spending.

On top of the map sit 19 lenses, including income, degrees, faith, and disasters, a City View for 524 metro areas, nine advisors, and an Explorer. The Explorer turns any column for any of 3,100-plus counties into a table and a scatter plot linked back to the map. There is also an honest caveat from the author: "Claude decided to skip a few states and territories sry."

He built it in the Claude Code desktop app, with Opus 5.5 on the medium effort setting and ultracode turned on. At the end of the post he notes that he has only half of his weekly Claude quota left, so someone else will have to take the project from here. Claude, he says, also made the trailer.

## What showed up next

Within a day, the idea had already been copied. A [France version](https://mathieuastruc.com/franceciv/) appeared, along with other country maps built on the same idea: public government data laid onto a hex grid. Those are not Karpathy's work, and the completeness of each map varies.

For anyone building interfaces with Claude or Cursor, the useful detail is not the spectacle of 45,000 lines in an evening. It is the quieter one: the model pulled in dozens of sources and produced a striking map, then quietly dropped a few states. When an agent splits a job across sub-tasks, checking what it skipped is still a person's job. The usage cost of a run like this also adds up quickly. Even Karpathy, on a regular subscription, said he had burned through half his weekly quota.

If you want a working interface to your own data rather than a game-like map, the last mile is the same: check that the views, filters, and deploy still hold up when some of the data is missing. If that interface is almost ready and you need help getting it to launch, you can start on our [services page](https://inqreon.com/en/).
