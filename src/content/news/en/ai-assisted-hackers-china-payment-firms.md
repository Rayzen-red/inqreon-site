---
title: "AI-assisted hackers hit more than 50 Chinese payment firms"
slug: "ai-assisted-hackers-china-payment-firms"
date: 2026-12-27
lang: en
description: "Caixin reports that hackers using AI sent unauthorized bank transfers through company finance systems. Here's what businesses with automated payments should check."
image: "/images/news/ai-assisted-hackers-china-payment-firms.webp"
imageAlt: "A giant brass vault whose glowing golden coins are being pulled sideways through a torn stream of electric magenta light, cinematic and vivid."
sources:
  - title: "Caixin: Hackers use AI to attack bank-connected payment accounts"
    url: "https://finance.caixin.com/2026-12-26/102519369.html"
  - title: "The Straits Times / Reuters: AI-powered hack hits over 50 Chinese payment firms"
    url: "https://www.straitstimes.com/asia/east-asia/ai-powered-hack-hits-over-50-chinese-payment-firms-caixin-reports"
  - title: "China Times: Caixin report on AI attacks and Kingdee's recommendations"
    url: "https://www.chinatimes.com/realtimenews/20261227000068-260408"
  - title: "Stripe Docs: Set up two-party approvals"
    url: "https://docs.stripe.com/account/approvals"
translationKey: "ai-assisted-hackers-china-payment-firms"
tags:
  - news
  - security
  - payments
cta: scan
draft: false
---

Chinese financial outlet Caixin reported on December 26 that hackers using AI tools had breached settlement accounts connected to more than 50 third-party payment firms in China. The attackers got in through business software and used it to order bank transfers. If your app or internal system can move money automatically, this is a good week to check who, or what, approves those payments.

## The banks received orders from company software

Many Chinese companies connect their finance systems directly to their banks, so the software can send payment instructions without an employee logging into online banking. According to [Caixin](https://finance.caixin.com/2026-12-26/102519369.html), which cited several people in the payments industry, most of the affected companies used enterprise resource planning (ERP) systems from vendors such as Kingdee and Yonyou and had enabled this direct connection.

The attackers exploited vulnerabilities in those ERP systems and in office automation software, Caixin wrote. Once inside, they changed the code and sent transfer orders to banks through the same direct link. Some third-party payment providers were also part of the chain. The latest wave of attacks happened on the night of December 24.

## How much was lost, and what is still unknown

Caixin says some corporate accounts lost several million yuan. In one case, two industry sources confirmed that a company had lost money through a connection supplied by a Shanghai payment firm's reseller.

[Reuters, republished by The Straits Times](https://www.straitstimes.com/asia/east-asia/ai-powered-hack-hits-over-50-chinese-payment-firms-caixin-reports), likewise reported a loss at one company and gave no combined total. The publicly available part of Caixin's report doesn't name the attackers or the AI tools they used, and it doesn't explain exactly how AI helped. Caixin describes the incident as the first in mainland China since a global wave of AI-assisted attacks on financial systems began in late September 2026. The reports concern corporate accounts and payment connections; they don't describe a breach of individual customers' bank accounts.

Reuters adds that financial regulators issued a warning on December 26, urging institutions to strengthen their defenses. One industry source told Caixin that an internal team expected another attack over the weekend.

## Put a second check between software and the bank

Kingdee advised companies to turn on a second review for online banking payments, allow transfers only to approved recipients, set transaction limits, and suspend direct-connection payments if necessary, according to [China Times, citing Caixin](https://www.chinatimes.com/realtimenews/20261227000068-260408).

The same principle applies to a much smaller product. Say you built a marketplace in Lovable, Bolt, or Cursor, and it pays sellers or issues refunds on its own. Write down every place where that app can send money out, including connected accounting tools and outside vendors. Then decide which actions need a person to approve them: a new recipient, a large refund, or a change to bank details.

Some payment providers already offer this kind of control. [Stripe's two-party approvals](https://docs.stripe.com/account/approvals), currently in public preview, let administrators require a designated reviewer for actions such as refunds or changes to bank accounts. Payouts and outbound transfers can require approval when they're initiated with API keys tagged for AI agents.

Start by reviewing the transactions from the past few days, especially if your team is away for the holidays. An automated payment should still have a limit that the software sending it can't raise by itself.

If you're building payments or payouts into an AI-generated app and want to check those permissions before launch, you can start with a review at [Inqreon](https://inqreon.com/en/).
