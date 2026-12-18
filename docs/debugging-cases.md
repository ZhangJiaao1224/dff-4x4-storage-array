# Debugging Case Studies

Four real faults found while building and testing the two boards. Each is
recorded as **symptom → investigation → root cause → resolution**, following
the format used in the original lab report. The last two are the most
instructive: they show how a *model* (not a multimeter) located a fault that
looked like a data problem.

---

## Case 1 — Mirrored DIP bit order (v2)

**Symptom.** The first 16-point DAC sweep was not monotonic. Code `0001`
gave 2.45 V while `1000` gave only 0.306 V — the exact reverse of the
expected 8:4:2:1 weighting.

**Investigation.** Checked Q0–Q3 latch levels against the DIP settings —
they matched. Measured every R-2R branch — the 8:4:2:1 connections were
correct. Re-ordering the 16 samples by reversing the bit sequence produced
a perfectly monotonic staircase with ~0.305 V steps.

**Root cause.** During PCB layout, SW1 was rotated 180° to improve routing.
The physical DIP order became D0,D1,D2,D3 from left to right, with the MSB
on the right — the mirror of the logical notation. LEDs were arranged in
the opposite direction.

**Resolution.** No circuit change. Document the physical convention
(left = LSB, right = MSB) and operate accordingly. *Lesson: when data is
systematically wrong, check the mapping between physical and logical bit
order before touching the circuit.*

---

## Case 2 — 1 kΩ误焊 and fault injection (v2)

**Symptom.** Post-solder resistance check found R1–R7 and R20 (specified
10 kΩ) soldered as 1 kΩ. R1–R6 are DIP pull-downs, R7 the write-button
pull-up, R20 the reset pull-down. The eight R-2R resistors were all correct.

**Impact analysis.** The pull-downs merely raised static current from
~0.5 mA to 5 mA. R7 was the concern: the debounce time constant dropped
from τ = 10 kΩ × 100 nF = 1 ms to 0.1 ms, theoretically too short to
suppress contact bounce.

**Fault injection.** Instead of replacing R7 immediately, the 1 kΩ was
kept deliberately and three press patterns were tested:

1. single slow press,
2. five rapid presses,
3. a 3-second long press.

All three produced exactly one write; Q0–Q3 never showed a double latch.

**Root cause / conclusion.** The 74LS14's hysteresis window
(VT+ ≈ 2.38 V, VT− ≈ 1.40 V, Δ ≈ 0.98 V) is what actually suppresses
bounce; the RC network only slows the input edge. The 1 kΩ mistake was
therefore functionally harmless. The resistors were later replaced with
10 kΩ to match the design and reduce static current. *Lesson: a fault
injection experiment is more convincing than a paragraph of theory.*

---

## Case 3 — Power-on false trigger (v2, fixed in v3)

**Symptom.** On cold power-up, LED1 and LED3 latched on (Q0 = Q2 = 1).
Power-cycling without unplugging made the symptom disappear; unplugging
the supply and reconnecting made it reappear with high probability.

**Investigation.** Pressing reset (SW4) cleared all LEDs and subsequent
write/read worked normally, so the storage and decoder were fine. The
symptom correlated only with "was the supply unplugged", i.e. with whether
C7 had fully discharged — the signature of a capacitor-charge-dependent
event, not a random flip-flop power-up state.

**Root cause.** At power-on, C7 charges through R7; DEB rises slowly. When
it crosses 74LS14's positive threshold VT+, the inverter output flips and
emits a rising edge on CP_W. With the D bus not yet stable, the 173s
latched a spurious value. Oscilloscope captures:

![DEB RC charge](images/waveforms/deb_rc_charge.png)
![CP_W glitch](images/waveforms/cpw_poweron_glitch.png)

**Resolution.** v2 uses an operating rule: press SW4 once after power-up.
v3 added a power-on reset (C12 = 1 µF, R20 = 10 kΩ, τ ≈ 10 ms) so the
reset line is held active during supply rise. *Lesson: an RC delay on a
clock input is also a power-on pulse generator — check the start-up case.*

---

## Case 4 — Open terminal resistor via cold solder joint (v3)

**Symptom.** v3 DAC data was monotonic and evenly spaced, but the two
low-order weights were ~50% high: code `0001` measured 0.467 V (theory
0.314 V) and full scale 4.9065 V (theory ~4.69 V). The data looked usable
but disagreed with the model.

**Investigation.** Flying-probe netlist and schematic agreed; every R8–R15
resistance measured correctly. Solving the R-2R node equations with the
measured resistor values gave theoretical weights
[0.314, 0.624, 1.247, 2.507] V vs measured [0.467, 0.693, 1.267, 2.488] V —
the deviation was concentrated in the low bits. Re-solving with the
terminal resistor R12 treated as an open circuit gave
[0.475, 0.705, 1.291, 2.537] V, matching the measurement.

**Root cause.** R12's ground pad had a cold solder joint. The resistor
body measured 19.5 kΩ correctly, but the pad was not connected to GND, so
the network effectively had no termination. An unterminated R-2R ladder
changes the low-bit equivalent impedance, raising the low weights and the
full scale while preserving monotonicity — which is why the fault hid in
plain sight.

**Resolution.** Re-soldering R12's GND pad. Code `0001` fell from
0.467 V to 0.309 V, full scale from 4.9065 V to 4.595 V. See
[`node-analysis.md`](node-analysis.md) for the full derivation.

*Lesson: when the data looks plausible but the model disagrees, solve the
circuit model with the measured component values and vary the suspected
fault — a cold solder joint can be located without desoldering anything.*

---

## Case 5 — Broken R15, replacement by a sorted spare (v2)

Near submission, the lead of R15 in the v2 main ladder broke mechanically.
A spare 10 kΩ resistor (measured 10020 Ω) from the sorted set was
soldered in. Two 16-point retests:

- code `1000` (Q3, which does not pass through R15) unchanged at 0.3060 V,
- full scale 4.564 V → 4.5834 V (+0.43%),
- retest-to-retest maximum difference 1.9 mV.

The unchanged MSB is the proof that the repair put the resistor in the
correct place; a 10020 Ω vs nominal 10 kΩ difference is well within the
±5% carbon-film tolerance. The original dataset was retained.
