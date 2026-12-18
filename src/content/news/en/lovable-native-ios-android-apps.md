---
title: "Lovable adds native iOS and Android app building in beta"
slug: "lovable-native-ios-android-apps"
date: 2026-12-18
lang: en
description: "Lovable now generates native Expo and React Native apps for iPhone and Android from chat, tests them on cloud devices, and prepares App Store and Google Play submissions."
image: "/images/news/lovable-native-mobile-apps.webp"
imageAlt: "A translucent glass smartphone floating above a glowing browser pane as coral, amber, and turquoise blocks rise and assemble inside the phone screen at sunset."
sources:
  - title: "Lovable: Create native mobile apps with Lovable (Dec. 17, 2026)"
    url: "https://lovable.dev/blog/native-mobile-apps-in-lovable"
  - title: "Lovable Changelog: Build native iPhone and Android apps (Dec. 17, 2026)"
    url: "https://docs.lovable.dev/changelog"
  - title: "TechCrunch: Lovable now lets you vibe-code native iOS and Android apps (Dec. 17, 2026)"
    url: "https://techcrunch.com/2026/12/17/lovable-now-lets-you-vibe-code-native-ios-and-android-apps/"
translationKey: "lovable-native-mobile-apps"
tags:
  - news
  - lovable
  - vibe-coding
cta: scan
draft: false
---

On Dec. 17, Lovable launched native mobile app building in beta across all subscription plans. You can now describe an iPhone or Android app in chat — or attach a mobile app to an existing Lovable web project — test it in cloud device previews or on your own phone, and package it for the App Store and Google Play.

Under the hood, Lovable generates a single codebase using Expo and React Native, so the result uses native navigation, the camera, and push notifications rather than a web wrapper. If you already run a web app in Lovable, the new mobile app plugs into the same Lovable Cloud backend: shared user accounts, database, file storage, and business logic. A customer who signs in on a laptop sees the same data on their phone.

## What Lovable handles beyond generating screens

Shipping a mobile app usually stalls after the UI works. Both stores require signing certificates, provisioning profiles, store descriptions, screenshots, privacy disclosures, permission explanations, and a test login for reviewers. Lovable cites Apple's 2025 figures showing 9.1 million app submissions reviewed and roughly one in four sent back, with more than 40% of unresolved issues tied to basic completeness problems like crashes, placeholder content, or missing info.

Lovable tries to take that checklist into the same chat workflow. Before submission, it checks the app and store listing against Apple and Google guidelines. For iOS, it builds, signs, and uploads the build straight to App Store Connect so you can submit for review. For Google Play, it bundles the app, icons, screenshots, and listing text into one download that you upload in Play Console. If a reviewer rejects the build, you can paste the rejection notes back into Lovable to fix what was flagged.

## Preview limits, pricing, and the catches

Building mobile apps uses your regular Lovable credits, with one year-end promo: through Dec. 31, 2026, the first prompt that adds a mobile app to a project is free up to 20 credits (once per account, excluding Enterprise and Goal Mode, according to Lovable's changelog and blog).

There are practical limits to plan around:

- **Cloud previews:** each workspace gets 10 free credits of cloud iPhone and Android previews per week (about two hours), after which previews charge per minute. Features like the camera require installing on a real phone.
- **Phone testing:** Android installs via QR code, while iOS requires an Apple developer account and TestFlight, where builds expire after 90 days.
- **Google Play wait time:** new personal Google Play developer accounts still must run a closed test with at least 12 opted-in testers for 14 consecutive days before public launch.
- **Beta status:** the feature is in beta, and TechCrunch notes that easier mobile vibe-coding could also lengthen store review queues as more first-time builders submit apps.

The release puts Lovable directly alongside Replit, which added native mobile building in January, and mobile-focused builders like Rork. It also arrives weeks after rival Anything shut down its AI app builder following clashes with Apple's App Store.

## What to check before you hit submit

Sharing one backend between your web app and a new mobile app is convenient, but it doubles the surface area of every shortcut you left in the database or login flow. App store reviewers will catch broken screens and missing privacy policies, not an exposed database table or a weak permission rule.

If you are turning a Lovable web project into a mobile app — or preparing any AI-built product from Lovable, Bolt, Cursor, or v0 for real users — it is worth checking auth, data rules, and error handling before store reviewers and customers see it. [We can start with a check of your app](https://inqreon.com/en/).
