# MOSFET Board test procedure

Do the steps in order. **If a check fails, power off, stop and write down what you saw.**

**Equipment:** multimeter, oscilloscope, function generator, three supplies with current limits (3.3 V, 12 V, 0–48 V / 6 A), 10 Ω load resistor rated **250 W or more** (mounted on a heatsink).

⚠️ The resistor gets very hot. Change wiring only with power off. Scope ground clips go on **board GND only**, never on V_OUT.

## 1. Look (no power)
- [ ] No solder bridges (check U1, U4, J1, J2 with magnification)
- [ ] Diodes, LED and C9 the right way round
- [ ] C6 is connected to the **J1 side of R1**, not directly to U1. If not, report it before continuing.

## 2. Meter (no power, nothing connected)

| Measure | Expect |
|---|---|
| +12 V, +3.3 V, J3, J4: each to GND | No short |
| J3 to J4 | No short |
| J3 to C9 positive | About 0 Ω |
| TP6 to J4 | About 100 kΩ |

## 3. Logic power (no 48 V, no PWM)
Connect 3.3 V (limit 50 mA) and 12 V (limit 100 mA) to J2.

| Measure to GND | Expect | Got |
|---|---|---|
| Supply currents | Under 20 mA each | |
| TP1 (fault) | About 3.3 V | |
| TP2 (current) | 1.55 to 1.75 V | |
| TP3 (voltage) | About 0 V | |

## 4. First switching, at 12 V
1. Power off. Connect the ground wire (C9 negative), and the 10 Ω resistor from J4 to supply negative. All supply negatives and the generator ground are common.
2. Set the generator to **High-Z**, 0 to 3.3 V square, 1 kHz, 95 %. Check it on the scope, then connect to J1 pin 1.
3. Turn on 3.3 V and 12 V, then PWM, then J3 at 12 V (limit 2 A).

| Measure | Expect | Got |
|---|---|---|
| J4 average (meter, DC) | About 11.4 V | |
| J4 (scope) | Clean 1 kHz square wave | |
| TP6 minus J4 while HIGH (two probes, math) | 9 to 12 V | |
| TP2 | About 0.05 V above step 3 | |
| TP3 average | About 0.56 V | |

Then set PWM to 20 %: J4 average should be about 2.4 V. Return to 95 %.

## 5. Up to 48 V
Raise J3 through **24 V, 36 V, 48 V** (limit 6 A). At each step hold 30 seconds and check:

- [ ] Peak at **C9 positive** (drain) stays under **58 V**
- [ ] J4 never dips below **−5 V**
- [ ] No smell, smoke or unusual noise

| J3 | J4 average | TP3 | TP2 above step 3 | Got |
|---|---|---|---|---|
| 24 V | 22.8 V | 1.11 V | 0.10 V | |
| 36 V | 34.2 V | 1.67 V | 0.15 V | |
| 48 V | 45.6 V | 2.22 V | 0.21 V | |

Allow about ±10 % (±0.05 V on the current readings).

## 6. Heat run
At 48 V, 95 %, run for 10 minutes and watch the whole time. The resistor takes about 220 W.

| Part | Stop if above | Got |
|---|---|---|
| Q1, Q2 | 60 °C | |
| C9 | 70 °C | |
| U1, R3 | 70 °C | |

## Shutdown
Turn **48 V off while PWM is still running**, so the load drains C9. Check J3 is below 5 V, then stop PWM, then 12 V and 3.3 V.

**Send back:** this filled-in sheet, plus scope screenshots of J4 and C9 positive at 48 V.
