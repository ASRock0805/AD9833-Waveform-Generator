# AD9833-Waveform-Generator

## Overview

Arduino sketch driving an AD9833 direct digital synthesis (DDS)
waveform generator over SPI. Control-register words select sine,
triangular, square (MSB/2), and half-square (MSB) output modes as
defined in the source (`SINE_WAVE 0x2000`, `TRIANGULAR_WAVE 0x2002`,
`SQUARE_WAVE 0x2020`, `HALF_SQUARE_WAVE 0x2008`).

## Source-Derived Pinout & SPI Parameters

| Item | Value in source |
|---|---|
| Bus | SPI (`SPI.h`, `SPI.beginTransaction` / `SPI.transfer`) |
| Reset + DB28 | `0x2100` |
| FREQ0 LSB | `0x50C7` (4295) |
| FREQ0 MSB | `0x4000` (0) |
| PHASE0 | `0xC000` (0) |
| Exit reset | `0x2000` |

Chip-select pin, SPI clock rate, reference clock frequency, and supply
voltage are `[Not specified in source; verify against physical hardware]`.

## Dependencies

Arduino core, `SPI.h`.

## Usage

Open `ad9833/ad9833.ino` in the Arduino IDE, wire the AD9833 module to
the SPI bus, and upload. Waveform selection is compile-time via the
control-word defines.

## License

MIT License. Copyright (c) 2026 Yi-Xuan (Starke) Wang.
