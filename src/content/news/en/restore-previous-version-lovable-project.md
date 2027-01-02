---
title: "How to undo changes in Lovable and restore a previous version"
slug: "restore-previous-version-lovable-project"
date: 2027-01-02
lang: en
description: "Use Lovable version history to recover a working version of your app, and learn what happens to your database and published site when you revert."
image: "/images/news/restore-previous-version-lovable-project.webp"
imageAlt: "A crimson film reel rewinds a collapsing glass building back into a whole, glowing building against a rich violet background."
sources:
  - title: "Lovable: Revert and restore your project with version history"
    url: "https://docs.lovable.dev/features/projects/history"
  - title: "Lovable: Back up, restore, and export your project's database"
    url: "https://docs.lovable.dev/features/database-backups"
  - title: "Lovable: Publish your Lovable project"
    url: "https://docs.lovable.dev/features/publish"
  - title: "Lovable: Explore changes with drafts"
    url: "https://docs.lovable.dev/features/drafts"
translationKey: "restore-previous-version-lovable-project"
tags:
  - news
  - lovable
  - guides
cta: fix
draft: false
---

Lovable saves a new version every time it changes your project, so you can go back to a working version after an edit breaks your app. Open **History** in the editor's top bar, preview an earlier version and click **Revert**. Before you confirm, check whether the broken edit also changed your database: reverting restores the code, but it leaves your data as it is.

Stop sending new instructions to fix the problem once you decide to roll back. Each one creates another version, and you'll have more changes to sort through.

## Find the last version that worked

According to [Lovable's version history documentation](https://docs.lovable.dev/features/projects/history), you can open the History panel from the **History** toggle in the top bar. The FAQ on the same page calls this control **Show history**. Another route is the menu next to the chat input, where you select **Project → History**.

The **History** tab lists every version. **Bookmarks** shows only the versions you've marked. Look for the **Published** badge to see which version your visitors currently get.

Click a version to preview it without changing anything. From its **More actions** menu you can:

- Choose **Open preview in new tab** to see that version full screen.
- Choose **View code changes** to see which files and lines changed.
- Choose **Go to message in chat** to read the request that led to that version.

If you aren't sure where things went wrong, start with the changes just before the error appeared and work backward. Use **Back to latest** to return to your current version at any point.

## Revert the whole project or just one part

A full revert is the right choice when a redesign or a series of edits broke several parts of the app. Click **Revert** on the version you want. Lovable shows a confirmation with that version's date; confirm with **Revert**, or click **View in chat** to check the corresponding message first.

You can't use the Revert button on a single page or component, because it restores the entire project. If only one element is wrong, Lovable recommends asking for a targeted fix in the project chat. For example:

> Restore only the contact form from before today's changes. Keep the rest of the current page as it is.

If you'd rather restart from an earlier point with different instructions, find your original message in the chat. Hover over it, click **Edit message**, change the text and choose **Revert and resend**.

Reverting doesn't erase your chat, and the later edits remain there so you can ask Lovable to apply them again. It also doesn't refund the credits used for those edits.

## When the Revert button is disabled

Lovable lists three cases:

- You're already on the selected version.
- Your project was remixed from a project using Lovable's built-in backend, and you're trying to restore a version from before the remix.
- The version is very old. You can still preview it, but the tooltip says **Cannot revert this far back in history**. Lovable doesn't specify an exact age limit on that page.

If the version is too old to restore, open its preview and save a description of what you need to recover. You can then ask Lovable to recreate that part in the current project.

## Check the database separately

A revert restores your code and redeploys the app's edge functions to match it. Database records and changes to the database structure stay untouched. Suppose an edit renamed a database field and updated your code to use the new name. After reverting, the old code may look for the previous field and fail.

The same limitation applies to [accepted drafts](https://docs.lovable.dev/features/drafts). Accepted drafts appear in history as a group. You can return to a version from before you accepted the draft, but you can't undo its individual edits, and its database changes remain.

For apps using Lovable's built-in backend, [database backups](https://docs.lovable.dev/features/database-backups) are a separate tool. Lovable creates one backup a day and keeps roughly two weeks of them, up to about 14 days. You'll find them under **More → Database → Manage → Backups**, with timestamps in UTC.

Restoring a database backup can't be undone. Any data created or changed after that backup will be lost, and the database is unavailable for a few minutes during the restore. Export the current database before you restore it: go to **More → Database → Manage → Settings**, then use **Export project data**. The export includes user accounts and password hashes, so store it privately. Neither backups nor database exports include files uploaded to storage.

If only a small mismatch exists between the old code and the current database, consider asking Lovable to adjust the code instead of rolling the whole database back.

## Test the restored app and publish it

Once the earlier version is back, test the feature that broke. If the app has user accounts, sign in, open existing records and try saving a new one. Also check any later feature you expected to lose and ask for it again only if you still need it.

Live visitors don't automatically see your restored version. [Lovable's publishing guide](https://docs.lovable.dev/features/publish) says the live site keeps showing the version you last published. When you're satisfied, click **Publish**, then **Publish changes**, and open the live site to confirm the fix.

Before your next redesign or database change, bookmark the working version. You can use **Bookmark in history** on the activity card of a finished change, or the bookmark toggle in the History panel. The next time something breaks, you'll find that version under **Bookmarks**.

If reverting brought back the old design but your app still fails because of database or deployment problems, you can ask [Inqreon to help fix it](https://inqreon.com/en/).
