---
title: "Claude Ship can review, fix, and approve pull requests"
slug: "claude-ship"
date: 2026-11-24
lang: en
description: "On Nov. 23, Anthropic launched Claude Ship in beta for Team and Enterprise. Agents can review GitHub PRs, fix feedback, and approve merges a team's policy allows."
image: "/images/news/claude-ship.webp"
imageAlt: "At midday, a white cargo ship eases through a bright lime lock gate in a turquoise harbor as the gates swing open."
sources:
  - title: "Introducing Claude Ship (Anthropic)"
    url: "https://claude.com/resources/articles/introducing-claude-ship"
translationKey: "claude-ship"
tags:
  - news
  - anthropic
  - claude
cta: scan
draft: false
---

On Nov. 23, Anthropic launched [Claude Ship](https://claude.com/resources/articles/introducing-claude-ship) in beta. Once you open a pull request on GitHub, agents can review it, work through the feedback, and approve a merge if the team's policy allows it. The product is available on Claude Team and Enterprise plans, and only for GitHub repositories.

The pitch is about the queue after the PR, not the first draft. Anthropic says Claude already writes most of the code on the Claude Code team, and the company wanted everything after a pull request to move at that same pace. Teams still choose where Ship runs and which changes need a person.

## Review, fix, then decide

Ship is three parts working together. Code Review is already generally available. It inspects a pull request, adversarially checks its own findings, categorizes them, and posts them on the PR. Admins can set the review depth per repository: Quick, Standard, or Deep. On the Claude Code team, where Claude's review is one layer in a broader process, Anthropic says merged PRs more than doubled from June to September, and the share that was reverted fell by more than 40%. Those are the company's internal figures, not an independent audit.

PR Steward and Claude Approvals are in beta. Steward is designed not to approve or merge. It steps in on failing CI, merge conflicts, and review comments from Code Review, other tools, or teammates. After every push, it comments on what it changed and how to undo it. A developer can steer it with `@claude` or tell it to stand down with `@claude stop`.

Approvals follows a policy file the team keeps in the repository. Anthropic describes it as a smarter CODEOWNERS file: Claude can approve routine changes on its own if the policy allows that, and it can require a person for specific cases. For most customers, the company recommends starting in observe-only mode before you make Claude Approvals a required check in branch protection.

Developers can try this on their own PRs with a new `/ship` command in Claude Code. Claude pushes the change, opens the PR, reviews it, and works through feedback and failing checks. What can actually merge still depends on the developer's permissions and the repository's branch rules. An admin can also turn Ship on for a whole repository, set the review level and a spend limit, and skip the need for each person to run `/ship`. Anthropic says `/ship` is rolling out in Claude Code and the desktop app.

## The limits that matter

Usage is billed on tokens, so turning Ship on can raise an organization's bill. The cost depends on the number and size of pull requests, the review level, how often reviews run, and how much work Steward does. Admins can set spend limits for Code Review and PR Steward. Approvals has no base charge, but classifiers in a policy are billed on the tokens they use, and a policy that relies on Claude's review triggers a billed Code Review, even in observe mode. Running `/ship` counts as regular Claude Code usage.

Ship is not available to organizations with Zero Data Retention, a HIPAA configuration, or customer-managed encryption keys. Anthropic also says eligible Enterprise organizations can claim at least $10,000 in Claude Ship credits, to be used within 30 days of claiming, if they claim by Jan. 15, 2027. The company's terms apply.

If your team already builds with Claude, Cursor, or another coding agent, the useful move is not to hand every merge to a model. It is to write down which changes can pass automatically, which still need a person, and to test that policy on one repository in observe mode first.

If an agent is already writing the code, but sign-in, payments, or the deploy still need a careful pass before launch, we help get those sites and apps over the last mile. You can start on our [services page](https://inqreon.com/en/).
