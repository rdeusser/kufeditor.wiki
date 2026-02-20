# STG File Format

STG is the mission data format used by **Kingdom Under Fire: The Crusaders** (PC port) for all unit placement, scripting, and battlefield configuration. Every mission, briefing screen, and world map state is defined by an STG file. This page documents the binary layout, all field definitions, and the practical details you need for modding.

## Table of Contents

[Overview](#overview) | [File Locations & Naming](#file-locations--naming) | [Related Files](#related-files)

**Format Sections**
- [Header](#header-628-bytes) — magic number, map paths, camera files, AI script, text/trigger IDs
- [Unit Blocks](#unit-block-544-bytes) — troop definitions, leader/officer config, stat overrides
- [AreaIDs](#areaid-section) — named map regions for scripting triggers
- [Variables](#variable-section) — mission state storage
- [Events](#event-section) — condition/action scripting system
- [Footer](#footer-section) — unit selection slots (briefing files)

**Reference Tables**
- [UCD](#ucd-unit-control-disposition) — player/enemy/ally/neutral
- [Direction](#direction) — facing orientation
- [JobType](#jobtype-unit-types) — all 43 troop types + CharInfo hero characters
- [AbilityType](#abilitytype) — ability slot values

**Practical Notes**
- [Briefing Files](#briefing-file-structure) — pre-battle unit selection
- [Worldmap ID Behavior](#worldmap-id-behavior) — save/load linkage
- [Text Linking](#text-linking) — connecting events to dialog text
- [Important Notes](#important-notes) — modding tips and gotchas

## Overview

Every STG file follows a fixed section order:

```
┌──────────────────────────────────────┐
│  Header (628 bytes)                  │
│    uint32  magic  (= 0x3E9)         │
│    620 bytes  mission metadata       │
│    uint32  unit_count                │
├──────────────────────────────────────┤
│  Unit Blocks (544 × unit_count)      │
│    Leader, officers, stats, overrides│
├──────────────────────────────────────┤
│  AreaIDs (4 + 84 × area_count)       │
│    Named map regions for scripting   │
├──────────────────────────────────────┤
│  Variables (variable-length)         │
│    Mission state values              │
├──────────────────────────────────────┤
│  Events (variable-length)            │
│    Condition/action trigger blocks   │
├──────────────────────────────────────┤
│  Footer (4 + 8 × footer_count)      │
│    Unit selection slots (briefings)  │
└──────────────────────────────────────┘
```

| Section | Size | Description |
|---------|------|-------------|
| Magic | 4 bytes | Format marker `0x3E9` (1001) |
| Header Body | 620 bytes (0x26C) | Mission metadata, filenames, configuration |
| Unit Count | 4 bytes | Number of unit blocks |
| Units | 544 bytes × count | Unit definitions (0x220 each) |
| AreaIDs | 4 + (84 × count) | Named map regions for scripting |
| Variables | 4 + variable data | Mission state variables |
| Event Blocks | 4 + variable data | Condition/action trigger data |
| Footer | 4 + (8 × count) | Unit selection slots or empty |

The format has been validated against all 178 STG files in the game data with zero remaining bytes in every file.

---

## File Locations & Naming

STG files live in three directories:

| Directory | Purpose |
|-----------|---------|
| `Mission/` | Main mission files |
| `Mission/Briefing/` | Pre-battle unit selection screens |
| `Mission/Worldmap/` | World map unit data |

### Mission Naming Convention

Missions use a single-letter campaign prefix followed by a 4-digit number:

| Prefix | Campaign | Protagonist | Range | Unlock |
|--------|----------|-------------|-------|--------|
| `H####.stg` | Hironeiden | Gerald | H0000–H0200 | Available from start |
| `V####.stg` | Vellond | Lucretia | V2000–V2200 | Available from start |
| `E####.stg` | Ecclesia | Kendal | E1001–E1140 | After Lucretia's campaign |
| `X####.stg` | Dark Legion | Regnier | X3001–X3140 | After Lucretia's campaign |

The first digit of the mission number is campaign-specific (0=Gerald, 1=Kendal, 2=Lucretia, 3=Regnier), redundant with the letter prefix.

### Text File Association

Text files are linked by mission number: mission E1100 uses `UserTextTable1100_ENG.txt` from `Data/Text/ENG/`.

## Related Files

| File | Contents |
|------|----------|
| `K2JobDef.h` | Unit/job type enum definitions |
| `K2AbilityDef.h` | Ability type enum definitions |
| `KufParticle_Def.h` | Particle effect IDs |
| `CruMission.h` | Mission scripting conditions and actions |
| `Text/KufReportMessage_Def.h` | Battle report message types |

---

## Header (628 bytes)

The header consists of a 4-byte magic number, a 620-byte body, and a 4-byte unit count.

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0x000 | 4 | uint32 | **Format magic** `0x3E9` (1001). All STG files share this value — it is a format identifier, not a mission ID. |
| 0x004 | 4 | int32 | Reserved (-1) |
| 0x008 | 4 | uint32 | Unknown (typically 1) |
| 0x00C | 4 | uint32 | Unknown (typically 3) |
| 0x010 | 4 | uint32 | Unknown (typically 3) |
| 0x014 | 24 | — | Reserved zeros |
| 0x02C | 4 | uint32 | Unknown (typically 1) |
| 0x030 | 24 | — | Reserved zeros |
| 0x048 | 64 | string | Map filename (null-terminated, e.g., `E1001.map`) |
| 0x088 | 64 | string | Bitmap filename (e.g., `E1001.bmp`) |
| 0x0C8 | 64 | string | Default camera file (e.g., `Default.cam`) |
| 0x108 | 64 | string | User camera file (e.g., `User.cam`) |
| 0x148 | 64 | string | Settings file (e.g., `(08)000114.set`) |
| 0x188 | 64 | string | Sky/cloud effects (e.g., `cloud08.smfx`) |
| 0x1C8 | 64 | string | AI script file (e.g., `AI1001.txt`, default: `K2TroopAI.txt`) |
| 0x208 | 2 | uint16 | **Text table ID** — indexes into `UserTextTable{ID}_{LANG}.txt` (0 = none) |
| 0x20A | 2 | uint16 | **Trigger ID** — matches the mission number (E1001→1001, H0020→20, V2020→2020) |
| 0x20C | 64 | string | Cubemap texture (e.g., `cubemap.dds`) |
| 0x24C | 36 | — | Configuration data |
| 0x270 | 4 | uint32 | **Unit count** |

---

## Unit Block (544 bytes)

Each unit block is exactly 544 bytes (0x220). The block is divided into four regions: core identity, leader configuration, officer slots, and combat configuration with stat overrides.

### Core Unit Data (84 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0x00 | 32 | char[32] | Unit name (null-terminated, padded) |
| 0x20 | 4 | uint32 | Unique ID (must be unique per mission) |
| 0x24 | 1 | [UCD](#ucd-unit-control-disposition) | Unit Control Disposition |
| 0x25 | 1 | uint8 | IsHero: 0=No, 1=Yes |
| 0x26 | 1 | uint8 | IsEnabled: 0=Disabled, 1=Enabled |
| 0x27 | 1 | uint8 | Reserved |
| 0x28 | 4 | float | Leader HP override (-1.0 = use default) |
| 0x2C | 4 | float | Unit HP override (-1.0 = use default) |
| 0x30 | 4 | float | Unknown (typically 0.5) |
| 0x34 | 16 | — | Reserved |
| 0x44 | 4 | float | Position X (world coordinates) |
| 0x48 | 4 | float | Position Y (world coordinates) |
| 0x4C | 1 | [Direction](#direction) | Facing direction |
| 0x4D | 1 | uint8 | Extra flags |
| 0x4E | 1 | uint8 | Extra flags (0xFF for wildcards) |
| 0x4F | 1 | uint8 | Category (typically 3) |
| 0x50 | 4 | int32 | Reserved (-1) |

### Leader Configuration (108 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0x54 | 1 | [JobType](#jobtype-unit-types) | Unit type. Values 0–42 are troop types from `K2JobDef.h`. Values ≥ 43 are [CharInfo indices](#charinfo-character-types-values--43) for named characters. |
| 0x55 | 1 | uint8 | Model ID variant (sub-type within the job type) |
| 0x56 | 1 | uint8 | **char_id** / [Worldmap ID](#worldmap-id-behavior). Universal linking field across save, STG, and runtime systems. |
| 0x57 | 1 | uint8 | Level (1–99) |
| 0x58 | 8 | SkillSlot[4] | Leader skill slots (SkillID + Level per slot) |
| 0x60 | 92 | AbilityType[23] | Ability/equipment slots (see [AbilityType](#abilitytype), -1 = empty) |
| 0xBC | 4 | uint32 | **Officer count** (0–2) |

#### Hero Character Job Types

These are the `job_type` values used for hero and named characters in the leader configuration:

| Hex | Decimal | Character | Campaign |
|-----|---------|-----------|----------|
| 0x20 | 32 | Gerald | Hironeiden protagonist |
| 0x21 | 33 | Ellen | Hironeiden ally |
| 0x22 | 34 | Regnier | Dark Legion protagonist |
| 0x23 | 35 | Morene | Vellond ally |
| 0x24 | 36 | Rupert | Hironeiden ally |
| 0x25 | 37 | Kendal | Ecclesia protagonist |
| 0x26 | 38 | Cirith | Vellond ally |
| 0x2B | 43 | Lucretia | Vellond protagonist |
| 0x2C | 44 | Leinhart | Dark Legion ally |

The game determines the active campaign from the player hero's job_type: Gerald (0x20) → Hironeiden, Lucretia (0x2B) → Vellond, Kendal (0x25) → Ecclesia, Regnier (0x22) → Dark Legion.

These values overlap with `K2_JOB_TYPE` enum values 32–42 (see the [JobType note](#jobtype-unit-types) below for how the game handles the overlap).

### Officer 1 Data (104 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0xC0 | 1 | JobType | Officer 1 unit type |
| 0xC1 | 1 | uint8 | Officer 1 Model ID |
| 0xC2 | 1 | uint8 | Officer 1 Worldmap ID |
| 0xC3 | 1 | uint8 | Officer 1 Level |
| 0xC4 | 100 | — | Officer 1 skills/abilities |

### Officer 2 Data (88 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0x128 | 1 | JobType | Officer 2 unit type |
| 0x129 | 1 | uint8 | Officer 2 Model ID |
| 0x12A | 1 | uint8 | Officer 2 Worldmap ID |
| 0x12B | 1 | uint8 | Officer 2 Level |
| 0x12C | 84 | — | Officer 2 skills/abilities |

### Unit Configuration (160 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0x180 | 12 | — | Padding |
| 0x18C | 4 | uint32 | Unit animation/grid config |
| 0x190 | 4 | uint32 | Grid X dimension |
| 0x194 | 4 | uint32 | Grid Y dimension |
| 0x198 | 40 | — | Reserved |
| 0x1C0 | 4 | int32 | **TroopInfo index** — references a record in TroopInfo.sox. If negative, the game computes the index from the unit's formation type at runtime. |
| 0x1C4 | 4 | uint32 | Formation type |
| 0x1C8 | 88 | float[22] | Stat overrides (all -1.0 = use defaults) |

### Stat Override Logic

The 22 float values at the end of the unit block can override the default combat stats from TroopInfo.sox on a per-unit basis. Each override is checked individually: if the value is `>= 0.0`, it replaces the corresponding TroopInfo field. A value of `-1.0` (`0xBF800000`) means "keep the default."

This lets mission designers tweak individual units without modifying the global troop data — for example, giving a boss unit higher HP or a scripted ally reduced attack power.

---

## AreaID Section

Follows immediately after the unit blocks. AreaIDs define named rectangular regions on the map used by mission scripting — spawn points, trigger zones, objective markers, and movement targets.

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| +0x00 | 4 | uint32 | **AreaID count** |
| +0x04 | 84 × count | AreaEntry[] | Area entries |

### AreaID Entry (84 bytes)

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0x00 | 32 | char[32] | Area description (null-terminated, often Korean + label) |
| 0x20 | 4 | uint32 | Unknown constant (observed: 15) |
| 0x24 | 4 | uint32 | Unknown |
| 0x28 | 24 | — | Unknown fields |
| 0x40 | 4 | uint32 | **Area ID** (sequential, referenced by event actions) |
| 0x44 | 4 | float | Bound X1 (world coordinates) |
| 0x48 | 4 | float | Bound Y1 (world coordinates) |
| 0x4C | 4 | float | Bound X2 (world coordinates) |
| 0x50 | 4 | float | Bound Y2 (world coordinates) |

### Area Behavior

- **Large areas cause randomized positioning:** if an AreaID covers a large region, any unit spawned or moved to that area is placed at a random position within it.
- **Minimap visualization:** areas can be shown on the minimap using the `ACT_SHOW_AREA_ON_MINIMAP` action (ID 97).
- **Respawn actions** (`ACT_RESPAWN_*`) reference both a TroopID and an AreaID. If the target area is large, the spawn position is randomized within it.

---

## Variable Section

Follows immediately after the AreaID section. Variables store mission state that conditions can read and actions can write during gameplay.

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| +0x00 | 4 | uint32 | **Variable count** |
| +0x04 | varies | Variable[] | Variable entries (variable-length) |

### Variable Entry

Each variable entry is read sequentially:

| Step | Size | Type | Description |
|------|------|------|-------------|
| 1 | 64 | char[64] | Variable name (null-terminated, padded) |
| 2 | 4 | uint32 | Variable ID (referenced by conditions/actions) |
| 3 | varies | ParamValue | Initial value — see [Parameter Type System](#parameter-type-system) |

Observed variable names include `stage`, `cnt`, `att_castle`, `nCurStage`, `nDebug`, `_TROOP_INDICATE_IN_MINIMAP`, `LF_WALL`, and `COUT`.

### Variable Usage in Events

- **Read:** `CON_VAR` (condition ID 19) checks a variable's value. Parameters: `[VariableID, Int, Compare]`.
- **Write:** `ACT_VAR_INT_SET` (action ID 55) sets a variable's value. Parameters: `[VariableID, Int]`.

All condition and action types are defined in `CruMission.h`.

---

## Event Section

Follows immediately after the variable section. Events are the core of mission scripting — each event pairs one or more conditions with one or more actions. Event entries are **variable-length** due to the typed parameter system.

### Event Block Container

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| +0x00 | 4 | uint32 | **Event block count** (typically 1) |

Each event block contains:

| Field | Size | Type | Description |
|-------|------|------|-------------|
| Block header | 4 | uint32 | Block identifier/flags (often 0) |
| Event count | 4 | uint32 | Number of events in this block |
| Events | varies | Event[] | Variable-length event entries |

### Event Entry

Each event is read sequentially:

| Step | Size | Type | Description |
|------|------|------|-------------|
| 1 | 64 | char[64] | Event description (editable label for identification) |
| 2 | 4 | uint32 | Unique event ID (must be unique per mission) |
| 3 | 4 | uint32 | **Condition count** |
| 4 | varies | Condition[] | Condition entries |
| 5 | 4 | uint32 | **Action count** |
| 6 | varies | Action[] | Action entries |

### Condition Entry

Each condition consists of:

1. **Condition type ID** (uint32) — maps to `CON_*` enums in `CruMission.h`
2. **Parameter count** (uint32) — number of parameters that follow
3. **Parameters** — each read via the [Parameter Type System](#parameter-type-system)

Example: `CON_VAR` (ID 19) with parameters `[VariableID, Int, Compare]` checks whether a variable equals a given value.

### Action Entry

Each action consists of:

1. **Action type ID** (uint32) — maps to `ACT_*` enums in `CruMission.h`
2. **Parameter count** (uint32) — number of parameters that follow
3. **Parameters** — each read via the [Parameter Type System](#parameter-type-system)

Example: `ACT_VAR_INT_SET` (ID 55) with parameters `[VariableID, Int]` sets a variable to a given value.

### Parameter Type System

All condition/action parameters and variable initial values use a common typed-value encoding. Each parameter is a 4-byte type tag followed by type-specific data:

| Type | Name | Data | Total Size | Description |
|------|------|------|------------|-------------|
| 0 | Int | 4 bytes (int32) | 8 bytes | Integer value |
| 1 | Float | 4 bytes (float32) | 8 bytes | Floating-point value |
| 2 | String | 4 bytes (length) + N bytes | 8+N bytes | Length-prefixed string |
| 3 | Enum | 4 bytes (int32) | 8 bytes | Enumerated value (same binary layout as Int) |

String parameters make event entries different sizes, which is why the event section is variable-length.

### Text Linking

Events can reference dialog text by ID from `Data/Text/{LANG}/` files. To find a specific event block in the binary:

1. Start the mission and note the first dialog text
2. Find that text's ID in the corresponding text file (e.g., `UserTextTable1100_ENG.txt` for mission E1100)
3. Convert the text ID to hex (e.g., 2042 decimal = 0x07FA)
4. Search for the hex value in little-endian byte order (`FA 07 00 00`) in the STG file
5. Navigate backwards to find the event block's description field

---

## Briefing File Structure

Briefing STG files (in `Mission/Briefing/`) control the pre-battle unit selection screen. They share the base STG format with some distinctive characteristics:

- **0 unit blocks** — units come from the corresponding mission file
- **Area definitions** for unit placement
- **1 event block** with 1 event (typically briefing configuration actions)
- **Footer entries** containing unit selection slot data (3–4 entries)

### Briefing-Specific Actions and Conditions

- `ACT_BRIEFING_START_SET_TROOP_POSITION` (ID 510): Configures troop positioning for the briefing screen. Defined in `CruMission.h`.
- `CON_ALWAYS_TRUE` (ID 27): A dummy condition that always evaluates to true. Used as a placeholder so actions fire unconditionally. Defined in `CruMission.h` with the comment "always-true dummy condition."

Other briefing-specific actions include `ACT_BRIEFING_POINT` (500), `ACT_BRIEFING_POINT_EX` (501), `ACT_BRIEFING_SAY` (504), and `ACT_PLAY_BGM` (110). All action and condition types are defined in `CruMission.h`.

---

## Footer Section

The footer is a counted array of 8-byte entries at the very end of the file.

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| +0x00 | 4 | uint32 | **Footer entry count** |
| +0x04 | 8 × count | Entry[] | 8-byte entries (2 × uint32 each) |

Each entry:

| Offset | Size | Type | Description |
|--------|------|------|-------------|
| 0x00 | 4 | uint32 | Slot data 1 (UniqueID / flags) |
| 0x04 | 4 | uint32 | Slot data 2 (configuration) |

**Observed patterns:**

| File Type | Footer Count | Purpose |
|-----------|-------------|---------|
| Mission files (`Mission/` and `Mission/Live/`) | 0 | No footer entries |
| Briefing files (`Mission/Briefing/`) | 3–4 | Unit selection slot data |
| Worldmap files (`Mission/Worldmap/`) | 0 | No footer entries |

In briefing files, the footer entries define the unit selection slots available to the player before battle.

---

## UCD (Unit Control Disposition)

Controls AI behavior and team allegiance.

| Value | Name | Description |
|-------|------|-------------|
| 0 | UCD_PLAYER | Player-controlled |
| 1 | UCD_AI_ENEMY | AI enemy |
| 2 | UCD_AI_ALLY | AI ally |
| 3 | UCD_AI_NEUTRAL | AI neutral |

## Direction

Counter-clockwise from East.

| Value | Name | Direction |
|-------|------|-----------|
| 0 | DIR_EAST | East (Right) |
| 1 | DIR_NE | Northeast |
| 2 | DIR_NORTH | North (Up) |
| 3 | DIR_NW | Northwest |
| 4 | DIR_WEST | West (Left) |
| 5 | DIR_SW | Southwest |
| 6 | DIR_SOUTH | South (Down) |
| 7 | DIR_SE | Southeast |

## JobType (Unit Types)

From `K2JobDef.h`. Values 0–42 correspond to the `K2_JOB_TYPE` enum. Values ≥ 43 (`JOB_LAST`) are [CharInfo indices](#charinfo-character-types-values--43) referencing named character records in `CharInfo.sox`.

**Dual-purpose range (32–42):** The enum defines these as unit types (e.g., `JOB_D_BLACK_WYVERN` = 32, `JOB_DO_GHOUL` = 33), but the game also uses values ≥ 32 (0x20) as a threshold for hero/character name resolution. In practice, hero characters like Gerald (32), Ellen (33), Regnier (34), and Kendal (37) use values that overlap with the enum. The game treats any job_type ≥ 0x20 as a CharInfo index for display name lookup, while the unit's combat behavior still depends on the underlying troop type.

| Value | Enum | Unit Type |
|-------|------|-----------|
| 0 | JOB_H_ARCHER | Human Archer |
| 1 | JOB_H_LONGBOW_MAN | Human Longbows |
| 2 | JOB_H_INFANTRY | Human Infantry |
| 3 | JOB_H_SPEARMAN | Human Spearman |
| 4 | JOB_H_H_INFANTRY | Human Heavy Infantry |
| 5 | JOB_H_KNIGHT | Human Knight |
| 6 | JOB_H_PALADIN | Human Paladin |
| 7 | JOB_H_CAVALRY | Human Cavalry |
| 8 | JOB_H_H_CAVALRY | Human Heavy Cavalry |
| 9 | JOB_H_STORM_RIDER | Human Storm Riders |
| 10 | JOB_H_SAPPER | Human Sapper |
| 11 | JOB_H_PYRO_TECHNICIAN | Human Pyro Technician |
| 12 | JOB_H_BOMBER_WING | Human Bomber Wing |
| 13 | JOB_H_MORTAR | Human Mortar |
| 14 | JOB_H_BALLISTA | Human Ballista |
| 15 | JOB_H_HARPOON | Human Harpoon |
| 16 | JOB_H_CATAPULT | Human Catapult |
| 17 | JOB_H_BATTALOON | Human Battaloon |
| 18 | JOB_DE_ARCHER | Dark Elf Archer |
| 19 | JOB_DE_CAVALRY_ARCHER | Dark Elf Cavalry Archer |
| 20 | JOB_DE_FIGHTER | Dark Elf Fighter |
| 21 | JOB_DE_KNIGHT | Dark Elf Knight |
| 22 | JOB_DE_LIGHT_CAVALRY | Dark Elf Light Cavalry |
| 23 | JOB_DO_INFANTRY | Dark Orc Infantry |
| 24 | JOB_DO_RIDER | Dark Orc Rider |
| 25 | JOB_DO_H_A_RIDERS | Dark Orc Heavy Armored Riders |
| 26 | JOB_DO_AXE_MAN | Dark Orc Axe Man |
| 27 | JOB_DO_H_A_INFANTRY | Dark Orc Heavy Armored Infantry |
| 28 | JOB_DO_SAPPER | Dark Orc Sapper |
| 29 | JOB_D_SCORPION | Scorpion |
| 30 | JOB_D_SWAMP_MAMMOTH | Swamp Mammoth |
| 31 | JOB_D_DIRIGIBLE | Dirigible |
| 32 | JOB_D_BLACK_WYVERN | Black Wyvern |
| 33 | JOB_DO_GHOUL | Ghoul |
| 34 | JOB_D_BONE_DRAGON | Bone Dragon |
| 35 | JOB_WALL | Wall |
| 36 | JOB_SCOUT | Scout |
| 37 | JOB_SELFDESTRUCTION | Self-Destruction Unit |
| 38 | JOB_ENCABLOSA_MONSTER | Encablosa Monster |
| 39 | JOB_ENCABLOSA_FLYING_MONSTER | Encablosa Flying Monster |
| 40 | JOB_ENCABLOSA_RANGED | Encablosa Ranged |
| 41 | JOB_ELF_WALL | Elf Wall |
| 42 | JOB_ENCABLOSA_LARGE | Encablosa Large |

### CharInfo Character Types (values >= 43)

Values at or above `JOB_LAST` (43) index directly into `CharInfo.sox` for hero and named character configurations. These entries define the character's base combat type, model, and stats. Names below are from `CharInfo_ENG.sox`.

| Value | CharInfo Name | Usage |
|-------|---------------|-------|
| 43 | Lucretia | Dark Elf hero |
| 44 | Leinhart | Dark Legion hero |
| 45 | Elf | Generic elf allied unit |
| 46 | Thomas | Named NPC |
| 47 | Duane | Named NPC |
| 48 | Wizard | Named wizard/caster |
| 49 | Dark Elf | Generic Dark Elf character |
| 50 | Flagman | Human flag bearer |
| 51 | Orc Flagman | Orc flag bearer |
| 52 | Dark Elf Flagman | Dark Elf flag bearer |
| 53 | Dwarf | Dwarf character |
| 54 | Lich | Lich boss/caster |
| 55 | Encablossa | Encablossa entity |
| 56 | Leader | Generic human leader |
| 57 | Orc Leader | Generic orc leader |
| 58 | Dark Elf Leader | Generic dark elf leader |
| 59 | Knight Leader | Knight faction leader |
| 60 | Castle Archer | Castle defense archer |
| 61 | Encablossa | Encablossa variant |
| 62 | Encablossa | Encablossa variant |

## AbilityType

From `K2AbilityDef.h`. Maps to ability slot values in the leader and officer configurations. A value of `0xFFFFFFFF` (-1) means empty slot.

| Value | Enum | Description |
|-------|------|-------------|
| 0 | ABILITY_SCOUT | Scout |
| 1 | ABILITY_LAY_TRAP | Lay Trap (Sapper) |
| 2 | ABILITY_SET_FIRE | Set Fire (Sapper) |
| 3 | ABILITY_LAY_MINE | Lay Mine (Sapper) |
| 4 | ABILITY_REMOVE | Remove (Sapper) |
| 5 | ABILITY_DAM_OPEN | Dam Open (Sapper) |
| 6 | ABILITY_E_TREE_HEAL | Tree Heal (Dark Elf, Earth Elemental) |
| 7 | ABILITY_ENRAGE_HEAL | Enrage Heal (Orc) |
| 8 | ABILITY_FIRE_ARROW | Fire Arrow (Human Archer) |
| 9 | ABILITY_DIRECT_ARROW | Direct Arrow (Human Archer) |
| 10 | ABILITY_POUR_OIL | Pour Oil (Human Sapper) |
| 11 | ABILITY_BLESS_HEAL | Bless Heal (Paladin) |
| 12 | ABILITY_WORSHIP_EXPLOSION | Worship Explosion (Paladin) |
| 13 | ABILITY_FIREPOT | Firepot (Catapult) |
| 14 | ABILITY_FIREPOT_DIRIGIBLE | Firepot (Dirigible) |
| 15 | ABILITY_SHOCKWAVE | Shockwave (Scorpion) |
| 16 | ABILITY_ELEMENTAL_BOOST | Elemental Boost (Dark Elf) |
| 17 | ABILITY_SELF_DESTRUCTION | Self-Destruction (Ghoul) |
| 18–20 | ABILITY_H_* | Holy elemental abilities |
| 21–23 | ABILITY_C_* | Curse elemental abilities |
| 24–26 | ABILITY_F_* | Fire elemental abilities |
| 27–29 | ABILITY_L_* | Lightning elemental abilities |
| 30–32 | ABILITY_I_* | Ice elemental abilities |
| 33–35 | ABILITY_E_* | Earth/Poison elemental abilities |
| 36–43 | ABILITY_[HERO] | Hero-specific abilities |
| 44–56 | ABILITY_[RACE]_* | Race-specific combat abilities |

---

## Important Notes

### Worldmap ID Behavior

The Worldmap ID field (offset 0x56 in the leader configuration) controls how the game saves and loads unit state relative to the world map:

- **0xFF**: Prevents the mission from loading any world map state. The unit is treated as entirely new. This is the safe default for custom units.
- **Any other value**: The game loads the corresponding world map entry and overwrites the STG unit data with whatever the world map save contains. The unit's type, level, equipment, and officers are all replaced by the saved state.

After a mission completes, the game saves the unit back to the world map entry referenced by this ID. Using an existing Worldmap ID on a different unit type can cause crashes or data corruption.

### Equipment Persistence

Equipment set in STG troop blocks is mission-only. The game never carries STG equipment over to the barracks or world map. Any equipment changes made via STG modding will only apply during that mission.

### Hero Limitation

Only Gerald, Lucretia, Regnier, and Kendal have working player-controllable animations. Other characters can be placed in missions but cannot be directly controlled by the player.

### Worldmap File Limitations (Crusaders Only)

- Worldmap STG files (`Mission/Worldmap/`) cannot use the action triggers that mission files use.
- Post-game triggers (on campaign completion + forced save) only fire once.
- There is no way to reset triggers or force the game to re-read worldmap files from the worldmap context.
