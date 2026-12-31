---
title: "US agencies name encryption to replace after AI discoveries"
slug: "us-agencies-ai-encryption-migration-deadlines"
date: 2026-12-31
lang: en
description: "Five US agencies named the cryptography at risk from AI math discoveries, and NIST set new migration deadlines. Here's what website owners should check."
image: "/images/news/us-agencies-ai-encryption-migration-deadlines.webp"
imageAlt: "A cracked orange crystal key lying beside a larger intact glowing blue key that opens a massive vault door."
sources:
  - title: "NIST: USG Follow-Up Joint Statement on Post-Quantum Cryptography"
    url: "https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography"
  - title: "NIST: Accelerating Cryptographic Algorithm Transition Timelines"
    url: "https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition"
  - title: "Vercel: Vercel's response to the NSA guidance on post-quantum cryptography"
    url: "https://vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography"
  - title: "SiliconANGLE: US agencies name the cryptographic algorithms most at risk"
    url: "https://siliconangle.com/2026/12/30/us-agencies-name-the-cryptographic-algorithms-most-at-risk-from-ai-lab-discoveries/"
translationKey: "us-agencies-ai-encryption-migration-deadlines"
tags:
  - news
  - security
  - encryption
cta: scan
draft: false
---

Five U.S. government agencies named on December 30 the cryptographic algorithms they want organizations to replace first, following mathematical discoveries by American AI labs. The list includes P-256 and Ed25519, which protect a large share of everyday internet traffic and developer access. The National Institute of Standards and Technology (NIST) published an accelerated migration schedule the same day.

The agencies are the NSA, CISA, NIST, the Office of the Director of National Intelligence, and the Office of the National Cyber Director. Their [joint statement](https://www.nist.gov/news-events/news/2026/12/usg-follow-joint-statement-post-quantum-cryptography) follows an earlier warning from December 2. The government says its assessment of the threat hasn't changed, but it wants the shift to post-quantum cryptography, meaning algorithms designed to resist quantum computers, to happen with more urgency.

## Which algorithms come first

The statement lists four groups. Three should be addressed immediately: DSA, a digital signature algorithm; Diffie-Hellman groups that were already deprecated; and pairing-based elliptic curve cryptography. Some of these still appear in older VPNs, blockchains, and other systems, as [SiliconANGLE notes](https://siliconangle.com/2026/12/30/us-agencies-name-the-cryptographic-algorithms-most-at-risk-from-ai-lab-discoveries/). If an organization can't replace them right away, the agencies suggest adding other protections until it can.

The fourth group affects far more websites. It covers elliptic curve cryptography on prime-field curves other than P-384 and P-521, including P-256 and Ed25519. P-256 is widely used for HTTPS connections and web certificates. Ed25519 is common in SSH keys, which developers use to sign in to servers, and in code signing.

The agencies ask organizations to prioritize valuable systems, data that must remain confidential for years, keys used for authentication, and services exposed to the internet. They also repeat basic advice: review credentials regularly and install security patches.

## NIST's new deadlines

The separate [NIST notice](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition) supplies the dates, which the joint statement itself doesn't give:

- **Now:** NIST considers elliptic curves smaller than 384 bits, including P-256 and Ed25519, deprecated and recommends moving off them.
- **After December 31, 2027:** those curves will be disallowed, except for verifying old signatures and recovering keys for data that's already protected.
- **After December 31, 2028:** other quantum-vulnerable public-key algorithms, such as RSA and curves of P-384 size or larger, will be deprecated.
- **After December 31, 2032:** NIST plans to generally disallow quantum-vulnerable public-key algorithms.

As replacements, NIST points to its post-quantum standards ML-KEM, ML-DSA, and SLH-DSA. The institute says it reviewed the recent research and remains confident in those standards. Until a full migration is possible, organizations can use algorithms that NIST still approves as a temporary step.

## What this means for a small website

For most people who built an app in Lovable, Bolt, Cursor, or v0, the hosting provider handles much of the connection security. Vercel, for example, [says](https://vercel.com/blog/vercels-response-to-the-nsa-guidance-on-post-quantum-cryptography) incoming TLS 1.3 connections already use a hybrid key exchange by default, combining a classical algorithm with a post-quantum one. It also says tokens signed with shared symmetric keys, which many apps use internally, aren't affected by this guidance. That's Vercel's account of its own platform, so check your own host rather than assuming the same setup.

You can still do a quick review of what you control. Ask your hosting, database, and authentication providers when they plan to finish migrating. Make a list of SSH keys and any code that signs or encrypts data yourself, and note which of them use Ed25519 or P-256. Don't let an AI assistant write a custom replacement for an encryption algorithm; use the standard libraries your provider recommends.

The statement is directed at organizations that secure sensitive information and systems. The work now falls mainly on the companies that run the underlying services, with the end of 2027 as the first hard cutoff for the most widely used curves.

If you're preparing an AI-built app for launch and want to know how it handles sign-ins and user data, you can start with a review at [Inqreon](https://inqreon.com/en/).
