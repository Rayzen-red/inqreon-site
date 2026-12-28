---
title: "Fix a Lovable custom domain that's stuck or shows the wrong site"
slug: "fix-lovable-custom-domain-not-working"
date: 2026-12-28
lang: en
description: "How to fix a Lovable custom domain that won't connect, opens your old website, or fails to get an SSL certificate, using Lovable's current documentation."
image: "/images/news/fix-lovable-custom-domain-not-working.webp"
imageAlt: "A bright yellow road bridge with one missing middle section, where a glowing orange segment is being lowered into place above a vivid blue canyon."
sources:
  - title: "Lovable Docs: Connect a domain from another provider"
    url: "https://docs.lovable.dev/features/custom-domain-connect"
  - title: "Lovable Docs: Set up a custom domain"
    url: "https://docs.lovable.dev/features/custom-domain"
translationKey: "fix-lovable-custom-domain-not-working"
tags:
  - news
  - lovable
  - domains
cta: fix
draft: false
---

Your Lovable app works at its `lovable.app` address, but your own domain won't finish connecting, or it still opens the website you used to have. Start in **More → Domains** and read the status under the domain. That message usually tells you whether Lovable can't find your DNS records, is waiting for changes to spread, or is having trouble issuing an HTTPS certificate.

This guide covers a domain you bought elsewhere, such as from Namecheap or GoDaddy, and connected to Lovable. Custom domains are available on paid Lovable plans, according to [Lovable's domain documentation](https://docs.lovable.dev/features/custom-domain).

## Read the domain status first

Lovable shows a progress line while it sets up a domain. Each stage calls for a different response:

- **Preparing**: Lovable is getting the connection ready.
- **Looking for your DNS records**: Lovable hasn't found the records it expects. Check them at your DNS provider.
- **DNS records found, waiting for them to take effect**: Lovable found the records, and other networks are still catching up. Give it time.
- **Finishing up**: Lovable is completing its checks and issuing the SSL certificate that enables HTTPS.
- **Active**: the connection is ready.

[Lovable says](https://docs.lovable.dev/features/custom-domain-connect) DNS changes can take up to 72 hours to propagate, although most updates go live within a few hours. If you added the records ten minutes ago, waiting is reasonable. If the domain has been stuck much longer, or you see a warning, work through the checks below.

You can also ask Lovable in the project chat about the domain. According to the documentation, it will report the domain's state, how long it has been there, which DNS records it expects and can see, and whether the project is published.

## Make sure you're editing DNS in the right place

The company where you bought a domain isn't always the company that manages its DNS. That depends on the domain's nameservers. If you bought your domain at one registrar but pointed its nameservers to Cloudflare, for example, you need to change the records in Cloudflare. Edits made at the registrar won't do anything.

Workspace admins and owners can check this in **Workspace settings → Build → Domains**. Open the domain and expand **Advanced → DNS records**. A read-only list means you manage the records at another provider. An **Add record** button means Lovable maintains them itself. In that second case, Lovable says you don't need to change any records: choose **Check again** from the domain's three-dot menu, and contact Lovable Support if the status stays the same.

## Compare every record with Lovable's instructions

In **More → Domains**, open the three-dot menu next to the domain and select **Setup instructions**. You may also see a **Set up DNS** button below the domain. Copy the records from there rather than from an old tutorial or a forum post. Lovable can move custom domains to new server addresses, and when it does, it shows a notice asking you to update your DNS.

For a standard connection, Lovable provides:

- an `A` record, which points the domain to an IP address;
- sometimes an `AAAA` record, which does the same for IPv6;
- a verification `TXT` record. For a root domain, its host is `_lovable`; for a subdomain such as `blog`, it's `_lovable.blog`. The value starts with `lovable_verify=`.

Add every record shown, including the full `TXT` value. If you connected both the root domain and `www`, each address has its own records.

The host field is a common place to get tripped up, because DNS providers expect different formats. Lovable notes that, depending on the provider, the root domain may need `@`, a blank host, or the full domain name. Amazon Route 53, for instance, requires the host to be blank or set to the domain name.

If the setup window itself fails with **Domain Service Error**, none of your DNS records have changed. Lovable attributes this error to script-blocking extensions, networks that filter third-party scripts, or a slow connection. You can allow scripts for Lovable, try another browser, or skip the window and add the records manually through **Setup instructions**.

## Remove leftovers from your previous website

If your domain opens your old site, or some visitors see the old version, look for extra records. Lovable warns that an additional `A` or `AAAA` record can send visitors to the wrong place even when the domain is marked **Active**. Some DNS providers automatically add an `AAAA` record to a new domain, and devices that prefer IPv6 may follow that record instead.

Compare the public records with what Lovable expects. Lovable suggests using a lookup tool such as dnschecker.org and checking both `A` and `AAAA`. Then, at your DNS provider, keep every record Lovable provided for that hostname and remove any other `A`, `AAAA`, or `CNAME` record for the same name.

Be selective here. Leave unrelated records alone, especially `MX` records, which handle your email. Keep an `AAAA` record if Lovable itself gave it to you. If you can't find the expected records, Lovable advises contacting its support team before changing DNS.

## Check Cloudflare and other proxies

For a standard connection, Lovable asks you to disable proxying while setup completes. If you see Cloudflare error 1001 or 1003, the error comes from Cloudflare's proxy. Lovable's fix is to open your Cloudflare DNS settings and switch the records for that domain from **Proxied** (orange cloud) to **DNS only** (gray cloud). Wait a few minutes and try again.

You can still put your app behind Cloudflare or another CDN on purpose. Lovable has a separate proxy mode for that, which you choose when connecting the domain under **Advanced → Uses Cloudflare or similar proxy**. In that mode, the domain uses `CNAME` records pointing to your project's `lovable.app` address. Lovable may also ask for a verification `TXT` record whose name starts with `_cf-custom-hostname`.

Proxy mode has one catch: Lovable can't see the `CNAME` behind your proxy, so an **Active** status doesn't confirm that this record is correct. Open the site yourself to check.

## Fix an SSL certificate stuck at Finishing up

Lovable issues and installs the SSL certificate automatically. You don't need to buy or upload one from your registrar, and Lovable's hosting won't use a certificate from your registrar.

If the domain stays at **Finishing up**, look for `CAA` records in your DNS. These records specify which certificate authorities are allowed to issue certificates for your domain. If you have none, this section doesn't apply to you. If you do have them, Lovable recommends allowing all three authorities it uses:

- Google Trust Services: `0 issue "pki.goog"`
- Let's Encrypt: `0 issue "letsencrypt.org"`
- SSL.com: `0 issue "ssl.com"`

A subdomain without its own `CAA` records inherits them from the parent domain. Check the parent domain too. If you can't edit the parent's records, add the appropriate `CAA` records to the subdomain you're connecting.

After correcting DNS, select **Check again** in the domain's three-dot menu. Lovable says to contact its support if the certificate still hasn't been issued after 72 hours.

## The domain is Active, but visitors don't see the app

Connecting a domain doesn't publish your project. You can set up a domain before publishing, but it won't show any content until you publish the app. Publish the project, then open the domain in a private browser window. Lovable also suggests clearing the browser cache when a domain doesn't appear to be live.

If the address redirects to a different one, check which domain is primary. When a project has a primary domain, Lovable redirects its other connected domains and its `lovable.app` address to that primary one. To change it, open the three-dot menu next to the domain you want and select **Set as primary**.

Lovable lists removing and re-adding the domain as another troubleshooting step for a domain that never becomes live. Save that for after you've checked the records, since reconnecting won't correct a wrong DNS entry at your provider.

Before you share the new address, open both the root domain and `www`, confirm that the browser shows a secure connection, and try signing in if your app has user accounts. Once everything loads on the right domain, Lovable recommends running an SEO review and verifying the domain in Google Search Console.

If your Lovable site still won't open on your domain and you'd rather have help sorting out DNS and launch settings, you can reach us through [Inqreon](https://inqreon.com/en/).
