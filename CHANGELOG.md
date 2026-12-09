# Changelog

## 2026-12-09 (branch `weapon-jobs`): weapon jobs rules and the Jobs Range test room
Spec: `docs/specs/weapon-jobs-spec.md` (project doc `claude/weapon_jobs_v1`). Lesson from Devil May Cry: each weapon gets a clear job, not a damage tier.
- **Audit (old rules, Worth 0.50, matching builds, no tags):** damage per $ was GLD 6.8, RED 4.0, BLU 20.0, GRN 4.0. GLD and BLU ignored Worth for damage; RED and GRN scaled linearly (the doc says Worth^0.7).
- **One round = one damage value** under the new rules: `roundDmg` (55) x Worth^`dmgExp` (0.7) for every frame. GRN Full-Auto fires every `grnRate` (0.14 s, was 0.085). A full BLU charge bills `chargeRounds` (3) rounds into one bolt; an early release bills 1 round at 0.5-1.5x. Result: 6.8 damage per $ for every build at Worth 0.50.
- **Job edges:** RED Pump pellets stagger `pumpStun` (0.15 s) and knock back x`pumpKb` (1.5); GRN Full-Auto rounds get a x`grnWhiz` (1.5) near-miss sphere; the BLU full-charge bolt gets +`boltPierce` (1).
- **Variety combo:** a kill with a different job (frame, or melee) than the last kill adds `varietyT` (1.5 s) to the combo timer and pops SWITCH-UP.
- **Second weapon slot:** two guns, swapped instantly and free with **X**, the **mouse wheel** or **LB** (LB stays next card when you carry one gun; the D-pad still picks cards). Each gun keeps its own cooldown, chamber and tags; a held Charge is lost on swap. Only the Jobs Range hands out a second gun so far.
- **Jobs Range** (new morning-paper button): a sandbox room with the market frozen at 0.50 (MARKET pad toggles it live), no Director, no APR, free deaths, $5,000 cash and $100k card limits. Slot A is your gun, slot B a matching build with another job. A rack swaps the gun in hand for any full brand build. Pads call RUSH, HORDE, PRIORITY, RANGE and MIXED encounters, CLEAR the room, toggle the MARKET and RESET STATS. A HUD card shows both slots, swaps, switch-ups, combo and a per-job table of spend, damage, damage per $ and kills. Nothing is saved.
- New Tuning section **Weapon jobs (trial)**: `jobRules` (0 = off in normal runs; the range always uses the rules), `roundDmg`, `dmgExp`, `grnRate`, `chargeRounds`, `boltPierce`, `pumpStun`, `pumpKb`, `grnWhiz`, `varietyT`.

## 2026-12-01 (branch `early-room-counts`): fewer enemies in combat rooms 1 and 2
- **Combat room 1 runs at 25% of its current head count; combat room 2 at 50%.** Applies in every wing, on top of the global `enemyScale`. Covers the scripted waves, the Temp pack that rides with each wave, the Director's reinforcement cap and bulk orders while you're in the room, and the extra units the Director pre-loads into those rooms.
- Two new Tuning entries: `room1Scale` (.25) and `room2Scale` (.5). Every count still rounds to at least 1, so room 1's waves are now a single scripted enemy plus about 2 Temps, and the Director's bulk orders (minimum 3 Temps) don't fire there.
- Rooms 3, 4 and the boss arenas are unchanged.

## 2026-12-01 (branch `hud-damage-card-bar`): damage numbers on tag badges; the card is the credit bar
- **Tag badges show damage, not letters.** The row of impact-tag badges (CL, SH, EX…) now shows how much damage each tag dealt, in the tag's brand colour and firing order. `-` means the tag dealt no damage itself (Holdover, Accelerant, a Cluster with nothing to split). Over 999 reads as `1.2K`.
- **Fragments and shards report back.** Fragment damage is split across the tags that made the fragments, in proportion to how many each added (Shrapnel 20 + Cluster 20 → half each). Flechette shards count for Flechette.
- **The breakdown sits under the target**, so it no longer collides with the running total that floats above it. Badges widen to fit their number and the row spaces itself to the widest badge.
- Capacitor release, the Dual Feed cancel burst and the Tag Bench preview lane use numbers too. Status triggers (BU, RA, ST, DV) and enemy reaction pops (HS, SL…) keep their letters: they report a state, not damage.
- **The card is the credit bar.** The old 6 px bar is gone. A card's unused credit is dark with brand-coloured text; used credit fills the card left to right in the brand colour with ink text, with a hard ink edge at the fill line. A dashed line marks where the Valued Customer zone starts; past it the fill turns to stripes that tighten and shift from yellow to pink as the card nears its cap, and the card flashes at the cap. Same treatment on the card in the reader and the cards in the wallet. Owed / limit now reads at full strength.

## 2026-11-30 (branch `boxy-bros`): the Boxy Bros are the RED boss; one boss per day; win and game over
Spec: `claude/store_structure_v1` (Store bosses) and the design reference (Target System, Win and lose conditions) in the Production Management project.
- **The BOXY BROS hold the RED store only.** GLD, BLU and GRN bosses aren't designed yet, so each of those boss rooms has a single **STAND-IN BOSS** (the old Big Box AI with its telegraphed charge, `hp_standin` 1900).
- **Big Bro:** extra large (`bigR` 52) and slow (`bigSpd` 55). Walks you down and slams for `bigDmg` 22 when he reaches you. No charge.
- **Lil' Bro:** runs laps of the arena edge (`lilEdge` 60 px in from the walls, `lilSpd` 190), flipping direction now and then, and fires a 3-shot spread whenever he can see you.
- **Two health bars:** a BOXY BROS panel at the top of the screen during the fight, one bar per Bro (stand-in bosses get one).
- **Rage:** when one Bro goes down the other enrages: move x`rageSpd` (1.5), attack / fire rate x`rageAtk` (1.5). Tell: a steam burst on enrage, then a constant coolant-cyan glow; his bars turn cyan and read RAGE. Replaces the old +30% speed.
- **Adrenaline:** before rage, a hit on a Bro can start RED's Adrenaline (`bossAdr` 0.5 chance per reaction roll; later hits stack and refresh it as normal). Bosses take no other reaction. Rage doesn't stack with it: an enraged Bro drops his stacks and gains no more.
- **Each store has its own BossUpgradePool.** Pay-to-pass and HUB door fees only strengthen the boss of the store they were paid in. The Bros share the RED pool, but each fee's HP goes to **one Bro or the other** (seeded roll). The boss file shows each Bro's HP multiplier and which Bro every upgrade went to. The Director's free upgrade (enemy damage / kill payouts) is unchanged and still store-wide.
- **One boss per day:** beating a store boss shuts the other stores for the day, and the day ends (Walk Home settlement) as soon as you're back in the hub, by ride or on foot.
- **Beaten bosses never come back:** saved in the browser (`indebted_bosses_v1`). Their store stays shut on later days, and the morning paper replaces their story with an **ad featuring Ed**.
- **Morning paper:** a Store bosses section with one story per boss (Boxy Bros for RED, a stand-in story for the rest) and a count of bosses beaten. Ad copy and the stand-in stories are placeholders.
- **Win:** beating the fourth boss wins the game (You win screen). **Game over:** hitting 0 HP with zero Savings ends the game at once, with no Medical Bill respawn. Both screens offer **Start a new career**, which resets Savings, card tiers and beaten bosses (the gun, tags and settings are kept). Savings only drops through card tiers in this build (no morning withdrawal yet), so game over is rare here.
- New Tuning values: `bigSpd`, `bigR`, `bigDmg`, `lilSpd`, `lilEdge`, `rageSpd`, `rageAtk`, `bossAdr`, `hp_standin`.

## 2026-11-29 (branch `red-dash-shove`): the RED dash shoves shelves and crushes
- **Ramming a shelf ends the dash and shoves it.** Below 100% RED card power it's the old nudge. From 100% up the shelf slides for real: `shoveD1` 60 px at 100%, `shoveD2` 120 px at 200%, `shoveDMax` 200 px at max power. Heavy shelves go as little as half as far. Merch spills off the shelf and the screen shakes. Ed no longer tunnels through shelves at dash speed.
- **A shoved shelf stays where it lands** (no spring back to its spot) until the store resets on a death. It stops on walls, closed doors, other shelves and **door gaps**, so it can't block a doorway. The pathing grid updates once it stops.
- **Crush:** a shoved shelf carries enemies in its path. If it pins an enemy against something solid while moving faster than `crushSpd` (60 px/s): enemies up to `crushMass` (1.4; Temps, rushers, ranged, buffers, flankers, dropshippers) are **CRUSHED**, which counts as a normal kill with its rebate. Heavier ones (tanks, bosses) take `crushDmg`, get stunned for 1 s, and stop the shelf (**PINNED**).
- New Tuning values: `shoveD1`, `shoveD2`, `shoveDMax`, `crushSpd`, `crushMass`, `crushDmg`.

## 2026-11-29 (branch `card-upgrades`): card tiers and perks at the morning paper
Spec: `claude/card_upgrades_v1` in the Production Management project.
- New morning paper section **Card upgrades**. Each card goes from tier 1 to 5. A tier-up costs `tierCost` x next tier x the brand's opening Worth, paid from **Savings**. It raises the limit (`cardLimit` x 1 / 1.5 / 2 / 3 / 4) and slows the Valued Customer fill (0.50 down to 0.30), and you pick one of that brand's six perks (some need tier 3).
- **Swap** a perk for `respecFee`, only at the morning paper.
- **Lock:** once a run is under way (you've left the apartment), the section and its buttons show a 🔒 and can't be used until the next morning paper.
- **Savings** is new and saved in the browser (starts at `startSavings`). At the Walk Home (win or leave early), cash on hand plus the performance bonus are deposited; a run that ends at 0 HP deposits nothing. The run still starts with `startCash` (no withdrawal step yet).
- All 24 perks are live in the store. Ability and Player perks work whenever the card is in the wallet (all four always are); Finance perks only touch their own card. The HUD cards show T1-T5 instead of LV.
- Two perks are adapted to this build's WALLET games: **Harvest** (GRN) doubles the beat game's streak bonus (the doc says Tetris rows), and **Target Lock** (BLU) runs the whole Galaga game 20% slower.
- New Tuning section **Card upgrades**: `startSavings` (1000), `tierCost` (400), `respecFee` (100).

## 2026-11-29 (branch `store-structure`): store layout re-tool, tag rooms replace the level-up draft
Spec: `claude/store_structure_v1` in the Production Management project.
- **Every wing is now a store:** FREE SAMPLE -> C1 -> ADD-ONS 1 -> C2 -> ADD-ONS 2 -> C3 -> ADD-ONS 3 -> C4 -> ADD-ONS 4 (boss file) -> BOSS. Each brand gets a new fourth combat room (GLD The Collection Plate, RED Press Shop, BLU Data Centre, GRN Cold Storage) with its own two waves; the old arena is now the boss room. The world is wider (everything shifted +2800 x and y) to fit the longer wings; the minimap now shows a window around Ed.
- **Free Sample room:** three tags of the store's brand on plinths. Take one (E, free) and the other two lock for the day, including after a death. The HUB door locks behind you once you're in; paying the HUB door fee (`hubFee`, x1.5 at Director tier 3) opens it and feeds the boss.
- **Add-on rooms:** three tags from all four brands, each priced tag brand Worth x `tagShopK` x width and billed to the selected card. Buy any or all. Bought and sampled tags go to the **inventory** (the gun's stock; **I** shows it) and stay with the gun across days. Each add-on room has a **workbench** (E) that opens the Tag Bench mid-run to install them; parts and ammo still change at the morning paper.
- **Boss file:** in ADD-ONS 4 a panel shows the BOXY BROS' literal stats (HP, hit, speed, rebate), the upgrade pool and every upgrade your fees bought. It updates live.
- **Pay to pass:** now on every combat room's exit door. Paying (`gateFee`, at the exit) skips the room and removes its enemies; the fee feeds the boss and buys a Director upgrade. The PayWindow timer (and `gateWindow`) is gone.
- **After the boss:** a RIDE kiosk by the boss room door (`rideFee`) takes you to the hub, or walk back (the HUB door opens free). Once you're back in the hub that store **closes for the day** (CLOSED sign, can't be re-run, contracts included).
- **Death in a store** (replaces CLOSED FOR CLEANING): every enemy is cleared, that store resets (rooms, doors, add-on stock, merch and shelves) and you respawn in its Free Sample room. The sample stays taken; inventory and installed tags are kept.
- **Level-up draft removed:** spending no longer levels cards in the store (cards will tier up at the morning paper, `claude/card_upgrades_v1`). Draft code is still in the file but never opens. The HUD's PERKS line now shows installed / inventory tag counts.
- Tag Bench: the free catalog is hidden unless `tagCatalog` is 1 (sandbox). New first-time notice: Free Sample. Pay to pass and Medical Bill notices rewritten.
- New Tuning section **Store layout**: `tagShopK` (100), `hubFee` (80), `rideFee` (40), `tagCatalog` (0).

## 2026-11-28 (branch `cleaning-lockdown`): death wipes enemies, wing closes for cleaning
- Going down (with the Medical Bill covered) now deletes every live enemy in the store. The Entrance shooting targets stay. Enemy shots are cleared.
- The wing Ed went down in is **closed for cleaning**: a yellow-striped barrier drops across its hub entrance, with a CLOSED FOR CLEANING sign on the hub side, a ticker headline and a banner. If the checkpoint was inside that wing, Ed respawns in the hub.
- The lock lifts the next time Ed goes down (and the wing he goes down in locks instead, if any), or when any BOXY BROS boss is beaten.
- Rooms entered but not cleared, in any wing, go back to fresh so they re-run on the way back in, rather than counting as cleared once their enemies vanish. Cleared rooms, open doors and the pay gate stay as they were. An unfinished boss fight resets and restarts on re-entry (replaces "a boss fight starts over" on respawn).
- A courier carrying a market event is deleted with everything else, so that event expires.
- Medical Bill first-time notice and the help text updated to match.

## 2026-11-28 (branch `music-tracks`): music tracks
- Added nine FLOW Music tracks under `assets/music/`: one hub/corridor track plus an explore and a combat track for each brand (GLD, RED, BLU, GRN). Files are named `<brand>_<explore|combat>_<title>.mp3`; `assets/music/README.md` maps each file to its slot.
- Brand Wings plays them. The hub track plays in the Hub, Entrance, Street, menus and Orientation; each wing plays its brand's explore track; combat switches to that brand's combat track while the current wing room is entered but not cleared, a boss arena is live, or an enemy can see Ed. Combat starts at once and holds for 4 s after the fight ends so stragglers don't flicker it. Tracks crossfade over 1.5 s, and a faded-out track pauses and picks up where it left off. Paused screens, the draft and menus duck the music to 35%. Music starts on the first key or click (browser autoplay rule).
- New Tuning section **Music**: `musOn`, `musVol` (0.45), `musFade` (1.5 s), `musHold` (4 s), `musDuck` (0.35). Separate from gun audio; `sfxOn` doesn't mute music.

## 2026-11-28: Ed walk cycle
- Ed now has legs: two black boots on grey exoskeleton shins stride out from under the body along the direction of travel, after OTXO. The stride follows movement, not aim, so strafing and backpedalling read. Cadence comes from distance covered (so GLD sprint and slowdowns change it on their own); feet settle side by side when he stops; legs tuck while airborne and don't stride on teleports. Tunables in `WALK` (stride, cycle length, hip width, foot size).

## 2026-11-28: Brand Wings is the main prototype
- `index.html` at the repo root is now Brand Wings (was the Store Slice). The Store Slice is archived at `prototypes/store-slice/`; `prototypes/brand-wings/index.html` is a redirect to the root.
- Ported the Store Slice's **Graphic Realism art pass** into Brand Wings: dark concrete walls with a lit top edge; one hard cast shadow down-right under walls, shelves, machines, pedestals, merchandise, enemies and Ed; painted-metal shelves with price tags; brand machines and the hub's wing signs brighten and dim with live Worth (`signLit`) and go dark at Floor; the wing signs are now physical signs with a black offset backing plate; a thermal receipt drops on the floor per pull (capped at 160); minimap walls in concrete. Floors stay the ad-tile mosaics; with `floorMosaic` at 0, shared spaces fall back to concrete with pour joints.
- Ported the **per-brand display fonts** (GLD Bebas Neue, RED Barlow Condensed 900, BLU DM Mono, GRN DM Sans 700): stock tile names, room-clear banners, Tag Bench cards, part groups and catalog, punchable machine labels, wing room names on the floor, hub wing signs, WALLET game titles and the Orientation pedestals. Numbers and prices stay in Space Mono, now with tabular figures.

## 2026-11-28 (branch `tutorial-onboarding`, from `chamber-triggers`): Orientation rooms 1-4 and first-time notices
- Brand Wings: new **Orientation** (New Customer Onboarding), started from the morning paper's Orientation button. A row of rooms below the store, one concept per room; each exit opens when you do the thing, not when you read about it. Design doc: `tutorial_onboarding_v1` in the project. Built: 1 Lobby (move, aim, turnstile; heavy shelf you can only nudge), 2 Loss Prevention (HAND OF THE MARKET on six dummies in clusters, optional merch smash), 3 Showroom (four pedestals, each a complete brand build; trigger pull gives a red DECLINED // NO CARD ON FILE), 4 Teller Window (withdraw $1000 of sandbox Savings to cash, card into the reader, fire one paid round). Rooms 5-11 are listed but not built.
- Orientation runs as its own run: market frozen, no Director, no APR, deaths free (respawn at the room start), sandbox cash discarded at the end. HUD pieces appear as rooms unlock them (gun module after the Showroom, card reader after the Teller, card rack later). Pause menu adds Skip this room and Leave Orientation.
- The build taken in the Showroom becomes the Day 1 gun on the morning paper (replaces the saved loadout).
- First-time notices ("Terms & Conditions" slips), once per browser: The Morning Paper and Settlement / Run over show inline on those screens; Pay to pass, Sudden Death and Medical Bill pause play the first time they happen, but only once nothing that can see you is within ~520 px. Hide toggle on each slip; every notice seen is kept under **Fine Print** (pause menu and morning paper). Orientation never queues them.
- Not covered yet because the systems aren't in this build: contract notices, wing-reset notice, loan offers at 0 HP (the Medical Bill notice describes the current checkpoint respawn).
- World height 5180 -> 6060 to fit the Orientation row; the store minimap keeps its old bounds.

## 2026-11-25 (branch `art-pass-graphic-realism`)
- Store Slice (`index.html`): first art pass toward **Graphic Realism** (art_direction_v1 in the Production Management project). Rendering only; no mechanics, values or seeded rolls changed.
  - Floors are neutral concrete with pour joints; walls are dark concrete with a lit top edge instead of flat black.
  - One hard cast shadow, down and to the right, under walls, shelves, machines, merchandise, enemies and Ed. Enemies keep their accent offset on top of it (accent in the shadow zone).
  - Shelves are painted metal with white price tags along the aisle edge.
  - FIRE brand space: pink floor replaced by concrete with a painted RED zone line, and the label is now a physical sign with a black offset backing plate.
  - Brand signage and brand machines brighten and dim with live Worth (`signLit`: 0.3 + 0.7 x Worth) and go dark at Floor.
  - Each pull drops a thermal receipt on the floor to the left of the chamber (capped at 160; uses `Math.random`, not the day seed).
  - Minimap uses the concrete palette. All values live in the new `ART` constant.
- Open conflict: `docs/specs/level-design-guide.md` says every district surface takes its brand hue with no grey; art_direction_v1 proposes a mostly neutral world with brand color reserved for things that matter. Needs a decision before the brand-wings level gets the same pass.

## 2026-11-25 (branch `chamber-triggers`): landscape phone HUD
- Brand Wings: any window 540 px tall or less gets a compact HUD. Top strip (~24 px): news ticker on the left, the four stock tiles on the right as single-line price chips. Bottom strip (~50-65 px): HP and bar on the left, card reader + cash + ammo price side by side in the middle, cards 1-4 as a 2 x 2 grid on the right (the card in the reader is dimmed).
- Hidden on phones: insurance rate rows, stock sparklines and 1-minute deltas, the perks line, the wallet illustration, gun debug rows. The DEBUG button reads DBG [T].
- WALLET mini game is scaled to 60% and sits above the bottom strip; the prompt and banners are smaller. Below 760 px wide (iPhone SE) the reader and card grid narrow further.
- Desktop layout unchanged.

## 2026-11-25 (branch `chamber-triggers`): controller support
- **Gamepads** (Backbone and any standard Xbox-layout controller) via the Gamepad API. Twin-stick: left stick moves, right stick aims (the last aim holds when centred). RT fires, LT is the chamber trigger (the WALLET game's button while the wallet is up), RB punch, LB next card, D-pad up/right/down/left = cards 1-4, A dash, B hop, X use, Y WALLET, L3 sprint, R3 zap, Menu pause/resume, View debug.
- Menus: A presses the screen's main button (start, resume, end screens); B closes the Tag Bench. Draft: X / A / B pick 1 / 2 / 3, Y rerolls. Moving the mouse hands aiming back to it.
- The chamber label and WALLET prompt show controller buttons (LT, Y) while the controller is in use. The Controls panel lists the layout.
- Not done yet: the mobile view (touch layout, sizing for a phone screen) and the Tag Bench / Loadout pickers, which still need a mouse or touch.

## 2026-11-25 (branch `chamber-triggers`, trial on top of `floor-mosaics`)
- **Controls:** **RMB is the chamber trigger**; **LMB still fires**. **F** stays melee; RMB no longer punches. With the WALLET up (R), RMB is the mini game's button as before and the chamber trigger is off; LMB still fires.
- **Chambers are now triggerable actions on RMB** (`chTrig`, 0 = the old passive chambers).
  - **GLD Cycle:** three chambers, each loaded with its own ammo brand and its own tag slot. RMB turns the drum to the next chamber and switches your ammo. You pick the three ammo brands under Loadout (default GLD / RED / BLU). Buying ammo at a machine loads it into the chamber you're on. The drum no longer advances on each shot.
  - **RED Triple:** RMB loads one more round into the next pull, up to `blastMax` (5) in total. The pull fires them as a fan (`blastFan`), every round charged to the card, then the blast resets. All three tags still go on every round.
  - **BLU Deep:** a second weapon slot. The sidearm has its own frame, barrel and ammo (no tags), set under Loadout (default GLD Pistol / GLD Fast / BLU Stun). RMB turns it on or off. While on, it fires at the nearest enemy in sight within `sideRange`, charged to the card in the reader, at the frame's rate x `sideRate`. A declined card switches it off. +2 durability still applies.
  - **GRN Burst:** RMB gives `btDur` (2) s of bullet time. Enemies, enemy shots and physics run at `btScale` (0.3), while you, your rounds and the market run at full speed. Then there's a `btCd` (10) s cooldown. The old +1 charge per 10 rounds is off.
- A label under Ed shows the chamber's state (chamber + ammo, blast count, sidearm on/off, bullet time ready/cooldown); the screen tints green during bullet time. Each trigger plays that chamber's Round Foundry sound.

## 2026-11-25 (branch `floor-mosaics`)
- **Gun audio from the Round Foundry.** Brand Wings now plays the Foundry's synthesized weapon sound on every pull, each layer voiced by the brand of the part that makes it: card terminal (the card in the reader), frame, chamber, barrel, ammo in flight (ammo brand) and receipt printer (chamber brand). Impacts play the ammo brand's hit; loaded tags colour the sound (GLD shine, RED drive, BLU pitch jitter, GRN bloom echo) and ring out after the first hit of each pull, 0.25 s apart. A declined card plays the decline buzz and a dry frame. The BLU Charge frame's whine plays while you hold the charge and cuts off if you release early.
- Foundry offsets before the trigger are clamped to 0 (the game can't play ahead of the shot). Impacts are throttled to one per 45 ms so Full-Auto and Scatter pellets don't pile up. Audio uses `Math.random`, so seeded runs are unchanged; it's off in headless runs.
- New tunables (Gun audio): `sfxOn`, `sfxVol` (default 0.5), `sfxReceipt`.
- **Enemy blood** in the enemy brand's contrast colour (GLD purple, RED coolant cyan, BLU arc orange, GRN bloom magenta). Every hit throws a few small speckles along the shot (more for bigger hits, `bloodHit` caps it); a death leaves a large pixel splotch with a darker core plus a ring of drops (`bloodDeath` sets its size). Drops stamp into stain canvases made only where fights happen, so stains last the whole run cheaply; landed blood is darkened so fresh drops read brighter. Drones and practice targets don't bleed. Toggle with `bloodOn`.
- Brand Wings: floors are now **ad-tile mosaics**. Every 20 px floor tile is a rented ad; colour follows location. The Entrance and Hub are public newsprint black and white; each wing uses only its brand's tone-board 950–600 (600 ink on 950/900 vinyl, alternating room to room), so step 500 stays reserved for things you can shoot, punch or pick up.
- Ink coverage per tile (five value bins) makes the tiles add up to a picture: each wing's room 1 and arena carry the brand logo (sampled from `assets/brand/`), and the Hub carries IDE with a smile under it (first pass used Ed's cracked smiley mask).
- Market link: below `mosVacAt` Worth a brand's tiles go vacant and fall back to public paper; at Floor the whole wing empties until Recovery. Brand tiles spill out of each Hub door, farther the higher that brand's Worth (`mosSpill`).
- Walls get a thin concrete rim and BLU's switched-off Beta panels a light outline, so both still read on the dark brand floors.
- Performance: tiles are baked into 320 px chunk canvases and only chunks whose look changes are re-baked (visible first, a few per frame). Measured in headless Chrome at 1440 × 900: about +0.5 ms per frame over flat floors; baking every chunk takes about 80 ms in total, spread over play as chunks come into view.
- New tunables (Floor mosaics): `floorMosaic` (0 = old flat room colours), `mosVacAt`, `mosSpill`.
- Noise pass: new `mosDetail` tunable, default **1 = quiet**. The fill now carries each tile's value; only tiles inside a mosaic hold an ad, printed 15% off the fill with one header bar and two lines (no borders or photo blocks); every other tile is plain vinyl; grout drops to 20%. Hub spill is a solid, tinted patch with a ragged edge instead of dithered speckle. `0` = flat tones only, `2` = the first busy pass.

## 2026-11-24
- Added `prototypes/brand-wings/`: a new level built on the Store Slice (`index.html` is unchanged). You start in the same Entrance; its north door opens into a central HUB, and four linear brand wings hang off it (BLU west, RED east, GLD and GRN north), playable in any order.
- Every wing runs R1 entry -> R2 signature room -> pay gate -> R3 gauntlet (checkpoint + that brand's ammo / health / buff machines) -> R4 arena. Clearing R1 opens R2; R3 clear opens the arena; the arena door locks until the bosses are down.
- Rooms: RED Loading Dock, Conveyor Lanes (belts push you sideways), Foundry Aisle (corridor with flanker bays), Crucible (pit and pillars). GLD Atrium (stepped diamond, relic on the altar), Procession (pews), Tithe Hall (V-pockets), Sanctum (octagon round a dais). GRN Produce Market, Greenhouse Stacks (two cubes swap on a timer), Fulfillment Maze (courier terminal), Canopy (cube rings). BLU Lobby (relic on the mezzanine), Server Hall (racks you can zap or hop through), Beta Floor (panels swap every 9 s with a warning flash), Keynote Stage.
- Wing enemies take the wing's brand (scripted waves always, Director spawns 70%, Temps 75%). One Director budget across the store, spent only in the wing you are in; RED leans Kill, BLU leans Drain (Taunt and Trick are not built yet).
- Placeholder: every arena uses the BOXY BROS pair in the wing's brand, which means four boss fights in one day against the one-Target-per-day design.
- Exit is the Street door on the Entrance's left wall: with all four arenas cleared it's the Settlement; leaving earlier ends the run and forfeits the loot bag.
- New tunables: `beltSpd`, `panelEvery`, `panelWarn`. Minimap is taller (300 x 180) to fit the wider store.

## 2026-11-23 (branch `brand-fonts`)
- Store Slice (`index.html`): per-brand display fonts, using the same mapping as the earlier prototypes. GLD = Bebas Neue, RED = Barlow Condensed 900, BLU = DM Mono, GRN = DM Sans 700. Applied to ticker tile names, market/event banners, Tag Bench tag cards, part labels and catalog, punchable machine labels, the RED brand space sign and WALLET game titles. Numbers and prices stay in Space Mono (now tabular figures). Font data lives in `[data-bf]` CSS rules and `BRAND[b].type` / `bfont()` in JS.

## 2026-11-23
- Added `docs/specs/melee-spec.md`: HAND OF THE MARKET melee hits now shove nearby enemies (neighbor kickback), and there are four brand strikes alongside the default: RED Rapid Deployment (short and quick), BLU Wire Transfer (fast and long), GRN Diversification (wide and arcing), GLD Tithe (heavy overhead slam). Mechanics Inventory rows 6.2–6.3 and the README docs table updated.
- Store Slice: removed the gun view from the bottom HUD; the panel now holds only the card reader, cash and ammo price per pull.
- Store Slice (`index.html`): the level now runs vertically. You start in the Entrance at the bottom and move up through Seg 1-3 to the Arena at the top. The layout is the same plan rotated 90° (`tp`/`tr`/`toPlan` helpers), so the FIRE brand space now sits on the right of Seg 2.
- Store Slice: 300 px of extra floor below the Entrance so the bottom HUD doesn't cover the start; practice targets moved to a column on the Entrance's right wall.
- Store Slice: the four brand stock tiles now sit in one row under the full-width news ticker; progress panel, DEBUG button and debug panels hang below the row.
- GRN enemy reaction bias changed from Task Force (regroup) to **Scatter & Flank**: shot or near-missed, a GRN enemy hops sideways off your aim line (groups alternate sides), then paths to a spot 60–120° off your facing and re-engages from there. Falls back to Break Sightline if no flank spot is found; counts toward the 3-repositioner cap (over the cap it only scatters); 6 s cooldown; not used by Flankers or Couriers. Weights: Flank +40, Sightline +10, Hesitate −15, Push −25. New tuning values replace the Task Force ones; badge is FL.
- Synced `docs/design/design-reference-v2.md` to the current Design Reference (2026-11-23), which also brings in the 2026-11-22 market fixes pass and the Enemy Reactions section.
- Updated the Store Slice Prototype (`index.html`) to the latest artifact version: pixel-art level effects, damage-only enemy numbers colored by ammo, room progress tracking, and the Director halting in cleared rooms.

## 2026-11-20
- Initial import of the Store Slice Prototype from its Claude artifact (version of 2026-11-19).
- Added 15 earlier browser prototypes under `prototypes/`.
- Added design docs (Design Reference v2, AI Director v0.2) and specs (Market, Credit Card, Mechanics Inventory, Level Design Guide) as Markdown.
- Added brand logos, tone boards and the rules sheet under `assets/brand/`.
