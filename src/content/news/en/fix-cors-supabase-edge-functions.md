---
title: "Fix CORS errors in Supabase Edge Functions for AI-built apps"
slug: "fix-cors-supabase-edge-functions"
date: 2026-12-31
lang: en
description: "See why your Lovable, Bolt, or Cursor app gets a CORS error from a Supabase Edge Function, and how to fix headers, failed requests, and deployments."
image: "/images/news/fix-cors-supabase-edge-functions.webp"
imageAlt: "A glowing orange parcel passing through a bright blue raised drawbridge between two colorful floating islands."
sources:
  - title: "Supabase: CORS support for Edge Functions"
    url: "https://supabase.com/docs/guides/functions/cors"
  - title: "Supabase: Unable to call Edge Function"
    url: "https://supabase.com/kb/troubleshooting/unable-to-call-edge-function"
  - title: "MDN: Cross-Origin Resource Sharing (CORS)"
    url: "https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS"
  - title: "Supabase: Edge Functions error codes"
    url: "https://supabase.com/docs/guides/functions/error-codes"
  - title: "Supabase: Deploy Edge Functions to production"
    url: "https://supabase.com/docs/guides/functions/deploy"
  - title: "Lovable: Supabase integration"
    url: "https://docs.lovable.dev/integrations/supabase"
translationKey: "fix-cors-supabase-edge-functions"
tags:
  - news
  - supabase
  - cors
cta: fix
draft: false
---

Your app calls a Supabase Edge Function to send an email or run an AI feature, and the browser console reports that the request was blocked by CORS policy. The function may work when you test it from a server or a command-line tool, which makes the error confusing. In most cases documented by Supabase, the function isn't returning the right CORS headers, isn't answering the browser's preliminary request, or is failing for another reason that you need to check in its logs.

## Why the browser blocks the request

An origin is the combination of a website's scheme, domain, and port. Your app on your own domain and your Supabase function at a different address are different origins. As [MDN explains](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), browsers stop a web page from reading a response from another origin unless that server explicitly allows it.

Before sending certain requests, the browser sends a preliminary request with the `OPTIONS` method. This is called a preflight. It asks which methods and headers the server accepts. Supabase's client library sends headers such as `authorization`, `apikey`, and `x-client-info`, so a browser call to an Edge Function needs CORS support on the server side.

That's why changing the button or the fetch call in your frontend rarely helps. The permission comes from the function that receives the request.

## Find out what actually failed

Open your browser's developer tools, go to the Network tab, and repeat the action that fails. Look for the request to your function URL, which for a deployed Supabase function looks like `https://YOUR_PROJECT_ID.supabase.co/functions/v1/your-function-name`. Check the function name and project ID. The full console message also tells you whether a header is missing or whether a particular request header isn't allowed.

Then open the Supabase dashboard and look at the function itself. Supabase's [troubleshooting guide](https://supabase.com/kb/troubleshooting/unable-to-call-edge-function) describes two useful views under Functions and the name of your function:

- **Invocations** shows the request and response for each execution.
- **Logs** shows platform events, including deployments and errors.

Supabase recommends checking these logs along with the CORS configuration and authentication. If you connected your own Supabase project to Lovable, [Lovable's docs](https://docs.lovable.dev/integrations/supabase) say it reads failed function logs and shows the error in the project chat. You can still open the same logs in Supabase under Edge Functions.

If there's no deployed function, or the URL points to the wrong project, adding headers won't solve it. Supabase lists an undeployed function and an incorrect URL among the common causes of network errors.

## Add CORS headers to the function

Supabase's current [CORS documentation](https://supabase.com/docs/guides/functions/cors), updated December 16, 2026, offers two approaches.

If the function uses the `withSupabase` wrapper, that wrapper handles CORS and preflight requests automatically. You don't need to add the headers yourself.

If the function handles requests directly and uses `@supabase/supabase-js` version 2.95.0 or later, import `corsHeaders` from the SDK. The following example follows the official documentation, with an error response that doesn't send internal details back to the browser:

```ts
import { corsHeaders } from 'npm:@supabase/supabase-js@^2/cors'

export default {
  fetch: async (req) => {
    if (req.method === 'OPTIONS') {
      return Response.json({ ok: true }, { headers: corsHeaders })
    }

    try {
      const { name } = await req.json()
      return Response.json({ message: `Hello ${name}!` }, { headers: corsHeaders })
    } catch (error) {
      console.error(error)
      return Response.json(
        { error: 'Request failed' },
        { status: 400, headers: corsHeaders }
      )
    }
  },
}
```

Importing the headers keeps the list in sync with the headers the Supabase client sends. Supabase notes that since version 2.112.3, the list includes optional tracing headers. Those tracing headers are sent only if the client explicitly enables trace propagation.

If your project has a shared CORS file and an older version of the library, check that the function actually imports it. For versions before 2.95.0, Supabase documents a manual `cors.ts` file in the `_shared` folder. That file needs to list every header your callers send. Upgrading to the SDK import reduces the chance that the two lists drift apart.

## Check every response, including errors

A function can return CORS headers when everything goes well and omit them when it exits early. For example, it might return a 401 response because the user isn't signed in, or a 400 response because a form field is missing. If that response lacks the headers, the browser reports a CORS problem and hides the underlying message from your app.

Go through each `return` in the function. The official example handles `OPTIONS` first, includes the headers in the successful response, and includes them again in the `catch` block.

Supabase also lists these common CORS causes: a missing `Access-Control-Allow-Origin` header, no handling for `OPTIONS`, and mismatched allowed methods or headers. If you added a custom header to requests from the frontend, make sure the function allows that header too.

Some functions call another service and pass its response straight back. Supabase's [error code documentation](https://supabase.com/docs/guides/functions/error-codes) advises against returning that external response directly. Create a new `Response` instead, and add your own CORS headers to it.

## Deploy the function and retest

Editing the function's code doesn't change a remotely deployed copy until you deploy the function. In Lovable with a connected Supabase project, you can ask the chat to deploy the updated Edge Function. If you work in Bolt or Cursor with the Supabase CLI, the [deployment docs](https://supabase.com/docs/guides/functions/deploy) give this command for a single function:

`supabase functions deploy hello-world`

Replace `hello-world` with your function's name. Publishing only the frontend won't update the backend function.

After deployment, retry from the published website as well as from the preview. Test one successful action and one that should fail, such as submitting an empty form. In the second case, your app should be able to read the error message instead of showing a CORS failure.

## When the error turns out to be authentication

Once CORS is fixed, you may see a more precise error. That's progress. Supabase lists invalid or expired tokens, a missing `Authorization` header, and insufficient permissions as separate authentication problems. Sign out and sign back in to check whether the session expired, and confirm that the app sends the user's token.

Don't disable authentication just to make a CORS message disappear. Supabase reserves disabling JWT verification for cases such as webhooks or public endpoints, and a function that reads private data still needs to know who is calling it.

Keep in mind that CORS controls what browser pages can read. It doesn't replace permission checks inside the function. A wildcard origin, which appears in Supabase's older manual example, also won't work for credentialed browser requests that include cookies. MDN says those responses must name a specific origin.

If the same request is used by your sign-up form, checkout, or AI feature, test that whole user flow before you launch. Check that the action itself completes, too.

If your Lovable, Bolt, or Cursor app still fails when it calls the backend, [Inqreon can help fix it](https://inqreon.com/en/) before you invite users.
