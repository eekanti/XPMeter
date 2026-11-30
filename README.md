# XPMeter

A small session XP and gold tracker for WoW Forever. It counts every point of XP
and every copper you earn, and shows where they came from.

## What it shows

- Session XP, XP per hour and active session time
- Level bar with your rested pool shaded, time to level and kills to level
- Breakdown by source, with share of the total:
  - **Kills**: mob XP without the rested part
  - **Rested bonus**: the extra XP rested gave you on kills
  - **Quests**: quest turn-in XP
  - **Exploration**: XP for discovering areas
  - **Other**: anything else the XP bar gained, so nothing goes uncounted
- Gold made and gold per hour, by source:
  - **Coin looted**: gold, silver and copper from mobs, chests and your share of group loot
  - **Items (AH)**: looted items at their usual AH price: the median of the daily lows in Auctionator's last 5 scanned days, so one odd scan doesn't set the price
  - **Items (vendor)**: items with no AH price (or an AH price below vendor), soulbound items and grey items, at vendor price
  - **Quest rewards**: quest money plus the value of reward items
  - Hover an item row to see its most valuable items
- **Items** (title bar button, or `/xpm items`): a scrollable window listing every item counted this session and its value, most valuable first
- A sound when you loot an item worth 1g or more while a session runs (`/xpm sound` turns it on or off)
- Selling to vendors or the AH, mail and trades are not counted: those items were already counted
  when looted, so counting the sale too would count them twice

## Controls

- **Start / Stop**: one toggle. Start begins a session from zero; Stop ends it,
  keeps its numbers on screen and saves it to the history.
- **Pause / Resume**: while paused, no XP, gold or time is counted.
- **Reset**: zeroes time, XP and gold. A running or paused session carries on from zero.

**Mini mode**: click the XP or gold headline (or its +/- box) to fold away that section's source breakdown
(the level bar stays); the box in the title bar folds both. The window remembers what's folded.

A running session survives `/reload` and logging out; offline time is never counted.

## Slash commands

`/xpm` shows or hides the window.
`/xpm start | pause | resume | stop | reset | history | items | mini | sound | debug`

## Look

Uses EllesmereUI's skinning API when EllesmereUI is installed (theme, font,
accent and bar fill); a plain flat dark window otherwise. Item values come from
Auctionator when it's installed; without it every item counts at vendor price.

## Changelog

### 1.2.0 (2026-11-30 18:55 EST)
- Items window: the new Items button in the title bar (or `/xpm items`) lists every item counted this session with its value, scrollable, most valuable first.
- Different "of the X" versions of the same gear are listed separately.
- A sound plays when you loot an item worth 1g or more while a session runs; `/xpm sound` turns it on or off.
- `/xpm` is now the only slash command (`/xpmeter` is gone).

### 1.1.4 (2026-11-29 00:07 EST)
- Fix: AH values came from the lowest listing in Auctionator's last scan, so one odd scan could price an item many times too high or low. They now use the usual price over the last 5 scanned days.
- Gear "of the X" with a short price history or only 1-2 listings counts at most at the price of the cheapest version of that item.
- Fix: disenchanting, prospecting or milling something you looted no longer counts the materials on top of the item.
- Fix: opening a looted lockbox, clam or bag counts what's inside and takes off the container's own value.
- Fix: a loot window that's still empty when it first reports in is read again once it opens.
- Fix: the reagent bag is included when checking your bags for loot and quest rewards.

### 1.1.3 (2026-11-24 20:12 EST)
- Grey (poor quality) items count at vendor price only, never their AH price.

### 1.1.2 (2026-11-24 18:21 EST)
- Fix: looted items weren't counted. Forever hides some loot chat lines from addons, so items are now read from the loot window and counted once you take them (or they land in your bags), quest reward items from your bags right after a turn-in, and coin from your money going up while looting.
- Chat lines Forever hides from addons are skipped instead of raising errors; any other error is now shown once in chat.
- /xpm debug prints what the gold tracking sees, to help track down problems.

### 1.1.0 (2026-11-24 01:50 EST)
- Gold tracking: coin looted, looted items at AH or vendor value, quest money and reward items.
- Gold per hour, item lists on hover, gold in /xpm history.
- Collapsible XP and gold sections, and a mini mode that folds both (title bar box or /xpm mini).

### 1.0.0 (2026-11-17 23:03 EST)
- First release.

## License

MIT, see LICENSE.
