# Durgod Hades 68 (ANSI) – QMK keymap

Board: `DGK68CST-RGB v1.1`, STM32F070RB (128 KB flash), 2x IS31FL3733 RGB drivers.
QMK target: `durgod/dgk6x/hades_ansi`, keymap `casper`.

## Layout (mirrors the 60% work keyboard)
- **Caps** = hold for layer 2 (tap does nothing). Real Caps Lock = Caps + Tab.
  - `1`-`5`: Vol-, Prev, Play/Pause, Next, Vol+
  - `WASD` / `IJKL`: arrows, Backspace: Delete
- **Fn1** (key directly right of Space) = hold for layer 1 – the keycap front legends
  - F1-F12 on number row, F13-F16 on Backspace / `\` / Enter / Right Shift
  - `ASD`: Left/Down/Right, `W`: Up, `P`: PrtScr, Esc: `` ` ``, Tab: `~`
- **Fn2** (key right of Fn1) = hold for layer 3 – keyboard/LED controls
  - Up/Down: brightness, Left/Right: previous/next RGB effect
  - `[` / `]`: effect speed down/up
  - Space: LEDs on/off
  - Esc: enter bootloader (for flashing)
  - Home: `EE_CLR` (reset saved settings, e.g. lighting)
- No Right Alt (its position is Fn1).
- Solid yellow backlight by default (`config.h`).

## Files
- `keyboards/durgod/dgk6x/hades_ansi/keymaps/casper/` – keymap.json + config.h
- `qmk.json` – QMK userspace marker
- Stock Durgod firmware dump: **not committed** (proprietary), kept locally.
  (SHA-256 `5B1F3027431A928365C0F6467DC5BCA52B3BA68185E2A02F8BDECC5CA6DAAEFA`)
- `firmware/` – last compiled firmware

## Build (QMK MSYS, `qmk setup` done, source in `~/qmk_firmware`)
```
cp -r keyboards/durgod/dgk6x/hades_ansi/keymaps/casper ~/qmk_firmware/keyboards/durgod/dgk6x/hades_ansi/keymaps/
qmk compile -kb durgod/dgk6x/hades_ansi -km casper
```

## Flash
Bootloader: unplug, **hold Esc**, plug in (Bootmagic) – or bridge R19/C30 (Boot0) if the board is unresponsive.
Windows needs the WinUSB driver on `STM32 BOOTLOADER` (Zadig, once).
```
dfu-util --alt 0 --dfuse-address 0x08000000:leave --download firmware/durgod_dgk6x_hades_ansi_casper.bin
```

## Restore stock firmware
Enter the bootloader, then:
```
dfu-util --alt 0 --dfuse-address 0x08000000:leave --download <your local stock dump>.bin
```
(Restore command is the same mechanism as flashing; untested.)
