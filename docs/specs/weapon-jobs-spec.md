# Weapon Jobs (v1)

*Drafted 2026-12-09. Status: rules and a test room built on branch `weapon-jobs` of indebted_browser (the Jobs Range, off the morning paper). Not yet on in normal runs: Tuning `jobRules` = 1 turns them on there.*

## The lesson

From Devil May Cry: **give each weapon a clear job, not a damage tier.** Players rotate weapons when each one answers a different problem. They stop rotating when one weapon is simply better.

For InDebtEd that splits responsibility:

- **The frame (plus its chamber trigger) decides the job:** what a gun is for and how it delivers rounds.
- **Worth decides the economics:** what a round costs and how hard it hits today. Worth never changes which job a gun does. A crashed GRN gun is a cheap suppressor, not a worse GLD gun.

## Audit: the four brand builds before this change

Browser build, matching brand sets (frame, chamber, barrel, ammo), no tags, 10 s of fire at a neutral target with every brand's Worth fixed.

| Build | Frame | DPS @ 0.50 | Damage per $ @ 0.25 | @ 0.50 | @ 0.85 |
|---|---|---|---|---|---|
| GLD | Pistol | 187 | 13.6 | 6.8 | 4.0 |
| RED | Pump Double | 56 | 4.0 | 4.0 | 4.0 |
| BLU | Charge (full) | 70 | 40.0 | 20.0 | 11.8 |
| GRN | Full-Auto | 198 | 4.0 | 4.0 | 4.0 |

Findings:

1. **The builds were tiered before Worth had a say.** At equal Worth the BLU Charge got 5× the damage per dollar of RED and GRN.
2. **Two damage models were in use.** GLD (34 flat) and BLU (100 flat) ignored Worth for damage. RED and GRN scaled linearly with Worth, not by Worth^0.7 as this reference specifies. So a market swing changed the RED/GRN ranking but not GLD/BLU's.
3. **RED had no job edge.** It was the lowest single-target DPS *and* the lowest efficiency, with nothing that paid it back against crowds.

## Rule 1: one round = one damage value

Every round from every frame does the same damage at the same Worth:

> **RoundDamage = 55 × Worth^0.7** (browser value; 33.9 at Worth 0.50)

Price per round is unchanged. Frames now differ only in **how rounds are delivered**: rate, spread, count per pull, charge. Every frame gets the same damage per dollar *on a hit*. Its real efficiency depends on how well its job fits the fight, which is the point.

- **GLD Pistol:** unchanged (0.18 s, no spread). 34 → 33.9 damage at 0.50.
- **RED Pump Double:** unchanged delivery (2 rounds a pull, 0.75 s). Each round now hits as hard as any other.
- **GRN Full-Auto:** fire interval 0.085 → **0.14 s**, so its DPS stays close to where it was now that each round hits harder.
- **BLU Charge:** a full charge **bills 3 rounds into one bolt** (3× price, 3× damage, about 100 at 0.50, the same as before). A released-early shot bills 1 round at 0.5–1.5× damage, scaling with charge. Before this, a full charge cost one round for 3× damage.

After the change (same test, `jobRules` on):

| Build | DPS @ 0.50 | Damage per $ @ 0.25 | @ 0.50 | @ 0.85 |
|---|---|---|---|---|
| GLD Pistol | 186 | 8.3 | 6.8 | 5.8 |
| RED Pump Double | 95 | 8.3 | 6.8 | 5.0 |
| BLU Charge | 71 | 8.3 | 6.8 | 5.8 |
| GRN Full-Auto | 223 | 8.2 | 6.7 | 5.7 |

Damage per dollar now depends only on Worth (cheap brands are more efficient per dollar, expensive brands kill faster), which is what the Worth^0.7 rule was meant to do. RED's lower figure at 0.85 comes from pellets missing at range, not from the rules.

## Rule 2: every build has a job

| Build | Job | Enemies it answers | Job edge (new) | Why it already fit |
|---|---|---|---|---|
| **GLD Cycle (Pistol)** | **Precision** | Stalling tank, buff unit: priority targets | none needed | No spread, fastest barrel. The three-chamber trigger switches ammo brand mid-fight, so it's the gun that exploits the day's stances. |
| **RED Pump** | **Crowd control** | Rushers, Temp hordes, GLD pushers | Pump pellets **stagger 0.15 s** and knock back **×1.5** | Packs up to 5 rounds into one blast. Pairs with the dash shelf-crush. The right answer to RED enemies: one big hit beats chip damage that feeds Adrenaline. |
| **GRN Full-Auto** | **Suppression** | Hordes, GRN scatter-and-flank groups | Near-miss whiz sphere **×1.5** | Near-misses already buy Hesitate, and GRN ammo is the cheapest. Bullet time helps track scatterers. Weak against RED by design (chip feeds Adrenaline). |
| **BLU Charge** | **Range & picks** | Ranged units, dropshipper and drones, BLU fall-back-and-converge | Full-charge bolt gets **+1 pierce** | One deliberate, expensive shot that reaches through a fodder screen. The auto-firing sidearm handles the nearest threat on its own. |

Melee (HAND OF THE MARKET) counts as its own job for the variety rule.

## Rule 3: two weapon slots, free instant swap

- The player carries **two guns**. Swapping is **instant and free**: no animation lock and no fee. You only ever pay per bullet, so carrying a second gun costs nothing on its own.
- Each gun keeps its own cooldown, chamber state, tags and sidearm. A Charge held during a swap is lost.
- **Bindings:** keyboard **X**; mouse **wheel** (either direction, two slots); controller **LB**. LB is "next card" today, but the D-pad already selects all four cards directly, so LB becomes swap whenever a second gun is carried and stays "next card" otherwise. Keyboard Q stays "next card".
- **Unlock (proposed, not built):** Day 1 starts with the Showroom pick only. The second slot unlocks in the first store's ADD-ONS 1 room, with a second build offered there.

## Rule 4: in mixed builds the job follows the frame

Parts stay fully interchangeable. A build's job is its **frame's job** (plus its chamber trigger's). A barrel or chamber from another brand changes how the shot is delivered but not the role. Brand conflict debuffs stay the price of mixing. Job edges key off the frame: a RED Pump frame staggers whatever barrel it carries.

The Showroom pedestals and the morning-paper loadout name the job ("CROWD CONTROL"), so picking a build reads as picking a role.

## Rule 5: variety pays (the style-meter lesson)

A kill made with a **different job than the previous kill** adds **+1.5 s to the combo timer** (a SWITCH-UP). The combo already feeds the performance bonus, so rotating jobs is worth money. Repeating one job isn't punished; it just doesn't earn the extension.

## Rule 6: rooms ask for jobs

Each store's four combat rooms should mix enemy problems so no single job clears every room cleanly. Guideline: every room has at least two of the four problems (crowd, horde/flankers, priority target, ranged/dug-in), and the store's boss asks for at least two jobs.

## Test room: the Jobs Range

A morning-paper button opens a single sandbox room:

- **Market frozen at Worth 0.50 for every brand** (MARKET pad toggles it live). No Director, no APR, free deaths, sandbox cash and card limits. Nothing is saved.
- **Slot A** = your morning-paper gun. **Slot B** = a matching build with a different job (RED, or GLD if A is RED).
- **Rack** on the west wall: E swaps the gun in your hand for a full brand build.
- **Encounter pads**, each built to ask for one job: RUSH (crowd control), HORDE (suppression), PRIORITY (precision), RANGE (range & picks), MIXED (all four), plus CLEAR, MARKET and RESET STATS.
- **HUD card:** both slots and their jobs, swaps, switch-ups, live combo, and a per-job table of spend, damage, damage per dollar and kills. The table shows real efficiency (misses, pierce, overkill), not the on-paper number.

## Issues

ISSUE-001
Balance
High
Built (trial)
Weapons / frames
Put every frame on one damage-per-round rule (55 × Worth^0.7), retime GRN Full-Auto to 0.14 s, and have the BLU full charge bill 3 rounds per bolt.
At equal Worth every frame lands the same damage per dollar on a hit; the market alone ranks builds on a given day.
Behind Tuning `jobRules` (default 0) in normal runs; always on in the Jobs Range. Retune `roundDmg` against enemy HP once it's on by default: the doc's "4 body hits at GLD baseline" assumed the old scale.

ISSUE-002
Design
High
Built (trial, Jobs Range only)
Weapons / input
Two weapon slots with free, instant swap: X, mouse wheel, LB when two guns are carried. Each gun keeps its own state.
Players rotate builds mid-fight because each answers a different problem, as in DMC.
Unlock in a real run (ADD-ONS 1 second build) not built. Morning paper needs a second loadout panel. UE5: swap should be an input action with no montage lock.

ISSUE-003
Design
Medium
Partly built
Encounters / Director
Give every enemy type a "best answer" job and mix each store's combat rooms so no single job clears them all (Rule 6). Add the job edges: RED stagger, GRN wider whiz, BLU bolt pierce.
Each job is felt in normal play, not just in the range.
Job edges and range encounters are built. Store wave mixes (WAVES table) not yet reviewed against Rule 6.

## Open

- Should the variety bonus also add combo *count*, or only time?
- Does a swap cancel the RED Triple blast count and GLD drum position, or keep them per gun (built: kept)?
- Second-slot unlock: a fixed ADD-ONS 1 offer, a purchase, or a card-tier perk?
- Should tags be installable per slot at the workbench (built: the workbench edits the gun in hand)?
