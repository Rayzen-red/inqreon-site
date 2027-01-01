---
title: "How to restore a paused Supabase project for your AI app"
slug: "restore-paused-supabase-project"
date: 2027-01-01
lang: en
description: "If your Lovable, Bolt, or Cursor app stopped loading data because Supabase paused its project, here's how to bring the database back."
image: "/images/news/restore-paused-supabase-project.webp"
imageAlt: "Golden sunlight passes through a giant hourglass in a frozen blue library, melting the ice into turquoise water and green plants."
sources:
  - title: "Supabase: Project Pausing"
    url: "https://supabase.com/docs/guides/platform/free-project-pausing"
  - title: "Supabase: How to restore a project paused for more than 1 year"
    url: "https://supabase.com/docs/guides/troubleshooting/restore-project-after-90-days-pause"
  - title: "Supabase: Project stuck in 'Restore failed' state"
    url: "https://supabase.com/kb/troubleshooting/project-stuck-in-restore-failed-state"
  - title: "Supabase: Database Backups"
    url: "https://supabase.com/docs/guides/platform/backups"
  - title: "Supabase: Billing on Supabase"
    url: "https://supabase.com/docs/guides/platform/billing-on-supabase"
  - title: "Lovable: Connect Lovable to Supabase"
    url: "https://docs.lovable.dev/integrations/supabase"
translationKey: "restore-paused-supabase-project"
tags:
  - news
  - supabase
  - troubleshooting
cta: fix
draft: false
---

Your Lovable or Bolt app still opens, but sign-ins fail and the pages that load data from Supabase are empty. If the app uses a free Supabase project and hasn't had much traffic lately, check whether Supabase paused that project. You can restore it from the Supabase dashboard for up to a year after the pause.

This often catches people who built an app, left it alone for a while, and came back to show it to someone. The frontend can keep loading because it's hosted separately from the database.

## Check that the project is actually paused

Open the [Supabase dashboard](https://supabase.com/dashboard) and look for the project your app uses. Select the organization first, then the project. If you have several projects with similar names, compare the project address in your app's configuration with the one in Supabase.

Supabase also emails the project owner twice: a warning roughly one week before pausing and a confirmation when the project is paused. Search that inbox for messages from Supabase if you're not sure when it happened.

According to [Supabase's project pausing guide](https://supabase.com/docs/guides/platform/free-project-pausing), Free Plan projects are paused after low activity over a seven-day period. Supabase looks at user database activity. You can still be editing and previewing your app while the database itself receives too few queries. The company says a few user requests to the database each day over the previous week is usually enough to keep a project active.

If your Supabase project is active, this isn't the cause. Check your app's error messages and the Supabase logs before changing anything.

These steps apply to a Supabase project you own. Lovable also offers a built-in backend, and [Lovable's documentation](https://docs.lovable.dev/integrations/supabase) says that its infrastructure, including pausing, is managed by Lovable. For an external Supabase project, you manage that yourself in Supabase.

## Resume the project from the dashboard

For a project that has been paused for less than a year, Supabase gives these steps:

1. Open the Supabase dashboard.
2. Select the organization, then the paused project.
3. Click **Resume project** and confirm.

Supabase says the project returns to its previous state, including its data and configuration. Don't delete the project or create a replacement while you're trying to recover this one.

Before resuming, you may need to check how many free projects you already have. [Supabase's billing documentation](https://supabase.com/docs/guides/platform/billing-on-supabase) allows two free projects across the organizations where you're an owner or administrator. Paused projects don't count toward that limit. In other words, if you paused one app and started another in the meantime, look at your other active free projects before bringing the old one back.

Once the project is active again, reload your published app. Sign in, open a page that reads existing records, and save a test record. If your app lets users upload files, open an existing upload too. These checks tell you whether the parts your users need are working, beyond the status shown in the dashboard.

If Lovable previously showed **Check project status in Supabase** when you tried to connect the project, resume it first. Lovable can't connect to a Supabase project that's paused or still being set up.

## What to do if restoring fails

Supabase documents a separate **"Restore failed"** panel, with the status `RESTORE_FAILED`. Its [troubleshooting page](https://supabase.com/kb/troubleshooting/project-stuck-in-restore-failed-state) says the last restore didn't finish and that existing backups weren't touched.

The page suggests these steps:

1. Optionally click **Download backup** to get a copy of your data.
2. Click **Retry restore** and choose a backup. Usually this is the latest one; if you originally tried to restore an older backup, choose that one.
3. Confirm and wait for the project to come back online.

Read the warning before confirming. Any changes made after the backup you choose will be lost. The retry option appears only if the project has a completed physical backup. If it's missing, or if another attempt fails, contact Supabase support instead of retrying repeatedly. Supabase also asks you to contact support when a project is stuck in another state, such as `COMING_UP` or `RESTORING`.

Include your project reference, the backup you tried to restore, and the time of the failed restore in UTC.

## If the project has been paused for more than a year

After one year, Supabase no longer lets you resume the project directly. You can still [download the available backups and move them to a new project](https://supabase.com/docs/guides/troubleshooting/restore-project-after-90-days-pause).

Start in the Project Overview of the paused project. Download the database backup, and separately download the files from your Storage buckets. Database backups don't include the objects stored through the Storage API, as [Supabase's backup guide](https://supabase.com/docs/guides/platform/backups) explains. Downloading only the database can leave you without the images and documents your users uploaded.

Create a new project and match the previous setup, including extensions, webhooks, and Realtime publications. Restore the database into it, upload the Storage files, and copy over the configuration for authentication, Realtime, and Storage. Supabase provides a script for transferring configuration; it requires Owner or Admin permissions on both projects.

The new project has its own connection details. Connect your app to it and publish the updated version before telling users the app is back. In Lovable, you can disconnect the old Supabase project and reconnect to a different one. Lovable says disconnecting doesn't change your code or delete anything in Supabase.

Keep the old project until you've downloaded everything and tested the new one. Deleting a Supabase project permanently removes its data and backups.

## Keep a live app from pausing again

If you only received the warning email, you can still prevent the pause. Supabase says you can visit the project in the dashboard to generate activity, or make API calls through the connected application.

For a project that real users depend on, Supabase's documented way to prevent automatic pausing is to upgrade to the Pro Plan. Paid projects aren't automatically paused for inactivity. If you're keeping a prototype on the Free Plan, watch the owner's email and turn the project back on before a demo or launch.

Supabase recommends that Free Plan projects regularly export their data with the Supabase CLI and keep a copy elsewhere. Remember to copy Storage files as well. That gives you something to recover even if you miss the warning emails.

If you'd rather hand off the recovery or want someone to check your app before relaunching it, [Inqreon can help get it working again](https://inqreon.com/en/).
