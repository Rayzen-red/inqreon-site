---
title: "Fix Google OAuth redirect_uri_mismatch in Lovable, Bolt & Cursor"
slug: "fix-google-oauth-redirect-uri-mismatch-ai-apps"
date: 2026-12-26
lang: en
description: "Fix Google Error 400 redirect_uri_mismatch and localhost login redirect loops in Lovable, Bolt, and Cursor apps using Supabase Auth and custom domains."
image: "/images/news/fix-google-oauth-redirect-uri-mismatch-ai-apps.webp"
imageAlt: "Two dark glass archways connected by an emerald-and-gold fiber-optic bridge, while a broken crimson light loop fades on the left and a clean beam locks into the right archway."
sources:
  - title: "Supabase Docs: Redirect URLs"
    url: "https://supabase.com/docs/guides/auth/redirect-urls"
  - title: "Supabase Docs: Sign in with Google"
    url: "https://supabase.com/docs/guides/auth/social-login/auth-google"
  - title: "Supabase Knowledge Base: Why am I redirected to the wrong URL with redirectTo?"
    url: "https://supabase.com/docs/guides/troubleshooting/why-am-i-being-redirected-to-the-wrong-url-when-using-auth-redirectto-option-_vqIeO"
translationKey: "fix-google-oauth-redirect-uri-mismatch-ai-apps"
tags:
  - news
  - supabase
  - auth
cta: fix
draft: false
---

Everything worked in your preview window, you connected your custom domain, clicked "Sign in with Google," and got slammed with **Error 400: `redirect_uri_mismatch`** — or Google accepted your login and bounced you straight back to `http://localhost:3000`.

This is one of the most common launch blockers in apps built with Lovable, Bolt, Cursor, and v0 using Supabase Auth. The fix takes five minutes once you see that Google Sign-In actually involves **two separate redirects**, not one.

## Why it breaks: the two-hop login flow

When a user clicks your Google sign-in button in a Supabase-backed app, the browser makes two hops:

1. **Google → Supabase:** Google authenticates the user and sends them back to your **Supabase callback URL** (`https://<project-ref>.supabase.co/auth/v1/callback`, or your Supabase custom auth domain).
2. **Supabase → Your App:** Supabase verifies the token and redirects the user to your **application URL** (controlled by `redirectTo`, your **Redirect URLs** allow list, and your **Site URL**).

Most AI-generated guides and prompts mix these two hops up. Putting your website domain in Google Cloud's redirect URI field triggers `redirect_uri_mismatch`. Forgetting to update Supabase's Site URL sends users to `localhost:3000`.

## Step 1: Fix Error 400 `redirect_uri_mismatch` in Google Cloud

Open the **Google Auth Platform** console (under your OAuth 2.0 Web Client ID):

1. Under **Authorized JavaScript origins**, add your site's root origin — for example `https://yourdomain.com` (no trailing path like `/app`). Keep `http://localhost:<port>` only while developing locally, and remove it for production.
2. Under **Authorized redirect URIs**, paste the exact callback URL from your Supabase Dashboard (**Authentication → Sign In / Providers → Google**). It looks like: `https://<your-project-ref>.supabase.co/auth/v1/callback`
3. Double-check for common typos: an extra trailing slash, `http://` instead of `https://`, or pasting your frontend URL instead of Supabase's callback URL will all trigger `redirect_uri_mismatch`.
4. Under **Data Access (Scopes)**, Supabase requires `openid` (added manually), plus `.../auth/userinfo.email` and `.../auth/userinfo.profile`.

## Step 2: Fix redirects back to `localhost:3000` in Supabase

If Google accepts the login but lands you on `localhost:3000` (or the wrong page), the problem is in **Supabase → Authentication → URL Configuration**:

1. **Change Site URL** from `http://localhost:3000` to your live production domain (for example, `https://yourdomain.com`). According to Supabase's documentation, Site URL is the fallback whenever `redirectTo` is missing or not on the allow list — and it also governs email confirmations and password resets.
2. **Add your production URLs to Redirect URLs.** If your code passes a `redirectTo` option (such as `https://yourdomain.com/dashboard` or `https://yourdomain.com/auth/callback`), that exact URL must match an entry in the Redirect URLs allow list.
3. **Handle preview deployments safely.** Supabase supports wildcards for Netlify and Vercel preview URLs: `*` matches characters without `.` or `/`, while `**` matches across slashes (for example, `https://*-yourteam.vercel.app/**`). For your live production domain, Supabase recommends listing the exact redirect URL rather than a broad wildcard.

## Step 3: Check your frontend `redirectTo` code

In Lovable, Bolt, and Cursor projects, AI agents often hardcode `http://localhost:3000` inside `signInWithOAuth`. Make sure your client code builds the redirect dynamically:

```ts
await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: {
    redirectTo: `${window.location.origin}/auth/callback`,
  },
})
```

Then confirm both `https://yourdomain.com/auth/callback` and `https://www.yourdomain.com/auth/callback` (if you serve both `www` and apex) are listed in Supabase Redirect URLs.

## Quick launch checklist

- Google Authorized Redirect URI = Supabase's `/auth/v1/callback` URL, never your frontend URL.
- Supabase Site URL = your live `https://` production domain, not `localhost`.
- Every `redirectTo` path (including `www` vs non-`www`) is explicitly allowed in Supabase URL Configuration.
- Optional polish: set up a custom Supabase auth domain (`auth.yourdomain.com`) and verify your brand in Google Auth Platform so users see your brand instead of `<project-ref>.supabase.co` on the consent screen.

Still stuck in an auth loop, broken session cookies, or a half-finished deployment from Lovable, Bolt, Cursor, or v0? Our team fixes AI-built apps and takes them cleanly to production — you can tell us what broke at [inqreon.com/en/](https://inqreon.com/en/).
