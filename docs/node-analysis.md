# Locating a Cold Solder Joint with the R-2R Node Equations

This note explains how a hidden terminal-resistor fault was found by solving
the DAC network with its **measured** resistor values, rather than by
probing the board.

## Network topology (from the flying-probe netlist)

```
Q0 --R11(2R)-- Va --R15(R)-- Vb --R14(R)-- Vc --R13(R)-- VOUT
Q1 --R10(2R)------------------Vb
Q2 --R9 (2R)-------------------------------------Vc
Q3 --R8 (2R)------------------------------------------------VOUT
GND--R12(2R)-- Va        (terminal match)
```

R8–R12 are 2R (20 kΩ); R13–R15 are R (10 kΩ). Four nodes Va, Vb, Vc, VOUT.

## Method

For each node, Kirchhoff's current law gives `(V − Vneighbour)/R` summed
over all branches = 0. With the DAC bit voltages as sources (0 or VREF),
this is a 4×4 linear system `A·V = b`; solving it gives VOUT for any code.

Measured values (Ω): R8=19760, R9=19920, R10=19800, R11=19500,
R12=19500, R13=9880, R14=9960, R15=9900. VREF = 5.0073 V.

## Result: normal termination

| Bit | Theoretical weight | Measured weight |
|---|---|---|
| D0 (Q0) | 0.314 V | 0.467 V |
| D1 (Q1) | 0.624 V | 0.693 V |
| D2 (Q2) | 1.247 V | 1.267 V |
| D3 (Q3) | 2.507 V | 2.488 V |

Low two bits are clearly high; the high two are close. A resistor value
error alone cannot explain this pattern.

## Result: R12 treated as open (R12 → ∞)

| Bit | Theory with R12 open | Measured |
|---|---|---|
| D0 | 0.475 V | 0.467 V |
| D1 | 0.705 V | 0.693 V |
| D2 | 1.291 V | 1.267 V |
| D3 | 2.537 V | 2.488 V |

A near-exact match. The conclusion was that R12's ground connection was
open, not that R12 itself was the wrong value — which is why an in-circuit
resistance check of the resistor body read correctly.

## Fix and verification

Re-soldering R12's GND pad:

| Quantity | Before | After |
|---|---|---|
| code 0001 | 0.467 V | 0.309 V |
| full scale (1111) | 4.9065 V | 4.595 V |
| max nonlinearity | — | 0.0095 V |
| step σ | — | 0.0034 V |
| inter-address spread | — | 1.3 mV |

## Why this matters

A cold solder joint on a termination resistor preserves the ladder's
monotonicity, so the raw data passes a casual "does it look right" check.
Only a quantitative comparison against the component-level model exposes
it. The general technique:

1. measure every component value,
2. solve the circuit model with those values,
3. vary the suspected fault parameter in the model,
4. compare predicted vs measured signatures.

No desoldering required to locate the fault.
