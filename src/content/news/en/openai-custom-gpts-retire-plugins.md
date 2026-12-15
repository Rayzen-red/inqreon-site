---
title: "OpenAI retires custom GPTs on Dec. 11 and points users to plugins"
slug: "openai-custom-gpts-retire-plugins"
date: 2026-12-11
lang: en
description: "Custom GPTs retire on Dec. 11 at 10 AM Pacific. Instructions and files can move to plugins, but custom actions do not, and links to unmigrated GPTs show Not Found."
image: "/images/news/openai-custom-gpts-retired.webp"
imageAlt: "A long row of small wooden toy robots on shelves whose lights switch off one by one, with one bright modular plug-in block glowing at the end."
sources:
  - title: "Custom GPT retirement and migration FAQ (OpenAI Help Center)"
    url: "https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq"
translationKey: "openai-custom-gpts-retired"
tags:
  - news
  - openai
  - chatgpt
cta: scan
draft: false
---

Custom GPTs are being retired across all ChatGPT plans. OpenAI's [help center](https://help.openai.com/en/articles/20001519-custom-gpt-retirement-and-migration-faq) gives the standard retirement time as Dec. 11, 2026, at 10 AM Pacific (18:00 UTC), and says the date for your own account or workspace is the one that applies. If you or your customers rely on a GPT, check what happens next.

## What OpenAI says will happen

After a GPT's retirement date, it disappears from the sidebar. Links to GPTs that were not migrated show "Not Found," while links to migrated ones open the plugin details only for people who have access to the plugin. Old conversations stay in chat history, and you do not need to do anything to keep them. Voice with custom GPTs ended on Dec. 11 for everyone, even in workspaces with a later date.

Some customers get more time. FedRAMP workspaces and affected Enterprise workspaces with an approved deferral retire on Feb. 28, 2027, and Enterprise admins can migrate through the ChatGPT Admin plugin until that date. For everyone else, the FAQ says migration in the ChatGPT interface is limited to deferred customers after Dec. 11.

## What moves, and what does not

A GPT's replacement is a plugin, which bundles reusable instructions, reference files and connected apps. During migration, per the FAQ:

- the GPT's instructions become a skill in the new plugin;
- connected apps are added to the plugin as apps;
- knowledge files are copied in as reference files;
- the GPT's selected model does not carry over;
- drafts and unpublished edits do not transfer, because migration uses the latest published version.

The biggest catch is custom actions. They do not transfer, and anything that depended on them will not work in the plugin until you set up a replacement. OpenAI says rebuilding such a connection may need a custom MCP server and some technical setup, and warns not to assume a rebuilt integration has every capability of the original. The new plugin starts private and is not installed or shared automatically. OpenAI also suggests a project instead of a plugin for ongoing work like writing, research or planning, though a project does not carry over actions or sharing settings.

## A quick check for site owners

If your website, newsletter, help center or app links to a custom GPT, that link is now likely to say "Not Found." Search your pages for chatgpt.com/g/ links, decide what each one should point to instead, and test it. If a GPT was your product's only front end, this is a good moment to ask whether that feature should live on your own site.

If a site or app built with Lovable, Bolt, Cursor or v0 leaned on a GPT and needs a proper replacement, we can help you rebuild it on infrastructure you control. You can start on our [services page](https://inqreon.com/en/).
