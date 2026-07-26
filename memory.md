# Memory

## Project Context
- **Project**: AD&D 2e → D&D 5e module conversion
- **Module**: "Ёжовый Туман" (Hedgehog Fog) — original by Makkawity
- **Language**: Russian source → Russian output with English game terms
- **Approach**: LLM-driven, no scripts, direct `.md` file writing
- **Source**: `input/TUMAN.rtf.docx` (503 paragraphs, no heading styles, all `normal` style)

## Conversion Rules

### AC Conversion
- Standard: `AC_5e = 20 - AC_2e`
- With plate: `AC_5e = 22 - AC_2e` (field plate = 18, full plate = 20)

### THAC0 → Attack Bonus
- `AB = 20 - THAC0`
- Split into proficiency + stat mod
- For monsters: CR ≈ HD/3, proficiency = 2 + (CR/4)

### Hit Points
- Keep HD expression, use 5e average

### Damage
- Keep dice expressions, add relevant stat modifier

### Spell Conversion
- AD&D 2e spell names → closest 5e equivalent
- Keep English names in parentheses
- Schools: Invocation → Evocation

### Conditions
- horror Check → fear (frightened) save
- Saving throw → appropriate ability save (Con, Wis, Dex, etc.)

### Skills
- Percentile thief skills → Dex-based skill checks with proficiency
- "чек на Древнюю Историю" → Intelligence (History) check

## Key NPCs

| NPC | Role | Notes |
|-----|------|-------|
| Домициус (Domitius) | Main villain, former monk, found forbidden ritual | Turned lich-like |
| Каяксигвик (Kayaksigvik) | Ancient hedgehog god, imprisoned in monastery | Key to ending |
| Сигвиккаяк (Sigvikkyak) | Previous director of the hedgehog god | Dead at start |
| Юлий Магнезиус (Yuliy Magnezius) | Rival mage, 8th level, specialist in Invocation/Abjuration | Sent by Eliot Spencer |
| Климп (Klimp) | Fighter 7, bodyguard | |
| Харрис (Harris) | Thief 8, servant | |
| Питон (Python) | Cleric of Set 8 | |
| Четверка (Four) | F/M/T 4/4/4 | |
| Торбо (Torbo) | Fighter 7 | |
| Барон де Лорш (Baron de Lorch) | Bandit baron, fighter 5 | |
| Павсикакий (Pavsikakiy) | Young priest, survived Red Rose attack | |
| Хомарак (Hovarak) | Half-orc cleric/assassin 6/6 | Necrorealist |
| ван Клеем (van Kleem) | Necrorealist companion | |
| Фаддей (Faddey) | Burglar 6, local thief leader | |
| Алфимий (Alfimiy) | Swashbuckler 4, half-elf | |
| Валаам (Valaam) | Thug 3 | |
| Панкратий (Pankratiy) | Ranger 7, Guardian kit | |

## Key Locations

| Location | Type | Description |
|----------|------|-------------|
| Трактир "Предпоследний приют" | Tavern | Safe hub, run by a hobbit, has a library |
| Замок Тур-женев | Castle | Abandoned castle, goblin outpost |
| Монастырь Св. Дагоберта | Monastery | Undead-infested, contains Kayaksigvik's prison |
| Башня Стремозопуса | Tower | Alchemist's tower, puzzle dungeon |
| Мертвая деревня | Village | Wiped out by Red Rose |
| Подземелья гоблинов | Dungeon | Goblin warrens, final approach |

## English Term Glossary (for reference)

- Зелье Сверх-Исцеления → Potion of Superior Healing
- Кольца Связи → Rings of Communication
- Защита от Зла → Protection from Evil
- Скипетр → Scepter (of Power/Control)
- Огненный шар → Fireball
- Glyph of Warding → Glyph of Warding (keep English)
- Scare → Cause Fear
- Horror Check → Fear save
- Спасбросок от заклинаний → Spell save
- Призвание Благодати → Invocation of Grace
- Красная Роса → Red Rose (disease)
- Полевой доспех → Field Plate
- Полуторный меч → Bastard Sword (versatile)
- Короткий лук → Shortbow
- Легкий арбалет → Light Crossbow
- Алебарда → Halberd
- Дарт → Dart
- Дубинка → Club
- Кольчуга → Chain Mail
- Посох → Quarterstaff
- Булава → Mace

## Gotchas
- Document has **no heading styles** — all paragraphs are `normal`
- Section detection uses heuristics: blank-line separation, short standalone lines, ALL CAPS
- Stat blocks are embedded in prose, not formatted as tables
- Some NPC stats are partial/incomplete and need DM interpretation
- Document mixes narrative text and mechanical blocks freely
- Some AD&D 2e mechanics (e.g., Kit, Signature Spell) have no direct 5e equivalent