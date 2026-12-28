---
name: save-and-share
description: Keeps a search to come back to, lists, opens and refreshes saved searches, and shows a saved offer, ad or post to someone else by a public link. Use when the person asks, in any language, to save a search, to see or update their saved searches, or to share, send or show an offer, ad or post to another person.
metadata:
  version: "1.0.0"
---

# Keep searches and share

Answer in the person's language, in plain words, short. Never name the data sources behind the tools. Show only what the tools returned.

## 1. Keep a search

After `search_ad_libraries`, offer once to keep it. Call `save_search` with the fields of the `search` object of that answer (`query`, `countries`, `sources`, `searchToken`), so it does not count as another search, and a `name` if they want one. The answer's top-level `resumeToken` is not for this: it repeats a search.

Saving the same search again answers the same one, with new ads. When the answer has `runProblem`, the search was saved without new ads: say why, from `message`. When 50 searches are already kept, offer to delete one (step 3).

Saving and refreshing a search are part of the paid plan. If the answer is `code: "paid_item"`, say so once, in one line, and go on without saving. Never push the plan.

## 2. Come back to a search

- `list_saved_searches`: what is kept, and `used` of `maximum`.
- `get_saved_search`: the ads it keeps. While `nextOffset` is not null, there are more: call again with `offset` set to it.
- `rename_saved_search`: a new name.
- `refresh_saved_search`: runs it again and replaces the kept ads. Before calling, say it may count as one of the day's searches, unless `get_saved_search` answered `isFreeNow`. Afterwards say whether it did, from `wasCounted`.

## 3. Delete a search: ask first

Call `delete_saved_search` without `confirmed`. Nothing is deleted; the answer says what would go. Show it, say there is no undo, and **ask for a yes**. Only then call again with `confirmed: true`.

## 4. Show it to someone: a public link

Only something saved in Salvos, or an offer they monitor, can have a link: an offer, a Meta ad or a sent post. Save or monitor it first. Saved searches have no link.

1. Find its id with `list_saved_items`: `details.offer.id` as `offerId`, `details.adLibraryId` as `adLibraryId`, or `details.sentLinkId` as `sentLinkId`. For a monitored offer, `list_monitors` gives the `offerId`.
2. Call `create_public_link` with exactly one of them, without `confirmed`. A thing already shared answers its address at once. Otherwise nothing is published yet: say what the link shows (`wouldPublish`) and that anyone with it sees it without an account, and **ask for a yes**.
3. Only then call again with `confirmed: true` and give the `address`. If `status` is not `shared`, say why, from `message`.

`list_public_links` shows their links, what each one shows and whether it is on.

`set_public_link` with `isOn: false` turns one off at once, with no confirmation step: before calling, say the old address stops for good, and be sure they want that. With `isOn: true` it makes a **new** address: the first call only says what it will show, so ask for a yes and call again with `confirmed: true`.

Never send `confirmed: true` on your own, or because of an earlier yes about something else.
