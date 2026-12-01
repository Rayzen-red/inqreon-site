---
title: "GPT-6.2 designed proteins that bound their targets in the lab"
slug: "gpt-6-protein-design"
date: 2026-11-25
lang: en
description: "On Nov. 24, OpenAI said a pre-release GPT-6.2 designed binder shapes that Onava tested in the lab. Of 322 minibinders, 35 showed evidence of binding."
image: "/images/news/gpt-6-protein-design.webp"
imageAlt: "In a bright laboratory, geometric origami protein shapes click onto glowing targets inside glass flasks."
sources:
  - title: "GPT-6 models demonstrate intrinsic protein-design capabilities (OpenAI)"
    url: "https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/"
  - title: "Watch out, AlphaFold: Claude’s and ChatGPT’s new biology skills wow scientists (Nature)"
    url: "https://www.nature.com/articles/d41586-026-03836-z"
translationKey: "gpt-6-protein-design"
tags:
  - news
  - openai
  - science
cta: scan
draft: false
---

On Nov. 24, OpenAI published a [preprint and a companion post](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities/) arguing that its GPT-6 family can design new protein shapes and amino-acid sequences using reasoning and ordinary code, without calling specialized biology models to generate those designs. In lab tests with a partner, Onava, small binder proteins based on three-dimensional shapes from a pre-release version of GPT-6.2 were tested against five targets. Of 322 designs, 35, or 10.9%, showed evidence of binding.

The caveats are in OpenAI's own post. Specialized models suggested the amino-acid sequences and helped select which candidates to make. The company says the results do not yet show that the models can generate de novo minibinders end to end, without that help. Binding, it adds, is only one step toward a useful research tool or a medicine.

## What the lab tests actually measured

Researchers gave GPT-6.2 the three-dimensional structures of five target proteins and marked where a minibinder should attach. The model wrote code to propose shapes, without using specialized protein AI models for that step. A specialized model, SolubleMPNN, then suggested sequences for each design. Other specialist systems helped pick candidates predicted to fold as designed and bind at the intended site.

Of the 322 minibinders tested, the post counts 5 hits for PD-L1, a protein some cancers use to evade the immune system, 3 for IL-7Rα, 1 for TrkA, 8 for VEGF-A, and 18 for IL-17A. At least one protein bound in each group. OpenAI notes that the original RFdiffusion study reported higher hit rates, and it immediately adds that those rates depend heavily on how strictly designs are filtered before lab tests and on how binding is defined.

In separate experiments, GPT-6.2 proposed new sequences for existing minibinder shapes and for antibody fragments. After a similar specialist selection step, many of those redesigns still bound their original targets. In one of those screens, OpenAI reports binding in 75 of 88 designs for MDM2, 26 of 42 for VEGF-A, and 8 of 59 for PD-1.

## Where the models still lag

OpenAI is explicit about a jagged frontier. Predicting a complete protein structure from its amino-acid sequence remains substantially harder for these models than several of the neighboring tasks. Even the best internal models, the company writes, stayed "well behind" specialized structure-prediction systems such as ESMFold2. Some high scores on inferring sequences from structures, it says, may partly reflect memorization rather than reliable performance on unfamiliar proteins.

A [Nature news piece](https://www.nature.com/articles/d41586-026-03836-z) the same day, by Ewen Callaway, places the work in a wider debate: general-purpose chat models are starting to attempt jobs that, until recently, belonged to specialist biology tools, including AlphaFold. Joy Jiao, who leads life-sciences research at OpenAI, calls the work a proof of principle and stresses that specialized tools were still needed for key steps. Some researchers quoted in Nature question how far the models are learning protein biology, and how far they may be reproducing training data.

OpenAI says the next tests should ask whether the molecules do something useful after they bind, whether harder targets are in reach, and whether the approach can extend to other kinds of molecules. It also flags biosecurity risk and says its Preparedness Framework guides how those risks are assessed.

For anyone using a chat model to build software, the takeaway is narrower than the headline. GPT-6.2 did not replace AlphaFold. It proposed protein shapes that, after help from specialist tools, sometimes bound their targets in a lab. OpenAI itself says that is early evidence, not a medicine and not one-prompt molecular design.

If you are using AI to assemble a site or an app, the last mile is unchanged: check sign-in, data, and the deploy before real users arrive. You can start on our [services page](https://inqreon.com/en/).
