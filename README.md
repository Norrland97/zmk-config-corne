# ZMK config – Corne

A 42-key Corne port of the "Glove80 Factory Default Layout modified" layout.
The keymap lives in [config/corne.keymap](config/corne.keymap), and the
diagrams below match what's in it.

- **Default:** the Swedish layer set. Set the OS keyboard layout to Swedish.
  The English set (for a US OS layout) can be switched on from the MAGIC layer.
- **Compared to the Glove80:** the number row, function row and extra keys at
  the bottom are gone. The three main rows, the outer columns and the lower row
  of thumb keys are unchanged.
- **Homerow mods:** the same `&hm` behavior as on the Glove80: tap-preferred,
  180 ms tapping term.
- **Thumbs:** `SPACE | NUM | TAB` on the left, `RET | SYM | BSPC` on the right.
  Tap NUM or SYM to turn that layer on for one key; double tap to lock it.
- **MAGIC layer:** hold **NUM + SYM** together. The Corne has no key for it
  (on the Glove80 it was the bottom-left key).

## Legend

| Symbol  | Meaning                                                     |
| ------- | ----------------------------------------------------------- |
| `X/Y`   | tap X, hold Y (homerow mod)                                 |
| `SYM`   | tap: sticky symbol layer (one shot), double tap: lock it    |
| `NUM`   | tap: sticky number layer (one shot), double tap: lock it    |
| `▽`     | transparent (uses the key from the layer below)             |
| blank   | no key                                                      |

Keys are shown as the character they type under the OS layout for that layer
set: Swedish layers with a Swedish OS layout, English layers with a US layout.

## Key positions

```
|  0 |  1 |  2 |  3 |  4 |  5 |   |  6 |  7 |  8 |  9 | 10 | 11 |
| 12 | 13 | 14 | 15 | 16 | 17 |   | 18 | 19 | 20 | 21 | 22 | 23 |
| 24 | 25 | 26 | 27 | 28 | 29 |   | 30 | 31 | 32 | 33 | 34 | 35 |
               | 36 | 37 | 38 |   | 39 | 40 | 41 |
```

## Swedish layers (default)

### 0 – Swedish base

```
,-----------------------------------------.   ,-----------------------------------------.
|  DEL |   Q  |   W  |   E  |   R  |   T  |   |   Y  |   U  |   I  |   O  |   P  |   Å  |
|  ESC | A/GUI| S/ALT|D/CTRL|F/SHFT|   G  |   |   H  |J/SHFT|K/CTRL| L/ALT|  Ö/' |   Ä  |
|   §  |   Z  |   X  |   C  |   V  |   B  |   |   N  |   M  |   ,  |   .  |   -  | PGUP |
`--------------------+------+------+------|   |------+------+------+--------------------'
                     | SPACE|  NUM |  TAB |   |  RET |  SYM | BSPC |
                     `--------------------'   `--------------------'
```

### 1 – Swedish symbols

```
,-----------------------------------------.   ,-----------------------------------------.
|      |  ESC |   @  |   [  |   ]  |   %  |   |   &  |   *  |   =  |   +  |   $  |   ^  |
|      | +/GUI| ?/ALT|(/CTRL|)/SHFT| COPY |   | LEFT | DOWN |  UP  | RGHT |   `  |   ~  |
|      |  DEL | CAPSW|   {  |   }  | PASTE|   | HOME |  END |   <  |   >  |   \  |   |  |
`--------------------+------+------+------|   |------+------+------+--------------------'
                     |   ▽  | SWE  |   ▽  |   |   ▽  |  NUM |   ▽  |
                     `--------------------'   `--------------------'
```
SWE = back to the Swedish base layer, NUM = switch to the Swedish number layer.

### 2 – Swedish numbers

```
,-----------------------------------------.   ,-----------------------------------------.
|      |  F1  |  F2  |  F3  |  F4  |  F5  |   |  F6  |  F7  |  F8  |  F9  |  F10 |      |
|      | 1/GUI| 2/ALT|3/CTRL|4/SHFT|   5  |   |   6  |7/SHFT|8/CTRL| 9/ALT| 0/GUI|      |
|      |      | CAPS | SYSRQ|   !  |      |   | PGUP | PGDN |  ./, |  F11 |  F12 |      |
`--------------------+------+------+------|   |------+------+------+--------------------'
                     |   ▽  | SWE  |   ▽  |   |   ▽  |  SYM |   ▽  |
                     `--------------------'   `--------------------'
```
SWE = back to the Swedish base layer, SYM = switch to the Swedish symbol layer.

## English layers

### 3 – English base

```
,-----------------------------------------.   ,-----------------------------------------.
|      |   Q  |   W  |   E  |   R  |   T  |   |   Y  |   U  |   I  |   O  |   P  |      |
|      | A/GUI| S/ALT|D/CTRL|F/SHFT|   G  |   |   H  |J/SHFT|K/CTRL| L/ALT|  ;/' |      |
|      |   Z  |   X  |   C  |   V  |   B  |   |   N  |   M  |   ,  |   .  |   /  |      |
`--------------------+------+------+------|   |------+------+------+--------------------'
                     | SPACE|  NUM |  TAB |   |  RET |  SYM | BSPC |
                     `--------------------'   `--------------------'
```

### 4 – English symbols

```
,-----------------------------------------.   ,-----------------------------------------.
|      |  ESC |   @  |   [  |   ]  |   %  |   |   &  |   *  |   =  |   +  |   $  |      |
|      | -/GUI| _/ALT|(/CTRL|)/SHFT| COPY |   | LEFT | DOWN |  UP  | RGHT |   `  |      |
|      |  DEL | CAPSW|   {  |   }  | PASTE|   | HOME |  END |   <  |   >  |   \  |      |
`--------------------+------+------+------|   |------+------+------+--------------------'
                     |   ▽  |  ENG |   ▽  |   |   ▽  |  NUM |   ▽  |
                     `--------------------'   `--------------------'
```
ENG = back to the English base layer, NUM = switch to the English number layer.

### 5 – English numbers

```
,-----------------------------------------.   ,-----------------------------------------.
|      |  F1  |  F2  |  F3  |  F4  |  F5  |   |  F6  |  F7  |  F8  |  F9  |  F10 |      |
|      | 1/GUI| 2/ALT|3/CTRL|4/SHFT|   5  |   |   6  |7/SHFT|8/CTRL| 9/ALT| 0/GUI|      |
|      |      | CAPS | SYSRQ|   !  |      |   | PGUP | PGDN |  ./, |  F11 |  F12 |      |
`--------------------+------+------+------|   |------+------+------+--------------------'
                     |   ▽  |  ENG |   ▽  |   |   ▽  |  SYM |   ▽  |
                     `--------------------'   `--------------------'
```
ENG = back to the English base layer, SYM = switch to the English symbol layer.

## Other layers

### 6 – Magic (hold NUM + SYM)

```
,-----------------------------------------.   ,-----------------------------------------.
| BTCLR|  BT0 |  BT1 |  BT2 |  BT3 |  BT4 |   |      |      |      |      |      |      |
| BOOT |  USB |  BLE |      |      |      |   |      |      |  SWE |  ENG |      | BOOT |
| RESET|      |      |      |      |      |   |      |      |      |      |      | RESET|
`--------------------+------+------+------|   |------+------+------+--------------------'
                     |      | held |      |   |      | held |      |
                     `--------------------'   `--------------------'
```
- `BTx`: select a Bluetooth profile.
- `BTCLR`: clear the current profile.
- `USB`/`BLE`: choose the output.
- `SWE`/`ENG`: switch the base layer.
- `BOOT`: enter the bootloader.
- `RESET`: reset this half.

## Differences from the Glove80 layout

- **Added keys:** the Swedish symbols layer has `^`, `~` and `|` on its right
  outer column. Without the Glove80's extra keys, the Swedish layers had no
  other way to type them.
- **Kept as on the Glove80:** the Swedish Ö key is `&hm BSLH SEMI`: tap gives
  Ö, hold gives `'`.
- **Not ported:**
  - The RGB keys, because RGB is turned off in `config/corne.conf`.
  - `BT_CLR_ALL`, because it may not exist in the pinned ZMK `v0.3`.
  - The Gaming layer.

## Removed from the previous Corne keymap

This keymap replaces the one that was in this repo before. These parts of it
are gone:
- the `hml`/`hmr` homerow mods (balanced flavor, 280 ms, positional hold
  triggers), replaced by the Glove80 `&hm` behavior
- the combos: positions 37+38 gave `LALT`, and 40+41 gave `DEL`
- the BT layer that came on when LOWER and RAISE were held together, replaced
  by the MAGIC layer
- the game layer that the BT layer turned on and off with J

## Building

GitHub Actions builds the firmware ([build.yaml](build.yaml)) for
`corne_left`, `corne_right` and `settings_reset` on `nice_nano_v2`, using ZMK
`v0.3` ([config/west.yml](config/west.yml)).

> **Note:** this keymap hasn't been built yet. Check the first GitHub Actions
> run after you push it.
