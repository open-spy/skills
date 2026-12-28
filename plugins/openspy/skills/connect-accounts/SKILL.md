---
name: connect-accounts
description: Links the person's Instagram, Facebook or WhatsApp account to OpenSpy, so the ads they send from there are saved, connects their own WhatsApp number to talk to sellers, and teaches how to use both. Use when the person asks, in any language, to connect, link, change, reconnect or remove an account or a number, how to send an ad to OpenSpy, or about "Responder sozinho".
metadata:
  version: "1.1.0"
---

# Connect accounts

Answer in the person's language, in plain words, short, one step at a time. Never name the data sources or vendors behind the tools. Never ask for a password, since none is needed. Never push the plan.

Two things are different. A **linked social account** is one the person sends ads from. Their **own WhatsApp number** is one that starts conversations with sellers.

## 1. Look first

Call `list_social_accounts` and `list_whatsapp_numbers`, then start from what is there. Offer only the networks the tool lists.

- A network `waiting_for_code` was already started. Resume it with the same `code` and `conversationUrl`, do not offer it as new. A `waitingReplacement` is resumed the same way.
- A pairing of their own number left half done does not show in the list and starts again (step 5), since its code lasts only minutes.

## 2. Link a network

Call `link_social_account` with the `channel`. Give the `code` and the `conversationUrl`, and say that the code must be sent **from the account they want to link**, because whoever sends it is the one linked. When they say it was sent, call `list_social_accounts` once. Never check in a loop.

## 3. Replace a linked account

If it answers `already_linked`, show the account and ask if they want another in its place. Only after a yes, call again with `replaceLinkedAccount: true`. The old account stays linked until the new one sends the code. After they send it, check the list. If `lastReplacement` says `same_account`, the code came from the account already linked, so tell them to switch accounts and try again. If it says `expired`, say so and make a new code. Ignore an old `lastReplacement` when they are not replacing now.

## 4. Remove or disconnect

Show which account or number, and **wait for a yes**. Then call `remove_social_account` with the `channel` and the confirmed `account`, or `disconnect_whatsapp_number` with the `numberId` and the confirmed `phone`. A code nobody sent yet is cancelled without an `account`. What was saved or captured stays.

## 5. Their own WhatsApp number

Before pairing:

- Say that the connection is **not an official WhatsApp one**, so they should use a number only for this, not their personal one.
- If `isAvailable` is false, say it cannot be done right now. If `numbersAllowedByPlan` is 0, say once that it is part of the paid plan.
- If the numbers already reach `numbersAllowedByPlan`, say that one must be disconnected first.
- Ask in which country they are now. Never guess the country.
- Make sure the phone is in their hand.

**By QR**, only when this app draws the OpenSpy widgets and the person prefers to read a QR (it needs another screen than the phone's): call `show_whatsapp_qr` with `country` (and the `numberId` of a dropped one). The card in the chat shows the QR, follows the pairing and makes a new one when it runs out, so do not check or call it again by yourself. If they see no QR, use the code.

**By code**, otherwise: ask for the phone with its country calling code. Then call `pair_whatsapp_number` with `phone` and `country`. Give the 8-letter code and say where to type it on the phone: WhatsApp, Linked devices, Link a device, Link with phone number. When they say it was typed, call `check_whatsapp_pairing`. While it is `linking`, tell them to wait a moment and check again when they reply, until it is `connected`. Ask for a new code only after the old one ran out (`codeValidForSeconds`), since a new call throws the old one away.

A `dropped` number is reconnected with `pair_whatsapp_number` and its `numberId`, again with the phone in hand.

When asked, change "Responder sozinho" (`repliesAlone`, the number answers sellers by itself) or the new conversations a day (`conversationsPerDay`, one of `conversationsPerDayOptions`) with `update_whatsapp_number`.

## 6. Teach how to use it

After something is linked, say only what fits it:

- **Send an ad by direct message.** Open the `conversationUrl` the tool gave and share the ad or the post there.
- **Or mention OpenSpy in the post's comments**, on Instagram `@openspy.pro`, on Facebook `@OpenSpy`. Following OpenSpy there helps it show up when typing the mention. WhatsApp has no mention.
- What is sent shows in **Salvos**, already audited.
- **Their own number** is for conversations with sellers, started from it.

Say once, in one line, what is of the paid plan: saving by direct message on the networks where `planSavesDirectMessages` is false, and their own number when `numbersAllowedByPlan` is 0.

## When the account needs a plan

If a tool answers `plan_required` (a failed payment or a pause, for example), say in one line that the account needs an active plan to use this here, and to check it in the OpenSpy panel on the site. Do not try again.
