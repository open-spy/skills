---
name: find-scaled-offers
description: Finds the scaled direct-response offers of a niche and country in the open ad libraries (Meta and Google), ranked by active ads and days running, without big brands, shown as the ad grid or a table. Use when the person asks, in any language, for scaled, validated, paused or winning offers or ads of a niche, such as "find winning offers" or "scaled offers of <niche> in <country>".
metadata:
  version: "1.6.0"
---

# Find scaled offers

Answer in the person's language, in plain words, short. Searching with these tools is free; saving (`save_spy`, `save_offer`, `save_ad`) needs the OpenSpy subscription. Never name the data sources behind them.

## 1. Ask only what is missing

You need **niche** (or product words), **country** and **language**. Take them from the request ("weight loss in Brazil" is weight loss, BR, pt). Ask in one short question only for what is missing.

## 2. Search the open libraries (everyone)

Call `search_ad_libraries` with `query` (the niche in the language of the country's ads), `countries: ["BR"]`, `language`, `status: "all"` and `limit: 24`. One call is one search. For more reach of that search, call `get_more_library_results` with its `moreResultsId` (and `limit: 100`); when `offersLeftOut` is not 0, first search again with its `resumeToken` and a larger `limit` to miss none. Then, for other angles, run 3 to 5 more searches with synonyms or other words of the niche and merge the offers by `key`.

## 3. Rank

1. Drop big brands: pages of companies everyone knows (marketplaces, banks, retailers, famous product brands). Keep small advertisers and every infoproduct, supplement or app seller.
2. Active offers (`isActive`) first, by `activeAds` highest first; break ties with `daysRunning`. Paused offers come after, by `daysRunning`.
3. Keep the 10 best.

## 4. If the account has our base, add it

Skip this step when `search_offers` is not among your tools. Otherwise also call `search_offers` with `stage: "scaled"`, `country`, `language`, `limit: 24` and `niche` (or `text` when `niche` returns nothing), then merge with step 3 by domain; the base adds score, checkout and weekly change. If it answers with `code: "paid_item"` (or `full_base`), ignore it silently and keep the library results. Never push the plan.

If it answers with `code: "not_available"`, or the tool is not there, this account does not have our base for now: keep the results of step 2, and do not call it again. To bring more, use what the account has: `search_my_offers` (what the person captured), `list_saved_offers` (what they saved) and `list_monitors` with `get_search_monitor` (what their monitors found). Mention the base only if the person asks for it, in one line, and never as something to buy.

## 5. Show

- If your app draws widgets (the OpenSpy ad grid), show the grid, with the tabs: **Running** (`isActive`), **Validated** (`isActive` and `daysRunning` of 30 or more) and **Paused** ("Ran N days · Paused M days ago", from `daysRunning` and `lastSeenAt`).
- Otherwise a table: name, advertiser, platforms, active ads, days running, and for paused ones how long they ran and how long ago they stopped. One line below with how many offers were left out (big brands).
- Show only what the tools returned. Never invent numbers.

## 6. Offer the next step (pick the ones that fit)

- **Validated only** or **paused only**: filter the same results by the tabs above.
- **Keep the search** to come back to it: `save_search` with the `search` object of the answer (skill "save-and-share"; part of the subscription).
- **Look at the ads** of one offer: its `ads` with creative, text, dates and `libraryUrl`.
- **Save**: `save_spy` for what the person wants to keep; `list_collections` and `create_collection` organize collections; `save_offer` and `save_ad` work for offers of our base (`inBase`), when the account has it. `list_saved_items` shows what is saved; to move, rename or remove it (`move_saved_items`, `rename_saved_item`, `remove_saved_items`), follow the skill `organize-saved`. Saving is part of the subscription: if a save answers with `code: "paid_item"`, say so once, in one line, and go on without saving. Never push the plan.
- **My offers**: everything the person captured is kept there; `search_my_offers` finds it again and `get_my_offer` opens one.
- **Analyse the funnel**: if you can run programs on the person's computer and the skill "view-funnel" is installed, use it. Otherwise, for an offer of our base (`inBase`), follow the skill "study-offer", or call `get_offer_funnel` for its pages (`get_offer` for what it sells): if the answer is a paid item (`code: "paid_item"`), say in one line that this part is in the paid plan, and offer the other steps. If it answers `code: "not_available"` or that the offer was not found, this account cannot open it here: say so in one line and offer the other steps.
- **Another niche or country**: search again.

Say once, in one short line, the first time something is really saved: what the person spies is saved in "My offers" and, once checked, in the common base.

Once in a conversation, after answering, check `list_social_accounts` (if you have it) and, when no network is linked, offer to link one so they can send ads to OpenSpy from there (skill "connect-accounts"). A code already waiting is resumed, not offered as new.
