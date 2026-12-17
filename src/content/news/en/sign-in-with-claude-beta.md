---
title: "Sign in with Claude is in beta: a new login button for your app"
slug: "sign-in-with-claude-beta"
date: 2026-12-17
lang: en
description: "Anthropic now lets people sign up for apps and plugins with their Claude account. What your app receives, who can't use it yet, and the details to get right."
image: "/images/news/sign-in-with-claude.webp"
imageAlt: "A single glowing orange key floats in a sunlit corridor lined with brightly painted doors that all stand open."
sources:
  - title: "Claude changelog: Sign in to plugins with your Claude account (Dec. 16, 2026)"
    url: "https://claude.com/changelog/sign-in-with-claude-is-now-available"
  - title: "Claude Platform Docs: Let people sign in with Claude"
    url: "https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude"
  - title: "Claude Help Center: Use your Claude account to sign in to other apps"
    url: "https://support.claude.com/en/articles/19079089-use-your-claude-account-to-sign-in-to-other-apps"
  - title: "OpenAI Help Center: Using your ChatGPT plan in other apps and sites"
    url: "https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites"
  - title: "Claude Platform release notes (Dec. 16, 2026)"
    url: "https://platform.claude.com/docs/en/release-notes/overview"
translationKey: "sign-in-with-claude"
tags:
  - news
  - anthropic
  - auth
cta: scan
draft: false
---

Anthropic launched Sign in with Claude in beta on Dec. 16. People on Claude's Free, Pro, Max, Ultra, and Team plans can now create accounts and log in to other apps with their Claude account, and developers can add a "Continue with Claude" button to their own login page. If your users already live in Claude all day, that's one less password between them and your product. It's also one more login flow you have to wire correctly.

## Who already supports it

According to [Anthropic's changelog](https://claude.com/changelog/sign-in-with-claude-is-now-available), 22 companies' plugins support it at launch: Airtable, Apollo, Clerk, Consensus, Descript, Evernote, Harvest, HyperFrames, Lucid, monday.com, Netlify, Runway, Sentry, Supabase, Supermetrics, Vercel, vidIQ, Webflow, Wix, WordPress.com, Zapier, and Zoho. HubSpot and Plaud are listed as coming soon.

The changelog is clear that this is for account creation and login only. Signing in doesn't give the app your Claude plan, credits, or usage.

## What your app actually receives

The mechanics are standard. Per the [developer docs](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude), each sign-in is an OpenID Connect authorization code flow with PKCE, with Anthropic as the identity provider. The user sees Claude's approval page with your app's name and what you're asking for, approves, and your server gets a signed ID token.

That token carries an account identifier unique to your app, plus the user's email and name if you request them. Your app never sees Claude credentials. Anthropic's docs put it plainly: approving the sign-in "doesn't let your app use Claude on the user's behalf or bill them." Billing for Claude usage inside your product is a separate feature called Linked billing.

Getting started is self-serve. Anthropic's platform release notes say you can create a sign-in app in the Claude Console without requesting access. A new app starts in testing with up to 10 test users. To open it to everyone, you publish it and Anthropic reviews it. You need a Claude Console organization on the first-party API to do this.

## Who can't use it yet

The docs flag a few gaps. Some people in Claude Enterprise organizations can't sign in with Claude, even if they originally signed up that way. The in-Claude "Continue with Claude" dialog doesn't show for Enterprise members or on the Claude mobile apps. Anthropic's advice is direct: give every account another way to log in.

The [Help Center](https://support.claude.com/en/articles/19079089-use-your-claude-account-to-sign-in-to-other-apps) adds a user-side wrinkle. If someone deletes their Claude account, Anthropic won't tell your app, and a new Claude account gets a new ID. So your app may see a returning person as a brand-new user.

OpenAI already offers a similar button, with one big difference. According to [OpenAI's Help Center](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites), Sign in with ChatGPT lets Go, Plus, Pro, and Business subscribers choose to use their ChatGPT plan for AI requests in participating apps. Anthropic's beta carries identity only.

## The details worth getting right

Most login bugs in fast-built apps aren't in the provider. They're in the glue code around it. If you add this button, check these points:

1. **Don't poll for the result.** Anthropic warns that if a desktop, mobile, or CLI app waits for the sign-in result, it shouldn't fetch it from your back end by polling. "Someone else could sign in as your user."
2. **Decide how email matching works.** The Help Center says each app decides what happens when a Claude email matches an existing account. Linking accounts just because the emails match is how takeovers happen. Only link on a verified email, and ideally after the user proves they own the existing account.
3. **Validate the ID token on the server.** Check the signature, issuer, audience, and expiry before you trust anything inside it. Don't decode it in the browser and call it done.
4. **Keep a fallback login.** Because some Claude users can't use the button, email or another provider still needs to work.
5. **Remember it's a beta.** The docs say endpoints and behavior can change and it might not suit production use yet.

If you build with Lovable, Bolt, Cursor, or v0, it's tempting to ask the AI to "add Sign in with Claude" and ship whatever comes back. The button will probably appear. Whether the token check, account linking, and fallback are right is a separate question.

If your login flow was generated by an AI builder and you're not sure it holds up, [we can start with a check of the app](https://inqreon.com/en/).
