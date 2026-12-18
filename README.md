# 4×4 D-Flip-Flop Storage Array with R-2R Waveform Playback

A complete, from-scratch digital/analogue course project: a 4-word × 4-bit
storage array built from discrete 7400-series logic, with a keyed write path,
tri-state bus readout, LED display, and an R-2R ladder DAC that replays stored
data as a stepped analogue waveform. Two hardware revisions were designed,
fabricated, soldered and measured; all raw data and the full debugging history
are included.

> Author: ZhangJiaao1224 — originally submitted as an undergraduate course
> design report (Digital Electronics + Analogue Electronics).

---

## Overview

| Item | Value |
|---|---|
| Storage | 4 words × 4 bit = 16 bit, four 74LS173 quad D flip-flops |
| Addressing | 2-bit, 74LS139 2-to-4 decoder, mutually exclusive active-low chip selects |
| Write | Mechanical button → RC filter → 74LS14 Schmitt trigger → clean single rising edge |
| Readout | Tri-state bus → 4 LEDs + R-2R ladder DAC (VOUT) |
| DAC | 4-bit R-2R, R = 10 kΩ, 2R = 20 kΩ, measured LSB ≈ 0.305 V |
| Supply (v2) | MB102 external board, +5 V |
| Supply (v3) | 78M05 linear regulator, 12 V DC input, 5.0073 V measured |
| Boards | 2-layer, 1.6 mm, 100×80 mm (v2) / 100×100 mm (v3) |
| Measured FS | 4.568 V (v2), 4.595 V (v3), VREF = 4.878 V |
| Nonlinearity | 0.034 V (v2), 0.0095 V (v3) |

## Architecture

```
  address DIP ──> 74LS139 ──> SEL0..SEL3 ──> 74LS173 enables
  data DIP ──────────────────> D0..D3 bus ──> 74LS173 inputs
  button ──> RC ──> 74LS14 ──> CP_W ────────> 74LS173 clocks
                                  │
                         Q bus (tri-state)
                          ├──> 4 × LED + 1 kΩ
                          └──> R-2R ladder ──> VOUT
```

Only the selected 74LS173 drives the bus; the other three present high-Z.
The write clock is broadcast to all four chips, but only the enabled one latches.

## Repository contents

```
hardware/   schematics (v2 and v3) and PCB top/bottom renders
data/       raw DAC measurements as CSV (v2, v3, and post-repair retest)
images/     oscilloscope captures (DM40) of the write path
docs/       debugging case studies, BOM, pin mapping, measurement notes
```

## Key results

- 16 output levels strictly monotonic across all four addresses.
- v2: full scale 4.568 V, mean step 0.305 V, max nonlinearity 0.034 V,
  max inter-address difference 14 mV.
- v3: full scale 4.595 V, mean step 0.3063 V, max nonlinearity 0.0095 V,
  max inter-address difference 1.3 mV — roughly 4× better linearity and
  10× better address consistency than v2, after resistor sorting and a
  terminal-resistor solder fix.
- Component-level fault injection confirmed that the 74LS14's 0.98 V
  hysteresis window, not the RC time constant, dominates switch debouncing.

## Debugging highlights

Four full case studies are in [`docs/debugging-cases.md`](docs/debugging-cases.md).
Short version:

1. **Mirrored DIP bit order** — v2 PCB rotated SW1 by 180°, so the physical
   DIP order was the reverse of the logical bit order. Data looked non-monotonic
   until the codes were read in the correct physical direction. A layout
   decision, not a circuit error.
2. **1 kΩ误焊 / fault injection** — eight 10 kΩ resistors were accidentally
   soldered as 1 kΩ. Instead of replacing them immediately, the team kept the
   1 kΩ pull-up and tested slow/fast/long presses: a single clean write every
   time. This proved the Schmitt trigger's hysteresis is what actually
   suppresses bounce.
3. **Power-on false trigger** — at cold start, C7 charging through R7 crossed
   the Schmitt threshold and produced a spurious CP_W edge, latching random
   data. Fixed in v3 with C12+R20 power-on reset. Oscilloscope captures of both
   the RC curve and the glitch are included.
4. **Open terminal resistor via cold solder joint** — v3 DAC data looked
   monotonic but the low-bit weights were ~50% high. The resistor measured
   correct in-circuit; solving the R-2R node equations with R12 treated as
   open matched the measured weights exactly. Re-soldering R12 restored
   full scale from 4.9065 V to 4.595 V. See
   [`docs/node-analysis.md`](docs/node-analysis.md).

## Files

- `data/dac_v2.csv` — five groups (1K + four addresses), 16 codes each.
- `data/dac_v3.csv` — four addresses, 16 codes each, after the R12 fix.
- `data/dac_v2_r15_repair.csv` — two retests after replacing a broken R15.
- `docs/measurement-notes.md` — how the data were taken and how the
  linearity figures were computed.
- `docs/bom.md` — bill of materials for both revisions.

## License

Released for educational reference. Schematics and data may be reused with
attribution; the author makes no warranty of fitness for any purpose.
