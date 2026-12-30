---
title: "Fix 404 on page refresh after deploying a Lovable or Bolt app"
slug: "fix-404-on-refresh-lovable-bolt-vercel-netlify"
date: 2026-12-30
lang: en
description: "Your app works from the homepage but shows 404 when you refresh /dashboard? Here's the one-line fix for Vercel, Netlify and Cloudflare Pages, from official docs."
image: "/images/news/fix-404-on-refresh-lovable-bolt-vercel-netlify.webp"
imageAlt: "A glowing doorway floating in a dark void, with a single bright path of light leading every wandering arrow back to one central door."
sources:
  - title: "Vercel Docs: Vite on Vercel (Using Vite to make SPAs)"
    url: "https://vercel.com/docs/frameworks/frontend/vite"
  - title: "Netlify Docs: Rewrites and proxies"
    url: "https://docs.netlify.com/manage/routing/redirects/rewrites-proxies/"
  - title: "Netlify: Deploy your Lovable app to Netlify"
    url: "https://www.netlify.com/knowledge-base/deploy-your-lovable-app-to-netlify/"
  - title: "Cloudflare Docs: Serving Pages"
    url: "https://developers.cloudflare.com/pages/configuration/serving-pages/"
  - title: "Lovable Docs: Deployment, hosting, and ownership"
    url: "https://docs.lovable.dev/tips-tricks/deployment-hosting-ownership"
translationKey: "fix-404-on-refresh-lovable-bolt-vercel-netlify"
tags:
  - news
  - lovable
  - deployment
cta: fix
draft: false
---
You moved your Lovable or Bolt app to Vercel or Netlify, the homepage loads, the menu works, and then you refresh `/dashboard` and get a 404. Or a customer opens a link you shared and lands on an error page. The app isn't broken. The host just doesn't know your routes exist, and one small config file fixes it.

## Why the 404 only shows up on refresh

Many apps built in Lovable and Bolt are React + Vite single-page apps. The build produces one `index.html` plus JavaScript files, and the router inside the browser decides what to show for `/dashboard` or `/settings`. Clicking a link inside the app never asks the server for a new page, so everything works.

A refresh or a direct visit is different. The browser asks the host for `/dashboard`, the host looks for a file with that name, finds nothing, and returns 404. [Netlify's guide for Lovable apps](https://www.netlify.com/knowledge-base/deploy-your-lovable-app-to-netlify/) describes exactly this: without a fallback rule, refreshing a route returns a 404. The fix is to tell the host to serve `index.html` for any path that isn't a real file and let the router take over.

Before you change anything, check what kind of project you have. If the repository has a `vite.config` file and a single `index.html`, the steps below apply. [Lovable's hosting docs](https://docs.lovable.dev/tips-tricks/deployment-hosting-ownership) note that newer TanStack Start apps run server code and need a host that runs that server part, so follow TanStack Start's hosting guide for those instead.

## Vercel: add vercel.json

[Vercel's Vite docs](https://vercel.com/docs/frameworks/frontend/vite) say deep linking in a Vite SPA won't work out of the box. Create `vercel.json` in the root of the repository, next to `package.json`:

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

Commit it and redeploy. If your `vercel.json` already sets `cleanUrls` to `true`, Vercel says to drop the file extension, so the destination becomes `/` instead of `/index.html`.

## Netlify: add a _redirects file

Create a file named `_redirects` with no extension inside the `public/` folder. Vite copies it into the build output. Put one line in it:

```
/* /index.html 200
```

The `200` matters. According to [Netlify's rewrite docs](https://docs.netlify.com/manage/routing/redirects/rewrites-proxies/), it serves `index.html` without changing the URL, so the address bar still says `/dashboard`. A `301` or `302` would bounce every visitor to the homepage. If you have other redirect rules, Netlify suggests putting this one last. Real files such as images still load, because Netlify doesn't rewrite paths that exist unless you add `!` to force it.

## Cloudflare Pages: remove a stray 404.html

Cloudflare Pages already falls back to `index.html` when it can't find a file. Its [docs](https://developers.cloudflare.com/pages/configuration/serving-pages/) explain the catch: a `404.html` at the top level of your build output turns that fallback off. If you get 404s on refresh there, look for a `404.html` in `public/` or in the build folder and remove it or move it into a subfolder.

## Check the fix properly

After the deploy, open a deep link in a private window, refresh a few inner pages, and test any link you send in emails, such as password reset or invite links. If sign-in still bounces you to the wrong place, the 404 is fixed and you're looking at a different issue: Netlify's Lovable guide reminds you to add the new domain to your Supabase site URL and redirect URLs after a move.

If your app still breaks after leaving Lovable or Bolt, whether it's routes, sign-in, or environment variables, [Inqreon can fix the deployment](https://inqreon.com/en/) and get it ready for real users.
