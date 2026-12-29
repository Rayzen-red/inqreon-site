---
title: "How to fix Stripe payments not working in Lovable"
slug: "fix-lovable-stripe-payments-not-working"
date: 2026-12-29
lang: en
description: "Fix Lovable Stripe checkout errors, live mode problems, missing subscriptions, and webhook errors using Lovable's and Stripe's documentation."
image: "/images/news/fix-lovable-stripe-payments-not-working.webp"
imageAlt: "A blank golden coin rolling toward a glowing orange gateway with an open luminous doorway, as a giant wrench tightens the mechanism."
sources:
  - title: "Lovable Docs: Connect your own Stripe account"
    url: "https://docs.lovable.dev/integrations/stripe"
  - title: "Lovable Docs: Add payments to your app"
    url: "https://docs.lovable.dev/features/payments"
  - title: "Stripe Docs: Manage webhook endpoints"
    url: "https://docs.stripe.com/events/manage-webhook-endpoints"
  - title: "Stripe Docs: Activate the customer portal"
    url: "https://docs.stripe.com/customer-management/activate-no-code-customer-portal"
translationKey: "fix-lovable-stripe-payments-not-working"
tags:
  - news
  - lovable
  - stripe
cta: fix
draft: false
---
If Stripe checkout won't open in your Lovable app, or a customer paid and still can't access what they bought, start in the project's **Payments** view. Lovable offers two separate payment setups, and the fix depends on which one you're using. Here's how to tell them apart and work through the most common failures, from a button that does nothing to a subscription that never activates.

## Find out which payment setup your project uses

Open **Payments** from the project's **More** menu. If you connected your own Stripe account, this view shows a **Self-managed Stripe** badge. With [your own Stripe account](https://docs.lovable.dev/integrations/stripe), you supply the API key and manage products, refunds, and webhooks in the Stripe dashboard.

With [built-in payments](https://docs.lovable.dev/features/payments), Lovable creates and manages the Stripe or Paddle account for you, including keys and webhooks. This setup has separate test and live environments: the preview uses test payments, and the published app takes real payments after you go live.

Your own Stripe account works differently. The project uses one key at a time. If that key is a live key, a purchase made in the preview charges a real card. Keep that in mind before you repeat a test.

## When clicking Buy does nothing

With your own Stripe account, Stripe Checkout opens in a new tab, and a popup blocker can prevent that. Allow popups for your app's address and click the button again.

If checkout opens but the payment fails, check that the card matches the mode. Use Stripe's test card with a test key, and use a real card only with a live key. The same applies to built-in payments in preview, where real cards won't work.

If checkout fails with an error message, look at the checkout function's logs:

- On Lovable's built-in backend, open **More → Developer → Logs** and check the function logs.
- On your own Supabase project, open the Supabase dashboard and look under **Edge Functions**.
- In Stripe, go to **Developers → Logs** to see the failed request and Stripe's error message.

Copy the error message into the Lovable project chat and ask it to fix the problem. Send only the error. Lovable warns you never to paste a Stripe key into the chat as a message; keys go into the **Connect Stripe** form or the **Update Stripe secret key** form.

## When Lovable rejects or pauses your Stripe key

If Stripe rejects a key you just submitted to your own integration, Lovable says to check that you copied a restricted API key with enough permissions. Publishable keys, which begin with `pk_`, don't work for this connection.

If the key worked before and Lovable now asks you to update it, the stored key is probably no longer valid. Lovable lists revoking the key or changing its permissions in Stripe as common reasons. Stripe actions stay paused until you submit a working key.

An invalid key message with built-in payments needs a different response. The Payments tab may say **The live API key is invalid** or **The sandbox API key is invalid**. Lovable tells you to contact its support team to restore that connection.

## When payments work in preview but not on the published site

Publishing a site doesn't automatically finish the switch to real payments.

For built-in payments, open the **Payments** tab and go through the go-live checklist. Until every step is complete, live checkout won't work. Some of those steps happen on Stripe's site, including email and business verification. At the end, click **Run check** in Lovable. If the readiness check fails, fix the issues listed in the Payments tab and run it again.

For your own Stripe account, you make the switch yourself. Ask Lovable to update your Stripe key and enter a live key in the form. Then confirm that your products and prices exist in Stripe's live mode. Price IDs are different in test and live mode, so ask Lovable to switch the app to the live price IDs as well.

Don't disconnect payments to solve a mismatch. Disconnecting built-in payments can't be undone, and disconnecting your own Stripe account doesn't cancel existing subscriptions or issue refunds.

## When the customer paid but didn't get access

First, check **Payments → Transactions** to see whether the payment went through.

With your own Stripe account, Lovable matches subscriptions to users by email address. The email the person uses to sign in must match the email on their Stripe customer record. A customer who signs in with one address and pays with another won't be recognized as a subscriber. Compare the two addresses before changing any code.

By default, this integration doesn't use webhooks; the app checks payment and subscription status directly with Stripe. If you asked Lovable to add webhooks, you create the event destination in Stripe yourself under **Developers → Webhooks**, choose the events, and save the signing secret when Lovable asks for it.

Built-in payments rely on webhooks to update subscriptions and unlock features. Lovable creates two webhook endpoints for each environment, test and live. One sends events to your app, and the other lets Lovable monitor delivery. They can look like duplicates, but leave both in place. If your app's endpoint is deleted, customers can still pay successfully while their subscriptions never activate.

If you created an extra endpoint pointing at the same URL as your app's endpoint, that duplicate can cause delivery problems. Lovable says you can remove endpoints you created yourself.

## How to fix webhook signature errors

With built-in payments, an **Invalid webhook signature** error is a reason to check that the webhook handler still exists and that no duplicate endpoint points to the same URL. If every delivery in one environment still fails, ask Lovable to rotate the webhook secret for that environment. Publish the app again right after rotation. Stripe or Paddle events that failed during this period won't be redelivered, so look through the provider dashboard for those payments and update the corresponding orders yourself.

If you manage your own webhook, [Stripe's documentation](https://docs.stripe.com/events/manage-webhook-endpoints) says the most common cause of a signature failure is the wrong endpoint secret. Each dashboard endpoint has its own secret, and the secret used by the Stripe CLI is different. Check that you're using the one for the affected endpoint and that it has no extra whitespace.

The second thing to check is the request body. Signature verification needs the exact body Stripe sent. If your server parses the JSON first and then passes a rebuilt version to the verification function, verification can fail. In Express, Stripe says to register the webhook route before `express.json()`. Keep signature verification turned on while you fix this, since it confirms that the request really came from Stripe.

## When the subscription management button fails

If you're using your own Stripe account, activate the customer portal once in your Stripe dashboard by following [Stripe's portal instructions](https://docs.stripe.com/customer-management/activate-no-code-customer-portal). The portal doesn't work inside Lovable's preview panel. Test it in a separate browser tab or on the published app, and check for a popup blocker if nothing opens.

Once the individual problem is fixed, run through another purchase and confirm that the right features unlock. Lovable also suggests testing cancellations, renewals, plan changes, and failed payments for subscriptions. For your own Stripe account, Lovable's final go-live step is a real purchase on the published app. Check the customer's access after that purchase too, rather than stopping at the success page.

If your Lovable app still loses track of payments or subscriptions, you can ask [Inqreon](https://inqreon.com/en/) to look into the checkout and help get it ready for paying customers.
