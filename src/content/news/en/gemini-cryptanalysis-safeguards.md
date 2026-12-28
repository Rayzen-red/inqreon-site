---
title: "Google adds Gemini safeguards against breaking encryption"
slug: "gemini-cryptanalysis-safeguards"
date: 2026-12-28
lang: en
description: "Google is limiting Gemini Carbon and Neon requests about breaking widely used encryption. Defensive security work and cryptography lessons remain allowed."
image: "/images/news/gemini-cryptanalysis-safeguards.webp"
imageAlt: "A massive glowing turquoise padlock surrounded by a protective shield of light, with orange sparks bouncing off it in a dark violet space."
sources:
  - title: "Google DeepMind: Dedicated cryptanalysis safeguards for Gemini"
    url: "https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/"
  - title: "Google: Supporting the U.S. government's guidance on post-quantum cryptography"
    url: "https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/"
  - title: "NIST: Frequently Asked Questions about Post-Quantum Cryptography"
    url: "https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/"
translationKey: "gemini-cryptanalysis-safeguards"
tags:
  - news
  - google
  - security
cta: scan
draft: false
---

Google DeepMind announced on December 27 that it has started adding safeguards to its latest Gemini models, Carbon and Neon, to stop people from using them to break widely used encryption. Google is also making this restriction more explicit in its rules for generative AI. Most people won't notice a change, but developers who use Gemini for security work should know which requests the company says will still go through.

## Why Google is restricting these requests

Cryptography protects private messages, financial systems, software updates, and cloud services. In its [announcement](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/), Google DeepMind says AI is rapidly increasing the risk that widely used cryptographic schemes could be broken. The company says some of these schemes are less secure than previously thought against an attacker using AI or a quantum computer. The post doesn't name a specific scheme that has been broken, and it doesn't say that Gemini itself broke one.

Google points to a December 2 advisory from the National Security Agency, the Cybersecurity and Infrastructure Security Agency, and the Office of the National Cyber Director. Those agencies urged organizations to move faster to post-quantum encryption, which is designed to withstand attacks from quantum computers. Google and seven other companies, including Amazon, Anthropic, Apple, Cloudflare, Microsoft, OpenAI, and Oracle, [pledged](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/) to support that transition.

## What Gemini will refuse, and what it will still do

The new safeguards target requests to break widely used cryptographic schemes or to weaken the mathematical assumptions those schemes rely on. They also cover attempts to narrow gaps between computational complexity classes when that would affect cryptography. Google says it introduced the limits after discussions with security defenders and the U.S. government.

The company expects the restrictions to affect only a limited number of very specific requests. According to Google, security teams can still ask Gemini to help move their code to post-quantum cryptography, secure software with cryptographic libraries, review code for security problems, and rewrite parts of a system to make it safer.

Students and teachers can continue to use Gemini for educational and textbook study of cryptography and cryptanalysis, the study of attacks on encryption. Google also says the models will keep helping generate and check mathematical proofs.

There will be mistakes. Google acknowledges that AI-based guardrails can occasionally refuse legitimate requests and says it's working to reduce those cases. The announcement names only Carbon and Neon and doesn't give a completion date for the rollout or a separate schedule for countries or subscription plans.

## Check where your own app relies on encryption

A chatbot refusing a request doesn't make an existing website any harder to attack. If you run an app built with Lovable, Bolt, Cursor, or v0, a more useful task this week is to find out who handles its encryption. For many such projects, that's the hosting provider, the database service, and a few libraries.

[NIST's migration project](https://pages.nist.gov/nccoe-migration-post-quantum-cryptography/) describes a cryptographic inventory as a record of where an organization uses cryptography across its systems, applications, services, and data flows. It includes algorithms, protocols such as TLS, libraries and their versions, and the data being protected. NIST specifically mentions sensitive data that needs to stay confidential for a long time, because an attacker could collect encrypted data now and decrypt it later.

You can start a small version of that list yourself. Write down the services that store or transmit your users' information, then look up each provider's plans for post-quantum cryptography. If your app uses its own cryptographic code, ask Gemini or another assistant to identify the libraries involved and check whether they're up to date. Don't ask a model to invent a custom encryption method for you.

Google says Gemini can still help with that defensive work. If a legitimate security review gets refused, that's the kind of false refusal the company says it's trying to fix.

If you'd like someone to review how your AI-built app protects user data before you launch, you can start with a check at [Inqreon](https://inqreon.com/en/).
