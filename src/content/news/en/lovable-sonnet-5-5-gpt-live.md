---
title: "Lovable adds Claude Sonnet 5.5 and GPT-Live 1.1 to apps"
slug: "lovable-sonnet-5-5-gpt-live"
date: 2026-11-27
lang: en
description: "As of Nov. 27, Lovable apps can use Claude Sonnet 5.5 and GPT-Live 1.1. Webflow and Contentstack connectors shipped, and primary-domain redirects are now permanent."
image: "/images/news/lovable-sonnet-5-5-gpt-live.webp"
imageAlt: "On a bright morning desk in chartreuse and cobalt, a microphone and an open notebook sit side by side, as if a voice and a draft are being built into the same object, with no logos or readable text."
sources:
  - title: "Lovable changelog"
    url: "https://docs.lovable.dev/changelog"
translationKey: "lovable-sonnet-5-5-gpt-live"
tags:
  - news
  - lovable
  - claude
cta: scan
draft: false
---

On Nov. 27, Lovable [updated its changelog](https://docs.lovable.dev/changelog) with a set of changes that matter if you build an app in the product, not just chat with it. New AI features inside your app can now run on Claude Sonnet 5.5 or on OpenAI's GPT-Live 1.1 for voice. The same day, Lovable added connectors for Contentstack and Webflow, and it changed how extra domains behave once you set a primary one.

These are not a new Lovable model. They are models you can ask the builder to use in features your users will touch.

## The two new models, and what stays the same

Lovable lists Claude Sonnet 5.5, as `anthropic/claude-sonnet-5-5`, as Anthropic's latest Sonnet generation, for "fast everyday coding, data analysis, and multi-step tasks." GPT-Live 1.1, as `openai/gpt-live-1.1`, is for live voice conversations. Compared with GPT-Live 1, Lovable says the new model "transcribes more accurately and keeps a steadier accent across languages."

The voice change is narrower than a full swap. Lovable will use GPT-Live 1.1 for new voice features unless you ask for another model. Existing voice features keep the model they already have. If you already shipped a voice flow, it will not move on its own.

You can ask Lovable to use either model in your app, or describe what you want and let it pick. That is useful when a feature needs a faster everyday model for text, or a live voice path that has to understand speech under noise and across languages. It is still your job to try the feature as a user would: a wrong transcription, a missed tool call, or a reply in the wrong language will show up in the product, not in the changelog.

## Connectors and a quieter SEO fix

The same entry adds two "app + chat" connectors. Contentstack lets an app fetch published entries and assets, and create, update, publish, or delete entries. Lovable points it at marketing sites, product catalogs, and multilingual sites. Webflow lets an app read a site's CMS collections and published items, create and publish CMS items, and read form submissions, which the docs suggest for marketing sites, blogs, and form inboxes. You can add either from Connectors, or ask Lovable in a project to connect it.

More useful for anyone who already pointed a custom domain at a Lovable project is the redirect change. When a project has a primary domain, visits to its other connected domains and to its `lovable.app` address now get a 301 permanent redirect to that primary domain. Lovable says a permanent redirect tells search engines which address is the main one. Requests that carry data, such as form submissions, get a 307 temporary redirect so the data is not dropped. If you have been splitting traffic across a custom domain and a leftover `.lovable.app` URL, this is the change to check first.

The same day's notes also include IP groups for API-key allowlists on Business and Enterprise plans, a redesign of account settings, desktop-app update checks while the app is open, starting with version 1.10.25, and a reconnect button when Bitbucket access expires. Those are narrower, but they sit in the same release.

## What to try this week

If you have a Lovable app with an AI feature, decide whether Sonnet 5.5 or GPT-Live 1.1 actually belongs in it, then test that path end to end. If you use voice, confirm whether you are on a new feature or an old one, so you do not assume the transcription improved. If you have more than one domain, load the old addresses and the `lovable.app` URL and see that they now send people, and search engines, to the primary host, while forms still submit.

A new model or a cleaner redirect does not finish the last mile. Sign-in, payments, and a deploy that holds traffic still have to work. If that is where you are stuck, we help fix and launch sites and apps built with AI. You can start on our [services page](https://inqreon.com/en/).
