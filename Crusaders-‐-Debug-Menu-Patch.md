# Restoring the Developer Debug Menu

Kingdom Under Fire: The Crusaders shipped with a fully intact developer debug menu baked into the retail PC executable. Blueside never stripped it — they just rewired the activation key to open the PC Key/Mouse Settings screen instead. The menu objects, submenus, cheat functions, and AI tracking tools are all constructed at runtime and sitting in memory. They're just never shown.

This doc covers how the patch works, what the debug menu contains, and how to navigate it.

## Background

The original Xbox build used the tilde key (`` ` ``) to open `CTestMenu`, the in-battle debug menu. When Blueside ported the game to PC, they repurposed that same key to open a PC-specific key/mouse rebinding screen. The function responsible — `CheckDebugMenuActivation` at `0x004d82d0` — still runs every frame during gameplay, still checks for the tilde keypress, but loads the address of the settings screen singleton (`DAT_00743cb0`) instead of the debug menu singleton (`DAT_00743cac`).

Both objects inherit from `CDebugMenu` and share the same vtable layout, field offsets, and visibility flag at `+0x88`. The patch is a straight address swap — no structural changes, no new code, no NOP sleds.

## What Gets Patched

Two instructions inside `CheckDebugMenuActivation` reference the PC settings screen address. We change both to point at `CTestMenu` instead.

### Disassembly

```asm
; CheckDebugMenuActivation (0x004d82d0)
004d82d0  A1 9C 3C 74 00        mov eax, [DAT_00743c9c]       ; K2PlayerJoypadCtl ptr
004d82d5  85 C0                  test eax, eax
004d82d7  74 43                  jz  0x004d831c
004d82d9  83 B8 18 01 00 00 02   cmp dword [eax+0x118], 2      ; DIK_GRAVE == newly pressed?
004d82e0  75 3A                  jnz 0x004d831c
004d82e2  80 3D 99 3C 74 00 00   cmp byte [DAT_00743c99], 0    ; already active?
004d82e9  75 31                  jnz 0x004d831c
004d82eb  56                     push esi
004d82ec  8B 35 B0 3C 74 00      mov esi, [DAT_00743cb0]       ; <<<< PATCH SITE 1
004d82f2  C6 05 99 3C 74 00 01   mov byte [DAT_00743c99], 1
004d82f9  80 BE 88 00 00 00 01   cmp byte [esi+0x88], 1
004d8300  74 07                  jz  0x004d8309
004d8302  8B 06                  mov eax, [esi]
004d8304  8B CE                  mov ecx, esi
004d8306  FF 50 04               call [eax+4]                   ; vtable[1] = Show
004d8309  C6 86 88 00 00 00 01   mov byte [esi+0x88], 1
004d8310  8B 0D B0 3C 74 00      mov ecx, [DAT_00743cb0]       ; <<<< PATCH SITE 2
004d8316  5E                     pop esi
004d8317  E9 54 0C 00 00         jmp DebugMenuFocusActivePanel
004d831c  C3                     ret
```

### Patch Bytes

| # | File Offset | Virtual Address | Old | New | What Changes |
|---|-------------|-----------------|-----|-----|-------------|
| 1 | `0x0D76EE` | `0x004D82EE` | `B0` | `AC` | `mov esi, [0x743cb0]` → `[0x743cac]` |
| 2 | `0x0D7712` | `0x004D8312` | `B0` | `AC` | `mov ecx, [0x743cb0]` → `[0x743cac]` |

That's it. Two bytes. `0xB0` becomes `0xAC` at both sites. The rest of the address (`3C 74 00`) stays the same because the two globals are only 4 bytes apart in the `.data` section.

### PE Section Math

The `.text` section has RVA `0x1000` and `PointerToRawData` `0x400`:

```
file_offset = (VA - 0x00400000 - 0x1000) + 0x400
```

So `0x004D82EE` → `(0x4D82EE - 0x400000 - 0x1000) + 0x400` = `0x0D76EE`.

## Applying the Patch

### Automated (Python)

```
python3 patch_debug_menu.py [path/to/Kuf2Main.exe]
```

If no path is given, it looks for `Kuf2Main.exe` in the same directory. Creates a `.bak` backup on first run. Validates context bytes before patching and detects if already applied.

### Manual (Hex Editor)

1. Back up `Kuf2Main.exe`
2. Go to offset `0x0D76EE`, change `B0` to `AC`
3. Go to offset `0x0D7712`, change `B0` to `AC`
4. Save

Verify the surrounding bytes match the disassembly above before editing. The instruction at `0x0D76EC` should be `8B 35 B0 3C 74 00` and the one at `0x0D7710` should be `8B 0D B0 3C 74 00`.

## Using the Debug Menu

Press tilde (`` ` ``) during gameplay — battles, world map, or online mode. The check runs in three game loop functions:

- `BattleLoopUpdate` (`0x00556190`)
- `WorldMapUpdate` (`0x00554320`)
- `OnlineLoopUpdate` (`0x0054f3a0`)

### Navigation

| Action | Keyboard | Gamepad |
|--------|----------|---------|
| Navigate | Arrow Up/Down | DPad / Left Stick |
| Page scroll | Page Up/Down | LT / RT |
| Select | Enter or Space | A |
| Back/Close | Escape or Tilde | B / X / Y / Back |

### Menu Hierarchy

```
CTestMenu (in-battle root)
├── Load stage            (file browser for *.stg)
├── Restart
├── DevMode: ON/OFF
├── Cam edit mode
├── Save Cam
├── Fog of war
├── Sight history
├── FPS: 30
├── Unit debug info >>    CUnitDebugMenu
│   ├── Standard Unit Info (11 overlay toggles)
│   ├── All Anim Info (5 toggles)
│   └── Additional debug views
├── Troop AI info: ON/OFF
├── Track troop AI >>     CTroopMenu (live troop list)
├── Sys info: ON/OFF
├── Show Trigger Var: ON/OFF
├── Load settings
├── Save settings
├── LightNFog >>          CLightNFogMenu
│   ├── Light setting
│   ├── Fog setting
│   ├── Load skybox
│   ├── Load/Save .Set file
├── Etc >>                CEtcMenu (22 items)
│   ├── No cam collision
│   ├── StartDebugMenu: OFF/ON
│   ├── Profiler
│   ├── Minimap params
│   ├── Bounding Box
│   ├── Hide interface
│   ├── Show TCR Area
│   └── ...
└── Cheat >>              CCheatMenu
    ├── Mission clear     (force victory)
    ├── Mission fail      (force defeat)
    ├── Power 10x / 1/10
    ├── Defense up
    ├── HP Up / SP Up
    ├── Reset gold / +100 / +1000 / +10000
    ├── Reset Exp / Show Exp / +100 / +1000 / +10000
    └── Disconnect
```

### Pre-Game Debug Menu

There's a second menu, `CStartDebugMenu`, accessible from the title screen. It's gated behind the "StartDebugMenu: OFF/ON" toggle inside CEtcMenu. Turn it on, return to the title screen, and it appears with options to load arbitrary STG files, browse save files, select campaigns, cycle languages, compile navigation meshes, and launch the two hidden minigames (Panzer Dragon and Fantasy Bow).

### Trigger Variable Display

"Show Trigger Var" renders all STG mission script variables and their current values on screen. Useful for debugging mission event triggers — you can see condition states updating in real time during battles.

## Internals

### Singleton Allocation

`CreateDebugMenuSingletons` (`0x004d80e0`) runs from 5 gameplay init sites and creates three objects:

| Address | Object | Size | Constructor |
|---------|--------|------|-------------|
| `DAT_00743cac` | CTestMenu | `0xF0` (240 bytes) | `CreateTestMenu` (`0x004dbf40`) |
| `DAT_00743cb0` | PC Key/Mouse Settings | `0xB0` (176 bytes) | `FUN_004ce9a0` |
| `DAT_00743cb4` | File browser | `0x3B8` (952 bytes) | inline alloc |

All three are null-checked before allocation (singleton pattern). CTestMenu's constructor chains into all 5 submenu constructors, building the full hierarchy every time.

### Menu Item Layout

Each menu item is 61 bytes (`0x3D`):
- Bytes `0x00`–`0x3B`: Label string (60 chars max, null-terminated)
- Byte `0x3C`: Enabled flag (1 = selectable, 0 = display-only separator)

Items sit in a dynamic array at `this+0x84`. The menu tracks max label width at `this+0x94` for rendering and caps visible items at 28 (`0x1C`).

### Input State

The keyboard state lives in `K2PlayerJoypadCtl` (the render context object at `DAT_00746a9c`, 0x618 bytes total). Keyboard entries are a 4-byte-per-key array at offset `+0x74`, indexed by DirectInput scan code:

```
state = *(K2PlayerJoypadCtl + 0x74 + DIK_scancode * 4)
// 0 = not pressed, 1 = held, 2 = newly pressed this frame
```

The tilde check specifically reads offset `0x118` = `0x74 + 0x29 * 4` (DIK_GRAVE = `0x29`).

## Related Globals

| Address | Type | Purpose |
|---------|------|---------|
| `DAT_00743c99` | byte | Debug menu active flag (1 = open) |
| `DAT_00743c9c` | ptr | K2PlayerJoypadCtl (input state, copied per-frame) |
| `DAT_00743cac` | ptr | CTestMenu singleton |
| `DAT_00743cb0` | ptr | PC Settings screen singleton |
| `DAT_00743cb4` | ptr | File browser singleton |
| `DAT_00743cf8` | byte | Mission restart flag (set by TestMenu → Restart) |
| `DAT_00747df0` | byte | Troop AI info overlay toggle |
| `DAT_0074581f` | byte | System info overlay toggle |
| `DAT_007533c8` | byte | Bounding box overlay toggle |
