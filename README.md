# Huff N' Puff Tier Ladder Study

Live app: https://richdow.github.io/huff-puff-tier-ladder/

A single-file, mobile-first iPhone web app for studying **tiered spinning ladders** on two separate titles: **Huff n' Lots of Puff** and **Huff n' More Puff**. It is a **logger and calculator only**: you enter what the machine shows, and it does the arithmetic (credits × denomination, meter tags, multiples, cost recovery). It contains **no odds, hit rates or RTP claims**, and no ladder can beat a slot machine over the long term.

It is one self-contained \`index.html\` with no external fonts, images, scripts or network requests, so it works offline once loaded. Strategies, meter tags, the active session and session history are saved in your browser's LocalStorage on your device only.

## Install on iPhone (Add to Home Screen)
1. Open https://richdow.github.io/huff-puff-tier-ladder/ in **Safari**.
2. Tap the **Share** button.
3. Tap **Add to Home Screen**, then **Add**.
4. Open it from the new icon. After the first load it works offline.

## Look and feel
The app opens in a **dark, casino-floor theme** by default, designed for dim lighting. Switch between **Auto / Light / Dark** on the **Info** tab; your choice is remembered. The accent color shifts with the game: burnished gold for Lots of Puff, warm copper for More Puff.

The status card shows **Tier spins** (with the walk-stop notch) and, on Lots of Puff, the **Chair streak** (with 60 ugly / 83 hard wall markers) as two separate readouts. When a walk rule, the 83 hard wall, or a low bankroll stops play, a decision sheet opens with stat tiles and the walk / next tier / override choices. Closing it leaves a compact lock bar with **Open Walk Decision**; spins stay locked until you decide.

## Tabs
- **Tiers**: build 1–6 tiers (denomination 1¢/2¢/5¢/10¢/25¢, credit multiplier or direct dollar bet, planned spins, optional "walk if no recovering feature by spin N" rule with tier-cost or full-ladder recovery). Shows the live ladder cost and the bankroll left. Save, load, duplicate, rename and delete named strategies.
- **Run**: declare a starting bankroll ($200–$600 presets or custom), start a session, then log spins: **Spin · Blank / $0**, **Line win**, **Batch of N**, or **Log feature**. Batches stop exactly at a walk-rule spin (and at the 83 hard wall on Lots of Puff). When a stop is reached, a **WALK** banner locks the spin buttons and offers *Walk away & end session*, *Move to next tier*, or *Override & continue* (logged as non-compliant). **Undo last action** is available.
- **Tags**: edit the Mini / Minor / Major / Grand meter amounts for each denomination, separately for each game.
- **Log**: coin-in, total won, net, features by tier, longest blank stretch (no win and no feature), walk-rule compliance, the event log with celebration replay, session history, and plain-text or JSON export (copy or download).
- **Info**: theme (Auto / Light / Dark), install guide, meter-tag guide, game notes, disclaimer and 1-800-GAMBLER.

## Updating meter tags from the glass
1. Choose the game at the top. Each game keeps its **own** tags.
2. Open the **Tags** tab.
3. Read the Mini / Minor / Major / Grand amounts on the machine for the denomination you are playing.
4. Enter each dollar amount in the matching denomination column. Changes save automatically.
5. Repeat for every denomination you play. **Reset game tags** restores that game's starting values only.

Starting Lots of Puff tags are the values Richard reported, badged **Reported**: **1¢ Minor $50**, **2¢ Minor $100**, **5¢ Minor $500**, **25¢ Mini $250**. Every other Lots of Puff cell is a placeholder shown as a subtle "Set" placeholder. More Puff tags all start empty, labelled "Set from glass", and are never copied from Lots of Puff. A meter pays the tagged dollar amount for the active game and denomination.

## Two games, modeled separately
**Huff n' Lots of Puff (home title)**
- Village / house feature with Straw, Wood, Mansion and Palace tiles, plus Hats and Saws counters. Features: Free Spins (Hats), Buzz Saw, Super Wheel, Palaces Feature, Custom.
- Your observed leave bands at $7.50 (your observations, not odds/RTP): Low ~4–15× ($30–$112.50), Low-mid ~39–46× ($292.50–$345), Mid ~64–74× ($480–$555), Mid-high ~104–112× ($780–$840), High = Major/Grand. **Walk signal: Houses $780+ / Major / Grand.**
- Dead-chair discipline: **60 ugly** shows a warning, and **83 hard wall** locks spins and suggests walking the chair. Both are tracked as spins since the last feature.

**Huff n' More Puff (separate title)**
- House frames Straw, Wood, Mansion (Palace is not part of the base house set), plus Hats and Saws. Features: Free Spins (Hats), Buzz Saw, Mega Hat, Mansions Feature, Wheel Feature, Custom.
- **Houses reset after each bonus, with no carry-over between bonuses or players.**
- The Lots of Puff leave bands and the 60/83 dead-chair rule are not applied to More Puff.

## Starter strategies (pre-loaded; "Restore starters" resets them)
| Template | Game | Tiers | Ladder cost |
|---|---|---|---|
| $7.50 home only | Lots of Puff | 10¢ × 75 = $7.50 × 15 spins, walk at spin 12 if no recovering feature | $112.50 |
| short $15 look | Lots of Puff | 1¢ × 75 = $0.75 × 8 spins (walk 8), then 2¢ × 75 = $1.50 × 6 spins (walk 6) | $15.00 |
| $0.75 × 30 then $10 | More Puff | 1¢ × 75 = $0.75 × 30 spins (walk 30), then 10¢ × 100 = $10.00 × 10 spins (walk 8) | $122.50 |

A feature "recovers" a tier when its win is at least that tier's planned cost (planned spins × bet), or at least the full ladder cost if the tier uses the full-ladder threshold.

## Feature calculator
Total win = feature credits × denomination + meters hit × tagged amount. The multiple is total win ÷ bet. The optional house-tile helper treats each tile value as a multiple of the total bet (credits = count × value × bet credits). Leave it at 0 if unknown and type the credits shown on screen instead. The celebration scales with the multiple: modest under 40×, stronger from 40× to 99×, and biggest at 100× or more.

## Privacy and disclaimer
Everything stays in your browser's LocalStorage. Nothing is uploaded. **Study and logging tool only, not real-money gambling.** If gambling stops being fun, call or text **1-800-GAMBLER**.


## UI/UX audit update

- The app opens on the **Run** tab, and the tab bar order is **Run | Tiers | Tags | Log | Info**.
- Outside an active Run session (and on Tiers, Tags, Log and Info) the status card collapses to a one-line bankroll strip.
- If a session is running on the other game, a compact banner says e.g. "Lots of Puff session active in background" with a **Switch back** button; the other game's tier/chair bars are not shown.
- The WALK decision sheet uses a 2-column tile grid; the chair tile reads "12 spins".
- The feature calculator puts feature chips and the credits / dollar inputs at the top, meters in a 2×2 grid, houses and symbols in a 2-column grid, and shows **Total win** in gold (dark) or green (light).
- **Preview celebration** lives on the **Info** tab. **End session** is a quiet outline button.
- In the celebration, houses with ×0 are dimmed and houses you hit are highlighted.

## Audit fixes and official artwork

- Toast messages appear just above the bottom tab bar instead of at the top of the screen.
- When the other game has a session running in the background, that session's bankroll and net are shown inside the "… session active in background" banner. The strip above keeps the bankroll of the game you are viewing.
- The main spin button reads **Log blank spin (−$7.50)**, using the active tier's bet.
- The **Session summary** numbers on the Log tab are bright and the same size; a positive Net is green and a negative Net is red. The dry-streak labels read **Max dry (no win)** and **Max dry (no feat)**.
- The runner subtitle above the spin pad only shows details that are not already in the status card, e.g. `10¢ × 75 · $7.50 · Tier spent $0.00 / tier cost $112.50`.
- The optional house-tile helper uses plain wording and stays collapsed until opened.
- In dark mode the tier builder has brighter labels and borders, and the tier bet is shown in the game accent (gold for Lots of Puff, copper for More Puff).
- Official game artwork is embedded in `index.html` (WebP data URIs, no network requests). It appears as a banner at the top of the game info card on **Run**, as a faint backdrop behind the feature-win celebration, and as two small thumbnails on **Info**. The **Official artwork** switch on **Info** turns all of it off or on and is remembered.
