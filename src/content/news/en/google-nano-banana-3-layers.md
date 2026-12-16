---
title: "Google's Nano Banana 3 edits one object and splits images into layers"
slug: "google-nano-banana-3-layers"
date: 2026-12-09
lang: en
description: "Google released Nano Banana 3 on Dec. 8. You can pick one object to edit, split an image into layers, get transparent backgrounds and export SVG with editable text."
image: "/images/news/nano-banana-3.webp"
imageAlt: "A yellow banana peeled open into transparent glass layers that float apart like sheets of acetate against a deep violet background."
sources:
  - title: "Nano Banana 3 brings precise creative control to your images (Google)"
    url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/"
  - title: "Google's Nano Banana 3 adds layers to take on pro image editing (TechCrunch)"
    url: "https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/"
translationKey: "nano-banana-3"
tags:
  - news
  - google
  - image-generation
cta: scan
draft: false
---

On Dec. 8, Google released Nano Banana 3, its newest image model, and the headline feature is that it stops treating a picture as one flat block. According to [Google's announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/), you can tap, sketch or describe a single object and change only that, while the rest of the scene stays as it was.

## What it can do

Google lists these abilities:

- **Layers.** Prompt a flat image into separate layers for the background, the objects and the text. The model fills in what was hidden behind each piece.
- **Precise color and type.** Recolor an object with an exact hex code, or restyle text by naming a font.
- **Transparent backgrounds.** Make stickers, icons and other assets without a background, or cut a subject out of an existing image.
- **Editable SVG.** In the API or in Google Flow, ask for SVG output, so text stays editable and shadows and reflections adapt when you move things.
- **Longer edits.** Google says characters, products and layout stay consistent across many turns, and images can be upscaled to 4K and 8K.

TechCrunch's [coverage](https://techcrunch.com/2026/12/08/googles-new-image-model-nano-banana-3-brings-non-destructive-editing-chops-with-support-for-layers/) frames it as Google going after professional image editing. Google also says more than 50 billion images have been made with Nano Banana models so far. Every image made or edited with the new model carries a SynthID watermark and C2PA Content Credentials.

## Where you can use it

Availability depends on the product. Google says the model is rolling out in the Gemini app, Google Search and Gemini Notebook for everyone. Google AI Pro and Ultra subscribers get it in the Google Pics app and in Docs, Slides and Drive. Developers can use it in the Gemini API paid tier, Google AI Studio with a paid key, and Google Antigravity. Adobe, Figma Weave, Comfy and Unreal Engine are listed as integrations that are starting to roll out. Some features, like SVG export, are limited to the API and Flow.

## What it means for a site you are building

If you build sites with Lovable, Bolt, Cursor or v0, image assets are often the slow part: a hero picture that needs a different color, a logo on a transparent background, a product shot that needs the shadow to match the page. Layers and transparent output make that kind of cleanup a prompt instead of a design job. Check the results before you ship them, though. Google's own examples are chosen by Google, and a transparent PNG that looks fine on white can show a rough edge on your dark theme. Keep files small, add real alt text, and test on the actual page.

If an AI-built site looks right in the preview but misbehaves after launch, we help fix it. You can start on our [services page](https://inqreon.com/en/).
