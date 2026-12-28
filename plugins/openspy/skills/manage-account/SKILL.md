---
name: manage-account
description: Tells the person what their OpenSpy account has and can still use, changes name, language or theme, uses a courtesy code, shows partner earnings and reports a problem. Use when the person asks, in any language, what plan they have, how many credits or monitors are left, what the plan includes, which AI apps are connected, how to subscribe, cancel, change the e-mail or delete the account, about their partner earnings or a courtesy code, or says something is wrong.
metadata:
  version: "1.0.0"
---

# Manage the account

Answer in the person's language, in plain words, short. These tools are free. Never name the data sources or vendors behind them. Show only what the tools returned: never invent a number, and say when there is none. Never offer the plan on your own.

## 1. Look before answering

Call `get_account` and answer only what was asked, with the real numbers:

- **Plan** (`plan`): `situation` and `summary` say where the account stands; `plan`, `price` with `currency`, `cycle`, `renewsOn`, `pausedFrom`, `pausedUntil` and `courtesy` say the rest. When the plan is paused, the payment failed or there is no plan yet, say so in one line and give `plan.link`. In that case this is the only account tool that answers.
- **Limits** (`limits`): monitors and WhatsApp numbers, `used` of `limit`. Monitors with `isUnlimited` have no limit.
- **Credits** (`credits`): give `balance` and, if it helps, `runsOutAt`. Credits pay only for the site page and the Dossiê on the site. "0 credits" never means the person cannot search: the tools of their AI and the live search need none.
- **What the plan includes** (`planIncludes`), **profile** (`profile`) and **partner standing** (`partner`).
- **Connected AI apps** (`connectedApps`): the name and when it was last used. When `isVerified` is false, the name was written by the app's maker: say that. To change the key or disconnect one, give the link (step 3).

For partner earnings, call `get_partner_statement`: accounts brought, accounts paying and each month's amounts, each currency apart. When `isPartner` is false, say so and give its `link`.

## 2. Change what the tools can

- Name, language of the site or theme: `update_account`. Say the site shows it within a minute.
- A courtesy code the person typed: `redeem_courtesy_code`. Never guess or try codes. If it is refused, say why in one line.

## 3. What stays on the site

Subscribing, buying credits, changing, pausing or cancelling the plan, the card and invoices, the e-mail, the profile photo, deleting the account, disconnecting an app and asking to be a partner are done only on the site. Each is in `onTheSite`: explain it in one or two lines and give its `url`. No tool does it, so never say you did.

## 4. A limit near its end

Once in a conversation, in one line, say it when:

- monitors or WhatsApp numbers are at the limit, or one below it (only with a limit above 0, never with `isUnlimited`);
- the saved searches are nearly full (45 or more of the 50; `list_saved_searches` says `used` and `maximum`);
- `cycleCredits` is above 0 and `percentUsed` is 80 or more. Judge credits only by these two.

Say the fact and stop: no offer of a plan.

## 5. Something is wrong

Write a short text with the person, in their words. Then call `report_problem` without `confirmed`: `about` is `app`, `offer`, `ad` or `sent_post`, with a `reason` and the `text`. Nothing is sent yet. Show the reason and the text exactly as answered and **ask for a yes**. Only then call again with the same arguments and `confirmed: true`.

For an offer, ad or sent post, use only ids you got from a tool, never typed or guessed ones: the account is checked only after the yes, and the report can still be refused. Say what `status` answered: sent, already reported in the last 7 days, or today's limit reached.
