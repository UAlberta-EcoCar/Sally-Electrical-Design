# Load Bank 

(A.I Can Summarize and Make a Step-by-Step Procedure to Follow)

The load bank replaces a box of manual switches. A **Mother Board** (STM32) controls several **MOSFET Boards**, each switching one resistor to load a fuel cell.

Solder one MOSFET Board (V2), then follow ["TESTING Procedures.md"](TESTING Procedures.md). The Mother Board (V1) is already tested and programmed, so it needs **no testing**, and the MOSFET test does not use it (although you can as well, up to you).

## How it works

```
48 V in (J3) → current sensor → MOSFETs → V_OUT (J4) → 10 Ω resistor → supply negative
```

A gate driver switches the MOSFETs with **1 kHz PWM**. The board reports current and output voltage as 0–3.3 V signals.

|Current Linearization|Voltage Linearization|
|0-5A|0-48V|
|1.65-1.875V|0-2.34V|

> ⚠️ **PWM only, 95 % duty maximum.** A constant HIGH signal turns the MOSFETs off after a fraction of a second.

**Ratings:** 48 V, 5 A average.

## Mother Board

STM32G474 with an OLED and rotary encoder. Power it with 16–28 V on the DC jack (J3), or over USB-C.

> ⚠️ The menu's **All Resistors ON** is a constant HIGH, not PWM. Do not use it with a MOSFET Board.

### Which header goes to which MOSFET Board

**1×2 headers:** pin 1 = current (from board J1 pin 2), pin 2 = PWM (to board J1 pin 1).

| Header | Current | PWM | Header | Current | PWM |
|---|---|---|---|---|---|
| J1 | PE13 | PC8 | J13 | PB11 | PD15 |
| J4 | PB0 | PA10 | J14 | PB15 | PC6 |
| J5 | PC0 | PB4 | J15 | PB2 | PC9 |
| J6 | PF1 | PB5 | J16 | PB1 | PD4 |
| J7 | PC1 | PE4 | J17 | PC2 | PF9 |
| J8 | PC3 | PE5 | J18 | PA1 | PD14 |
| J9 | PA0 | PF10 | J19 | PA2 | PD12 |
| J10 | PA3 | PD13 | J20 | PA4 | PA5 |
| J11 | PA6 | PE9 | J28 | PC5 | PB10 |
| J12 | PA7 | PE11 | | | |

**J23 (the one channel with voltage sensing):**

| J23 pin | STM32 | Connects to board J1 |
|---|---|---|
| 1 | PC7 (PWM) | pin 1 |
| 2 | PB14 (current) | pin 2 |
| 3 | PB12 (voltage) | pin 3 |

**Power headers J21 and J22:** pin 1 = GND, pin 2 = 3.3 V, pin 3 = 12 V. This is the reverse of the board's J2, so wire pin 1 to pin 3, 2 to 2, and 3 to 1.

**Programming header J26:** pin 2 SWCLK, pin 4 SWDIO, pin 6 GND, pin 8 3.3 V.

## MOSFET Board connectors (J1 and J2 are 1.00 mm pitch)

| Connector | Pin 1 | Pin 2 | Pin 3 |
|---|---|---|---|
| J1 signals | PWM in | Current out | Voltage out |
| J2 power | +12 V | +3.3 V | GND |
| J3 | 48 V in (both tabs) | | |
| J4 | V_OUT (both tabs) | | |

> ⚠️ J2 is in the **reverse order** of the Mother Board's J21/J22. Never connect them straight across.

**Ground:** J2 pin 3 is the signal and logic ground (it links to the Mother Board). It is too small for power current, so also connect negative 48V lead to MOSFET GND pin.

## MOSFET Board soldering notes

- U1, Q1 and Q2 have pads underneath: use hot air or a hot plate.
- **Diodes D1, D3, D4:** stripe goes to pad 1. **C9:** positive to the square pad.
- **Voltage ratings:** C9 and C10 at least 100 V, C4 and C8 at least 25 V, C2 at least 100 V.
- Suggested order: U1, Q1, Q2 → other surface-mount parts → R3, C9 → connectors and tabs.

## MOSFET Board parts

| Ref | Part / value | Ref | Value |
|---|---|---|---|
| U1 | ACS711 (31 A) | R1, R10 | 1k |
| U4 | IRS10752 | R2, R3 | 10k |
| U5 | MCP6001 | R4 | 47k |
| Q1, Q2 | GSGN0648 | R5 | 39 Ω |
| D1, D3, D4 | SBR1U200P1 | R6, R7 | 390k |
| D2 | LED | R8, R9 | 20k |
| J3, J4 | TE 63824-1 | R11 | 100k |
| C1, C3, C5, C6, C7 | 100 nF | C2 | 68 nF |
| C4 | 4.7 µF | C8 | 10 µF |
| C9 | 100 µF | C10 | 1 µF |
