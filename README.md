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

### Legend experience
Legend progression still uses its own dedicated XP table, kept separate from the standard one. Since both tables were extended to 40 levels with the same values, the old Legend advantage is gone: reaching a given level no longer requires much less experience than a non-Legend character. The in-game **Legend** feat description is trimmed accordingly and now only mentions its +4 bonus to all ability scores.

---

## 2. Companions

### Animal companions up to level 40
The animal companion rank cap is extended and the pet level is calculated as `min(master level, rank)`. Companion progression is kept in sync through level-up and save loading.

### Bismuth / Triceratops Statuette
The Triceratops Statuette animal companion (Bismuth) receives the Bulwark archetype, full level progression up to 40, a complete feat list, and rewritten descriptions.

---

## 3. Feats and mythic progression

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

### Stalwart Defender rework
Defensive Stance is rebuilt: it no longer has a per-round limit, applies a -10 penalty to movement speed, -20% damage dealt (not healing) and -10% damage taken, and can be entered while fatigued or exhausted. It is mutually exclusive with Rage (entering one ends the other). The Defensive Power selections are replaced by fixed grants: **Renewed Defense** (level 2, swift, combat only, unlimited uses, 9 rounds cooldown at 2nd level down to 1 at 10th; its healing is not reduced by the stance damage penalty), **Sentinel Strike** (level 4, each successful attack of opportunity while in stance reduces all damage dealt by the target by 10% for 1 round), **Stalwart Expertise** (level 5, while in stance the attack penalty from Combat Expertise is halved), **Unrelenting Vigor** (level 6, attacks of opportunity per round increase by your Constitution bonus, minimum 1), **Restricted Territory** (level 8, each successful attack of opportunity while in stance sets the target's movement speed to zero for 1 round), **Retaliation** (level 9, while in Defensive Stance anyone attacking you provokes an attack of opportunity, as with Come and Get Me), and **Guardian** (level 10, while in stance a circumstance bonus to attacks of opportunity equal to half your Constitution modifier and a circumstance bonus to CMB and CMD equal to half your Constitution modifier). The Strike and Territory effects keep only the last application. Descriptions are localized in the current game language.

Italiano: la Posizione Difensiva viene ricostruita: niente limite di round, -10 alla velocità di movimento, -20% di danni inflitti (non alle cure) e -10% di danni subiti, e può essere attivata anche se stanchi o spossati. È incompatibile con Furie (attivandone una si disattiva l'altra). Le selezioni di Poteri Difensivi diventano assegnazioni fisse: **Difesa Rinnovata** (livello 2, azione veloce, solo in combattimento, usi illimitati, ricarica di 9 round al 2° fino a 1 al 10°; le cure non sono ridotte dalla penalità ai danni della posizione), **Colpo del Sentinella** (livello 4, ogni attacco di opportunità riuscito in posizione riduce del 10% tutti i danni inflitti dal bersaglio per 1 round), **Perizia del Difensore** (livello 5, in posizione la penalità all'attacco di Combattere con Perizia è dimezzata), **Vigore Incessante** (livello 6, gli attacchi di opportunità per round aumentano del bonus di Costituzione, minimo 1), **Territorio Limitato** (livello 8, ogni attacco di opportunità riuscito in posizione azzera la velocità di movimento del bersaglio per 1 round), **Ritorsione** (livello 9, mentre sei in Posizione Difensiva chiunque ti attacchi provoca un tuo attacco di opportunità, come "Vieni a prendermi") e **Guardiano** (livello 10, in posizione un bonus di circostanza agli attacchi di opportunità pari a metà del modificatore di Costituzione e un bonus di circostanza a CMB e CMD pari a metà del modificatore di Costituzione). Gli effetti di Colpo e Territorio mantengono solo l'ultima applicazione. Descrizioni localizzate nella lingua attuale del gioco.

### Tower Shield Specialist rework
The archetype gains Defender of the Hearth's **Shield Block** and **Tower Shield Negate Penalty** at level 1. **Total Cover** moves to level 5, **Tower Shield Defense** to level 13, **Tower Shield Evasion** to level 9, and **Improved Tower Shield Evasion** to level 17. A new level-20 feat, **Tower Shield Mastery** (Tower Shield Training icon), grants stackable DR 5/- while a tower shield is equipped. The Shield Block damage reduction now scales with the character: 20% by default, 30% for a Defender of the Hearth of level 15+, and 30% for a Tower Shield Specialist of level 20+ while a tower shield is equipped; it applies to all damage, including area effects. Tower Shield Training's buff icons are hidden but its effects remain, and while a tower shield is equipped the maximum Dexterity bonus to AC is determined only by the shield. Descriptions are localized in the current game language.

Italiano: l'archetipo ottiene **Blocco con lo Scudo** di Difensore del Focolare e **Eliminazione Penalità Scudo Torre** al livello 1. **Copertura Totale** passa al livello 5, **Difesa con lo Scudo Torre** al 13, **Evasione con lo Scudo Torre** al 9 e **Evasione Migliorata con lo Scudo Torre** al 17. Una nuova feat al livello 20, **Maestria con lo Scudo Torre** (icona di Addestramento con lo Scudo Torre), concede DR 5/- cumulabile quando è equipaggiato uno scudo torre. La riduzione del danno di Blocco con lo Scudo ora scala con il personaggio: 20% di base, 30% per un Difensore del Focolare di livello 15+, e 30% per uno Specialista dello Scudo Torre di livello 20+ mentre è equipaggiato uno scudo torre; si applica a tutti i danni, incluso quelli ad area. Le icone del buff di Addestramento con lo Scudo Torre sono nascoste ma gli effetti restano, e con uno scudo torre equipaggiato il bonus massimo di Destrezza alla CA dipende solo dallo scudo.

### Weapon feats by weapon group
Weapon Focus, Greater Weapon Focus, Weapon Specialization, Greater Weapon Specialization, Improved Critical and their mythic variants are replaced at level-up by dedicated selections: **"Weapon Focus (Weapon Groups)"**, **"Improved Critical (Weapon Groups)"**, etc. Each option grants the weapon-specific feat for **every weapon in that Fighter Weapon Training group** (for example, "Weapon Focus — Axes" covers battleaxe, dwarven waraxe, greataxe, handaxe, picks, throwing axe, etc.).

The old per-weapon feats still exist in the game but are no longer selectable. Prerequisites are carried over: for instance, Greater Weapon Focus requires the Weapon Focus feat of the same group, and Fighter-level requirements still apply. Group selections are available in the normal feat list and in the bonus combat feat lists of Fighter, Cavalier, Crusader, Monk, Scaled Fist, Zen Archer and similar classes. Descriptions and names are localized in English and Italian.

---

## 4. Legendary items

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

## 5. Kineticist infusion fixes

Only the infusion damage from `Round` is applied: the duplicate `UnitEnter` damage on Deadly Earth and Cloud areas (all elemental variants) is removed, so damage is no longer quadrupled. Duplicate damage lines are removed from the ability tooltip.

Target restrictions:
- **Deadly Earth** does not affect flying creatures.
- **Cloud** does not affect creatures under **Winds of Vengeance**.

Both restrictions are documented in the ability and infusion descriptions.

---

## 6. Hexes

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

### Familiar selections
Chicken, Hare and Lizard are removed from every familiar selection (Wizard Arcane Bond, Witch, Rogue Familiar talent, Unlettered Arcanist and Kineticist Elemental Whispers). Their blueprints remain in the game for NPCs and old saves.

### Cackle and Chant
Both hexes are **swift actions** instead of move actions, and receive a **1-round cooldown** on the caster so they cannot be spammed outside combat.

---

## 7. Cave Fangs

- **Cave Fangs (Stalactites)** is a **swift action** instead of a free action.
- For each subcategory (Stalactites and Stalagmites), only one active set of traps per caster is allowed: casting a new one ends the previous one. The two subcategories and different casters are independent.

---

## 9. Miscellaneous

### Skip the Defender's Heart wait (Anevia)
With **Delay the Defender's Heart attack** enabled, a new answer appears when talking to Anevia at the Defender's Heart ("Look who it is! Hi!"): **"Anevia, send your scouts to lure the enemies to the tavern. We're not waiting any longer, we make our stand here and now."** Choosing it immediately advances *A Stay of Execution* — it completes "Be Wary", grants "Get Ready", starts the `DHReadyForAttack` etude and teleports the party to the tavern entrance, exactly like the messenger's "What are we waiting for? Let's go!" reply. No need to wait for the timer or fight the random encounter on the world map. A native in-game confirmation pop-up (Yes/No) warns that advancing the defense may interfere with quests already in progress; choosing "No" leaves the dialog open with no effect. The answer is shown only while the *A Stay of Execution* quest is at the "Be Wary" stage, so it disappears once the defense is over. Anevia's reply is a dedicated clone of the messenger's reply cue, so the random encounter on the world map keeps its original text: "I see... you want to lure them so we can meet them in more favorable conditions? Sounds like a good plan, I'll inform Irabeth, get ready for battle!"

Italiano: con l'opzione **Ritarda l'attacco al Cuore del Difensore** attiva, parlando con Anevia al Cuore del Difensore compare la risposta **"Anevia, manda i tuoi esploratori a attirare i nemici alla taverna. Non aspettiamo oltre: facciamo fronte qui e adesso."** Sceglierla avanza subito *Una sospensione dell'esecuzione*: completa "Diffidenza", assegna "Prepararsi", avvia l'etude `DHReadyForAttack` e teletrasporta il gruppo all'ingresso della taverna, esattamente come la risposta del messaggero "Cosa aspettiamo? Andiamo!". Non serve aspettare il timer né affrontare l'incontro casuale sulla mappa. Un pop-up nativo del gioco (Sì/No) avvisa che procedere con la difesa potrebbe interferire con le quest in corso; scegliendo "No" il dialogo resta aperto senza effetti. La risposta compare solo mentre la quest *Una sospensione dell'esecuzione* è allo stadio "Diffidenza", quindi scompare una volta finita la difesa. La risposta di Anevia è un clone dedicato del cue di risposta del messaggero, quindi l'incontro casuale sulla mappa mantiene il testo originale: "Capisco... vuoi attirarli così da affrontarli in condizioni più favorevoli? Sembra un buon piano, informerò Irabeth. Preparati alla battaglia!"

### Ironhide
The **Ironhide** feat keeps its +1 natural armor bonus and also grants **stackable DR 1/-**. Its description is updated in the current game language.

Italiano: la dote **Pelle di Ferro** mantiene il bonus di armatura naturale +1 e concede anche **DR 1/- cumulabile**. La descrizione è aggiornata nella lingua attuale del gioco.

### Stonelord Wisdom
The Stonelord archetype's spellcasting uses Wisdom.

### Initial chest loot
The first chest in the Kenabres underground caves contains extra items (full plate, tower shield and the Triceratops Statuette).

### Elixir on boss loot
The **Elixir of Inconceivable Transmutations of Body, and Soul, and Also Mind** is added to the loot of these bosses when defeated: Water Elemental (Shield Maze), the Nabasu in the Kenabres marketplace, Blightmaw, Hundred-Face (Blackwater), the Pathetic Quasit (Alushinyrra) and the Ashen Lady (Ivory Labyrinth). Its vanilla description incorrectly calls the bonus "inherent"; the mod corrects it to "alchemical" in the current game language.

### Tower shields and unique shields
Shield bonuses count toward touch AC and CMD, and Tower Shield Defense / Deflective Shield convert them into deflection bonuses (only the higher one applies). Several unique shields are reworked: Warden of Darkness loses its evil-only restriction and damages attackers, Dawn of Life loses its movement penalty and can heal on any attack, Bastion of the Lion Heart becomes mithral and gains +2 shield bonus to Strength and Constitution, Spellbreaker keeps its original enchantment and +10 competence bonus on saving throws against Evocation spells and gains +4 shield bonus to Dexterity and Constitution, Shield of Chastise becomes mithral and gains a general +4 competence bonus to AC, and Impassable Guard gains DR 15/— with demoralize on every attack. Descriptions are updated in the current game language. The **"Update modified shields in loaded saves"** option rebuilds the enchantments of these shields from their patched blueprints so the reworks also apply to items already present in an old save.

### Eternal Bulwark
A new unique tower shield named Eternal Bulwark is sold by Hilor in Inevitable Excess. It is mithral, grants +4 shield bonus to Strength, Dexterity and Constitution, and applies the permanent, non-dispellable effects of Winds of Vengeance and Sea Mantle. Its dedicated icon and 3D model come from the supplied artwork, converted into a compact binary mesh by `tools/obj_to_bin.py` and loaded at runtime; the "Custom model and icon for Eternal Bulwark" option restores the Impassable Guard appearance.

Italiano: un nuovo scudo torre unico chiamato Bastione Eterno è venduto da Hilor in *Inevitable Excess*. È di mithral, concede +4 bonus di scudo a Forza, Destrezza e Costituzione e applica in modo permanente e non dissolvibile gli effetti di Vendetta dei Venti e Mantello del Mare. La sua icona e il suo modello 3D dedicati provengono dall'illustrazione fornita, convertita in una mesh binaria compatta da `tools/obj_to_bin.py` e caricata a runtime; l'opzione "Custom model and icon for Eternal Bulwark" ripristina l'aspetto di Guardia Impassabile.

### Wrath of Ancestor
The unique +3 thundering dwarven waraxe **Wrath of Ancestor** (which grants +2 inherent AC and +1 inherent attack to a dwarf) is now offered for sale by **Hilor** in Inevitable Excess and by **Wilcer Grams**, the quartermaster at the crusader camp, from **Act 2** onward. Previously it was only obtainable as random loot.

Italiano: l'ascia nanica da guerra unica **Furia dell'Antenato** (+3 tuonante, +2 CA intrinseca e +1 attacco intrinseco per un nano) è ora venduta da **Hilor** in *Inevitable Excess* e da **Wilcer Grams**, l'intendente del campo crociato, a partire dall'**atto 2**. Prima era ottenibile solo come bottino casuale.

### Wrath of Ancestor — custom model and icon
The unique **Wrath of Ancestor** uses a dedicated 3D model and inventory icon: a double-headed dark-steel axe with an extra-long, nearly black metallic haft and a gold pommel, rotated 90 degrees so it is held like the other axes, plus a transparent icon. The model files are built outside the game from the supplied GLB by `tools/glb_to_obj.py` into compact binary meshes and loaded at runtime; all other dwarven waraxes keep their vanilla model and icon. The two "Custom 3D model / Custom icon for Wrath of Ancestor" options can disable the rework independently.

Italiano: la sola **Furia dell'Antenato** usa un modello 3D e un'icona dedicati: un'ascia a doppia lama in acciaio scuro con un manico allungato, grigio metallico tendente al nero, e un pomello dorato, ruotata di 90 gradi per essere impugnata come le altre asce, più un'icona a sfondo trasparente. I file del modello sono creati fuori dal gioco dal GLB fornito tramite `tools/glb_to_obj.py` come mesh binarie compatte e caricati a runtime; tutte le altre asce naniche da guerra mantengono modello e icona originali. Le due opzioni "Custom 3D model / Custom icon for Wrath of Ancestor" disattivano indipendentemente la modifica.

### Inevitable Excess experience
Enemies in the virtual/simulated encounters of Inevitable Excess normally grant no experience. Their `PlayerGainsNoExp` flag is cleared so they grant the XP listed in their stat block, exactly like real enemies.

---

## Fast Save
The game writes every etude/debug event to a `history` log that is packed into each save. In long campaigns this file grows to tens of MB and makes saving progressively slower. The **"Fast Save"** option truncates that log at startup and stops new writes. The file is never read back by the game and is excluded from save checksums and bug reports, so no gameplay data or save information is lost. Existing saves are not modified.

Italiano: il gioco scrive ogni evento delle etude in un log `history` che viene incluso in ogni salvataggio. Nelle campagne lunghe il file cresce fino a decine di MB e rende i salvataggi sempre più lenti. L'opzione **"Fast Save"** svuota il log all'avvio e ne blocca la scrittura. Il file non viene mai riletto dal gioco ed è escluso dai checksum e dai bug report, quindi nessun dato di gioco o informazione di salvataggio viene perso. I salvataggi esistenti non vengono modificati.

A separate option, **"Fast Save: compress new saves at BestSpeed"**, writes new ZIP saves with Deflate level 1 instead of the game's default level 6. Measured on a real late-game save: compression time drops from ~2.1 s to ~1.0 s, while files grow by about 18%. The ZIP structure and all data are unchanged, so existing saves remain readable and no information is lost.

Italiano: un'opzione separata, **"Fast Save: compress new saves at BestSpeed"**, scrive i nuovi salvataggi ZIP con Deflate livello 1 invece del livello 6 predefinito. Su un salvataggio reale di fine gioco il tempo di compressione passa da ~2,1 s a ~1,0 s, con file più grandi del 18%. La struttura ZIP e tutti i dati restano identici, quindi i salvataggi esistenti restano leggibili e nessuna informazione viene persa.

## Inventory sorting
**"Cache item names during inventory sorting"** memoizes `ItemEntity.Name` per item instance. The game resolves that name O(n log n) times while sorting the inventory, which is noticeable with many items. The cached value is refreshed automatically when an item becomes identified, and new items are computed on first use. Only the sort cost changes — no item data is altered.

Italiano: **"Cache item names during inventory sorting"** memorizza `ItemEntity.Name` per singolo oggetto. Il gioco risolve quel nome O(n log n) volte mentre ordina l'inventario, effetto visibile con molti oggetti. Il valore memorizzato viene aggiornato automaticamente quando un oggetto viene identificato, e gli oggetti nuovi vengono calcolati al primo utilizzo. Cambia solo il costo dell'ordinamento: nessun dato degli oggetti viene modificato.

## Mythic Armor Focus (Medium) — UNTESTED
**Status: untested in game.** A single feat replaces the three Medium variants. While wearing medium armor it grants the Assault extra damage with generic physical damage type (slashing + piercing + bludgeoning), the Endurance benefit limited to removing the armour movement penalty (the AC bonus derived from armour bonus is removed), and a mythic AC bonus equal to half the Strength modifier. Icon and localized names are provided; the toggle is **"Unify Mythic Armor Focus (Medium) into one feat"** (default ON).

Italiano: **Stato: non testato in gioco.** Una feat unica sostituisce le tre varianti Medium. Con armatura media concede il danno extra di Assalto di tipo fisico generico (taglio + perforazione + contusione), il beneficio di Resistenza limitato alla rimozione della penalità al movimento (il bonus CA derivato dall'armatura viene rimosso) e un bonus mitico alla CA pari a metà del modificatore di Forza. Icona e nomi localizzati sono inclusi; il toggle è **"Unify Mythic Armor Focus (Medium) into one feat"** (default ON).

---

## Loading performance
**"Adaptive memory"** skips `ResourcesLibrary.CleanupLoadedCache` (unloading unused assets) only while more than 4 GB of RAM is free, and leaves the original behaviour when memory gets tight. This speeds up re-entering previously visited areas without letting memory grow unchecked. The exact decision is logged once at startup.

Italiano: **"Adaptive memory"** salta `ResourcesLibrary.CleanupLoadedCache` (lo scaricamento delle risorse inutilizzate) solo quando ci sono più di 4 GB di RAM libera, e mantiene il comportamento originale quando la memoria scarseggia. Accelera il rientro in aree già visitate senza lasciare crescere la memoria in modo incontrollato. La decisione viene loggata una volta all'avvio.

---

## Mythic Armor Focus (Light) — UNTESTED
**Status: untested in game.** This build adds a single feat that merges the three existing Light mythic armor focus options (Assault, Avoidance, Endurance) into one, granting all three buffs while wearing light armor. The old feats stay registered for save compatibility but are no longer offered. The toggle is **"Unify Mythic Armor Focus (Light) into one feat"** (default ON); disable it to restore the vanilla three-way selection.

Italiano: **Stato: non testato in gioco.** Questa build aggiunge una feat unica che unisce le tre opzioni mitiche di Armor Focus (Leggera) — Assalto, Schivata e Resistenza — concedendo tutti e tre i buff quando si indossa un'armatura leggera. Le vecchie feat restano registrate per compatibilità coi salvataggi ma non sono più offerte. Il toggle è **"Unify Mythic Armor Focus (Light) into one feat"** (default ON); disattivandolo si ripristina la selezione vanilla a tre opzioni.

---

## Mythic Spellbook Merge

Toggle: **"Mythic spellbook merge for Aeon, Azata, Trickster and Demon"** (default ON, requires a game reload).

These mythic paths can now merge their mythic spellbook with a class spellbook, the same way Angel and Lich do. Each path keeps its own mythic spell list, spells-known progression and slot progression:

- **Aeon**: Inquisitor, Living Grimoire, Warpriest, Magus
- **Azata**: Hunter, Bard, Skald
- **Trickster**: Alchemist, Eldritch Scoundrel, Magic Deceiver
- **Demon**: Bloodrager, Ranger, Master Spy (Crossblooded is excluded — it has no spells)

Caster level is class level + mythic level. The class progression stays unchanged; the mythic spellbook progression is added on top, and the maximum spell level increases by one. The extra column only exists at class level 21+, so the visible level 1-20 progression is untouched and high-level mythic spells are not unlocked too early. Standalone mythic spellbooks and Angel/Lich merges keep their vanilla behaviour.

Italiano: **"Mythic spellbook merge for Aeon, Azata, Trickster and Demon"** (attivo di default, richiede il riavvio del gioco).

Queste quattro path mitiche possono fondere il proprio spellbook mitico con uno spellbook di classe, come già fanno Angelo e Lich. Ogni path usa la propria lista di incantesimi e le proprie progressioni di spells known e slot. Il caster level è livello di classe + livello mitico; la progressione di classe resta invariata e quella mitica si somma sopra, con un livello massimo di incantesimi aumentato di uno. La colonna extra esiste solo dal livello di classe 21 in poi, quindi la progressione visibile 1-20 non cambia e gli incantesimi mitici di livello alto non si sbloccano troppo presto. Gli spellbook mitici standalone e i merge di Angelo/Lich mantengono il comportamento vanilla.

---

## Aspect of the Kalavakus — UNTESTED
**Status: untested in game.** Not verified in a play session yet; the edit is based on the raw blueprint data. Toggle: **"Remove Kalavakus aspect free attack after a maneuver"** (default ON, requires a game reload).

The Demon minor aspect "Aspect of the Kalavakus" no longer grants a free extra melee attack after a successful combat maneuver. All its other effects (skill bonuses, CMB/CMD/natural armour in demonic rage, and the free disarm on a charge hit) are unchanged, and the in-game description has been updated to match.

Italiano: **Stato: non testato in gioco.** Non ancora verificato in una sessione di gioco; la modifica è basata sui dati grezzi dei blueprint. **"Remove Kalavakus aspect free attack after a maneuver"** (attivo di default, richiede il riavvio del gioco).

L'aspetto minore demoniaco "Aspetto del Kalavakus" non concede più un attacco extra gratuito dopo una manovra in combattimento riuscita. Tutti gli altri effetti (bonus alle abilità, CMB/DMC/armatura naturale in Ira Demoniaca e il disarmo gratuito colpendo in carica) restano invariati e la descrizione in-game è stata aggiornata di conseguenza.

---

---

## Bane of Vorlesh (Legend)
Toggle: **"Bane of Vorlesh (Legend mythic path)"** (default ON, requires a game reload).

Adds a **Bane of Vorlesh** feature to the Legend mythic path at mythic rank 3 (alongside Legend and Legend's Corruption Resistance); the Legend feat description also mentions it. In the final confrontation with Areelu Vorlesh at Threshold, a Legend character of mythic rank 3+ inflicts on her double damage from every source and removes her Unbreakable Defense and Demonic Rage buffs. The other mythic paths are unaffected.

Debuff on Areelu: *"The time has finally come. Areelu knows that she's about to face reckoning for her actions. The dread of her failure has shattered her unbreakable defense and drained her demonic rage, leaving her exposed to your wrath: she takes double damage from all sources."*

---

