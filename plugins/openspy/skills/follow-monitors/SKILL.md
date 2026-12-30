---
name: follow-monitors
description: Tells how the person's OpenSpy monitors are doing and changes them. Use when the person asks, in any language, how their monitors are, to open one or see what changed, or to pause, resume, rename, change the link of or delete a monitor. For what a search monitor found, use find-new-offers-daily.
metadata:
  version: "1.0.1"
---

# Follow the monitors

Answer in the person's language, in plain words, short. Never name the data sources behind the tools. Show only what the tools returned: never invent a number, and say when there is none. Monitors send no alerts, so never promise to warn them.

If a tool answers `code: "paid_item"`, say once, in one line, that monitoring is part of the paid plan, and stop there. Do not push the plan.

## 1. Start with the list

Call `list_monitors`. When the person asks for only some of them or for an order, pass `types`, `situations`, `leadsTo` or `order` instead of sorting by hand. Say first, in one or two lines:

- **what is paused** (`status` `paused` or `autoPaused`) and why;
- **what left the air** (`hasLeftTheAir`: the post no longer opens; for a post that runs as an ad, the ad was taken down), with the day of its last numbers (`lastOpenedPostDay`);
- **what could not be read** (`unreadSince`: the numbers are from that day, it is tried again every day, and it did not leave the air);
- **how many monitors the plan has left** (`planMonitors.left`; without `planMonitors` there is no limit).

Why it is paused:

- `autoPaused`: its 30 days ended. It can be turned back on.
- `pausedReason` `notOpened`: it was not opened for some days. Opening it on the site turns it back on; reading it here does not.
- `pausedReason` `planEnded`: the plan ended or does not cover it.
- `pausedReason` `postLinkRetired`: an old post monitor that stays paused for good.
- `paused` with no `pausedReason`: the person paused it.

Then list the monitors by name, with the number now. A monitor with `isCollecting` has no reading yet.

## 2. A search monitor

For a monitor of `type` `search` (what it found, its terms and countries, pausing or deleting it), follow `find-new-offers-daily`.

## 3. Open one

Call `get_monitor` with its `monitorId`. Explain each number in plain words:

- **Now** (`now` in `list_monitors`, with its `unit`): `activeAds` is how many ads are on the air; `adCopies` is how many copies of that one ad are running; `views` or `likes` is the post's or video's total.
- **Variation** (`variationPercent`): from the first to the last reading of the last 30 days.
- **Gained since yesterday** (`gainedYesterday`): only for posts and videos, and only when read on both days.
- **Days on air** (`daysOnAir`): only for a single ad.
- **Cycle** (`cycleDay`, `pausesAt`): each monitor runs 30 days, then pauses by itself; say the day of 30 and the date.
- **Score** (`score`): OpenSpy's score of what is watched, with `weekChange` against a week before.
- **Daily numbers** (`series`): a null day had no reading, which is not zero.
- **Destinations**: the addresses the ads lead to, with how many ads and what share.
- **Changes**: `beforeAfter` shows the price or the text before and after on that page. Say both, and when.
- `noAdsRunning`: no ad on air since that day.

For an account monitor there are no daily numbers and no period: its news are its videos, in `list_monitor_changes`.

## 4. A period or older changes

- A period: call `get_monitor` again with `from` and `to` (YYYY-MM-DD, both), at most 90 days per call; the numbers come in `history`. Longer periods take one call per part.
- Older changes: `list_monitor_changes`, with `filter` `new`, `scaling`, `gone` or `pages` when they ask for one kind, and `cursor` set to `nextCursor` for more.

## 5. Change it

Only when the person asks.

- Pause, turn back on, rename: `update_monitor` with `isPaused` or `name`. Turning back on is refused when all the plan's monitors are in use.
- **New link**: `update_monitor` with `link`, without `confirmed`, changes nothing and says what would go. Say that the old readings are deleted, **ask for a yes**, and only then call again with `confirmed: true`. The monitor gets a new id: use it from then on.
- **Delete**: `delete_monitor` without `confirmed` deletes nothing and says what would go. Say that its readings and changes are deleted with no undo, **ask for a yes**, and only then call again with `confirmed: true`. If they only want it to stop for a while, offer to pause it instead.

Never send `confirmed: true` on your own.
