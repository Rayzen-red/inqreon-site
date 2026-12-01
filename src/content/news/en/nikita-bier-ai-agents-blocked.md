---
title: "Nikita Bier says AI agents are blocked on half the internet"
slug: "nikita-bier-ai-agents-blocked"
date: 2026-11-28
lang: en
description: "The former X head of product said his AI agents could not shop, book travel, or reach banks on Black Friday until he ran a custom browser on a home Mac Mini."
image: "/images/news/nikita-bier-ai-agents-blocked.webp"
imageAlt: "At rainy noon in a cyan-and-scarlet city, a glass revolving door stays shut in front of a small, neatly made machine holding a shopping bag, with no people and no logos."
sources:
  - title: "The web spent 20 years blocking bots. Now everyone wants their bot let in. (MODEL Mag)"
    url: "https://readmodelmag.com/stories/ai-agents-blocked-bot-in-a-trench-coat"
translationKey: "nikita-bier-ai-agents-blocked"
tags:
  - news
  - agents
  - security
cta: scan
draft: false
---

On Saturday, Nov. 28, Nikita Bier, a former head of product at X, wrote that his AI agent apps "kept getting blocked during normal web browsing (Black Friday, travel, and banking)." In his words, "basically half the internet wasn't accessible." [MODEL Mag](https://readmodelmag.com/stories/ai-agents-blocked-bot-in-a-trench-coat) reported the thread the next day. By Sunday afternoon Pacific time, the post had about 1.38 million views and 12,000 likes, the magazine said, after checking the counts on Nov. 29.

Bier was describing his own apps, not a formal study of the web. MODEL Mag also noted that it did not test his setup or confirm which sites blocked him. The interest in the post is still practical. A lot of product pitches this year assume an agent can buy, book, and log in for you. Bier is saying that, on a peak shopping weekend, many sites still treated those agents as bots.

## What he says he saw, and how he got around it

Bier wrote that he inspected the browser those apps were using, and "they all were emitting the most basic signals that X used to detect bots." His fix, as he described it, was "a custom Chromium browser where I hide those signals on a Mac Mini from my own network." After that, he said, the agents "can now browse any site and the apps are actually useful."

The replies filled in the edges. Elon Musk asked whether Grok Bot had been blocked. Bier answered, "Yep, but working with the team to make it better." When someone suggested a hosted browser service, he said it "still gets blocked, a lot." Later he wrote that he was moving the setup to a cloud server so no computer had to stay on, "but keeping the residential IP."

That last detail matters more than the hardware. A home or residential address is one of the signals sites use to tell a person from a data-center script. Hiding automation flags on a machine that looks like it sits in a house is a known way around bot defenses. It is also, as MODEL Mag put it, the same kind of technique abusive bots use. The magazine did not present this as a product recommendation. Neither should anyone building a service that has to stay on the right side of a site's rules.

## Why this keeps happening

Websites have spent years getting better at spotting scripts: automation flags, data-center IP addresses, odd timing. They have reasons to keep doing it. Bots are used for scalping, scraping, credential stuffing, and fake sign-ups. An agent that books a flight or checks a balance often runs through a browser, and to a fraud system that browser can look like any other automated client.

Bier's point is that the current generation of "do it for me" agents is running into that wall just as more people try to use them on a busy weekend. A workaround that works for one person on a home network does not scale into a product you can sell, and it may violate a site's terms. The longer-term path that many builders already talk about is the opposite of a disguise: agents that say who they are and who they are acting for, so a site can decide what to allow.

Until that exists in a form sites accept, the gap is simple. You can build an agent that fills a cart in a demo. You cannot assume the same agent will clear a bank login, a ticket checkout, or a store that is already under pressure from bots.

If you are building a site or an app that real customers will use, that cuts both ways. You may want good agents to complete a purchase they were asked to make, and you still need defenses that keep the destructive ones out. Getting sign-in, payments, and bot rules right is part of that last mile.

If that is where a project built with AI is stuck, we help review, fix, and launch those sites and apps. You can start on our [services page](https://inqreon.com/en/).
