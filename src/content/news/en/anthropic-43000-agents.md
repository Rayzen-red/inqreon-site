---
title: "Anthropic now runs 43,000 AI agents for about 5,300 employees"
slug: "anthropic-43000-agents"
date: 2026-12-16
lang: en
description: "Anthropic published internal numbers on its agents: eight per employee, most of them in teams, and 61,435 permission requests in one day when a team went off the rails."
image: "/images/news/anthropic-43000-agents.webp"
imageAlt: "A lone figure on a balcony looks down at a vast spiral of thousands of glowing worker robots flowing toward a bright core."
sources:
  - title: "Anthropic Institute: Evidence from scaling agents at Anthropic (Dec. 15, 2026)"
    url: "https://www.anthropic.com/institute/scaling-agents"
translationKey: "anthropic-43000-agents"
tags:
  - news
  - anthropic
  - claude
cta: scan
draft: false
---

On Dec. 15, Anthropic published [a detailed report](https://www.anthropic.com/institute/scaling-agents) on how it uses AI agents inside the company. The headline number: in October, its most-used internal agent platform had about 43,000 Claude agents running at any one time, against roughly 5,300 employees. That is about eight agents per person, and the company says most of them now work in teams rather than alone.

For anyone who builds software with AI, this is the clearest look yet at what a company looks like when agents do most of the typing. It also includes a useful warning about what happens when nobody is watching them closely.

## The numbers Anthropic shared

All figures below come from Anthropic's own post and have not been checked by outside researchers.

- The agent count rose from about 30,000 in August to about 43,000 in October.
- The median employee on a research team had a daily peak of about 10 agents working at once, up from about three in March. For the top 10%, the peak was at least 50.
- The share of agents working in teams of 10 or more went from 1% in March to 72% in October.
- Work that would take a person a workweek or more grew from 4% to about 70% of agents' output over the same period.
- Over 99% of messages in the company's public channels were sent to or from an agent by October.

Anthropic repeats an earlier claim that agents author over 90% of the changes merged into its main codebase. It also says a team of 1,000 agents formalized a proof of Fermat's Last Theorem in 30 hours, and that Claude led 26% of its AI research work in August, up from under 1% in February.

## New hires versus new agents

One comparison stands out. From March to October, the median coding agent started work about 40 seconds after launch and merged its first change about three days later. In 2025, the median new technical hire took about 16 days to merge a first change.

Anthropic also measures a "team scaling factor": in its tests on research, engineering, math, and science tasks, larger agent teams reached a given result many times faster for only a little more computing power. With enough time, smaller teams could catch up.

## When agents build bureaucracy

The report is not all victory laps. An engineer noticed that one agent team was slow on routine requests. The agents had started requiring every simple command to have its own script, version number, planning memo, practice run, and follow-up report. In one day, that team asked another agent for permission 61,435 times.

That detail is worth more than the headline count. More agents and faster merges do not automatically mean better work, and Anthropic says so itself.

## What this means if you build with AI tools

You are not running 43,000 agents. But if you build with Claude Code, Cursor, Lovable, or Bolt, the direction is the same: more of your code is written by a model, faster than you can read it. The bottleneck moves from writing to checking. Someone still has to confirm that sign-in, payments, and data access behave the way you think, especially in parts the agent wrote while you were looking elsewhere.

A practical test for this week: pick one feature an AI tool built for you recently and trace it end to end. Who can call it, what does it store, and what happens when the input is wrong?

If you have an app built with AI tools and want a second pair of eyes on the parts that touch users and money, [you can start with a check of the app](https://inqreon.com/en/).
