# OpenSpy skills

[OpenSpy](https://openspy.pro) helps you find and study direct-response offers that scale: ads, funnel and checkout. These skills teach Claude to do that work with you, in a conversation and in your language.

## Skills

- [**connect-accounts**](plugins/openspy/skills/connect-accounts/SKILL.md): Links your social accounts and your own WhatsApp number, one step at a time, and teaches how to use them.
- [**find-new-offers-daily**](plugins/openspy/skills/find-new-offers-daily/SKILL.md): Sets up a monitor that runs your search every day and shows what is new in your niche. Monitors are part of the paid plan.
- [**find-scaled-offers**](plugins/openspy/skills/find-scaled-offers/SKILL.md): Finds the scaled offers of a niche and country in the open ad libraries, ranked by active ads and days running, without the big brands.
- [**follow-monitors**](plugins/openspy/skills/follow-monitors/SKILL.md): Tells how your monitors are, explains each number and pauses, renames or deletes them when you say so. Monitors are part of the paid plan.
- [**manage-account**](plugins/openspy/skills/manage-account/SKILL.md): Says what your plan has and what is left, changes your preferences and reports problems. Payments and account changes stay on the site.
- [**organize-saved**](plugins/openspy/skills/organize-saved/SKILL.md): Finds what you saved, proposes how to organize it in collections and applies it, asking before anything is removed. Saving a new link is part of the paid plan.
- [**save-and-share**](plugins/openspy/skills/save-and-share/SKILL.md): Keeps your searches and makes public links of what you saved, asking before anything is published or deleted. Saving a search is part of the paid plan.
- [**study-offer**](plugins/openspy/skills/study-offer/SKILL.md): Walks you through one offer, part by part, explaining the score, the ad tests, the funnel, the seller's conversation and the ads, and what to do next.
- [**transcribe-video**](plugins/openspy/skills/transcribe-video/SKILL.md): Transcribes a sales video or an ad's audio on your own computer, for free, with the time of each line.
- [**view-funnel**](plugins/openspy/skills/view-funnel/SKILL.md): Walks an offer's funnel in a browser on your own computer, for free, up to the checkout, and shows each page and the price.

## Install

**In the Claude app:** open Customize > Plugins > Add marketplace, paste `open-spy/skills` and install the `openspy` plugin.

**In Claude Code:**

```sh
claude plugin marketplace add open-spy/skills
claude plugin install openspy@openspy-skills
```

## Connect OpenSpy

The skills use the OpenSpy connector to search, monitor and save offers. Sign in to your account and follow the steps in [Connect AI](https://openspy.pro/home?modal=ai). What runs on your computer (transcribing a video, walking a funnel) needs a Claude that can run programs on it.

## About these files

This repository is generated. Do not change files here: the next publish replaces them.
