# AD&D 2e → D&D 5e Module Conversion: "Ёжовый Туман" (Hedgehog Fog)

## Project Overview

Converted a Russian-language AD&D 2nd edition module `input/TUMAN.rtf.docx` (503 paragraphs, ~120 KB) into a D&D 5th edition Obsidian vault in `output/`. Russian flavor text preserved, English game mechanic terms added in parentheses on first mention. AD&D 2e mechanics converted to 5e: THAC0→proficiency bonus, descending AC→ascending AC, HP/HD kept same, saves→6 ability saves.

## Output Structure (29 files)

### Core (6)
| File | Content |
|------|---------|
| `README.md` | Vault overview, style conventions, DM instructions |
| `01-quest-hook.md` | Adventure hook, initial setup, equipment |
| `02-dm-background.md` | History of Domitius, the rose, the curse |
| `03-travel-and-encounters.md` | Random encounters, wounded messenger, journey events |
| `04-finale.md` | Domitius confrontation, Kayaksigvik, ending conditions |
| `magic-items.md` | All magic items with 5e stats |

### Locations (10)
| File | Content |
|------|---------|
| `locations/tavern.md` | "The Lost Hound" — social hub, rumors, NPCs |
| `locations/dream.md` | Prophetic dream sequence — adventure foreshadowing |
| `locations/castle-tur-zhenev.md` | Central dungeon — baron, rose, Domitius' lair |
| `locations/monastery.md` | Monastery of St. Kavvad — phantom monks, lore |
| `locations/library.md` | Hidden library — Domitius' research, the phrase |
| `locations/dead-village.md` | Goblin-occupied village, destroyed bridge |
| `locations/alchemist-tower.md` | Yuliy Magnezius' tower — potions, magic items |
| `locations/goblin-encounter.md` | Goblin ambush on the road |
| `locations/goblin-dungeons.md` | Goblin caves — Grumsh shrine, goblin boss |
| `locations/trap-gauntlet.md` | Castle traps — gas, blade, pit, arcane lock |

### NPCs (11)
| File | Content |
|------|---------|
| `npcs/baron-de-lorsh.md` | Baron de Lorsh — cursed artifact, quest giver |
| `npcs/father-pavsikakiy.md` | Father Pavsikakiy — temple, lore, healing |
| `npcs/yuliy-magnezius.md` | Yuliy Magnezius — alchemist, custom potions |
| `npcs/local-bandits.md` | Bandits — combat encounter, social bypass option |
| `npcs/necrorealists.md` | Necrorealists — artistic necromancers, neutral |
| `npcs/domitius.md` | Domitius (final boss) — unwinnable direct fight, prophetic phrase weakness |
| `npcs/allies.md` | Royal Advisor, Pankratiy, Feognost |
| `npcs/evlampiy-expedition.md` | Evlampiy, Evfrosinya (Val'kir), Sir Tonstan |
| `npcs/tavernkeepers.md` | Tavernkeep, daughter |
| `npcs/castle-inhabitants.md` | Vakhrimor, Gebefreniya, Gervasius, Mrs. Vakhrimor, brother of wife |
| `npcs/father-evgraf.md` | Library keeper at the monastery |

### Monsters (4)
| File | Content |
|------|---------|
| `monsters/goblins.md` | 4 stat blocks + 4 clan variants |
| `monsters/random-encounters.md` | Flippopotamus, Killer Hamster, orc patrol |
| `monsters/undead.md` | Red Zombies, Phantom Monks |
| `monsters/special.md` | Yum-yum, Gervasius, Beholder, Automaton Knights, Kayaksigvik |

### Hazards (1)
| File | Content |
|------|---------|
| `hazards/red-rose.md` | Red Rose curse — stages, effects, removal |

## Key Design Decisions

- **Monks at monastery**: Not hostile — tragic undead who think they're still alive
- **Domitius**: Unwinnable in direct combat — solution is the prophetic phrase
- **Kayaksigvik**: Story encounter (not combat) — north wind spirit
- **Magnezius party**: Rival adventuring group, not necessarily enemies
- **All files** have Obsidian `[[wiki links]]` at the bottom linking to related entities

## Progress Tracking

- `progress.md` — tracks which paragraphs have been converted
- `memory.md` — project context, commands, preferences
- `IMPLEMENTATION_PLAN.md` — plan with Obsidian vault section