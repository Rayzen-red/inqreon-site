---
title: "Lovable moves every app preview from Vite to its Rust server OJ"
slug: "lovable-oj-rust-dev-server-migration"
date: 2026-12-24
lang: en
description: "Lovable finished migrating over a million daily previews from Vite to OJ, its open-source Rust dev server, cutting median FCP from 16.5s to 9.1s."
image: "/images/news/lovable-oj-rust-dev-server-migration.webp"
imageAlt: "A copper and brushed-steel jet turbine engine on a dark studio table projecting a glowing glass browser window with luminous amber light trails."
sources:
  - title: "Lovable: Every Lovable preview now runs on OJ (December 22, 2026)"
    url: "https://lovable.dev/blog/every-preview-runs-on-oj"
translationKey: "lovable-oj-rust-dev-server-migration"
tags:
  - news
  - lovable
  - vibe-coding
cta: scan
draft: false
---

Lovable has finished moving every app preview off Vite onto OJ, its own dev server written in Rust. Published on December 22, 2026 by Lovable engineer and OJ creator Raphael Amorim, the migration covers more than a million sandboxes a day without requiring builders to change their project code.

If you build prototypes or products in Lovable, this is the reason preview panes now open faster and stall less often during rapid edits.

## How the rollout went and what changed under the hood

Lovable first introduced OJ in September and rolled it out in stages: internal users first, 10% of traffic at the end of October, 50% in early November, and finally 100%. Amorim writes that the team pulled the plug more than once along the way—once at 10% when previews served stale code, and again at 50% when a TanStack Start app failed to hydrate—before shipping fixes and resuming.

Under the hood, OJ is now a single Rust binary (about 98MB, up from 30MB) that embeds V8 and the Deno runtime directly instead of spawning a separate Node sidecar. Running a Lovable app now takes two processes instead of six: OJ and Cloudflare’s `workerd`.

Key technical additions Lovable highlighted in the post:

- **Fast module compilation:** OJ compiles TypeScript and JSX with Oxc tools and serves cached modules from memory—0.2ms at the median and 4.2ms at the 95th percentile in production.
- **Engineless boots when possible:** For plain React apps and TanStack Start configs that OJ can read natively in Rust, it skips booting a JavaScript plugin host altogether. On a local benchmark of the TanStack Start template, cold boot dropped from 2,134ms to 667ms.
- **Built-in type checking and linting:** OJ bundles `tsrs` (a Rust port of the TypeScript 7 compiler) and `oxlint`, cutting 95th-percentile build type-check time roughly in half—from about 8 seconds to about 4 seconds.
- **Runtime env values:** Selected `import.meta.env` keys can now update in open preview pages without restarting the dev server or recompiling, removing wait time when a preview database spins up after the server.

## Production numbers—and their caveats

Lovable published a 72-hour production comparison between all previews on OJ and the final 72 hours when Vite still served half of them. Amorim explicitly cautions that it is not a controlled A/B test—the OJ window carried about 1.6 times as many preview loads—but the directional shift is clear:

- **Median First Contentful Paint (FCP):** 9.1s on OJ vs. 16.5s on Vite.
- **Median server TTFB:** 269ms vs. 374ms (95th percentile: 1.36s vs. 2.87s).
- **Hot update errors per 100 loads:** 0.83 vs. 5.04.
- **Median resident memory:** 409 MiB vs. 933 MiB (90th percentile: 936 MiB vs. 1.99 GiB).

For typical projects, hot-update latency is roughly tied at around 76ms, while OJ’s biggest gain is eliminating multi-minute tail spikes during heavy hours.

## What comes next for Lovable builders

Lovable’s own web app is already built in production with `oj build`, cutting its CI bundle action median from 239s to 175s. User apps still use `vite build` for production deploys for now; moving user builds to `oj build` is the next step. OJ itself is open source under the MIT license (`github.com/lovablelabs/oj`), and developers can test it locally via Homebrew or Cargo.

Faster previews take friction out of iterating, but a snappy sandbox does not guarantee that sign-in, payments, database rules, or your live deploy are production-ready. If your Lovable app looks great in preview yet stalls on auth, billing, or launch, we help get AI-built apps across the finish line on our [services page](https://inqreon.com/en/).
