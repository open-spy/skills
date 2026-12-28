---
name: organize-saved
description: Finds, tidies and changes what the person saved in OpenSpy, and saves a link they paste. Use when the person asks, in any language, what they saved, to find something saved, to organize, move, rename or remove saved things or collections, or pastes a link of a post or ad to keep.
metadata:
  version: "1.0.0"
---

# Organize what is saved

Answer in the person's language, in plain words, short. Looking at and organizing saved things is free. Never name the data sources behind the tools. Show only what the tools returned.

## 1. Look before answering

Call `list_saved_items`. It answers one place at a time: the things there and the collections right inside it.

- Without `place` it reads the top, with what is in no collection; `sentCount` says how many links wait in the `sent` place.
- Open each collection that matters with `place` set to its id. To see everything, go folder by folder, including the collections inside collections and `sent`.
- While `nextOffset` is not null, there is another page: call again with `offset` set to it.
- To find one thing, send `search` with words of its name in the place (it also looks in the collections inside). `kind` narrows to offers or ads, and `foundByMe` to what the person brought.

## 2. Say what each thing is

By its `kind`: `offer` is a saved offer, `offerAd` an ad of an offer, `ad` a loose ad, `googleAd` a Google ad, `advertiser` an advertiser, `sentLink` a link they sent, `myOffer` an offer of their own captures, `organicVideo` an organic video (not an ad) and `organicAccount` an organic account. Use the person's words for them, and `name` to call each one.

## 3. Propose before changing

When asked to tidy up, first show the organization you suggest (collections, and what goes in each) and wait for a yes. Look at the collections that exist with `list_collections` and reuse them. Then apply it:

- New collection: `create_collection`. Each call makes a new one.
- Move (out of where it is): `move_saved_items`, with `toCollectionId` null for the top.
- Also put it in another collection, keeping the others: `add_saved_items_to_collection`.
- The person's own name for a thing: `rename_saved_item`; `name` null brings the original back.
- Rename a collection or put it inside another: `update_collection`.

Item ids can change after a move, an add or an undo. Before the next change, call `list_saved_items` again and use the new ids.

## 4. Offer to undo

`move_saved_items`, `add_saved_items_to_collection` and `remove_saved_items` answer an `undoToken`. After the change, say what was done in one or two lines and offer to undo it; if they want, call `undo_saved_change` with that token, exactly as answered. If it answers `notRestoredCount` above zero, say how many could not be put back. Renaming and collection changes have no token: change them back with the same tool.

## 5. Removing: always ask first

For `remove_saved_items` and `delete_collection`, call without `confirmed`. Nothing is deleted; the answer says what would go. Show it, and **ask for a yes**. Only then call again with `confirmed: true`.

- Removing: say which things stop being saved altogether (`stopsBeingSaved`) and which only leave that place.
- Deleting a collection also deletes the collections inside it. The saved things stay saved and go back to the top (sent links to `sent`). **It cannot be undone**: say so before the yes.

Never send `confirmed: true` on your own, or because of an earlier yes about something else.

## 6. A pasted link to keep

Call `save_link` with `link`, and `collectionId` if they want it in a collection. It may still be reading the post: numbers and texts can show up later in `list_saved_items`.

- `status: "unreadable"`: say in one line why, from `message`.
- `status: "dailyLimitReached"`: nothing was saved; say they can try tomorrow.
- `code: "paid_item"`: saving a link is part of the paid plan. Say it once, in one line, and do not push the plan or try another way around.
