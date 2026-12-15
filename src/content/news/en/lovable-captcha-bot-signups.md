---
title: "Lovable adds CAPTCHA to stop bot sign-ups and logins"
slug: "lovable-captcha-bot-signups"
date: 2026-12-08
lang: en
description: "Lovable apps on the built-in backend can now use hCaptcha or Cloudflare Turnstile at sign-up and login. Switch it on in the wrong order and real users get locked out."
image: "/images/news/lovable-captcha.webp"
imageAlt: "A velvet rope and a golden turnstile guard the door of a glowing app-shaped building while identical paper robots are turned away."
sources:
  - title: "Block bot sign-ups and sign-ins with CAPTCHA (Lovable docs)"
    url: "https://docs.lovable.dev/features/captcha"
  - title: "Lovable changelog, Dec. 7"
    url: "https://docs.lovable.dev/changelog"
translationKey: "lovable-captcha"
tags:
  - news
  - lovable
  - security
cta: scan
draft: false
---

On Dec. 7, Lovable added a CAPTCHA setting for apps that use its built-in backend. You pick hCaptcha or Cloudflare Turnstile, and your backend starts rejecting sign-ups and logins that did not pass the check. If your app has a public sign-up form, this is worth ten minutes this week.

## What it covers

According to [Lovable's docs](https://docs.lovable.dev/features/captcha), the check applies to sign-up (including anonymous sign-in), email or phone sign-in by password, one-time code or magic link, resending a confirmation email or code, password reset, and SAML SSO. It does not apply to sign-in with Google, Apple, Microsoft, Lovable or OIDC. Google reCAPTCHA is not supported. If your app runs on your own Supabase project, the setting does not apply: you enable CAPTCHA in the Supabase dashboard instead.

The docs make one point that is easy to miss. A check on the page alone does not stop bots, because a bot can send requests straight to your backend. The Lovable setting makes the backend reject unchecked requests too.

## The order matters

There are two keys. The site key goes to Lovable in the project chat, so the app can show the check. The secret key goes into the CAPTCHA setting (More, Users, Settings, Advanced) and never into the chat. Saving it as a project secret does not turn CAPTCHA on.

The docs lay out the sequence:

1. List every domain your app opens on in the provider's dashboard: preview, published address and each custom domain.
2. Ask Lovable to add the check to every sign-up, login and password reset form, giving it your provider and site key.
3. Publish the app.
4. Only then enable the CAPTCHA setting with your secret key.
5. Test sign-up, sign-in and password reset on the published app and on each custom domain.

Skip step 3 and switch the setting on first, and your backend rejects real users too, because the app does not send a check yet. The docs also warn against provider test keys, which fail on the backend, and note that switching providers later breaks requests until the app and the setting match.

## What it does not fix

CAPTCHA slows spam and password guessing. It does not replace row-level security or sensible permissions, and Google or Apple sign-in bypasses it. If you have a contact form, you have to ask Lovable separately to add a check there.

If you want a second pair of eyes on sign-in, forms and database permissions before real users arrive, we do that for sites built with Lovable, Bolt, Cursor and v0. You can start on our [services page](https://inqreon.com/en/).
