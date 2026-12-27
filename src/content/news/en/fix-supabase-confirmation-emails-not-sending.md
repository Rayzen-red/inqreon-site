---
title: "Fix Supabase confirmation emails not sending in AI apps"
slug: "fix-supabase-confirmation-emails-not-sending"
date: 2026-12-27
lang: en
description: "Why signup and password reset emails fail in Lovable, Bolt, and Cursor apps using Supabase, and how to set up custom SMTP or Lovable's own email sender."
image: "/images/news/fix-supabase-confirmation-emails-not-sending.webp"
imageAlt: "A glowing orange envelope bursting out of a narrow glass bottleneck toward a row of open colorful mailboxes, cinematic turquoise and orange light."
sources:
  - title: "Supabase Docs: Send emails with custom SMTP"
    url: "https://supabase.com/docs/guides/auth/auth-smtp"
  - title: "Supabase Docs: Auth rate limits"
    url: "https://supabase.com/docs/guides/auth/rate-limits"
  - title: "Resend Docs: Send emails using Supabase with SMTP"
    url: "https://resend.com/docs/send-with-supabase-smtp"
  - title: "Lovable Docs: Add email authentication to your app"
    url: "https://docs.lovable.dev/features/email-auth"
  - title: "Lovable Docs: Send branded emails from your own domain"
    url: "https://docs.lovable.dev/features/custom-emails"
translationKey: "fix-supabase-confirmation-emails-not-sending"
tags:
  - news
  - supabase
  - auth
cta: fix
draft: false
---

Your app sends a confirmation email to you, but a new user signs up and nothing arrives. Or the signup form shows `Email address not authorized` or `over_email_send_rate_limit`. In apps built with Lovable, Bolt, or Cursor on your own Supabase project, the usual cause is Supabase's built-in email sender, which is meant for testing. Connect your own email provider before you invite real users.

## Find out which service sends your emails

First, check where your app manages user accounts. In [Lovable's documentation](https://docs.lovable.dev/features/email-auth), projects connected to your own Supabase project manage authentication in Supabase. If Lovable itself handles your users, Lovable sends the emails, and you should skip to the Lovable section below.

If you're unsure, ask your builder: "Does this app use my own Supabase project or the built-in backend for user authentication?" Don't paste passwords or API keys into that chat.

Then try to reproduce the problem once and note the exact error. You can also look at the failed request in your browser's developer tools, under the Network tab.

- `Email address not authorized`: the recipient isn't a member of your Supabase organization, and the project is still using the default sender.
- `over_email_send_rate_limit`: the project or the user hit an email sending limit.
- No error, but no email: check the spam folder, then check whether the message was sent through a custom provider.

## Why the default Supabase sender stops working

[Supabase](https://supabase.com/docs/guides/auth/auth-smtp) provides a default SMTP server so you can try out authentication and email templates. SMTP is the standard protocol for sending email. Without a custom server, Supabase Auth only delivers messages to members of the project's team, which you manage in the organization's Team settings.

The same page lists a current limit of 2 messages per hour. That's the limit on every Supabase plan, so upgrading won't fix it. Supabase also says the default limit can change without notice and that the service has no delivery guarantee. These restrictions cover signup confirmations, magic links, one-time codes, invitations, and other authentication emails.

## Connect a custom SMTP provider

You can use any email service that supports SMTP. Supabase lists Resend, Amazon SES, Postmark, Twilio SendGrid, ZeptoMail, and Brevo. Custom SMTP and the alternative Send Email hook are both available on Supabase's Free plan.

Here's the setup with Resend, following [Resend's official guide](https://resend.com/docs/send-with-supabase-smtp):

1. Create a Resend account, add and verify a domain you own, and create an API key. Resend requires both a verified domain and an API key.
2. Open your project in Supabase. Go to **Authentication**, then **Email** under Notifications, and open **SMTP Settings**.
3. Enter a sender email and sender name. Use an address on the domain you verified, such as `no-reply@auth.yourdomain.com`.
4. Enter the SMTP details from Resend: host `smtp.resend.com`, port `465`, username `resend`. The password is your Resend API key.
5. Save the settings.

Keep that key in the Supabase settings. It doesn't belong in your frontend code or in a prompt.

If you choose Amazon SES instead, Supabase notes two extra details. New SES accounts start in a sandbox and can only send to verified addresses and domains until that changes. SES also uses separate SMTP credentials, generated for the same region as its SMTP endpoint.

## Check the limits after saving

When you enable custom SMTP in the Supabase Dashboard, the email rate limit changes to 30 messages per hour, according to Supabase. If you configure it through the Management API, the limit stays at 2 per hour until you change `rate_limit_email_sent` yourself. Raise the limit only as far as your email provider allows.

There's also a per-user timer. The [Supabase rate limits page](https://supabase.com/docs/guides/auth/rate-limits) says a user normally has to wait 60 seconds before requesting another confirmation email, magic link, or password reset. Clicking "resend" repeatedly won't help. With custom SMTP, you can adjust this interval through **Minimum interval per user**.

Other limits apply to the number of requests from one IP address. If your form still returns a rate limit error after you set up SMTP, check the exact error code to see which limit you reached.

## If emails arrive in spam or still don't show up

Supabase recommends setting up SPF, DKIM, and DMARC records with your email provider. These DNS records let receiving mail servers verify that your messages really come from your domain.

Keep authentication emails separate from marketing emails, ideally on different subdomains such as `auth.yourdomain.com` and `marketing.yourdomain.com`. A short subject line and a plain message with few links also help. Leave promotional content out of password resets and confirmation emails.

If you see a burst of unexpected signups, bots may be abusing the form. Supabase recommends CAPTCHA as the most effective protection against this. Don't turn off email confirmation to make the errors go away: Supabase warns that doing so can let an attacker register an account under someone else's address.

## If Lovable sends the emails for you

Lovable advises starting with the user's spam folder, because emails from new domains often land there. For classic user accounts, you can find the hourly limit under **More → Users → Settings → Email → Advanced**. Lovable says that until you set up custom emails, messages go through a shared sender with its own strict limit. Raising the project limit won't deliver more messages in that case.

To send from your own domain, open **More → Emails** and select **Enable**, as described in [Lovable's custom email guide](https://docs.lovable.dev/features/custom-emails). You'll need a paid plan, a domain whose DNS you can manage, and workspace admin or owner access. Lovable walks you through the DNS records and starts sending from that domain after verification. Only domains marked **Active** can send.

One more detail from Lovable: if a classic account is stuck unconfirmed, signing in again doesn't resend the confirmation. The user needs to sign up again with the same email address.

## Test the whole flow before launch

Open the published app in a private browser window and register with an email address that isn't part of your team. Confirm the account, then request a password reset. If both messages reach the inbox and their links open your live site, new users can get through the same door.

If signup or password recovery still fails in your AI-built app, you can tell us what's happening at [Inqreon](https://inqreon.com/en/), and we'll help you fix it.
