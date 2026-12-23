# Clangeddin's Wrath

Configurable overhaul mod for **Pathfinder: Wrath of the Righteous** (installed via Unity Mod Manager).

All features are enabled by default and can be toggled individually in the mod's UMM settings panel.

---

## Installation

Copy the `ClangeddinsWrath` folder into `Wrath_Data/Mods/` (or install the zip with UMM) and enable the mod in Unity Mod Manager.

---

## Configuration

Open the mod entry in Unity Mod Manager and use the on/off toggles. Every option defaults to **ON**. Settings are persisted in `UserSettings/settings.json` inside the mod folder.

Changes to toggles take effect after reloading the game (or restarting the current area, depending on the feature).

---

## 1. Progression and experience

### 40-level progression
Two separate experience tables (`XPTable` and `LegendXPTable`) are extended to 40 levels with identical values. The maximum character level reported by the game is raised accordingly.

### Locked campaign experience options
The settings "Only active companions receive experience" and "Only initiator receives skill check experience" are forced to `false` and their UI toggles are locked, so experience is shared consistently with the party.

### Forced difficulty options
"Autolevel up possible with All" is forced to **AllPossible** and "Enable Retraining" is forced **On** on every difficulty.

### Fixed experience after the first dialogue
Seelah and Anevia grant a fixed **1500 XP** to the party after their first dialogue.

### Initial chest loot
The first chest in the Kenabres underground caves contains extra items (full plate, tower shield and the Triceratops Statuette).

### Elixir on boss loot
The **Elixir of Inconceivable Transmutations of Body, and Soul, and Also Mind** is added to the loot of these bosses when defeated: Water Elemental (Shield Maze), the Nabasu in the Kenabres marketplace, Blightmaw, Hundred-Face (Blackwater), the Pathetic Quasit (Alushinyrra) and the Ashen Lady (Ivory Labyrinth). Its vanilla description incorrectly calls the bonus "inherent"; the mod corrects it to "alchemical" in the current game language.

### Skip the Defender's Heart wait (Anevia)
With **Delay the Defender's Heart attack** enabled, a new answer appears when talking to Anevia at the Defender's Heart ("Look who it is! Hi!"): **"Anevia, send your scouts to lure the enemies to the tavern. We're not waiting any longer, we make our stand here and now."** Choosing it immediately advances *A Stay of Execution* — it completes "Be Wary", grants "Get Ready", starts the `DHReadyForAttack` etude and teleports the party to the tavern entrance, exactly like the messenger's "What are we waiting for? Let's go!" reply. No need to wait for the timer or fight the random encounter on the world map. A native in-game confirmation pop-up (Yes/No) warns that advancing the defense may interfere with quests already in progress; choosing "No" leaves the dialog open with no effect. The answer is shown only while the *A Stay of Execution* quest is at the "Be Wary" stage, so it disappears once the defense is over. Anevia's reply is a dedicated clone of the messenger's reply cue, so the random encounter on the world map keeps its original text: "I see... you want to lure them so we can meet them in more favorable conditions? Sounds like a good plan, I'll inform Irabeth, get ready for battle!"

### Feats from level 21 to 40
A second "Feats (Level 21 to 40)" page is added to the character sheet and level-up screen, with its own grid, icons and background.

### Mythic feat at every mythic level
Every mythic level grants a Mythic Feat. Previously chosen ability selections are migrated into the new feat selections, nested selections are resolved, and the Legend case is handled.

### Free mythic features
The following features are granted automatically and removed from all selection lists (including Extra Mythic Ability):
- **Always a Chance** — at mythic level 1
- **Mythic Resolve** — at mythic level 1; its hit point bonus is increased from 1 to **10 per mythic rank**, and its description is updated
- **Flawless Attacks** — at mythic level 2
- **Emergency Potion** — at mythic level 2

### Enemy stat scaling and Inevitable Excess
Enemies scale by quest group with "highest chapter wins": Prologue none, Act 1 +8 HD, Act 2 +10, Act 3 +12, Act 4 +14, Act 5 +16, Epilogue +18, Inevitable Excess +20. Hit Dice are raised at spawn; HP, BAB, saving throws, ability scores, concentration, spell penetration and spell resistance are raised at combat start. Undead use Charisma for HP, constructs gain none; negative level / CON modifier changes grant the corresponding HP per final level. The two Inevitable Excess final bosses also receive +10000 base/max HP. Toggles (default ON): **"Enemy level scaling from XP (Acts 3+ and Inevitable Excess)"**, **"Inevitable Excess: +10000 HP to Ssila'meshnik and Valmallos"** and **"XP from Inevitable Excess simulated enemies"**.

### Inevitable Excess experience
Enemies in the virtual/simulated encounters of Inevitable Excess normally grant no experience. Their `PlayerGainsNoExp` flag is cleared so they grant the XP listed in their stat block, exactly like real enemies.

---

## 2. Companions

### Animal companions up to level 40
The animal companion rank cap is extended and the pet level is calculated as `min(master level, rank)`. Companion progression is kept in sync through level-up and save loading.

### Bismuth / Triceratops Statuette
The Triceratops Statuette animal companion (Bismuth) receives the Bulwark archetype, full level progression up to 40, a complete feat list, and rewritten descriptions.

### Story companions rebalanced
All recruitable companions of the main campaign use a **25-point-buy** spread like the main character (Arueshalae 24, after applying her Demons Revisited half-succubus racial modifiers: Dex +2, Con +4, Int +2, Wis +2, Cha +8). Some companions also change class/archetype and alignment:

- Seelah 16/14/14/10/10/14 — Paladin
- Camellia 10/16/10/10/16/14 — Shaman (Spirit Hunter), **Neutral Evil**
- Lann 14/14/14/12/16/8 — Monk (Zen Archer)
- Wenduag 14/18/14/10/8/10 — **Fighter (Mutation Warrior)**, **Chaotic Evil**
- Woljif 12/16/14/14/8/14 — Rogue (Eldritch Scoundrel)
- Ember 8/14/12/8/14/18 — Witch (Stigmatized Witch)
- Nenio 8/14/14/18/10/10 — Wizard (Scroll Savant)
- Daeran 8/14/14/10/10/18 — **Oracle (Possessed Oracle)**, **Chaotic Neutral**
- Arueshalae base 14/16/10/12/12/14 + racial bonuses — Ranger (Espionage Expert)
- Sosiel 16/10/14/10/14/14 — **Cleric (Crusader)**
- Regill 16/16/12/10/8/14 — Fighter (Armiger)/Hellknight, **Lawful Neutral**
- Greybor 16/16/12/14/8/10 — **Spawn Slayer 8 / Assassin 1**
- Trever 18/14/14/10/8/10 — **Two-Handed Fighter 5 / Armored Hulk 5** (Paladin and Hellknight levels removed)

Changes are applied to both new recruits and companions already present in a save.

---

## 3. Mythic Paths

### Mythic Spellbook Merge

Toggle: **"Mythic spellbook merge for Aeon, Azata, Trickster and Demon"** (default ON, requires a game reload).

These mythic paths can now merge their mythic spellbook with a class spellbook, the same way Angel and Lich do. Each path keeps its own mythic spell list, spells-known progression and slot progression:

- **Aeon**: Inquisitor, Living Grimoire, Warpriest, Magus
- **Azata**: Hunter, Bard, Skald
- **Trickster**: Alchemist, Eldritch Scoundrel, Magic Deceiver
- **Demon**: Bloodrager, Ranger, Master Spy (Crossblooded is excluded — it has no spells)

Caster level is class level + mythic level. The class progression stays unchanged; the mythic spellbook progression is added on top, and the maximum spell level increases by one. The extra column only exists at class level 21+, so the visible level 1-20 progression is untouched and high-level mythic spells are not unlocked too early. Standalone mythic spellbooks and Angel/Lich merges keep their vanilla behaviour.

### Aspect of the Kalavakus — UNTESTED
**Status: untested in game.** Not verified in a play session yet; the edit is based on the raw blueprint data. Toggle: **"Remove Kalavakus aspect free attack after a maneuver"** (default ON, requires a game reload).

The Demon minor aspect "Aspect of the Kalavakus" no longer grants a free extra melee attack after a successful combat maneuver. All its other effects (skill bonuses, CMB/CMD/natural armour in demonic rage, and the free disarm on a charge hit) are unchanged, and the in-game description has been updated to match.

### Legend experience
Legend progression still uses its own dedicated XP table, kept separate from the standard one. Since both tables were extended to 40 levels with the same values, the old Legend advantage is gone: reaching a given level no longer requires much less experience than a non-Legend character. The in-game **Legend** feat description is trimmed accordingly and now mentions its +4 bonus to all ability scores (and Bane of Vorlesh when that option is enabled).

### Bane of Vorlesh (Legend)
Toggle: **"Bane of Vorlesh (Legend mythic path)"** (default ON, requires a game reload).

Adds a **Bane of Vorlesh** feature to the Legend mythic path at mythic rank 3 (alongside Legend and Legend's Corruption Resistance); the Legend feat description also mentions it. In the final confrontation with Areelu Vorlesh at Threshold, a Legend character of mythic rank 3+ inflicts on her double damage from every source and removes her Unbreakable Defense and Demonic Rage buffs. The other mythic paths are unaffected.

All Legend item bonuses are granted by **native character features**, applied at save-load time. They are saved and restored like any other fact, so they work immediately without opening the inventory or re-equipping.

### Legendary Bracers
Existing bonuses are replaced with:
- +10 deflection bonus to AC
- +10 natural armor enhancement bonus to AC
- +10 resistance bonus on all saving throws
- +10 enhancement bonus to all ability scores

### Bound of Possibility (Legend cloak)
- Every d20 is rolled twice, taking the best result (all rule types, not only skill checks).
- +4 luck bonus to all ability scores.

### Trusted Friend
- Ability-score toggle effects are removed.
- +2 circumstance bonus to all ability scores for the **entire party** on equip (description updated accordingly).

Item descriptions are rewritten in the current game language (English or Italian); no `(Clangeddin's Wrath)` suffix and no mixed-language text.

---

## 4. Classes

### Familiar selections
Chicken, Hare and Lizard are removed from every familiar selection (Wizard Arcane Bond, Witch, Rogue Familiar talent, Unlettered Arcanist and Kineticist Elemental Whispers). Their blueprints remain in the game for NPCs and old saves.

### Stonelord Wisdom
The Stonelord archetype's spellcasting uses Wisdom.

### Stalwart Defender rework
Defensive Stance is rebuilt: it no longer has a per-round limit, applies a -10 penalty to movement speed, -20% damage dealt (not healing) and -10% damage taken, and can be entered while fatigued or exhausted. It is mutually exclusive with Rage (entering one ends the other). The Defensive Power selections are replaced by fixed grants: **Renewed Defense** (level 2, swift, combat only, unlimited uses, 9 rounds cooldown at 2nd level down to 1 at 10th; its healing is not reduced by the stance damage penalty), **Sentinel Strike** (level 4, each successful attack of opportunity while in stance reduces all damage dealt by the target by 10% for 1 round), **Stalwart Expertise** (level 5, while in stance the attack penalty from Combat Expertise is halved), **Unrelenting Vigor** (level 6, attacks of opportunity per round increase by your Constitution bonus, minimum 1), **Restricted Territory** (level 8, each successful attack of opportunity while in stance sets the target's movement speed to zero for 1 round), **Retaliation** (level 9, while in Defensive Stance anyone attacking you provokes an attack of opportunity, as with Come and Get Me), and **Guardian** (level 10, while in stance a circumstance bonus to attacks of opportunity equal to half your Constitution modifier and a circumstance bonus to CMB and CMD equal to half your Constitution modifier). The Strike and Territory effects keep only the last application. Descriptions are localized in the current game language.

### Tower Shield Specialist rework
The archetype gains Defender of the Hearth's **Shield Block** and **Tower Shield Negate Penalty** at level 1. **Total Cover** moves to level 5, **Tower Shield Defense** to level 13, **Tower Shield Evasion** to level 9, and **Improved Tower Shield Evasion** to level 17. A new level-20 feat, **Tower Shield Mastery** (Tower Shield Training icon), grants stackable DR 5/- while a tower shield is equipped. The Shield Block damage reduction now scales with the character: 20% by default, 30% for a Defender of the Hearth of level 15+, and 30% for a Tower Shield Specialist of level 20+ while a tower shield is equipped; it applies to all damage, including area effects. Tower Shield Training's buff icons are hidden but its effects remain, and while a tower shield is equipped the maximum Dexterity bonus to AC is determined only by the shield. Descriptions are localized in the current game language.

### Defender of the Earth
- Gains Shield Bash at level 1
- Gains Shield Master at levlel 10.
- Shield block improves to +30% at level 15.
- Defender's Gift at level 20 now make Heaven Strike usable multiple times in combat with a 1 round cooldown.

### Dragonheir Scion
- Gains Intimidating Prowess and Shatter Defenses at levels 4 and 6;
- Gains additional feat progression from the Dragon Disciple (AC bonus, Strength Bonus and Wings);
- Gains Draconic Surge at level 20, which converts all physical weapon damage to the chosen dragon's element.

### Kineticist infusion fixes

Only the infusion damage from `Round` is applied: the duplicate `UnitEnter` damage on Deadly Earth and Cloud areas (all elemental variants) is removed, so damage is no longer quadrupled. Duplicate damage lines are removed from the ability tooltip.

Target restrictions:
- **Deadly Earth** does not affect flying creatures.
- **Cloud** does not affect creatures under **Winds of Vengeance**.

Both restrictions are documented in the ability and infusion descriptions.

---

## 5. Races and racial feats

### Dwarf subraces
- **Barrow Dwarf** keeps Hatred (normally removed), loses Stability (normally kept), and its +1 attack / +1 dodge AC bonus against undead now also applies to demons.
- **Unstoppable Dwarf** keeps Stability and Defensive Training (normally removed) but loses Hatred (normally kept), on top of its vanilla Endurance feat and +1 racial Fortitude bonus.

### Ironhide
The **Ironhide** feat keeps its +1 natural armor bonus and also grants **stackable DR 1/-**. Its description is updated in the current game language.

---

## 6. Feats

### Weapon feats by weapon group
Weapon Focus, Greater Weapon Focus, Weapon Specialization, Greater Weapon Specialization, Improved Critical and their mythic variants are replaced at level-up by dedicated selections: **"Weapon Focus (Weapon Groups)"**, **"Improved Critical (Weapon Groups)"**, etc. Each option grants the weapon-specific feat for **every weapon in that Fighter Weapon Training group** (for example, "Weapon Focus — Axes" covers battleaxe, dwarven waraxe, greataxe, handaxe, picks, throwing axe, etc.).

The old per-weapon feats still exist in the game but are no longer selectable. Prerequisites are carried over: for instance, Greater Weapon Focus requires the Weapon Focus feat of the same group, and Fighter-level requirements still apply. Group selections are available in the normal feat list and in the bonus combat feat lists of Fighter, Cavalier, Crusader, Monk, Scaled Fist, Zen Archer and similar classes. Descriptions and names are localized in English and Italian.

### Ray Shield
Ray Shield no longer adds its shield bonus to touch AC. Instead it deflects the first ray attack received each round, like Missile Shield.

---

## 7. Mythic Feats

### Mythic Armor Focus (Heavy) unification
A single feat replaces the three Mythic Armor Focus (Heavy) variants: critical hit immunity, 25% incoming damage reduction (damage only, unlimited uses) and a mythic AC bonus equal to half the Constitution modifier. The old feats stay registered for save compatibility. Toggle: **"Unify Mythic Armor Focus (Heavy) into one feat"** (default ON).

### Mythic Armor Focus (Medium) — UNTESTED
**Status: untested in game.** A single feat replaces the three Medium variants. While wearing medium armor it grants the Assault extra damage with generic physical damage type (slashing + piercing + bludgeoning), the Endurance benefit limited to removing the armour movement penalty (the AC bonus derived from armour bonus is removed), and a mythic AC bonus equal to half the Strength modifier. Icon and localized names are provided; the toggle is **"Unify Mythic Armor Focus (Medium) into one feat"** (default ON).

### Mythic Armor Focus (Light) — UNTESTED
**Status: untested in game.** This build adds a single feat that merges the three existing Light mythic armor focus options (Assault, Avoidance, Endurance) into one, granting all three buffs while wearing light armor. The old feats stay registered for save compatibility but are no longer offered. The toggle is **"Unify Mythic Armor Focus (Light) into one feat"** (default ON); disable it to restore the vanilla three-way selection.

### Mythic Shield Focus
Mythic Shield Focus absorbs the other four mythic shield feats and doubles the bonus from Shield Focus / Greater Shield Focus.

---

## 8. Spells

### Cave Fangs
- **Cave Fangs (Stalactites)** is a **swift action** instead of a free action.
- For each subcategory (Stalactites and Stalagmites), only one active set of traps per caster is allowed: casting a new one ends the previous one. The two subcategories and different casters are independent.

### True Seeing, Communal 
**True Seeing, Communal** no longer requires 10 Diamond Dust as a material component. 

### Animal Growth
**Animal Growth** now stacks with size increases already granted to animal companions by their level-up progression.

---

## 9. Hexes

### Evil Eye
Only the most recent application of a given subcategory affects a target. Applying a new Evil Eye removes previous applications of the **same** subcategory (AC, Attack Rolls, or Saving Throws), regardless of whether it came from a Witch, Shaman or Hexcrafter.

### Fortune and Protective Luck
Fortune and Protective Luck cannot coexist on the same target: applying one removes all previous Fortune/Protective Luck effects on that target, regardless of caster.

- **Fortune**: the "once per target per 24 hours" limit is removed.
- **Protective Luck**: incoming damage dice are rerolled and the worse result is kept, in addition to the existing attack-roll reroll. Each reroll is reported in the combat log with both results, in the current game language.

### Misfortune Hex
A successful Will save against Misfortune Hex (Shaman and Witch) reduces its duration to 1 round instead of negating it. Only the most recent application of the hex affects the target. Descriptions are updated in the current game language.

### Healing Hex cooldown and prerequisites
Healing Hex (Shaman and Witch) and Major Healing (Witch) can be used again after 2 rounds instead of 24 hours. Major Healing requires Healing Hex, and Major Ameliorating requires Ameliorating. Descriptions are updated in the current game language.

### Iceplant and Icy Protector
Iceplant (Shaman and Witch) no longer grants +2 natural armor AC: it adds 1d4 + half the Constitution modifier cold damage to melee attacks instead, shown both in combat and in the character sheet. If the wearer has Iceplant, the Icy Protector ring no longer grants +2 natural armor AC but doubles that cold damage; the doubling applies only once even with two rings. Descriptions are rewritten in the current game language.

### Cackle and Chant
Both hexes are **swift actions** instead of move actions, and receive a **1-round cooldown** on the caster so they cannot be spammed outside combat.

---

## 10. Items

### Item prices
Reduced prices for resurrection components: **1000 gp** diamond, **1125 gp** Scroll of Raise Dead, **2275 gp** Scroll of Resurrection.

### Chaplain cooking recipes
The Chaplain merchant of the Murky Grotto in the main campaign no longer sells every cooking recipe through the DLC integration vendor tables. The standalone roguelike DLC keeps its own recipes. Toggle: **"Main campaign Chaplain: remove cooking recipes from his stock"** (default ON).

### Tower shields and unique shields
Shield bonuses count toward touch AC and CMD, and Tower Shield Defense / Deflective Shield convert them into deflection bonuses (only the higher one applies). Several unique shields are reworked: Warden of Darkness loses its evil-only restriction and damages attackers, Dawn of Life loses its movement penalty and can heal on any attack, Bastion of the Lion Heart becomes mithral and gains +2 shield bonus to Strength and Constitution, Spellbreaker keeps its original enchantment and +10 competence bonus on saving throws against Evocation spells and gains +4 shield bonus to Dexterity and Constitution, Shield of Chastise becomes mithral and gains a general +4 competence bonus to AC, and Impassable Guard gains DR 15/— with demoralize on every attack. Descriptions are updated in the current game language. The **"Update modified shields in loaded saves"** option rebuilds the enchantments of these shields from their patched blueprints so the reworks also apply to items already present in an old save.

### Eternal Bulwark
A new unique tower shield named Eternal Bulwark is sold by Hilor in Inevitable Excess. It is mithral, grants +4 shield bonus to Strength, Dexterity and Constitution, and applies the permanent, non-dispellable effects of Winds of Vengeance and Sea Mantle. Its dedicated icon and 3D model come from the supplied artwork, converted offline into a compact binary mesh and loaded at runtime; the "Custom model and icon for Eternal Bulwark" option restores the Impassable Guard appearance.

### Wrath of Ancestor
The unique +3 thundering dwarven waraxe **Wrath of Ancestor** (which grants +2 inherent AC and +1 inherent attack to a dwarf) is now offered for sale by **Hilor** in Inevitable Excess and by **Wilcer Grams**, the quartermaster at the crusader camp, from **Act 2** onward. Previously it was only obtainable as random loot.

### Wrath of Ancestor — custom model and icon
The unique **Wrath of Ancestor** uses a dedicated 3D model and inventory icon: a double-headed dark-steel axe with an extra-long, nearly black metallic haft and a gold pommel, rotated 90 degrees so it is held like the other axes, plus a transparent icon. The model files are built outside the game from the supplied GLB offline into compact binary meshes and loaded at runtime; all other dwarven waraxes keep their vanilla model and icon. The two "Custom 3D model / Custom icon for Wrath of Ancestor" options can disable the rework independently.

---

## 11. Miscellaneous

### Physical-only damage reduction
Damage reduction now filters by damage type/element rather than by `DamageRealityType`: DR only reduces plain physical damage (Holy, Unholy and Force are no longer mistakenly reduced). Physical damage form (slashing/piercing/bludgeoning) is unaffected.

### Save and technical fixes
Runtime blueprint edits avoid duplicate component types on facts; `ComponentsDictionary` is kept consistent for FastSave, BestSpeed compression, save/load and cleanup; item-name caching for inventory sorting; outgoing self-damage overrides are skipped; and legacy blueprint GUIDs stay registered as empty blueprints for old-save compatibility.

### Fast Save
The game writes every etude/debug event to a `history` log that is packed into each save. In long campaigns this file grows to tens of MB and makes saving progressively slower. The **"Fast Save"** option truncates that log at startup and stops new writes. The file is never read back by the game and is excluded from save checksums and bug reports, so no gameplay data or save information is lost. Existing saves are not modified.

A separate option, **"Fast Save: compress new saves at BestSpeed"**, writes new ZIP saves with Deflate level 1 instead of the game's default level 6. Measured on a real late-game save: compression time drops from ~2.1 s to ~1.0 s, while files grow by about 18%. The ZIP structure and all data are unchanged, so existing saves remain readable and no information is lost.

### Inventory sorting
**"Cache item names during inventory sorting"** memoizes `ItemEntity.Name` per item instance. The game resolves that name O(n log n) times while sorting the inventory, which is noticeable with many items. The cached value is refreshed automatically when an item becomes identified, and new items are computed on first use. Only the sort cost changes — no item data is altered.

### Loading performance
**"Adaptive memory"** skips `ResourcesLibrary.CleanupLoadedCache` (unloading unused assets) only while more than 4 GB of RAM is free, and leaves the original behaviour when memory gets tight. This speeds up re-entering previously visited areas without letting memory grow unchecked. The exact decision is logged once at startup.
