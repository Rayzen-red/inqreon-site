---
title: "Hacker copied Gemini 4 model code from a Google test environment"
slug: "google-gemini-4-code-stolen-test-environment"
date: 2026-12-30
lang: en
description: "Google says an attacker used an employee credential to copy Gemini 4 Hydrogen and Carbon code over Christmas. What was taken, what wasn't, and the lesson for builders."
image: "/images/news/google-gemini-4-code-stolen-test-environment.webp"
imageAlt: "A glowing crystal brain inside a glass vault, with a single key left in an open side door and a thin stream of light escaping into the night."
sources:
  - title: "Google: Unauthorized exfiltration from a testing environment"
    url: "https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/"
  - title: "Reuters via New York Post: Google says hacker stole code of two Gemini AI models"
    url: "https://nypost.com/2026/12/29/business/google-says-hacker-stole-code-of-two-gemini-ai-models-in-data-breach/"
  - title: "Decrypt: FBI investigates hack that stole code from Google's AI models"
    url: "https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model"
  - title: "SiliconANGLE: Hackers steal code of Google's Carbon and Hydrogen models"
    url: "https://siliconangle.com/2026/12/29/hackers-steal-code-of-googles-carbon-and-hydrogen-models/"
  - title: "The Guardian: Cyber-attackers steal code linked to Google's Gemini AI models"
    url: "https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas"
translationKey: "google-gemini-4-code-stolen-test-environment"
tags:
  - news
  - google
  - security
cta: scan
draft: false
---
Google said on December 29 that an attacker broke into a standalone cloud testing environment on December 24 and 25 and walked away with copies of code from two of its public AI models, Gemini 4 Hydrogen and Gemini 4 Carbon. The way in, according to [Google's security post](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/), was "a vulnerability involving an employee credential." If you build on the Gemini API, nothing changes today. If you run a test or staging setup of your own, this story is worth a few minutes.

## What Google says happened

The post is signed by Heather Adkins, Google's VP of security engineering, and Chris Betz, CISO of Google Cloud. They write that the attacker obtained "copies of code from versions" of the two models, and that Google's security teams then blocked access to the environment.

Google lists what it did not find: no signs of model tampering, no insider involvement, and no unauthorized access to customer, user, or training data. It also says it has seen no indication that the attacker reached its other models, including unreleased ones. Products are running normally, and the company is working with law enforcement to identify the attacker.

According to [Decrypt](https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model), Alphabet also disclosed the breach in an SEC filing under the category for material cybersecurity incidents, without putting a dollar figure on the damage.

## Why "code" is the open question

Google hasn't said exactly what was copied, and that detail decides how serious this is. Juan Andres Guerrero-Saade of SentinelOne told [Reuters](https://nypost.com/2026/12/29/business/google-says-hacker-stole-code-of-two-gemini-ai-models-in-data-breach/) that if "model code" means the software that runs a model, the theft isn't very worrying. If it means model weights, the trained numbers that hold the result of an expensive training run, it's a much bigger problem, because an attacker could use them to copy part of Google's product.

[SiliconANGLE](https://siliconangle.com/2026/12/29/hackers-steal-code-of-googles-carbon-and-hydrogen-models/) cites a source who told the Financial Times that the attackers would find it hard to recreate the models from what they took. That's an anonymous claim, not something Google has confirmed in its post.

Isaac Evans, CEO of security firm Semgrep, told [The Guardian](https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas) this appears to be the first publicly known theft of model code from a leading AI company. Reuters also notes that Google's disclosure came two days after Mistral reported a security incident affecting its own testing environments. Google's post adds that it has seen many attempts to access, distill, or extract model code from Google and other AI companies.

## The part that applies to your app

The details are specific to Google, but the pattern is familiar. The target wasn't production. It was a test environment, reached through one person's login. Teams often lock down the live app and leave the staging copy with looser rules, shared accounts, and real keys pasted into settings.

If you build with Lovable, Bolt, Cursor, or v0, the same gap shows up in smaller form: a preview deployment that talks to the real database, a test Supabase project with permissive access rules, or an API key that a former collaborator still has. A quick pass this week:

- Turn on two-factor sign-in for every account that can deploy or reach your database, including teammates and contractors.
- Check that test and preview environments use their own keys, not production secrets.
- Remove people and tokens you no longer need, and rotate any key that has lived in a shared chat or document.

Google caught this one and said so publicly within days. For a small app, the risk usually isn't a nation-scale attacker. It's a forgotten test setup that nobody is watching.

If you're not sure what your AI-built app exposes outside production, you can [start with a check from Inqreon](https://inqreon.com/en/). We look at access, keys, and environments before real users find the gaps.
