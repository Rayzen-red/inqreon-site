---
title: "OpenAI says its AI proved Beal's conjecture, a $1 million problem"
slug: "openai-beal-conjecture"
date: 2026-12-16
lang: en
description: "An unreleased OpenAI model wrote a claimed proof of Beal's conjecture. An MIT mathematician says the Lean version passes every check. The paper itself is unreviewed."
image: "/images/news/openai-beal-conjecture.webp"
imageAlt: "A massive stone vault door cracks open in a dark cavern, and three glowing crystal cubes float in the beam of gold light."
sources:
  - title: "OpenAI math repository: Beal's conjecture and primes of order three (Dec. 14, 2026)"
    url: "https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/README.md"
  - title: "Andrew Sutherland (MIT): Beal's conjecture and Fermat's Last Theorem, verification status"
    url: "https://math.mit.edu/~drew/beal/"
  - title: "Apple Scoop: OpenAI's Beal's conjecture proof, what it is and what's verified (Dec. 15, 2026)"
    url: "https://applescoop.org/story/openai-beals-conjecture-proof-what-it-means-1-million-prize"
translationKey: "openai-beal-conjecture"
tags:
  - news
  - openai
  - math
cta: scan
draft: false
---

OpenAI has posted a paper, dated Dec. 14, that claims a proof of Beal's conjecture, a number theory problem from 1993 with a $1 million prize attached. The work came from an unreleased internal model, and the paper lists "OpenAI" as its only author. A day later, MIT mathematician Andrew Sutherland reported that the machine-checkable version of the proof [passed every check he ran](https://math.mit.edu/~drew/beal/).

That is a big claim, and it comes with real caveats. Here is what is actually confirmed.

## What Beal's conjecture says

Take three whole numbers, raise each to a power of 3 or higher, and suppose the first two add up to the third. Beal's conjecture says the three numbers must then share a prime factor. When all three exponents are equal, the statement becomes Fermat's Last Theorem, which Andrew Wiles proved in 1994 after more than 350 years of attempts.

So a proof of Beal would also give a new proof of Fermat as a special case. OpenAI's [repository note](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/README.md) says exactly that, and adds that the paper also solves the Nagell–Ljunggren equation and a signed version of the Catalan equation.

## What has been checked

Alongside the paper, OpenAI published a proof written in Lean, a language where software checks every step mechanically. Sutherland ran the checks using Claude Code, on a 192-core cloud machine, in a sandbox with no network access. His page lists 925 Lean modules and 176,218 lines of code, all accepted, with no unexpected axioms.

He also confirmed that the theorem statement matches the one in Formal Conjectures, an outside project run by Google DeepMind, so OpenAI did not quietly prove an easier version of the problem.

## What has not

Two important limits are spelled out in the sources. First, OpenAI's own scope document says the Lean proof uses a different argument from the one in the paper. The computer has verified one route. Mathematicians still have to read the roughly 45 pages of the paper, which has not been peer reviewed.

Second, the prize is not close. According to [Apple Scoop's explainer](https://applescoop.org/story/openai-beals-conjecture-proof-what-it-means-1-million-prize), the Beal Prize is held by the American Mathematical Society and requires publication in a refereed journal plus two years of broad acceptance. The same report notes that OpenAI withdrew three papers from this repository in October after a sign error broke an argument.

## Why it matters outside math

The interesting part for everyone else is how the claim is being judged. Nobody is asked to trust the model. The Lean proof either compiles against an agreed statement or it does not, and an independent person can rerun it. Sutherland is careful even there: whether the formal statements say what the papers claim is, in his words, a separate question.

That is the healthy pattern for any AI-generated work, including code. A model can produce something impressive in hours. Its value depends on checks that someone else can repeat.

When it comes to software, the same rule holds: code an AI wrote still needs tests and a human review before real users touch it. If your app was built with Lovable, Bolt, Cursor, or v0 and nobody has checked it that way yet, [you can start with a check of the app](https://inqreon.com/en/).
