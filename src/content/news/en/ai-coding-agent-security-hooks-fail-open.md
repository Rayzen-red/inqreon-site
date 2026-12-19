---
title: "AI coding agent security hooks fail open in 16% of scripts"
slug: "ai-coding-agent-security-hooks-fail-open"
date: 2026-12-19
lang: en
description: "An arXiv audit of 2,639 public coding-agent hook scripts found 16% fail-open patterns and showed guards can return Deny while still writing files on your machine."
image: "/images/news/ai-coding-agent-security-hooks-audit.webp"
imageAlt: "A massive glowing crimson holographic vault gate and heavy iron padlock locked shut in a dark steel corridor, while a molten amber beam slips through the keyhole and cracks the floor behind it."
sources:
  - title: "arXiv: Who Guards the Guard? Measuring and Enforcing Execution Integrity of AI Coding-Agent Security Controls (Dec. 17, 2026)"
    url: "https://arxiv.org/abs/2612.22175"
  - title: "i10X News: AI coding agent security hooks can deny commands and still write host files (Dec. 18, 2026)"
    url: "https://i10x.ai/news/ai-coding-agent-security-hooks-fail-open-write-host-files-study"
translationKey: "ai-coding-agent-security-hooks-audit"
tags:
  - news
  - security
  - vibe-coding
cta: scan
draft: false
---

A security hook that blocks an AI coding agent can print a clean "Deny" and still write files to your computer. That is the core finding of a new study titled *Who Guards the Guard?* (arXiv:2612.22175v2, revised Dec. 17), which audited 2,639 public hook scripts across 2,051 repositories and seven coding-agent ecosystems.

If you rely on community hook scripts to keep Claude Code, Cursor, GitHub Copilot, Gemini CLI, or Windsurf from running dangerous commands, the study is a blunt reminder: the guard itself runs with your full developer privileges.

## How a blocked command still runs code

Modern AI coding agents use PreToolUse hooks — usually short Bash or Python scripts — to inspect a proposed shell command before the agent executes it. If the command looks risky, the script exits with code 2 to deny it.

Researcher Xinhua Xiao at Dalian Maritime University traced unmodified upstream guards in 92 live production sessions across Claude Code, Qwen Code, and Codex CLI using a Linux syscall monitor (`aeif_tracer`). In 31 out of 31 invoked bare guard runs, the hook successfully wrote a canary file to the host machine via `openat` even while returning a Deny verdict that stopped the agent's tool call.

The paper highlights two real upstream bugs showing how this happens before any tool sandbox ever starts:

- **Bash `eval` on Python `repr()`:** Four generated PreToolUse hooks in `lktiep/cortex-hub` fall back to Python when `jq` is missing and pass `repr()` output into Bash `eval`. A crafted command string lets Bash execute `$(...)` command substitutions inside the guard process right before it prints Deny.
- **Inline Python string splicing:** A `workflow-gate.sh` guard in `ATTCKDigital/smith` inserts untrusted substrings into an inline `python3 -c` call while formatting its own Deny JSON response, running attacker-controlled code during the rejection path itself.

## Fail-open scripts across popular ecosystems

Across the 2,639 audited scripts, 422 (16.0%) contained fail-open patterns — meaning a crash, malformed input, or oversized payload lets the blocked action slip through silently. Ten scripts across nine repositories had source-verified command-injection sinks.

The issue was not confined to obscure repos: 6.5% of audited scripts in repositories with over 1,000 stars (3 of 46) and 10.6% in repositories with 100 to 999 stars (23 of 216) carried fail-open patterns. By ecosystem group, the audit reported fail-open rates of 16.5% in Claude/OpenCode/Kilo (277 of 1,678 scripts), 14.3% in Cursor (43 of 301), 14.7% in GitHub Copilot (33 of 225), 13.6% in Gemini CLI (51 of 374), and 55.6% in Windsurf Cascade (10 of 18).

In a separate test of 100 unique community Bash hooks under a no-network manifest, 2 opened undeclared network sockets and 4 failed open on malformed input.

## Why standard linters did not catch it

Teams often assume static analysis will flag dangerous shell scripts. In the paper's baseline check, ShellCheck v0.11.0 flagged 0 of 7 verified Bash injection sinks, and Semgrep 1.189.0 (`p/security-audit`) flagged 0 of 8 primary sinks.

To confine existing hooks without rewriting them, the author built SafeHook v2, a dependency-free C shim using Linux Landlock LSM and seccomp-bpf that enforces fail-closed behavior with 0.29 to 1.11 milliseconds of median overhead. That helps on Linux, though it does not replace auditing what your hooks and generated code actually do.

## What this means if you ship AI-built apps

Security layers you copy from GitHub feel reassuring right up until an untrusted repo or edge case bypasses them. The same pattern shows up inside AI-built web apps themselves: a login screen looks locked, or an admin route appears hidden, while the underlying database rule or API endpoint quietly fails open.

If you are building a product with Cursor, Claude Code, Lovable, Bolt, or v0 and want a second pair of eyes on auth, permissions, and exposed endpoints before launch, [we can start with a check of your app](https://inqreon.com/en/).
