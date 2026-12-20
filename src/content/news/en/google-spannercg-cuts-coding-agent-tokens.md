---
title: "Google open-sources SpannerCG to cut coding-agent token use by 50%"
slug: "google-spannercg-cuts-coding-agent-tokens"
date: 2026-12-20
lang: en
description: "Google Cloud released SpannerCG, an open-source MCP code-graph tool for Claude Code, Codex, and Antigravity that cuts token use by up to 50% in internal tests."
image: "/images/news/google-spannercg-code-graphs-mcp.webp"
imageAlt: "A glowing 3D crystal constellation of sapphire and emerald glass nodes inside a dark obsidian vault, with a single golden laser beam pinpointing one node above a tangled storm of dark paper sheets."
sources:
  - title: "Google Cloud Blog: Cut AI coding agent token costs with code graphs on Spanner (Dec. 18, 2026)"
    url: "https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner"
  - title: "Google Codelabs: Accelerate AI coding agents with Spanner Code Graphs"
    url: "https://codelabs.developers.google.com/spannercg-code-graphs-ai-agents"
translationKey: "google-spannercg-code-graphs-mcp"
tags:
  - news
  - vibe-coding
  - google
cta: scan
draft: false
---

Google Cloud has open-sourced Spanner code graph (SpannerCG), a code-graph indexer and Model Context Protocol (MCP) tool designed to stop AI coding agents from burning through token budgets on blind file searches. Announced on the Google Cloud Blog on Dec. 18, 2026, the tool connects to MCP-compatible harnesses including Claude Code, Google Antigravity, and OpenAI Codex.

If you have ever watched a coding agent hit a rate limit halfway through a feature because it spent twenty turns grepping your repository, SpannerCG targets that exact bottleneck.

## Why coding agents burn tokens before writing code

In small prototypes, letting an agent run `grep`, `find`, and full-file reads works fine. Across production codebases with hundreds of thousands of lines and multiple microservices, Google engineers Charlie Qian and Piyush Mathur note that agents often spend 40% to 60% of their conversation turns and token budgets just locating the right code.

Because coding sessions are stateful, those early exploratory reads compound. Loading 50,000 tokens of raw files at the start of a task means re-sending that context on every follow-up turn. Worse, flooding the context window with unrelated files degrades reasoning while still leaving the agent blind to downstream callers and affected test suites.

## How SpannerCG replaces file scans with graph queries

SpannerCG parses repository syntax structures, symbol definitions, call paths, and cross-repository dependencies, then stores the resulting structural map inside a customer-managed Spanner database. When an agent needs to trace an execution flow or check the blast radius of an edit, it queries the graph through MCP and pulls back only the relevant code slices and caller chains.

In Google's internal A/B tests across multi-file open-source repositories, coding agents using SpannerCG used up to 50% fewer tokens and made up to 65% fewer tool calls compared with standard file search. Google cautions that those numbers are internal benchmarks and actual savings vary by codebase structure, language, model reasoning effort, and agent output limits.

Key practical details from the release:

- **Source code stays in your perimeter:** Parsing happens locally or inside your CI/CD pipeline. Only structural graph metadata is stored in your private Spanner instance, under your existing encryption keys (CMEK) and regional rules.
- **Shared across the team:** Platform teams index repositories once in CI/CD (with optional SCIP files for compiler-verified bindings) and keep them current via `spannercg sync` on merged pull requests.
- **Quick MCP setup:** Developers connect via an agent plugin or by installing the CLI (`npm install -g @google-cloud/spannercg`) and running `spannercg connect`.

## Where the limits are

SpannerCG is built around Google Cloud Spanner, which makes sense for teams already running multi-repo production infrastructure on Google Cloud. Solo builders or small startups shipping a single web app do not need to spin up enterprise database infrastructure just to save a few prompts, though Google notes individual developers can test it locally with SpannerOmni Developer edition for 90 days.

## What this means if you ship AI-built apps

Even with better navigation tools, coding agents still make risky assumptions when a codebase grows past prototype stage — especially around authentication, shared API helpers, and database permissions that span several files. A missed caller or forgotten middleware check is one of the fastest ways an AI-assisted edit breaks a live product.

If your app started in Cursor, Claude Code, Lovable, Bolt, or v0 and is now big enough that every AI edit feels fragile, [we can start with a check of your app](https://inqreon.com/en/) to map out the real security and stability gaps before you push the next release.
