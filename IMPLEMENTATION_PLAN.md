# Implementation Plan: AD&D 2 → D&D 5 Module Converter

## Overview

Convert the Russian-language AD&D 2nd edition module **"Ёжовый Туман"** (`input/TUMAN.rtf.docx`) into a set of D&D 5th edition `.md` files in `output/`, preserving Russian flavor text while adding English game mechanic terms as cross-reference.

## Approach

**LLM-driven conversion.** No parsers, no Python scripts. I (Crush) will:

1. Read the source docx paragraph by paragraph
2. Convert AD&D 2e mechanics to D&D 5e on the fly
3. Write output `.md` files directly
4. Track progress in `progress.md`
5. Store project context in `memory.md`

## Output Structure

```
output/
├── README.md                  # Module overview, level range, player handout
├── 01-quest-hook.md           # Introduction, patron briefing, equipment
├── 02-dm-background.md        # Secret history, Domitius, Kayaksigvik
├── 03-travel-and-encounters.md # Travel + random encounters table
├── 04-finale.md               # Multiple endings, rewards, consequences
│
├── locations/
│   ├── tavern.md              # "Predposledniy Prieut"
│   ├── castle-tur-zhenev.md   # Castle Tour-Genev
│   ├── monastery.md           # Monastery of St. Dagobert
│   ├── library.md             # Monastery library
│   ├── dead-village.md        # The dead village
│   ├── alchemist-tower.md     # Tower of Stremozopus
│   ├── goblin-dungeons.md     # Goblin underground complex
│   └── trap-gauntlet.md       # Trap corridor
│
├── npcs/
│   ├── baron-de-lorsh.md      # Baron de Lorch + retinue
│   ├── father-pavsikakiy.md   # Young Father Pavsikakiy
│   ├── yuliy-magnezius.md     # Magnezius + party
│   ├── local-bandits.md       # Tavern thieves guild
│   ├── necrorealists.md       # Hovarak, van Kleem
│   └── domitius.md            # Final boss
│
├── monsters/
│   └── random-encounters.md   # Monster stat blocks for random table
│
├── hazards/
│   └── red-rose.md            # The Red Rose disease
│
└── magic-items.md             # Unique magic items
```

## Conversion Rules

### Mechanic Mapping

| AD&D 2e | D&D 5e |
|----------|--------|
| THAC0 | Proficiency + stat modifier |
| AC (descending) | AC (ascending: 20 - descending) |
| Level | CR (~level/3) |
| Saving throws | 6 ability saves |
| Percentile skills | Skill bonuses |
| Kit | Subclass / Background |
| Spell slots (Vancian) | 5e spell slots |

### English Term Insertion

First mention of any game term → `Russian text (English Term)`. Examples:
- Spell names: `Огненный шар (Fireball)`
- Items: `Зелье Сверх-Исцеления (Potion of Superior Healing)`
- Conditions: `испуган (frightened)`
- Damage types: `дробящий урон (bludgeoning)`

## Workflow

1. Read a chunk of the source docx (30-50 paragraphs)
2. Identify content type (flavor, stat block, mechanics, DM note)
3. Convert to D&D 5e
4. Write to appropriate output file
5. Update `progress.md`
6. Repeat until all 503 paragraphs processed

## Obsidian Vault Usage

The output directory is structured as an **Obsidian vault** for easy DM navigation.

### Wiki Links

All files use `[[file]]` syntax for cross-references:
- Between related entities: `[[npcs/baron-de-lorsh]]` → `[[locations/tavern]]`
- Between locations and their inhabitants
- Between NPCs and their associated items/monsters
- Between hazards and affected areas

### File Naming Conventions

- Files use **kebab-case** (lowercase, hyphens) — Obsidian compatible
- Subdirectories: `locations/`, `npcs/`, `monsters/`, `hazards/`
- Core files prefixed with numbers: `01-quest-hook.md`, `02-dm-background.md`
- Stats-only files (monsters, NPCs) include full 5e stat blocks in Markdown tables

## Files

- `progress.md` — tracks which paragraphs have been converted, which output files are complete
- `memory.md` — project notes, AD&D→5e conversion rules, term glossary, gotchas
- `IMPLEMENTATION_PLAN.md` — this file