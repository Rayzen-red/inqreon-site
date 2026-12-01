---
title: "OpenAI tells staff not to use AI on encryption-breaking math"
slug: "openai-bans-encryption-breaking-research"
date: 2026-11-30
lang: en
description: "The Information: Nov. 12 Mark Chen told OpenAI staff not to use models on math that could break encryption. Experts say Anthropic's work does not break today's systems."
image: "/images/news/openai-bans-encryption-breaking-research.webp"
imageAlt: "In a bright laboratory of ice white and ultraviolet, a sealed vault of interlocking crystal lattices sits under a hard scientific lamp, with no people, logos, or readable symbols."
sources:
  - title: "OpenAI bars researchers from using AI to crack encryption (The Information, via Investing.com)"
    url: "https://www.investing.com/news/stock-market-news/openai-bars-researchers-from-using-ai-to-crack-encryption-the-information-93CH-5057147"
  - title: "OpenAI tells researchers to stay away from math that could melt the internet (India Today)"
    url: "https://www.indiatoday.in/technology/news/story/openai-tells-researchers-to-stay-away-from-math-that-could-melt-the-internet-and-expose-your-passwords-3050899-2026-12-01"
  - title: "Relax, Anthropic Probably Didn't Break Encryption. But It Could Pose a Post-Quantum Threat (WIRED)"
    url: "https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/"
translationKey: "openai-bans-encryption-breaking-research"
tags:
  - news
  - openai
  - security
cta: scan
draft: false
---

On Nov. 30, The Information reported that OpenAI's chief research officer, Mark Chen, had told company researchers to stop using the company's AI on math or algorithm problems that could break encryption. The internal message, according to that report, was sent on Nov. 12. Chen, the report said, told staff to "tread carefully," warning that a breakthrough in this area could "melt the internet."

This is a leaked internal note, as reported by The Information, not a public policy paper from OpenAI. The company had not, in the secondary accounts reviewed here, published the full text itself.

## What the note is said to cover

Accounts of The Information's story, including [Investing.com's write-up](https://www.investing.com/news/stock-market-news/openai-bars-researchers-from-using-ai-to-crack-encryption-the-information-93CH-5057147) and a more detailed recap in [India Today](https://www.indiatoday.in/technology/news/story/openai-tells-researchers-to-stay-away-from-math-that-could-melt-the-internet-and-expose-your-passwords-3050899-2026-12-01), describe the same core instruction: do not point OpenAI models, including powerful unreleased internal ones, at work that could undermine the math behind passwords, private messages, and payments.

India Today's recap, citing The Information, lists four kinds of problems Chen named: integer factorization, discrete logarithms, lattice problems, and Boolean satisfiability, or SAT. Those are families of math that underpin widely used encryption and some of the systems meant to replace it in a world with quantum computers. The same reporting says cryptography work inside OpenAI is now on a tighter, need-to-know basis, and that the limit is about researchers independently asking models these questions, not a total shutdown of all cryptography research.

Chen also, according to those accounts, compared the risk with recent software bugs that sites had to rush to fix. Encryption, in that framing, is harder to patch after the fact than a single flaw in a programming language. We are repeating that comparison as part of the reported memo, not as a technical verdict of our own.

## What Anthropic published the same day

The memo became public on the same day Anthropic released research that had already been the subject of rumors. In a late update on Nov. 30, [WIRED](https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/) reported that Anthropic published theoretical papers on lattice cryptography, a method used in some post-quantum standards. In a post quoted by WIRED, Anthropic said the work was part of evaluating its models and "making cryptographic security harder to attack."

Both Anthropic and the Cryptography Incident Review Group, a panel of outside cryptographers, said the results do not have practical consequences for today's security systems. Anthropic wrote that it still recommends the transition to post-quantum cryptography, including hybrid setups that can be switched if a flaw is found. CIRG said the reported attack "falls far short of compromising the current NIST standards," and that delaying the move to those standards would leave systems on older methods that would be easier to break with a future quantum computer. WIRED's earlier reporting, and cryptographers it interviewed, had already stressed the same point: this is about a possible future, not about opening today's mail or emptying a bank account this week.

The two stories are easy to mash into one panic. They should be kept apart. OpenAI, according to The Information, asked its own staff not to wander into a sensitive class of problems without oversight. Anthropic published a theoretical result that, on the public assessment of the company and of CIRG, does not break the locks in use now.

## What this means if you just need a working site

You do not need to change your passwords tonight because of this memo or this paper. You do need the ordinary kind of care that already applies: keep sign-in and payments in good shape, patch what you run, and do not treat an AI coding assistant as a license to poke at the math that protects other people's data.

If you are launching a site or an app built with AI, the risk that usually matters is more mundane than a theoretical break in encryption: an open form, a leaked key, a checkout that was never reviewed. We help check and launch those projects. You can start on our [services page](https://inqreon.com/en/).
