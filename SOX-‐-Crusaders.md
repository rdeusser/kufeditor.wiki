# SOX File Format

SOX is the binary data format used by **Kingdom Under Fire: The Crusaders** (PC port) for all structured game data — troop stats, character definitions, skill tables, item properties, and more. This page documents the format itself, each known file type, and the quirks you'll run into when modding.

## Table of Contents

[Overview](#overview) | [File Variants](#file-variants) | [All SOX Files](#all-sox-files) | [References](#references)

**Units & Characters**
- [TroopInfo.sox](#troopinfosox) — troop combat stats, resistances, formations
- [CharInfo.sox](#charinfosox) — character/hero definitions
- [JobInfo.sox](#jobinfosox) — job type metadata and skill mappings
- [LeaderGeneration.sox](#leadergenerationsox) — leader name pools and templates
- [SpecialNames.sox](#specialnamessox) — named character overrides

**Skills & Abilities**
- [SkillInfo.sox](#skillinfosox) — skill definitions
- [AbilityInfo.sox](#abilityinfosox) — ability cooldowns, ranges, effects
- [AbilityByJob.sox](#abilitybyjobsox) — job-to-ability mappings
- [SkillPointTable.sox](#skillpointtablesox) — XP progression curve

**Equipment & Items**
- [ItemTypeInfo.sox](#itemtypeinfosox) — equipment stats and pricing
- [ItemAttInfo.sox](#itemattinfosox) — item enchantment/attribute definitions
- [ResistInfo.sox](#resistinfosox) — resistance type definitions

**World Map & Visuals**
- [WorldMap_TroopInfo.sox](#worldmap_troopinfosox) — world map troop display config
- [WorldMap_CharInfo.sox](#worldmap_charinfosox) — world map character display config
- [UnitUVID.sox](#unituvidsox) — unit upgrade/variant ID mappings
- [UnitUVInfo.sox](#unituvinfosox) — unit UV texture data

**UI & Misc**
- [LibraryInfo.sox](#libraryinfosox) — library/encyclopedia offsets
- [FontType.sox](#fonttypesox) — UI font style definitions
- [KUF2CustomRandomTable.sox](#kuf2customrandomtablesox) — unused random generation config

## Overview

Every SOX file follows a simple layout:

```
┌──────────────────────────────┐
│  Header (8 bytes)            │
│    uint32  marker  (= 100)   │
│    uint32  record_count      │
├──────────────────────────────┤
│  Records (variable)          │
│    Fixed or variable-length  │
│    depending on file type    │
├──────────────────────────────┤
│  Footer (64 bytes)           │
│    "THEND" + space padding   │
└──────────────────────────────┘
```

A few ground rules:

- **Byte order** is little-endian throughout.
- **Encoding** is raw binary. Each field sits in the file as its native type (uint32, int32, uint16, etc.). There is no text encoding layer. Earlier community docs claimed ASCII hex encoding — this was disproven by decompiling the game's SOX reader functions.
- **Strings** are length-prefixed: a `uint16` byte count followed by that many raw bytes. No null terminator.
- **Null/empty values** are represented as `-1` (`0xFFFFFFFF`).
- The one known exception to the standard header is **ItemTypeInfo.sox**, which uses marker `2` instead of `100` and has no THEND footer.

## File Variants

Most SOX data comes in up to three flavors:

| Variant | Example | Purpose |
|---------|---------|---------|
| Main | `AbilityInfo.sox` | Gameplay data with localization keys like `@(Scout)` |
| Localized | `ENG/ENG_AbilityInfo.sox` | Display names and descriptions for a given language |
| LIVE | `LIVE_AbilityInfo.sox` | Xbox Live multiplayer remnant — identical to the main file on PC |

The game loads the main file first, then overlays localized strings from the matching language subfolder (`ENG`, `JAP`, `KOR`, etc.).

## All SOX Files

| File | Records | Record Size (file) | Description |
|------|---------|-------------------|-------------|
| [TroopInfo.sox](#troopinfosox) | 43 | 148 bytes | Troop combat stats, resistances, formations |
| [CharInfo.sox](#charinfosox) | 63 | 136 bytes | Character/hero definitions |
| [JobInfo.sox](#jobinfosox) | 35 | variable | Job type metadata and skill mappings |
| [SkillInfo.sox](#skillinfosox) | 15 | variable | Skill definitions |
| [AbilityInfo.sox](#abilityinfosox) | varies | variable | Ability cooldowns, ranges, effects |
| [ItemTypeInfo.sox](#itemtypeinfosox) | 96 | variable | Equipment stats and pricing |
| [ItemAttInfo.sox](#itemattinfosox) | 23 | 12 bytes | Item enchantment/attribute definitions |
| [AbilityByJob.sox](#abilitybyjobsox) | 35 | 24 bytes | Which abilities each job type can use |
| [SpecialNames.sox](#specialnamessox) | 12 | variable | Named character overrides |
| [ResistInfo.sox](#resistinfosox) | 10 | variable | Resistance type definitions |
| [UnitUVID.sox](#unituvidsox) | 61 | 72 bytes | Unit upgrade/variant ID mappings |
| [UnitUVInfo.sox](#unituvinfosox) | 109 | 36 bytes | Unit UV texture data |
| [WorldMap_TroopInfo.sox](#worldmap_troopinfosox) | 35 | 28 bytes | World map troop display config |
| [WorldMap_CharInfo.sox](#worldmap_charinfosox) | 63 | 28 bytes | World map character display config |
| [LeaderGeneration.sox](#leadergenerationsox) | 19 | 72 bytes | Leader name pools and templates |
| [SkillPointTable.sox](#skillpointtablesox) | 100 | 8 bytes | XP progression curve |
| [LibraryInfo.sox](#libraryinfosox) | 100 | 6 bytes | Library/encyclopedia offsets |
| [FontType.sox](#fonttypesox) | 34 | variable | UI font style definitions |
| [KUF2CustomRandomTable.sox](#kuf2customrandomtablesox) | non-standard | non-standard | Unused random generation config |

---

## TroopInfo.sox

The big one. Defines all 43 troop types with their movement, combat, resistance, and leveling stats.

> **Known bug (Patch 4+):** Resistance values are inverted in Patch 4 and later — positive resistance now *increases* damage taken. To get correct behavior, roll back to Patch 3 via Steam depot: `download_depot 1121420 1121421 4395673366137241035`

### Structure

Standard 8-byte header, then 43 records of exactly 148 bytes each (37 × int32), followed by the THEND footer.

Every field is stored as a raw **int32** in the file. The game converts them at load time using three divisor constants:

| Divisor | Used for |
|---------|----------|
| 10.0 | MoveSpeed, MoveAccel, MoveDecel, MaxUnitSpeedMultiplier, LevelUp bonuses |
| 1000.0 | RotateRate |
| 100.0 | All 10 resistance fields, DamageDistribution |

Fields that aren't divided are simply cast from int to float (or truncated to byte for the formation fields).

### Record Fields

| # | Name | Transform | Description |
|---|------|-----------|-------------|
| 0 | Job | direct | Troop job type (see `K2JobDef.h`) |
| 1 | TypeID | direct | Troop type class (Melee, Archer, Spear, etc.) |
| 2 | MoveSpeed | ÷ 10 | Max movement speed. 130 in file → 13.0 in game. |
| 3 | RotateRate | ÷ 1000 | Turn rate. 50 → 0.05. |
| 4 | MoveAcceleration | ÷ 10 | How quickly the unit reaches top speed |
| 5 | MoveDeceleration | ÷ 10 | How quickly the unit stops |
| 6 | SightRange | cast | Visibility range in game units |
| 7 | AttackRangeMax | cast | Maximum attack distance |
| 8 | AttackRangeMin | cast | Minimum attack distance (0 for melee) |
| 9 | AttackFrontRange | cast | Frontal attack reach |
| 10 | DirectAttack | cast | Melee attack strength |
| 11 | IndirectAttack | cast | Ranged attack strength |
| 12 | Defense | cast | Defense rating |
| 13 | BaseWidth | cast | Physical footprint of the unit |
| 14 | ResistMelee | ÷ 100 | Melee damage multiplier (100 = normal) |
| 15 | ResistRanged | ÷ 100 | Ranged damage multiplier |
| 16 | ResistFrontal | ÷ 100 | Frontal charge damage multiplier |
| 17 | ResistExplosion | ÷ 100 | Explosive damage multiplier |
| 18 | ResistFire | ÷ 100 | Fire damage multiplier |
| 19 | ResistIce | ÷ 100 | Ice damage multiplier |
| 20 | ResistLightning | ÷ 100 | Lightning damage multiplier |
| 21 | ResistHoly | ÷ 100 | Holy damage multiplier |
| 22 | ResistCurse | ÷ 100 | Curse damage multiplier |
| 23 | ResistEarth | ÷ 100 | Earth/Poison damage multiplier |
| 24 | MaxUnitSpeedMultiplier | ÷ 10 | Speed cap multiplier. 15 → 1.5×. |
| 25 | DefaultUnitHP | cast | Base HP per individual soldier |
| 26 | FormationRandom | → byte | Formation placement randomness |
| 27 | DefaultUnitNumX | → byte | Formation width (columns) |
| 28 | DefaultUnitNumY | → byte | Formation depth (rows) |
| 29 | UnitHPLevUp | cast | HP gained per level |
| 30 | LevelUpData[0].skillID | direct | First level-up skill (-1 = none) |
| 31 | LevelUpData[0].bonus | ÷ 10 | Bonus per level for skill 0 |
| 32 | LevelUpData[1].skillID | direct | Second level-up skill (-1 = none) |
| 33 | LevelUpData[1].bonus | ÷ 10 | Bonus per level for skill 1 |
| 34 | LevelUpData[2].skillID | direct | Third level-up skill (-1 = none) |
| 35 | LevelUpData[2].bonus | ÷ 10 | Bonus per level for skill 2 |
| 36 | DamageDistribution | ÷ 100 | Damage distribution factor |

### Resistance Values

Resistance fields (14–23) are stored as integers that get divided by 100 to produce a damage multiplier. Higher values mean *more* damage taken:

| File Value | Multiplier | Meaning |
|------------|------------|---------|
| 0 | 0.0× | Immune |
| 50 | 0.5× | Resistant |
| 100 | 1.0× | Normal |
| 150 | 1.5× | Vulnerable |
| 250 | 2.5× | Very vulnerable |
| 1000000+ | 10000× | Instant death (used on scouts) |

Flying units like Storm Riders and Black Wyverns have `ResistMelee = 100` (normal), not 0. Their melee immunity comes from the game engine — ground troops physically can't reach them — not from the resistance system.

### Resistance Field Swap

The file stores resistance fields 14–23 in a slightly different order than how the game arranges them in memory. Specifically, three consecutive pairs are swapped during loading:

| File Order | → | Memory Order |
|------------|---|-------------|
| 14: Melee | | Melee |
| 15: Ranged | | Ranged |
| **16: Frontal** | ↔ | **Explosion** |
| **17: Explosion** | ↔ | **Frontal** |
| 18: Fire | | Fire |
| **19: Ice** | ↔ | **Lightning** |
| **20: Lightning** | ↔ | **Ice** |
| 21: Holy | | Holy |
| **22: Curse** | ↔ | **Earth/Poison** |
| **23: Earth** | ↔ | **Curse** |

The memory order matches the `ResistInfo.sox` ID numbering (0–9). You only need to care about this if you're reading the raw binary and comparing it to runtime memory — if you're editing the file, just follow the field numbering above.

### Troop List

| Index | Name | Index | Name |
|-------|------|-------|------|
| 0 | Archer | 22 | Dark Elf Cavalry |
| 1 | Longbows | 23 | Orc Infantry |
| 2 | Infantry | 24 | Orc Riders |
| 3 | Spearman | 25 | Orc Heavy Riders |
| 4 | Heavy Infantry | 26 | Orc Axe Man |
| 5 | Knight | 27 | Orc Heavy Infantry |
| 6 | Paladin | 28 | Orc Sappers |
| 7 | Cavalry | 29 | Orc Scorpion |
| 8 | Heavy Cavalry | 30 | Orc Swamp Mammoth |
| 9 | Storm Riders | 31 | Orc Dirigible |
| 10 | Sappers | 32 | Orc Black Wyverns |
| 11 | Pyro Techs | 33 | Orc Ghouls |
| 12 | Bomber Wings | 34 | Orc Bone Dragon |
| 13 | Mortar | 35 | Wall Archers (Human) |
| 14 | Ballista | 36 | Scouts |
| 15 | Harpoon | 37 | Ghoul Selfdestruct |
| 16 | Catapult | 38 | Encablossa Melee |
| 17 | Battaloon | 39 | Encablossa Flying |
| 18 | Dark Elf Archer | 40 | Encablossa Ranged |
| 19 | Dark Elf Cavalry Archer | 41 | Wall Archers (Elf) |
| 20 | Dark Elf Infantry | 42 | Encablossa Main |
| 21 | Dark Elf Knight | | |

### TypeID Classes

From `K2TroopDef.h`:

| ID | Name | ID | Name |
|----|------|----|------|
| 0 | MELEE | 10 | CAVALRY_ARCHER |
| 1 | ARCHER | 11 | SAPPER |
| 2 | SPEAR | 12 | SELFDESTRUCTION |
| 3 | RIDER | 13 | ELF_ARCHER |
| 4 | FLYING | 14 | PALADIN |
| 5 | SIEGE | 15 | SCORPION |
| 6 | AXE | 32 | BATTALOON |
| 7 | BOMBER | 33 | BALLISTA |
| 8 | WALL | 34 | SCOUT |
| 9 | MORTAR | 35–39 | SWAMP_MAMMOTH through ENCABLOSSA variants |

### Notable Resistance Profiles

| Unit | Vulnerabilities | Immunities |
|------|----------------|------------|
| Storm Riders / Black Wyverns | Ranged (1.5×), Explosion (2.0×) | — |
| Ghouls | Holy (3.0×), Ice (2.0×) | Earth, Curse (0.0×) |
| Infantry | Ice (2.5×), Lightning (1.2×), Earth (1.5×) | — |
| Scouts / Exploding Ghouls | Everything (10000×+) | — |

---

## CharInfo.sox

Defines all 63 character/hero types. Each record is 136 bytes in the file (34 × uint32), expanded to 140 bytes in memory to hold a localized name string pointer.

### Record Fields

| # | Type | Description |
|---|------|-------------|
| 0 | uint32 | Character ID (0–62) |
| 1 | int32 | Animation ID (-1 = default) |
| 2 | int32 | Model variant ID (-1 = default) |
| 3 | int32 | Unknown (-1 = default) |
| 4 | uint32 | Max HP |
| 5 | uint32 | Hero class (see below) |
| 6–8 | uint32 | Misc stat fields |
| 9–11 | uint32 | Base stat values |
| 12–19 | uint32 | Combat stats and modifiers |
| 20–32 | int32 | Skill/ability slot IDs (-1 = empty) |
| 33 | uint32 | Unknown footer value |

### Hero Class (Field 5)

This field controls whether a character can receive elemental equipment attributes (Fire, Ice, Lightning, Holy, Poison, Curse):

| Value | Meaning | Who |
|-------|---------|-----|
| 5 | Human hero | Gerald, Kendal |
| 10 | Dark Elf hero | Lucretia |
| 15 | Empowered hero | Regnier |
| 40 | Officer/support | Ellen, Rupert, Morene, Cirith, Leinhart, etc. |
| 20 | Standard troop | Infantry, spearmen, knights |
| 0 | Generic | Siege units, flying units |

Only values 5, 10, and 15 grant elemental attribute eligibility. Officers (40) cannot receive elemental enchantments.

### Playable Heroes

| Char ID | Name | Campaign | Hero Class | Anim ID |
|---------|------|----------|------------|---------|
| 32 | Gerald | Hironeiden | 5 | 30 |
| 37 | Kendal | Ecclesia | 5 | 31 |
| 43 | Lucretia | Vellond | 10 | 44 |
| 34 | Regnier | Dark Legion | 15 | 32 |

### Localized File

The `CharInfo_ENG.sox` file contains variable-length records: a uint32 character ID, then a length-prefixed display name string.

---

## JobInfo.sox

Metadata for all 35 job types (one per `K2_JOB_TYPE` enum value, 0–34). Each record is 376 bytes in memory.

### Record Fields

| # | Type | Description |
|---|------|-------------|
| 0 | uint32 | K2_JOB_TYPE value |
| 1–10 | uint32/int32 | Stat fields |
| 11–12 | int32 pair | Skill entry 0: ID and bonus (-1 = empty) |
| 13–14 | int32 pair | Skill entry 1: ID and bonus |
| 15–16 | int32 pair | Skill entry 2: ID and bonus |
| — | Lps string | Localization key (e.g., `@(J_HArcher)`) |
| — | Lps string | Icon path (e.g., `IL_job_archer.tga`) |

The three skill entry pairs determine which skills contribute to a unit's effective level, used by the game's skill level calculation.

---

## SkillInfo.sox

All 15 skills available to heroes and troops.

### Record Fields

Each record contains: a skill ID (int32), two length-prefixed strings (localization key and icon path), a skill type (uint32), and a max level (uint32).

### Skill Table

| ID | Name | Type | Max Level | Slots | Notes |
|----|------|------|-----------|-------|-------|
| 0 | Melee | Combat | 50 | 1 | Hand-to-hand damage, best defense bonus |
| 1 | Ranged | Combat | 50 | 1 | Arrow/projectile damage |
| 2 | Frontal | Combat | 50 | 1 | Spearmen, axemen, cavalry charges |
| 3 | Riding | Magic | 50 | 2 | Cavalry turning speed |
| 4 | Teamwork | Combat | 50 | 1 | Sapper speed, siege weapon attack |
| 5 | Scouting | Combat | 3 | 1 | Scout speed and sight range |
| 6 | Gunpowder | Combat | 50 | 1 | Mortar and mine explosive damage |
| 7 | Taming | Combat | 50 | 1 | Beast attack (Dirigibles, Scorpions, Mammoths) |
| 8 | Fire | Magic | 25 | 2 | Meteor spell |
| 9 | Lightning | Magic | 25 | 2 | Thunderstorm spell |
| 10 | Ice | Magic | 25 | 2 | Chilling Touch spell |
| 11 | Holy | Magic | 25 | 2 | Curatio, Bless, Heal |
| 12 | Earth | Magic | 25 | 2 | Vine spell (poison damage) |
| 13 | Curse | Magic | 25 | 2 | Darkmist spell |
| -2 | Elemental | — | 25 | — | Wildcard: matches any elemental skill |

Combat skills use 1 slot. Magic skills use 2. Scouting caps at level 3.

---

## AbilityInfo.sox

Ability definitions with stats, cooldowns, and effects. Each record has 15 uint32 fields and 2 length-prefixed strings; in memory they expand to 484 bytes.

### Record Fields

| # | Type | Description |
|---|------|-------------|
| 0 | uint32 | Ability type ID (from `K2AbilityDef.h`) |
| 1 | uint32 | Active flag |
| 2–8 | uint32/int32 | Various stat fields (-1 = none for signed fields) |
| 9–10 | uint32 | Direct-copy values |
| 11–14 | uint32/int32 | Two pairs of linked values |
| — | Lps string | Localization key |
| — | Lps string | Icon path |

Localized strings from the `_ENG.sox` file fill in display names and descriptions.

---

## ItemTypeInfo.sox

Equipment definitions for all 96 item types. **This file is an exception to the standard format** — it uses header marker `2` instead of `100` and has no THEND footer.

### Record Fields

Each record has 44 uint32 fields plus one length-prefixed string, totaling 300 bytes in memory. The fields break down as:

- **3 header fields** — item ID, buy price, sell price
- **6 pair fields (loop A)** — stat pairs at two tiers
- **4 individual stats**
- **1 byte + 2 bool flags**
- **6 pair fields (loop B)** — additional stat pairs
- **3 more stats + 1 bool flag**
- **3 × 6 equipment tier slots** — resistance and stat bonuses per enhancement tier
- **1 Lps string** — item key name

### Item Naming Convention

Items follow the pattern `X_YY_ZZZ`:

| Code | Meaning |
|------|---------|
| `E` | Equipment/Weapon |
| `A` | Armor/Accessory |
| `HU` | Human Unit |
| `HL` | Human Leader |
| `HP` | Human Paladin |
| `DU` | Dark Unit |
| `DL` | Dark Leader |
| `DO` | Dark Orc |

### Enhancement Tiers

| Tier | Weapon Prefix | Armor Prefix |
|------|---------------|--------------|
| 1 | Improved | Brass |
| 2 | Enhanced | Iron |
| 3 | Master's | Steel |

### Equipment Resistances

Resistance bonuses on equipment come from the item's stat fields within this file, not through ItemAttInfo. Equipment only provides **elemental** resistances (Fire, Lightning, Ice, Holy, Poison, Curse). Physical resistances (Melee, Ranged, Explosion, Frontal) exist only on troops via TroopInfo.sox.

---

## ItemAttInfo.sox

Item attributes are enchantments that can roll on equipment. There are 23 of them, stored as 12-byte records (3 × uint32). In memory each record expands to 164 bytes to hold localized name and description strings.

### Record Fields

| Offset | Type | Description |
|--------|------|-------------|
| 0x00 | uint32 | Attribute ID (0–22) |
| 0x04 | uint32 | Power value (0, 2, 5, or 10) |
| 0x08 | uint32 | Category (0–7) |

Power values are inversely related to bonus strength: power 2 gives +20–25%, power 10 gives +10%.

### All Attributes

| ID | Name | Category | Effect |
|----|------|----------|--------|
| 0 | Iron Will | HP Recovery | HP recovery +10% |
| 1 | Steadfast | HP Recovery | HP recovery +20% |
| 2 | Plenty | EXP Bonus | EXP earned +10% |
| 3 | Abundance | EXP Bonus | EXP earned +15% |
| 4 | Wealth | EXP Bonus | EXP earned +20% |
| 5 | Desire | SP Bonus | SP earned +10% |
| 6 | Greed | SP Bonus | SP earned +15% |
| 7 | Obsession | SP Bonus | SP earned +20% |
| 8 | Star | HP Bonus | HP +10% |
| 9 | Moon | HP Bonus | HP +15% |
| 10 | Sun | HP Bonus | HP +25% |
| 11 | Iron Will | HP Recovery+ | HP recovery +30% |
| 12 | Steadfast | HP Recovery+ | HP recovery +50% |
| 13 | Durability | KO Recovery | KO recovery speed +30% |
| 14 | Indomitable | KO Recovery | KO recovery speed +50% |
| 15 | Defend | Autoblock | Autoblock rate +10% |
| 16 | Impenetrable | Autoblock | Autoblock rate +20% |
| 17 | Fire | Elemental | Add Fire to attacks |
| 18 | Lightning | Elemental | Add Lightning to attacks |
| 19 | Ice | Elemental | Add Ice to attacks |
| 20 | Holy | Elemental | Add Holy to attacks |
| 21 | Poison | Elemental | Add Poison to attacks |
| 22 | Curse | Elemental | Add Curse to attacks |

Category 7 (Elemental) adds damage *to* your attacks. It does not provide resistance. There are no resistance attributes in this system at all.

**Elemental priority order:** Fire > Lightning > Ice > Holy > Poison > Curse. Vanilla files apply elemental effects with a 15% chance on hit.

---

## AbilityByJob.sox

Maps each of the 35 job types to up to 5 available abilities. Fixed 24-byte records (6 × uint32): the job type ID followed by 5 ability slot IDs referencing AbilityInfo.sox (-1 for empty slots).

---

## SpecialNames.sox

Handles named character overrides. When a unit's name in an STG file starts with `-`, the game looks it up here via string matching.

### Record Structure

Each record is a key/value pair of length-prefixed strings. The main file contains 12 entries with keys like `monarch`, `hugh`, `rumen`, plus some Korean-language keys.

### Localized Names (ENG)

| Index | Display Name |
|-------|-------------|
| 0 | King |
| 1 | Hugh |
| 2 | Rumen |
| 3 | Rithrin |
| 4 | Enemy Scout |
| 5 | Walden |
| 6 | Magic Infantry |
| 7 | Head Troop |
| 8 | Patriarch |
| 9 | Patriarchal Guard |
| 10 | Walter |
| 11 | Hugh |

---

## ResistInfo.sox

Defines the 10 resistance types and their UI icons. Variable-length records: uint32 ID, uint32 unknown (always 10), then two length-prefixed strings (localization key and icon path).

| ID | Key | Icon | Damage Type |
|----|-----|------|-------------|
| 0 | @(R_Melee) | IL_RES_MELEE.tga | Melee attacks |
| 1 | @(R_Range) | IL_RES_RANGE.tga | Ranged attacks |
| 2 | @(R_Unblock) | IL_RES_UNBLOKABLE.tga | Explosions/siege |
| 3 | @(R_Frontal) | IL_RES_FRONTAL.tga | Frontal charges |
| 4 | @(R_Fire) | IL_RES_FIRE.tga | Fire |
| 5 | @(R_Light) | IL_RES_LIGHTING.tga | Lightning |
| 6 | @(R_Ice) | IL_RES_ICE.tga | Ice |
| 7 | @(R_Holy) | IL_RES_HOLY.tga | Holy |
| 8 | @(R_Poison) | IL_RES_POISON.tga | Poison/Earth |
| 9 | @(R_Curse) | IL_RES_CURSE.tga | Curse |

---

## UnitUVID.sox

Maps 61 unit types to their available upgrades and visual variants. Fixed 72-byte records (18 × int32): a unit ID followed by up to 17 upgrade slot IDs (-1 for unused slots).

---

## UnitUVInfo.sox

UV texture coordinate and animation data for 109 unit entries. Fixed 36-byte records (9 × uint32) covering UV offsets, scales, and animation frame data.

---

## WorldMap_TroopInfo.sox

Troop display configuration for the world map and barracks screens. 35 records of 28 bytes (7 × int32).

### Record Fields

| # | Type | Description |
|---|------|-------------|
| 0 | int32 | Job type ID |
| 1 | int32 | Primary reference ID |
| 2 | int32 | Secondary reference ID (-1 = none) |
| 3 | int32 | Tertiary reference ID (-1 = none) |
| 4 | int32 | Unknown (-1 = none) |
| 5 | int32 | Icon ID 1 |
| 6 | int32 | Icon ID 2 |

Community research (credit: Keaton on the KUF Discord) mapped these int32 fields to a packed struct controlling barracks weapon/armor mesh display:

```c
struct _WORLDMAP_TROOPINFO {
    int   job;
    char  weaponmeshid;
    char  offhandid;
    char  offhandid2;
    char  offhandid3;
    short armorid_start;
    short armorid_end;
};
```

The char and short fields are padded to 4-byte alignment in the SOX file.

---

## WorldMap_CharInfo.sox

Character display configuration for the world map. 63 records of 28 bytes (7 × int32): character ID, slot/equipment references (-1 for empty), and portrait IDs.

---

## LeaderGeneration.sox

Templates and name pools for procedurally generated troop leaders. The main file holds stat templates; the localized file (`LeaderGeneration_ENG.sox`) holds the actual name strings.

### Main File Records (72 bytes = 18 × uint32)

| # | Type | Description |
|---|------|-------------|
| 0 | uint32 | Template ID (links to name pool) |
| 1 | uint32 | Faction (0 = Human, 1 = Dark, 2 = Mixed) |
| 2 | uint32 | Base stat tier (0, 5, or 10) |
| 3 | uint32 | Stat modifier (0–10) |
| 4–6 | uint32 | Attributes |
| 7 | uint32 | Reserved (0) |
| 8–17 | uint32 | Equipment/ability slot IDs (-1 = unused) |

### Localized Name Pools

Each localized record contains an ID (matching the template ID / troop info index) followed by a space-separated list of names. The `leader_name_index` field in saved unit data selects which name from the pool to display.

For example, a pool with names `"Abel Allen Baron Cecil Drake Edmond Eldric ..."` and `leader_name_index = 6` resolves to `"Eldric"`.

### Stat Tiers

| Base | Tier | Characteristics |
|------|------|-----------------|
| 10 | High | More equipment slots, higher stat mods |
| 5 | Mid | Moderate slots, lower mods |
| 0 | Low | Fewer slots, no mod, fixed single names |

### Faction Distribution

| Faction | Count | Example Names |
|---------|-------|---------------|
| Human | 10 | Mattew, Andrew, Gabriel, Edward, Ellen, Rupert |
| Dark | 5 | Vrark, Parak, Leinhart, Urukubarr |
| Mixed | 4 | Endith, Rothhaal, Morene, Cirith |

---

## SkillPointTable.sox

XP progression curve for levels 1–100. Fixed 8-byte records: uint32 level + uint32 cumulative XP required.

### Progression Curve

| Level | Cumulative XP | XP to Next |
|-------|---------------|------------|
| 1 | 10 | 10 |
| 10 | 131 | 29 |
| 20 | 1,071 | 174 |
| 30 | 3,801 | 372 |
| 50 | 16,431 | 869 |
| 75 | 45,906 | 1,494 |
| 100 | 91,756 | 2,119 |

The curve is roughly polynomial — XP per level increases by about 25 each level.

---

## LibraryInfo.sox

Offset table for 100 in-game library/codex entries. Fixed 6-byte records: uint32 data offset + uint16 (always 0). The offsets point to string data used by the library UI.

---

## FontType.sox

UI font style definitions for 34 text styles. Variable-length records: uint32 font ID, then two length-prefixed style strings (primary and fallback).

### Style String Syntax

Font styles use a markup format:

| Directive | Meaning |
|-----------|---------|
| `@(restore)` | Reset to default |
| `@(color=ffRRGGBB)` | Set text color (ARGB hex) |
| `@(regular)` / `@(italic)` | Font weight |
| `@(scale=X.X,Y.Y)` | Text scale (width, height) |
| `@(linespace=N)` | Line spacing in pixels |

### Common Colors

| Hex | Name | Usage |
|-----|------|-------|
| FFE9A3 | Gold | Headers, important text |
| B59D68 | Brown | Secondary text |
| FFC000 | Orange | Highlights |
| F1B423 | Dark Gold | Titles |
| 89B3FF | Blue | Links, special text |
| FF6A42 | Red | Warnings |

---

## KUF2CustomRandomTable.sox

A non-standard SOX file for custom battle random generation. Unlike every other SOX file, it uses a mixed layout with header strings, a 7-entry lookup table, and 9 data records rather than a uniform record array.

This file is **not referenced by the game executable** and appears to be an unused development remnant.

### Layout

| Section | Size |
|---------|------|
| Standard header | 8 bytes |
| 2 Lps strings ("6000", "7002") | variable |
| 7 lookup entries × 16 bytes | 112 bytes |
| uint32 separator (0) | 4 bytes |
| 9 data records × 120 bytes | 1,080 bytes |
| THEND footer | 64 bytes |

Data records contain 30 uint32 fields each, with `999999` as the sentinel for unused table slots.

---

## References

- [Steam SOX Modding Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2016205613) — partial SOX format documentation
- [Steam STG Modding Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=3033606561) — mission file format
- [Steam Save Hex Editing Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2089344971) — save file manipulation
- KUF Discord `#modding-chat` — community research by Keaton and Weeb
