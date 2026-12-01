## Althera 4.4.0 — Spells and Academy

Minecraft 1.21.1 · NeoForge 21.1.219 · requires GeckoLib 4.7+

> New items, blocks, entities and a new dimension: clients and servers must both run 4.4.0.

### Added
- **Player spells (work in progress)**: players can now learn and cast spells. Fire Bolt (20 mana), Lightning Strike
  (25) and Frost Shard (20) are the first ones; the other branches of the spell tree are `?` placeholders for now.
  - A spell in **training** casts at **double mana** and has no real effect, only a puff of magic; each training cast
    fills part of its progress. More max mana means fewer casts: a 20 mana spell takes 10 casts at 200 max mana and
    only 3 at 1000. Harder (higher tier) spells take longer.
  - Once **learned**, a spell casts at its normal cost with its full effect. Player spells hit as hard as a strong
    weapon (Fire Bolt 7.2, Frost Shard 6, Lightning Strike 9.6 plus 3.6 around the target), never hurt your own Hero
    and follow the server's PvP and team rules.
  - Training progress is kept on death.
- **Spell Tree** screen (**K**): Knowledge in the centre, Damage up, Defense left and Utility down. Node borders show
  each spell's state: green learned, blue training, yellow can be learned, red locked (learn the spell before it
  first), orange learned but not usable yet; `?` nodes are spells still to come. Hover a node for its cost, cooldown,
  tier, description and how many training casts are left at your current max mana.
  - **Click** a yellow node to start training it, click a blue one to pause (progress is kept).
  - The 9 book slots sit at the bottom: **drag** a spell onto a slot (or **right-click** it) to equip it, drag a slot's
    spell elsewhere or right-click the slot to clear it, click a slot to select it. Drag the background to move
    around, scroll to zoom.
- **Spell Book**: crafted from a book, two amethyst shards and a lapis lazuli. It has **9 spell slots**: a spell joins
  the first free slot when you start training it or learn it. **Right-click** with the book casts the selected spell
  (at double mana while training). Holding the book shows the selected spell, its cost, training progress and
  recharge next to the hotbar.
  - **V** (hold) opens the **spell wheel** with the 9 slots: point at one and release to select it. **Z** / **B**
    select the previous / next spell. With a book in hand, hold **Left Shift** and use the **mouse wheel** to scroll
    through the spells instead of the hotbar. All four can be changed in Controls.
  - Held spells are supported for datapacks: `charge` spells drain their mana while charging (`cast_ticks`) and fire
    on release, `continuous` spells drain their `mana_cost` per second while held (Flame Jet is the first).
- **Character sheet** (**G**): the hero screen now has two tabs on top, **Player** and **Hero**. The Player tab shows
  you, your mana, your Command Seal charges in your seal's colour, your spells (learned, training, selected) and a
  **Spell Tree** button (closing the tree brings you back to the sheet). The settings gear is on both tabs. The sheet
  reopens on the last tab you used.
  Without a Hero, **G** now opens the sheet on the Player tab, and the Hero tab opens Choose your Hero.
- **Spell Tome**: every Noble can drop one (see Changed below). The spell tree starts
  with only the tier 1 spells, hidden (`?`): right-click a spell's tome to **discover** it, then train it.
  Discovering a spell reveals the next one in the tree, and the new nodes glow the next time you open it. A tome's
  tooltip shows whether you know its spell (unknown, discovered, learned with its level, mastered). A spell
  discovered before the
  spell leading to it is learned stays locked (faded) until that one is learned. Once the spell is learned, each
  tome of it adds **10% of its current level** to its proficiency (not to the element's mastery). The creative tab
  has one tome per spell.
- A spell can't level up past the spell before it in the tree (with Fire Bolt at level 1, the next fire spell stays
  at level 1).
- **Spell proficiency**: every learned spell now has a **level** (1-10) and every element (Fire, Lightning, Ice) a
  **mastery** level (1-10). Both grow with the mana you spend on real casts (training casts don't count; nothing in
  Creative). Spell level 2 takes about 5 minutes of casting, mastery level 2 about 10, and each level after that
  takes 1.5 times longer: level 10 is about 6 hours of use for a spell and 12 for an element.
  - Each spell level adds +10% damage (and healing), +5% size (areas, reach, particle spread), denser particles and -3% mana cost.
    Each mastery level adds +5% damage to every spell of that element. At level 10 with mastery 10, Fire Bolt deals
    19.8 damage instead of 7.2 and costs 15 mana instead of 20.
  - A message and a sound announce every level up. The spell tree tooltip shows the level, progress and bonuses, the
    book and spell wheel show the level, and the Player tab of the character sheet shows the three masteries.
  - Datapacks: the spell's `player` block takes an optional `proficiency` block (`damage_per_level`,
    `size_per_level`, `visual_per_level`, `cost_per_level`).
  - Datapacks and Ultimates: new `chain` effect (leaps from the hit creature to the nearest enemies, running its
    `on_jump` effects on each).
  - Datapacks: new particles `althera:glow`, `ember`, `frost`, `spark`, `ring` and `rune` (colour, scale and lifetime
    of your choice, glowing); projectiles can have a `visual` (a texture that faces the camera or stretches along the
    flight); `particles` gets `direction_speed` and `circle`; new `aura` effect (particles circling a creature for a
    while, `on_break` effects when it ends early); spells get `on_charge` effects while being cast, charged or held;
    `mob_effect` gets `stack` and `max_amplifier`.
  - `/althera_spell level <node> <level>` and `/althera_spell element <element> <level>` (cheats).
- Spells and elements have their own **icons** (Fire Bolt, Lightning Strike, Frost Shard; Fire, Lightning, Ice and
  an arcane rune for the Knowledge root) in the spell tree, the book HUD, the spell wheel and the character sheet.
  Resource packs can add an icon for any spell at `textures/gui/spell/<spell>.png`; spells without one show their
  element's icon.
- New spells: **Frost Ward** (Defense, ice, 25 mana): Absorption II for 10 seconds and pushes back and slows the
  enemies around you, 10 second cooldown. **Flame Jet** (tier 2 fire, after Fire Bolt, 24 mana per second): hold
  right-click to pour a 5 block stream of fire that burns everything in it.
- New spells: **Chain Lightning** (tier 2 lightning, after Lightning Strike, 35 mana): a bolt that leaps from its
  target to up to 3 enemies nearby. **Glacial Spike** (tier 2 ice, after Frost Shard, 40 mana): hold to charge for a
  second, release to fire a spike of ice that hits hard and all but freezes the target. **Mend** (the first Utility
  spell, 30 mana): heals 3 hearts and gives Regeneration I for 5 seconds.
- Getting started with spells: the Spell Book recipe unlocks when you pick up an amethyst shard or lapis lazuli, and an
  empty Spell Book says what to do next ("Find a Spell Tome", then the Spell Tree key).
- The Spell Book and the Spell Tome have new textures.
- **Casting pose**: your character raises the book with both hands while casting (seen by everyone), the book lifts in
  first person while you hold a spell, and every cast puffs in the spell's element colour.
- **Mastered spells** (level 10) get a gold star in the spell tree, sparkle when cast and leave a trail of light.
- Advancements: **Hidden Knowledge** (discover a spell), **First Words** (learn a spell), **Adept** (a spell at level 5) and the challenge **Archmage** (Fire,
  Lightning and Ice mastery at 10).
- **Spells look the part**: a rune circle at your feet when you cast, visible projectiles (a ball of fire, a
  crackling spark, shards and spikes of ice that point where they fly), bursts, flashes and rings of light on impact,
  ice gathering around you while Glacial Spike charges, a real stream of embers for Flame Jet, a shell of ice around
  you during Frost Ward and healing lights during Mend. Nobles' spells get the same looks.
- **Spell damage balanced**: every spell of a tier now deals the same damage per second to a single target, and tier
  2 spells deal 15% more than tier 1. Lightning Strike 7.2 (was 9.6, its area damage is unchanged), Frost Shard 7.2
  (was 6), Flame Jet 8.3 twice a second (was 3.6), Chain Lightning 16.6 on its first target (was 6), Glacial Spike
  33.1 (was 10.4) with a 1 second cooldown (was 2). Nobles casting Lightning Strike and Frost Shard change the same
  way.
- **Fire Bolt** also sets everything within 1.5 blocks of its target ablaze (2 seconds). **Frost Shard** slows more:
  hitting an already slowed target gives Slowness III. **Frost Ward** shatters when its shell is broken early,
  slowing the enemies around you again.
- Player spells have **no cooldown** unless their spell says so: Fire Bolt, Lightning Strike and Frost Shard can be cast
  as often as your mana allows (Nobles keep their own cooldown on the same spells).
- Datapacks: spells take an optional `player` block (`mana_cost`, `description`, `cast_mode`, `cooldown_ticks`, default
  0 = no cooldown, separate from the spell's own `cooldown_ticks` used by mages) and the tree is defined
  in `data/<namespace>/spell_node/*.json` (`spell`, `parent`, `x`, `y`, `branch`, `element`, `tier`, `name`).
  See the new wiki pages "Spells" and "Creating Custom Spells" (the spell fields moved there from "Nobles").
- `/althera_spell info | reset | progress <node> <value> | train <node> | untrain <node> | cast <node> [player]`
  and `/althera_spell equip <slot> <node>` / `unequip <slot>` / `discover <node>` / `forget <node>` (cheats) to
  inspect, set and test spells.

- **Noble Magic Academy** (work in progress): a new dimension, a floating island in the sky with the school of magic
  (a hall, a library, Fire, Lightning and Ice classrooms and a training yard). It is a safe place: no monsters, no
  PvP, no breaking or placing blocks, no sleeping; a magic ward around the island, a faint violet dome that glows as
  you get close, keeps you from leaving or falling. Classrooms with desks and element decorations, trees, flowers,
  lamps along the paths and its own music.
  - **Academy Portal**: build a frame of **amethyst blocks** like a Nether portal (at least 2 wide and 3 tall
    inside) and right-click it with a **Spell Book** to open it (**100 mana**). Stand in it for 2 seconds to travel.
    Only players **invited** to the academy get through. The portal in the academy's hall takes you back where you
    came from.
  - **Journal** (**J**, or the new Journal button on the Player tab of the character sheet): your quests from the
    academy. The first one, **An Invitation**, is ready from the start: click Accept to get the invitation. The next
    ones send you to the academy, to learn and level spells and to defeat a Noble, and reward you with new spells.
    Quests are data-driven (`data/<namespace>/academy_quest/`, see the wiki page "Noble Magic Academy").
  - **Training Dummies** in the academy's training yard, and craftable (armor stand + hay bale) to place anywhere:
    they never die and show the last hit, the total and the damage per second, to try spells and Heroes on. Sneak
    and punch one with an empty hand to pick it up.
  - **Teachers**: the Headmaster in the hall, a master in each classroom (Fire, Lightning, Ice) and the librarian.
    Right-click one to talk and see their quests. The masters teach their element's basic spell, the librarian a
    random one for a few books. Teachers are data-driven too (`data/<namespace>/academy_teacher/`).
  - New players start in the academy the first time they join (server config `academy.spawnInAcademy`, on by
    default; turn it off for modpacks with their own starting map).
  - `/althera_academy tp | return | invite | uninvite [player]` and `/althera_academy rebuild`, `/althera_quest
    complete <quest> [player]` and `/althera_quest reset [player]` (cheats).

### Changed
- Your Hero now joins the fight when you hit a creature with a spell (or any ranged damage), as it does for melee hits.
- Creatures your Hero defeats, and creatures that burn to death from your spells' fire, count as yours: they count
  for quests and drop what a player kill drops (experience, player-only loot), like a tamed wolf's kills.
- **Noble drops**: Nobles no longer drop diamonds. They drop Spell Tomes instead: green **25%** a tier 1 tome; yellow
  **25%** a tier 1 tome and **25%** a tier 2 tome; red its Hero Catalyst, **25%** a tier 2 tome and **10%** a tier 3
  tome (no tier 3 spell exists yet).

**Full Changelog**: https://github.com/gabriellaurindo/althera/compare/althera-v4.3.0-neoforge-1.21.1...althera-v4.4.0-neoforge-1.21.1

💬 Join the community on Discord: https://discord.gg/mvkUSnWtm6
