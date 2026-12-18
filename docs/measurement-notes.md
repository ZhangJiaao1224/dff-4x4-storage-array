# Measurement Notes

## How the DAC data were taken

1. Fix the address DIP at the target address (00/01/10/11).
2. Set the data DIP to each code from `0000` to `1111`.
3. Press the write button once per code (the RC + Schmitt path guarantees
   exactly one latch edge).
4. Read VOUT with a digital multimeter (10 MΩ input) / DM40 oscilloscope.
5. v2 and v3 use **opposite physical bit orders** on the data DIP
   (v2 left = D0/LSB; v3 left = D3/MSB). Before comparison, codes in the
   v2 dataset are re-ordered to the standard 8421 (left = MSB) notation.
   This is a reading-direction difference, not a circuit error — see
   Case 1 in `debugging-cases.md`.

## Linearity figures

For each group of 16 samples V[0..15]:

- `full scale = V[15]`
- `step = V[i] − V[i−1]`, `mean step = mean(step)`
- `step σ = stdev(step)`
- `VREF (implied) = full scale × 16 / 15`
- `max nonlinearity = max | V[i] − VREF·i/16 |`
- `inter-address spread = max_i(max_addr V[i] − min_addr V[i])`

## Summary

| Metric | v2 (original) | v3 (after sorting + R12 fix) |
|---|---|---|
| Full scale | 4.568 V | 4.595 V |
| Mean step | 0.305 V | 0.3063 V |
| Step σ | — | 0.0034 V |
| Max nonlinearity | 0.034 V | 0.0095 V |
| Inter-address spread | 14 mV | 1.3 mV |
| Implied VREF | 4.878 V | 4.90 V |

Supply measured: 78M05 output 5.0073 V (v3). Because these are CMOS-process
74LS parts (µA static current, VIH = 0.7·VCC), VOH ≈ 4.88 V rather than the
TTL 3.4 V — the reference voltage must be taken from the measured high
output, not from the nominal supply.

## Resistor sorting

Before assembly, resistors were measured and paired: three ~10 kΩ for the
main ladder, matched with ~2× 20 kΩ branches so the ratio 2R/R ≈ 2.000.
The three best pairs were 2.0000 / 1.9980 / 1.9980. This pairing, plus the
R12 re-solder, explains v3's ~4× better linearity than v2.

## Files

- `data/dac_v2.csv` — 1K + addr00/01/10/11, raw as recorded.
- `data/dac_v3.csv` — addr00/01/10/11 after the R12 fix.
- `data/dac_v2_r15_repair.csv` — two retests after R15 replacement.
