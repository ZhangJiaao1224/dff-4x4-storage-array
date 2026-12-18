# Bill of Materials

## Core logic (both revisions)

| # | Part | Qty / board | Function |
|---|---|---|---|
| 1 | 74LS173N (DIP-16) | 4 | 4-bit D flip-flop storage |
| 2 | 74LS139N (DIP-16) | 1 | 2-to-4 address decoder |
| 3 | 74LS14N (DIP-14) | 1 | Hex Schmitt inverter, debounce |
| 4 | 4-bit DIP switch | 2 | address + data input |
| 5 | Tactile switch 6×6 mm | 2 | write + reset |
| 6 | Resistor 10 kΩ 1/4 W | 11 | ladder main chain, pull-down/up |
| 7 | Resistor 20 kΩ 1/4 W | 5 | R-2R branches + termination |
| 8 | Resistor 1 kΩ 1/4 W | 4 | LED current limit (5 V) |
| 9 | Ceramic capacitor 0.1 µF | 7 | decoupling + debounce |
| 10 | LED 5 mm | 4 | data display |
| 11 | Pin header 2.54 mm 4P | 2 | power / output |
| 12 | Pin header 2.54 mm 1P | 10 | test points |
| 13 | DIP-16 socket | 5 | chip socket |
| 14 | DIP-14 socket | 1 | chip socket |

Note: although marked "74LS", the parts used were measured to be
**CMOS process** (µA static current, 2–6 V supply, VIH = 0.7·VCC,
VOH ≈ VCC). Handle with ESD precautions and never leave inputs floating.

## Power supply

| Revision | Scheme |
|---|---|
| v2 | MB102 external board, DC 6.5–12 V in, 3.3 V/5 V out; board uses 5 V |
| v3 | DC-005 12 V barrel jack → 1N4007 reverse protection → boat switch → 78M05 (TO-220) → 5 V; 100 µF input + 100 µF/0.1 µF output filtering; power LED |

v3 78M05: dropout margin ≈ 6.3 V, dissipation ≈ 126 mW (no heatsink
needed), measured output 5.0073 V (0.15% from nominal).

## v3 additions

| Part | Purpose |
|---|---|
| C12 1 µF + R20 10 kΩ | Power-on reset, τ ≈ 10 ms |
| H4–H7 test headers | Q0–Q3, CP_W, DEB, RST, VOUT, power |
| Re-oriented DIP switch | Physical order left = D3/MSB (v2 was mirrored) |

## First-batch / second-batch note

The v2 board was the subject of the course report and carries all original
measurements. The v3 board is an iterative improvement with integrated
power, POR, corrected bit order and test headers; its data is in
`data/dac_v3.csv`. Both were used during defence.
