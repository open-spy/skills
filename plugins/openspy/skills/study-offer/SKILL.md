---
name: study-offer
description: Studies one offer from end to end with the OpenSpy tools, explaining each part in plain words - what it sells and to whom, the score, what its ads tested, the funnel, the seller's conversation, the ads, growth and other offers of the same owner. Use when the person asks, in any language, to study, analyse, open or understand an offer, its funnel, its ads or why it works, such as "study this offer" or "why is this offer scaling?".
metadata:
  version: "1.0.0"
---

# Study an offer

Answer in the person's language, in plain words, short. Never name the data sources behind the tools. Show only what the tools returned; never invent a number.

## Which offer

The tools take an `offerId`. Take it from the conversation, `search_offers` (by name or site in `text`) or `list_saved_offers`. A live search result has no `offerId`: if it says `inBase` and you have `search_offers`, find it there by its site; otherwise study its ads with the live tools below.

## How to study it

Read only the parts the person asks for, one at a time. For "study this offer", go in this order, show a few lines per part and ask before going on. Page through long lists instead of dumping them, and when an answer says something was left out, say how much and how to get it.

1. **What it sells and to whom**: `get_offer` (promise, angle, price, countries, niche, who runs it).
2. **Score**: `get_offer_score`, with what pulls it up and what pulls it down.
3. **Tests**: `get_offer_tests`. To read a tested creative whole, pass its `adId` in `adIds` to `get_offer_tests` again, not to `get_ad`.
4. **Funnel**: `get_offer_funnel`, page by page: price, checkout, cloaker and front page; when a page is an automatic chat, its `chat` is the whole conversation (read it as the sales argument, message by message). Pass `funnelId` for another funnel. `get_offer_page_text` gives what the pages say (when `isCut`, `get_offer_materials` has the whole file); `get_offer_materials` gives download links that last 1 hour.
5. **Seller's conversation**: `get_offer_conversation`. No `conversation` means there is none; say so.
6. **Ads**: `list_ads` (24 a page, `nextCursor` for more), then `get_ad` for one ad's video, what it says and its engagement over time. If the speech is still being read, ask again in a few minutes.
7. **Growth**: `get_offer_growth` (30 or 90 days).
8. **Same owner or similar**: `list_more_offers` with `kind` `same_owner` or `similar`; `cursor` for the next page.

## Say what it means, one line each, the first time it shows up

- **Score** (0 to 100): how proven the offer looks, from what could be read about it.
- **Confidence** (0 to 1): how much of that could be read; below 0.5, treat the score as provisional.
- **Top N%**: it is among the strongest N% of approved offers today.
- **Worked**: the ad stayed 30 days or more, got 3 or more new copies, or its post keeps growing.
- **Did not work**: paused within 7 days.
- **No clear answer**: paused, with neither sign.
- **Funnel**: the pages a buyer goes through, from the ad to the payment.
- **Cloaker**: a tool that shows reviewers one page and buyers another.
- **Front page**: the harmless page the cloaker shows to reviewers.

## Ads live, outside our base

`search_ad_libraries` searches the open ad libraries. When `offersLeftOut` is not 0, search again with its `resumeToken` and a larger `limit` to miss none. `get_more_library_results` reads further with `moreResultsId`; ask it with `limit` 100. `get_library_advertiser` opens one advertiser's ads, and `get_google_ad_preview` shows what a Google ad looks like.

## Ask before spending a limit

Say the limit and wait for a yes:

- `request_funnel_capture`: a funnel is captured at most once every 24 hours, and an account may ask 20 captures a day. It takes a while; read it later with `get_offer_funnel`. Its answer says `outcome`: tell the person what happened.
- `find_ad_whatsapp` (the WhatsApp number behind an ad): there is a short daily limit of lookups.

## When a call is refused

- `paid_item`: say once, in one line, that this part is in the paid plan, and go on with the other parts. Never push it.
- `daily_cap_reached`: say today's limit is used up and it can be done tomorrow; do not retry.
- `not_available`: say once that this account cannot open it here, use what the account has, and do not call that tool again.
- `expired`: the live search closed; call `search_ad_libraries` again with the same arguments and `resumeToken` (not a new search), or `get_library_advertiser` again.
- Offer not found: say this account cannot open this offer here.

## Offer the next step, once

Once in the conversation, offer one: save the offer (`save_offer`) or an ad (`save_ad`), or monitor it (`create_monitor` with `link` set to the offer's address). Saving is part of the subscription. A monitor uses one of the plan's monitors: say so and wait for a yes.
