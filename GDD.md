# Cardlike — Game Design Document

**Version:** 0.3 (Revised)
**Last Updated:** 2026-03-31

---

## 1. Overview

**Title:** Cardlike
**Genre:** Roguelite Tactical Deckbuilder with Class-Based Hero Combat
**Platform:** Browser (HTML5)
**Art Style:** Cartoonish, stylized card art (Hearthstone/MTG-inspired presentation)
**Target Audience:** Fans of Slay the Spire, Monster Train, Inscryption, and auto-battler hybrids — players who enjoy strategic deckbuilding with high replayability

### Elevator Pitch

Cardlike is a browser-based roguelite where players command a hero alongside summoned card-units on a tactical battlefield. Cards aren't actions you play and discard — they're minions you summon, position, and fight alongside. Your hero has their own growing ability kit that reshapes how the entire board plays. Same card pool across all classes, but a Wizard commanding a Flame Elemental plays nothing like a Barbarian commanding the same unit.

### Core Differentiator

The player's hero exists as an active combatant on the battlefield alongside their summoned card-units. The hero has a full ability kit (attacks, buffs, debuffs, heals, AoE) that grows over the course of a run, creating two parallel progression tracks: your army (card deck) and your hero (ability loadout). Two resource systems — Energy for board actions and Class Resource for hero identity abilities — create layered decision-making every turn.

---

## 2. Core Gameplay Loop

### Single Run

A run consists of 4–5 **Zones**, each with a distinct theme tied to the game's narrative (see Section 2.3). Each zone contains several encounters — a mix of combat, elite combat, shops, events, and rest nodes — arranged on a branching map. The player navigates through encounters, growing their hero and army along the way, until they face the zone's **Boss** at the end. Defeating the boss advances the player to the next zone. Defeating the final zone's boss completes the run.

```
Choose Class → Zone 1 (encounters → Boss) → Zone 2 (encounters → Boss) → ... → Final Zone (encounters → Final Boss) → Run End
```

Within each zone:
```
Navigate branching map → Combat / Elite / Shop / Event / Rest → Gain cards, abilities, relics, gold → Boss Fight → Advance
```

### Session Loop (Meta)

```
Run End → XP/Essence → Unlock new cards, hero abilities, class upgrades, cosmetics → Start New Run (stronger hero, broader options)
```

### 2.0 Encounter Persistence Rules

**What persists across encounters within a run:**
- Hero HP (damage carries forward; healing is limited and strategic)
- Hero ability loadout (abilities acquired mid-run stay equipped)
- Card deck (new units added mid-run stay in the deck)
- Relics (persist for the entire run)
- Gold and meta-currencies
- Class Resource resets to its starting value at the beginning of each encounter
- Energy resets to base at the beginning of each encounter

**What resets each encounter:**
- The board is cleared — no card-units carry over between encounters
- All unit buffs, debuffs, and status effects are removed
- Unit HP resets (units return to their hand/deck at full base HP)
- Destroyed units return to the deck (they are only permanently lost if a specific mechanic removes them from the run)
- Temporary combat effects (Fused units, Transmuted units, per-combat blessings) are removed

**Minion Veterancy (meta-progression unlock, see Section 6):** A late meta-progression upgrade allows a limited form of unit persistence across encounters. With Veterancy unlocked, units that survive an encounter gain a small permanent buff for the rest of the run (+1 HP or +1 Atk, stacking up to a cap). This rewards keeping units alive and adds a layer of army management between encounters.

### 2.3 Narrative Framework (To Be Developed)

The game's story provides the thematic scaffolding for zones, enemies, bosses, and the reason for repeating runs. The narrative will define:

- **Why runs repeat** — The in-world justification for the roguelite loop (e.g., time loop, cyclical dungeon, dream realm, arena tournament, fractured reality). This framing affects tone, dialogue, and how death/failure is presented.
- **Zone themes** — Each of the 4–5 zones has a distinct environment, enemy faction, and visual identity. Themes progress in difficulty and narrative stakes (e.g., Zone 1: corrupted forest outskirts → Zone 5: the source of corruption).
- **Boss characters** — Each zone boss is a named character with personality, dialogue, and mechanics tied to their narrative role. Bosses should feel like encounters with characters, not just stat blocks.
- **Class-specific story threads** — Each class may have unique dialogue, events, or story beats that give the player a personal connection to the world through their chosen hero.
- **Lore progression** — Story fragments and world-building unlock through meta-progression (Class Mastery, events, boss defeats), giving long-term players a reason to explore all classes and push deeper.

Narrative details (setting, characters, zone specifics) will be developed in a separate Story Bible document. The GDD references narrative hooks where they affect gameplay systems.

### 2.4 Encounter Types

Each zone's branching map contains the following node types:

- **Combat** — Standard enemy encounter (2–4 enemies). Reward: choose 1 of 3 card-units OR 1 of 3 hero abilities, plus gold.
- **Elite Combat** — Harder enemies with unique mechanics. Reward: choose 1 of 3 card-units (higher rarity) OR 1 of 3 hero abilities (higher tier), plus a relic, plus gold.
- **Shop** — Spend gold to buy card-units, hero abilities, remove cards from deck, or buy relics.
- **Event** — Narrative encounters with choices. Outcomes can be positive, negative, or mixed. Some events are class-specific. Events may grant unique cards, abilities, or relics not available elsewhere.
- **Rest** — Heal hero HP or upgrade a card-unit (permanently improve a unit's stats for the rest of this run).
- **Boss** — End-of-zone mandatory fight. Named character with unique mechanics and dialogue. Reward: choose 1 of 3 relics + bonus card-unit or ability.

### 2.5 Relics

Relics are passive items collected during a run. They provide persistent bonuses that last until the run ends. Players can hold up to 8 relics at a time.

Examples:
- **Ember Ring** — Start each encounter with +5 bonus Energy.
- **Cracked Mirror** — The first card-unit you summon each encounter is summoned twice (clone with 50% HP).
- **Blood Vial** — Heal hero for 3 HP after each encounter.
- **Thief's Gloves** — Draw 2 extra cards at the start of each encounter.
- **Veteran's Badge** — Units with Veterancy bonuses gain an additional +1 to their stacks.

Relics interact with hero abilities and class mechanics in interesting ways (e.g., Cracked Mirror + Wizard's Empower = two units attacking twice).

### 2.6 Card Reward Rarity Weights

Card-unit rarity in rewards is weighted by zone progression:

- Zone 1: 70% Common, 25% Uncommon, 5% Rare
- Zone 2: 50% Common, 35% Uncommon, 13% Rare, 2% Legendary
- Zone 3: 30% Common, 40% Uncommon, 25% Rare, 5% Legendary
- Zone 4: 15% Common, 35% Uncommon, 35% Rare, 15% Legendary
- Zone 5: 10% Common, 25% Uncommon, 40% Rare, 25% Legendary

Players can always skip the card reward (deck thinning is a valid strategy). Hero ability rewards follow similar rarity weighting.

---

### Combat Turn Structure

Each combat turn follows this sequence:

**1. Intent Display**
Enemies display their intended actions for this turn (attack targets, buffs, debuffs, etc.). This information is visible to the player before they act.

**2. Player Turn**
The player may perform actions in any order, spending Energy and/or Class Resource:
- **Summon card-units** from hand to the board (front or back row) — costs Energy
- **Use hero abilities** — generic abilities (attacks, repositioning, defending) cost Energy; class-identity abilities cost Class Resource
- **Recall a card-unit** from the board back to hand — costs Class Resource
- **Draw extra cards** — costs Class Resource
- The player ends their turn when they choose to stop or run out of resources

**3. Unit Combat**
All friendly card-units on the board execute their attacks/abilities based on their behavior type (see Section 4). Units act automatically — the player does not micromanage individual unit actions. The hero also executes any queued Command abilities during this phase.

**4. Response Phase**
Any hero abilities tagged as Responses resolve after unit combat (reactive heals, finishers, counter-debuffs). These are abilities the player already selected during the Player Turn but are flagged to resolve after seeing combat results.

**5. Enemy Turn**
Enemies execute their declared intents. Damage is dealt, debuffs are applied, enemy summons arrive.

**6. End of Turn**
- Unspent Energy undergoes decay (see Section 2.1)
- Class Resources are retained per class rules (see Section 3)
- Status effects tick, Poison resolves, temporary buffs expire

### 2.1 Energy System

Energy is the currency for all board-affecting actions: summoning units, using generic hero abilities, repositioning units, and defending. Energy uses a larger numeric scale to allow fine-grained cost tuning, meaningful decay math, and granular progression upgrades.

- **Base gain:** 30 Energy per turn
- **Cap:** 50 Energy (unspent Energy above the cap is lost)
- **Decay:** Unspent Energy decays by 30% between turns, calculated to 1 decimal place (truncated). You keep 70% of what you didn't spend, added to next turn's base gain, up to the cap.
- **Example:** You have 30 Energy, spend 10 on a unit, leaving 20 unspent. Decay: 20 × 0.7 = 14.0 carries over. Next turn: 14.0 + 30 base = 44.0 Energy available.
- **Example (banking):** You spend 0 Energy. 30 × 0.7 = 21.0 carries over. Next turn: 21.0 + 30 = 50 (at cap). Banking further yields no benefit.
- **Example (small remainder):** You spend 25, leaving 5. Decay: 5 × 0.7 = 3.5 carries over. Next turn: 3.5 + 30 = 33.5 Energy. The decimal allows abilities costing 15 vs 20 to matter differently when banking.

**Why the larger scale matters:**
- Unit summon costs range from 0–40 Energy, allowing finer distinctions (a 15-cost unit vs. a 20-cost unit is a meaningful 5-point difference, not an entire turn's worth of resources)
- Hero abilities can cost 5, 10, 15, or 20 Energy — providing more design space for cheap utility vs. expensive power plays
- Repositioning and defending can cost 5 Energy — small but non-trivial
- Late-game meta-progression can grant +2 or +5 Energy per turn (meaningful but not game-breaking)
- Decay with 1 decimal place creates smoother carry-over curves and makes decay-reduction upgrades feel less binary

Both the cap and decay rate are upgradeable through meta-progression (see Section 6). Increasing the cap allows bigger spike turns. Reducing decay (e.g., keeping 75% or 80% instead of 70%) allows more sustained resource advantage. These are distinct strategic choices in the progression system.

Energy resets to 0 at the start of each new encounter (no carry-over between encounters).

### 2.2 Board Layout

The battlefield has two rows per side:

**Player Side:**
- **Front Row** — Units here take damage first. Melee units must be in the front row to deal damage. Front row units shield back row units from single-target attacks (enemies must clear or bypass the front row).
- **Back Row** — Units here are protected while the front row has units. Ranged and support units operate from the back row. The hero defaults to the back row but can move forward.

**Enemy Side:**
- Mirrors the player layout. Front row enemies absorb hits, back row enemies are protected. Some enemies have abilities that bypass row positioning.

**Positioning matters for:**
- Targeting (who gets hit by single-target vs. AoE abilities)
- Card-unit effectiveness (melee vs. ranged vs. support behavior)
- Hero safety (hero in back row is protected; moving to front row enables melee abilities but exposes the hero)
- Class Action targeting (Barbarian's Cleave hits a row, Cleric's Bless can reach any row)

---

## 3. Player Classes

All classes use the same universal card pool for summoning units. Classes are differentiated by their hero — a combatant on the battlefield with a growing ability kit and a unique Class Resource.

Each class has a **Class Resource** that fuels their identity-defining abilities. Class Resources have their own caps and generation rules, and are retained between turns (no decay). Energy handles board actions; Class Resource handles what makes your hero special.

### 3.1 Wizard — The Transmuter

**Fantasy:** A brilliant mind reshaping reality. High skill ceiling, combo-oriented, rewards planning.

**Class Resource: Arcana** (starts at 2, max 5, gains 1 per turn, gains 1 when a friendly spell-tagged unit attacks)

**Starter Abilities (beginning of run):**
- **Arcane Bolt** (10 Energy) — Deal 4 damage to a target enemy. Command.
- **Empower** (2 Arcana) — Target a friendly unit. It attacks twice this turn. Command.

**Class-Identity Abilities (acquired during run, cost Arcana):**
- **Transmute** (2 Arcana) — Transform a card-unit on the board into a random unit of the next higher rarity. Retains current HP percentage.
- **Fuse** (3 Arcana) — Merge two adjacent friendly units into a single hybrid unit with combined stats and abilities. Lasts this combat.
- **Echo** (1 Arcana) — The next hero ability you use this turn triggers twice.
- **Arcane Shield** (1 Arcana) — Grant a friendly unit a shield that absorbs the next instance of damage. Response.
- **Chain Lightning** (3 Arcana) — Deal damage to an enemy; damage bounces to 2 additional enemies at reduced power. Command.
- **Arcane Recall** (2 Arcana) — After unit combat, pull a damaged unit back to your hand and draw 1 card. Response.

**Passive: Spell Weave** — When 3+ spell-tagged units are on your board simultaneously, all friendly units gain +1 damage.

**Playstyle:** The Wizard rewards board setup and sequencing. Empower and Echo amplify key units. Fuse creates powerful hybrid units for critical turns. Transmute introduces controlled randomness for upgrades. The Arcana economy is steady (passive regen + spell synergy) and suits multi-turn planning.

---

### 3.2 Barbarian — The Berserker

**Fantasy:** Overwhelming force with escalating risk. Simple to learn, rewards aggression and taking damage.

**Class Resource: Rage** (starts at 0, max 10, gains 2 when the hero takes damage, gains 1 when a friendly attack-type unit kills an enemy)

**Starter Abilities (beginning of run):**
- **Brutal Strike** (10 Energy) — Deal 6 damage to a target enemy. Command.
- **Cleave** (3 Rage) — All friendly front-row units hit ALL enemies in the front row this turn. Command.

**Class-Identity Abilities (acquired during run, cost Rage):**
- **Reckless Blow** (5 Rage) — Hero deals damage equal to current Rage to a target. Lose all Rage. Hero takes 3 self-damage. Command.
- **War Cry** (2 Rage) — All unit summons cost 10 less Energy this turn (minimum 0). Command.
- **Intimidate** (2 Rage) — Target enemy deals 50% less damage this turn. Command.
- **Enrage** (1 Rage) — Target friendly unit gains +3 damage but takes +2 damage from all sources this turn. Command.
- **Second Wind** (4 Rage) — Hero heals HP equal to half the Rage spent (round down). Response.
- **Bloodlust** (3 Rage) — If a friendly unit killed an enemy this turn, that unit attacks again. Response.

**Passive: Blood Frenzy** — When the hero's HP drops below 50%, all friendly attack-type units deal +2 damage for the rest of combat.

**Playstyle:** The Barbarian builds Rage by taking hits and killing enemies. The class rewards aggression — you can't play defensively and build Rage. Reckless Blow is the high-risk nuke. Cleave turns single-target front-row units into AoE threats. War Cry enables explosive summoning turns.

---

### 3.3 Cleric — The Sustainer

**Fantasy:** Patient, resilient, inevitable. Outlasts enemies through healing, unit recovery, and board control.

**Class Resource: Faith** (starts at 3, max 8, gains 1 per turn, gains 1 whenever a friendly unit heals or gains a shield)

**Starter Abilities (beginning of run):**
- **Smite** (10 Energy) — Deal 3 damage to a target enemy. If the target has a debuff, deal 5 instead. Command.
- **Heal** (2 Faith) — Restore 4 HP to a friendly unit or the hero. Response.

**Class-Identity Abilities (acquired during run, cost Faith):**
- **Bless** (2 Faith) — Target a friendly unit. It heals 2 HP whenever it attacks for the rest of this combat. Command.
- **Resurrect** (4 Faith) — Return a destroyed card-unit to the board with 50% HP. Summoned to back row. Response.
- **Purify** (1 Faith) — Remove all debuffs from a friendly unit or the hero. If no debuffs present, grant 3 shield instead. Response.
- **Divine Storm** (4 Faith) — Deal 2 damage to all enemies. Heal all friendly units for 2 HP. Command.
- **Judgment** (2 Faith) — Mark an enemy. It takes 50% more damage from all sources for 2 turns. Command.
- **Sanctuary** (3 Faith) — All friendly back-row units cannot be targeted for 1 turn. Command.

**Passive: Divine Patience** — At the end of any turn where the player spent 2 or less Energy, gain 2 Faith.

**Playstyle:** The Cleric is the control and sustain class. Bless turns any unit into a self-sustaining fighter. Resurrect recovers destroyed units — powerful but expensive. The passive rewards restraint: spending less Energy (fewer summons, fewer hero attacks) generates more Faith for powerful class abilities. The Cleric plays fewer units but keeps them alive longer.

---

### 3.4 Rogue — The Manipulator

**Fantasy:** Information warfare and tempo theft. Tricky, reactive, rewards reading the enemy and exploiting cheap plays.

**Class Resource: Shadow** (starts at 1, max 6, gains 1 per turn, gains 2 when the player summons a unit that costs 0 Energy)

**Starter Abilities (beginning of run):**
- **Backstab** (10 Energy) — Deal 5 damage to a target enemy. If the target hasn't acted this turn, deal 8 instead. Command.
- **Poison Blade** (1 Shadow) — Target a friendly attack-type unit. Its next attack applies 3 Poison to the target (1 damage/stack at end of enemy turn, decreasing by 1 each tick). Command.

**Class-Identity Abilities (acquired during run, cost Shadow):**
- **Steal** (3 Shadow) — Preview the enemy's next 2 intended actions. Choose one to cancel entirely. Gain 1 Shadow. Response.
- **Vanish** (2 Shadow) — Hero becomes untargetable until next turn. Hero cannot use Command abilities while vanished. Response.
- **Fan of Knives** (2 Shadow) — Deal 2 damage to all enemies. Apply 1 Poison to each. Command.
- **Shadow Mark** (1 Shadow) — Mark an enemy. The next friendly unit that attacks it deals double damage. Command.
- **Smoke Bomb** (3 Shadow) — All friendly units dodge the next attack that targets them. Response.
- **Pickpocket** (2 Shadow) — When an enemy is destroyed this turn, draw 1 extra card and gain 10 Energy. Response.

**Passive: Opportunist** — The first unit summoned each turn that costs 0 Energy draws 1 card.

**Playstyle:** The Rogue thrives on information, cheap units, and reactive play. Steal cancels enemy threats. Poison Blade gives inevitability against high-HP enemies. Shadow builds through cheap summons, rewarding a deck full of low-cost units. The Rogue has the most Response-tagged abilities, making them the strongest reactive class.

---

## 4. Card System

Cards in Cardlike represent **units** that are summoned to the battlefield. They are persistent entities with their own HP, attack values, and behaviors. They remain on the board until destroyed, recalled, or the combat ends.

### 4.1 Card-Unit Stats

Every card-unit has:
- **Name**
- **Summon Cost** (0–40 Energy)
- **HP** — How much damage the unit can take before being destroyed
- **Attack** — How much damage the unit deals when it attacks
- **Behavior** — How the unit acts during the Unit Combat phase (see 4.2)
- **Row Preference** — Front or Back (determines default placement; player can override)
- **Rarity** (Common / Uncommon / Rare / Legendary)
- **Tags** (optional) — Keywords like "Fire", "Holy", "Beast", "Spell" that enable synergies with hero abilities and other units
- **Special Ability** (optional) — Unique effects that trigger under specific conditions (on summon, on attack, on death, per turn, etc.)

### 4.2 Unit Behavior Types

Card-units act automatically during the Unit Combat phase. Their behavior type determines targeting and action:

- **Aggressive** — Attacks the enemy with the lowest HP. Deals full damage. Prefers front row.
- **Defensive** — Attacks the nearest enemy. Has higher HP, lower damage. Provides a shield to adjacent units. Prefers front row.
- **Ranged** — Attacks any enemy (ignores row). Deals moderate damage from back row safety. Prefers back row.
- **Support** — Does not attack. Instead, heals the friendly unit with the lowest HP each turn, or applies a buff. Prefers back row.
- **Assassin** — Attacks the enemy with the highest attack value (priority targeting). Deals bonus damage to back-row enemies. Prefers front row.

The player does not micromanage unit actions. Strategic decisions come from which units to summon, where to place them, and how to use hero abilities to reshape the board before and after units act.

### 4.3 Card Rarity

- **Common** — Baseline stats and simple behaviors. Reliable, cheap to summon. The foundation of any army.
- **Uncommon** — Better stats or useful special abilities. Introduce synergies with specific tags or hero abilities.
- **Rare** — Powerful units with strong special abilities. Build-defining. Usually higher summon cost.
- **Legendary** — One per deck maximum. Game-warping special abilities. Extremely rare drops.

### 4.4 Starter Deck

Every run begins with the same 10-card starter deck regardless of class:

- 3x **Recruit** (10 Energy, 4 HP, 3 Atk, Aggressive) — Basic front-line fighter. No special ability.
- 2x **Shieldbearer** (10 Energy, 6 HP, 1 Atk, Defensive) — Absorbs hits. Grants 1 shield to adjacent units each turn.
- 2x **Archer** (10 Energy, 3 HP, 3 Atk, Ranged) — Attacks from back row. Can target any enemy.
- 1x **Field Medic** (20 Energy, 3 HP, 0 Atk, Support) — Heals lowest HP friendly unit for 2 each turn.
- 1x **Scout** (0 Energy, 2 HP, 2 Atk, Assassin) — Priority targets highest-attack enemy. On summon: draw 1 card.
- 1x **War Banner** (10 Energy, 1 HP, 0 Atk, Support) — All friendly units gain +1 attack while War Banner is on the board. Fragile but high value.

The starter deck is intentionally basic. The game begins when the player acquires specialized units and discovers how their hero abilities transform a generic army into something class-defining.

### 4.5 Unit Lifecycle

- **Summoned** — Player plays a card from hand, paying Energy cost. Unit enters the board in the chosen row.
- **Active** — Unit acts each turn during Unit Combat. Takes damage from enemies. Can be buffed/debuffed by hero abilities.
- **Destroyed** — Unit's HP reaches 0. Removed from the board. Card goes to a "destroyed" pile (not the deck). Some abilities can Resurrect destroyed units.
- **Recalled** — Player spends Class Resource to pull a unit from the board back to their hand. The unit retains any buffs/debuffs but resets HP to base when re-summoned.

---

## 5. Hero Ability System

The hero's ability kit is a second progression track alongside the card deck. Over the course of a run, the player acquires new hero abilities from combat rewards, shops, and events — just like cards, but for the hero's personal skill bar.

### 5.1 Ability Slots

- The hero starts each run with 2 abilities and 4 empty ability slots (6 total slots).
- New abilities are acquired as rewards (choose 1 of 3 after elite combats, found in shops, or granted by events).
- When all slots are full, acquiring a new ability requires swapping out an existing one (similar to deck management but for hero skills).
- Slot count can be increased through meta-progression (up to 8 max).

### 5.2 Ability Timing

Every hero ability is tagged as either **Command** or **Response**:

- **Command** — Resolves during the Player Turn and Unit Combat phase. Setup abilities, buffs, direct attacks, AoE. The player activates these during their turn, and they take effect before or during unit combat.
- **Response** — Queued during the Player Turn but resolves during the Response Phase (after unit combat). Reactive abilities: heals after seeing damage, finishers after seeing kills, counter-debuffs after seeing enemy actions.

The player selects which abilities to use during their turn. The system determines when they resolve based on the tag. This keeps the depth of "before and after" timing without requiring the player to manually sequence everything.

### 5.3 Ability Categories

Each class has unique versions of these ability types. New abilities are acquired during the run:

- **Direct Attack** — Single-target damage. Every class starts with one. (Arcane Bolt, Brutal Strike, Smite, Backstab)
- **AoE Attack** — Hits multiple targets. (Chain Lightning, Cleave, Divine Storm, Fan of Knives)
- **Buff** — Enhances friendly units. (Empower, War Cry, Bless, Shadow Mark)
- **Debuff** — Weakens enemies. (Slow, Intimidate, Judgment, Poison Blade)
- **Heal/Support** — Sustain and protection. (Arcane Shield, Second Wind, Heal, Smoke Bomb)
- **Manipulation** — Class-identity abilities that bend the rules. (Transmute, Fuse, Echo, Resurrect, Steal, Vanish, etc.)

### 5.4 Ability Acquisition

After elite combats and boss fights, the player chooses between a **card reward** (new unit for the deck) and a **hero ability reward** (new ability for the skill bar). This creates a meaningful fork: invest in your army or invest in your hero. Shops sell both. Some events grant one or the other.

All hero abilities scale with Channeling (see Section 6.2). A Wizard with Channeling 3 who acquires Chain Lightning mid-run deals more damage than a fresh Wizard with the same ability. This means both progression tracks (units and abilities) benefit from meta-progression equally.

---

## 6. Meta-Progression

Meta-progression serves two purposes: making the player feel tangibly stronger between runs (vertical) and expanding the strategic options available (lateral). The key principle is that **the player character grows in power, and that power flows through both hero abilities and the units they command.** A veteran Wizard commanding the same Recruit as a fresh Wizard produces a stronger result — the Wizard's Channeling stat enhances the unit's output, and the Wizard's deeper ability kit creates more synergy opportunities.

### 6.1 Player XP and Class Levels

Each run awards XP based on:
- Zones cleared
- Enemies defeated
- Bosses killed
- Class-specific challenges completed (e.g., "Fuse 5 units in a single run" for Wizard)

XP is earned per-class. Each class has 20 levels. Leveling up grants a mix of vertical power and lateral unlocks.

### 6.2 Channeling Power (Vertical Progression — Core System)

Every class has a **Channeling** stat that increases as the class levels up. Channeling passively enhances every card-unit the player controls and every hero ability they use, representing the player character's growing mastery.

**How Channeling works:**
- Each Channeling point provides a flat bonus to card-unit stats and hero ability effects. The bonus type depends on the player's class:
  - **Wizard:** +1 damage to spell-tagged units' attacks, +1 to hero ability damage that targets multiple times
  - **Barbarian:** +1 attack to all friendly attack-type units, +1 to hero ability damage
  - **Cleric:** +1 to all healing values (units and hero abilities), +1 to shield values
  - **Rogue:** +1 Poison applied per Poison effect, +1 damage to units that cost 0 Energy

- Channeling starts at 0 and caps at 5 (reached around class level 15). This means a maxed player's units and abilities are noticeably stronger but not game-breakingly so — roughly a 30-50% boost to base values.

**Example:** Recruit (3 Atk) commanded by a Barbarian with Channeling 3 attacks for 6 damage. Same unit, same deck, stronger hero.

### 6.3 Preparation Upgrades (Vertical Progression — Between-Run Purchases)

Between runs, players spend **Essence** (a meta-currency earned from runs, with bonus Essence for completing challenges and defeating bosses) on persistent upgrades from a shared Preparation tree and a class-specific tree.

**Shared Preparation Tree:**
- Start runs with +5 max HP (3 tiers: +5, +10, +15)
- Increase Energy cap (3 tiers: cap 55, cap 60, cap 65)
- Increase base Energy gain (2 tiers: 32/turn, 35/turn)
- Reduce Energy decay (3 tiers: keep 75%, keep 80%, keep 85%)
- Start runs with bonus gold (3 tiers: +25, +50, +75)
- Starter deck units begin with +1 HP
- Card/ability reward options increased from 3 to 4
- Start each run with 1 random Common relic
- Hero ability slots increased by +1 (2 tiers: 7 slots, 8 slots)
- **Minion Veterancy** — Units that survive an encounter gain +1 HP or +1 Atk (player's choice) for the rest of the run. Stacks up to +3 per unit. (Unlocked as a late-tier upgrade)

**Class-Specific Preparation Tree:**
- Start runs with +1 to your Class Resource
- Your Class Resource maximum is increased by +2
- One starter ability begins enhanced (e.g., Arcane Bolt deals +2 damage)
- Start runs with a class-synergy Common unit added to your deck
- Unlock a persistent "Heirloom Relic" slot — carry a weakened version of one relic between runs

Preparation upgrades are bounded — the trees are finite, completable after roughly 20-30 hours of play. This ensures there's a satisfying sense of "I've built up my character" without infinite power scaling.

### 6.4 Lateral Unlocks (Breadth Progression)

Alongside the vertical power, leveling up and spending Essence also unlocks wider options:

- **New Card-Units** — Added to the card pool permanently. Increases the variety of units that appear as rewards and in shops. These are NOT auto-included in your deck.
- **New Hero Abilities** — Added to the ability reward pool. More options for building the hero's skill bar during runs.
- **Relics** — New relics added to the relic pool.
- **Events** — New narrative events added to the event pool.
- **Cosmetics** — Card backs, hero skins, board themes. No gameplay impact.

### 6.5 Class Mastery

Each class has a Mastery track (10 levels, earned after reaching class level 20 by completing escalating challenges). Mastery unlocks are specific to that class and include advanced hero abilities, class-specific relics, lore entries, and advanced Channeling bonuses (e.g., Wizard Mastery 5: Channeling now also reduces spell-tagged units' summon cost by 1). Reaching Mastery 10 unlocks an alternate hero skin and a special Legendary relic unique to that class.

### 6.6 Difficulty Scaling (Ascension)

To keep the game challenging as the player grows stronger, completing a run unlocks the next **Ascension level** for that class (up to 20). Each Ascension adds a modifier: enemies have more HP, enemy units hit harder, elites appear more often, shops cost more, healing is reduced, etc. Higher Ascension levels yield more XP and Essence, creating a positive feedback loop where stronger players are rewarded for seeking harder challenges.

---

## 7. Class Resource — Detailed Uses

Class Resource is the currency for everything that makes your hero's class identity feel special. It does NOT decay between turns and is retained at its current value. It is generated through class-specific mechanics (not passively granted alongside Energy).

### 7.1 Primary Uses (All Classes)

- **Class-identity hero abilities** — The signature abilities that define each class. Transmute, Cleave, Resurrect, Steal, etc.
- **Recalling units** — Pulling a card-unit from the board back to your hand costs 2 Class Resource. This lets you save a damaged unit, free a board slot, or re-summon a unit with on-summon effects.
- **Drawing extra cards** — Spend 2 Class Resource to draw 1 additional card from your deck.

### 7.2 Overcharge (High-Risk Resource Sink)

Each class has an **Overcharge** ability unlockable during runs. Overcharge consumes ALL remaining Class Resource and produces an effect that scales with the amount spent:

- **Wizard — Arcane Nova:** Deal damage to all enemies equal to Arcana spent × 2.
- **Barbarian — Berserker Frenzy:** All friendly units attack an additional time for each 3 Rage spent.
- **Cleric — Mass Resurrection:** Resurrect one destroyed unit for each 3 Faith spent, each at 50% HP.
- **Rogue — Shadow Storm:** Apply Poison stacks equal to Shadow spent to all enemies, then become untargetable for 1 turn.

Overcharge creates a tension between spending Class Resource on incremental advantages each turn versus saving up for a game-changing burst.

### 7.3 Class Resource Tuning

Each class's resource has different caps and generation rates to reinforce class identity:

| Class | Resource | Start | Cap | Generation |
|-------|----------|-------|-----|------------|
| Wizard | Arcana | 2 | 5 | +1/turn, +1 per spell-tagged unit attack |
| Barbarian | Rage | 0 | 10 | +2 when hero takes damage, +1 per enemy killed by friendly unit |
| Cleric | Faith | 3 | 8 | +1/turn, +1 when any friendly unit heals or gains shield |
| Rogue | Shadow | 1 | 6 | +1/turn, +2 when summoning a 0-cost unit |

Arcana is steady and plannable. Rage is volatile and combat-dependent. Faith is slow but reliable. Shadow rewards specific deckbuilding choices.

---

## 8. Enemy Design Principles

### 8.1 Intent System

Enemies telegraph their next action via visible intents (icons above their heads). This gives the player information to plan around — especially important for the Rogue's Steal ability and for deciding whether to use Command or Response abilities.

Intent types: Attack (single target), Attack (AoE), Defend, Buff Self, Debuff Player, Summon, Special

### 8.2 Enemy Board

Enemies also occupy front and back rows, mirroring the player's board. Enemy armies can include:
- Front-line melee fighters that attack player's front row
- Back-line ranged attackers that can target any player unit
- Support enemies that heal or buff other enemies
- Boss units with unique multi-phase mechanics

### 8.3 Enemy Archetypes

- **Grunt** — Low HP, simple attacks. Teaches basic combat and positioning.
- **Tank** — High HP, armor. Tests sustained damage and unit synergies.
- **Buffer** — Buffs other enemies. Priority target — rewards strategic targeting.
- **Debuffer** — Applies negative effects to player units. Tests Cleric's Purify and general sustain.
- **Swarm** — Multiple low-HP enemies filling both rows. Tests AoE abilities and Barbarian's Cleave.
- **Assassin** — Bypasses front row, targets back-row units or hero directly. Tests positioning and defensive play.
- **Boss** — Multi-phase, unique mechanics, tests full deck and ability composition.

### 8.4 Class-Reactive Enemies (Design Space)

Some enemies react to hero actions or class mechanics specifically:
- A "Mirror Mage" enemy might copy the player's last hero ability.
- A "Null Zone" enemy might disable all Class Resource spending for 1 turn.
- A "Raging Beast" might gain power when the Barbarian has high Rage.
- A "Shadow Hunter" might reveal and attack the Rogue even while Vanished.

This creates an additional layer of strategy without breaking the universal card pool.

---

## 9. Technical Architecture (Preliminary)

### 9.1 Stack

- **Rendering:** Phaser 3 or PixiJS (2D WebGL rendering — well-suited for board-based unit combat with card animations)
- **UI Framework:** React (for menus, meta-progression screens, deck/ability viewer) — game canvas embedded in React app
- **State Management:** Zustand or Redux (game state, board state, run state, meta-progression)
- **Data:** JSON files for unit definitions, hero ability definitions, enemy definitions, relic definitions, event scripts
- **Build:** Vite (fast HMR for development, optimized builds)
- **Deployment:** GitHub Pages initially, Vercel/Netlify when needed
- **Audio:** Howler.js

### 9.2 Architecture Overview

```
src/
├── engine/          # Core game logic (turn system, combat resolver, board manager, unit AI)
├── data/            # JSON definitions (units, abilities, enemies, relics, events)
├── rendering/       # Phaser/Pixi scenes (combat board, unit sprites, map, animations)
├── ui/              # React components (menus, HUD, deck viewer, ability bar, meta screens)
├── progression/     # Meta-progression logic (XP, Channeling, Preparation tree, save/load)
├── audio/           # Sound manager and audio assets
├── utils/           # Helpers, RNG, math
└── index.ts         # Entry point
```

### 9.3 Key Technical Decisions (To Be Resolved)

- Phaser vs. PixiJS — Phaser has built-in scene management and game loop; Pixi is lighter. The board-based unit combat may benefit from Phaser's structure.
- Save data — LocalStorage for browser, with optional cloud save later.
- Unit AI system — Behavior trees vs. simple priority rules for unit auto-combat. Start simple, add complexity if needed.
- Card effect system — Data-driven (JSON defines unit stats and abilities) vs. code-driven (complex abilities get custom functions). Likely hybrid.

---

## 10. Open Questions

- **Multiplayer design space:** If PvP is added, do both players have heroes and card-units? Does the board become a shared battlefield? Does Channeling need to be normalized in PvP?
- **Narrative setting:** The Story Bible needs to define the world, the reason for repeating runs, zone themes, and boss characters. This is the next major creative workstream.
- **Monetization:** If this becomes a product, what's the model? Cosmetics-only? One-time purchase?
- **Unit upgrade system:** Can card-units be permanently upgraded between runs (beyond Veterancy), or only during a run (via hero abilities, relics, rest nodes)?
- **Channeling depth:** Should Channeling unlock qualitative changes at certain thresholds (e.g., Channeling 3: attack-type units pierce 1 armor), or keep it as flat stat bonuses?
- **Board size limits:** How many units can each side have on the board simultaneously? Too few feels restrictive; too many slows combat. Likely 3 front + 3 back = 6 max per side.
- **Energy tuning:** Does the 30 base / 50 cap / 70% retention scale feel right in practice? The decimal decay needs playtesting to confirm it creates meaningful banking decisions without being confusing to players.
- **Zone count:** 4 or 5 zones? 4 keeps runs tighter (~30-45 min). 5 gives more room for story, power curve, and card/ability acquisition. May depend on pacing feel during prototyping.
- **Veterancy balance:** Does Minion Veterancy create a dominant strategy of always protecting the same units, or does it create interesting risk/reward around keeping units alive vs. summoning fresh ones?

---

## 11. Next Steps

1. **Prototype board combat** — Playable browser prototype with 1 class (Wizard), 6-8 card-units, 3 enemy types, front/back row. Validate that unit auto-combat + hero abilities feels engaging.
2. **Playtest hero abilities** — Do hero abilities feel impactful alongside auto-battling units? Is the Energy vs. Class Resource split intuitive?
3. **Playtest Energy economy** — Does cap + decay create interesting banking decisions, or does it feel punitive? Tune numbers.
4. **Second class** — Add Barbarian to test whether the same unit pool genuinely plays differently with a different hero.
5. **Map and run loop** — Implement branching map, card rewards, ability rewards, shops.
6. **Meta-progression** — Implement Channeling, Preparation tree, XP. Test the between-run growth hook.
