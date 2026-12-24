# Load Bank

Our old load bank was a box of manual switches. This project automates it with a **Mother Board** that controls a set of **MOSFET daughter boards**.

> ⚠️ **Safety:** Connect and check everything with the load power off. "All Resistors ON" switches every output at once. Resistors and MOSFETs can get very hot.

## Hardware

### Mother Board
- STM32G474 microcontroller
- OLED display and rotary encoder
- Output (PWM-capable) and ADC pins for the MOSFET boards
- USB-C

| Power stage | Output |
|---|---|
| eFuse (14–19 V input) | Protected input |
| Buck converter | 12 V |
| Buck converter | 5 V |
| LDO | 3.3 V |

### MOSFET Board
- N-channel MOSFETs as high-side switches
- Hall effect sensor for current measurement
- Op-amp voltage follower for voltage measurement
- RDC snubber to limit transients

**Rating:** 48 V, 5 A average per board. MOSFET heat dissipation limits how far the current can be raised.

### How the boards communicate
1. The Mother Board sends a signal to turn on a MOSFET.
2. Current flows through the MOSFET to the load.
3. The sensors send voltage and current readings back to the ADC pins.

## Getting Started

### Connections
- **Board power (14–19 V):** _DC Jack_
- **MOSFET boards:** _IDC Cables_
- **Load supply and resistors:** _Fuel Cell, and 10 Ω Resistors_

### Flashing
1. Open the project in STM32CubeIDE.
2. Connect an ST-LINK to SWDIO, SWCLK and GND.
3. Power the board and click **Run**.

### Using the menu
Turn the knob to move and press to select.

| Menu item | What it does |
|---|---|
| All Resistors ON | Switches all outputs on |
| All Resistors OFF | Switches all outputs off |
| Measuring | Opens calibration settings and readings |

To go back from Measuring, select **Exit**.

### Calibration
1. In Measuring, select a setting and press.
2. Turn to choose a digit, then press.
3. Turn to change it, then press to confirm.
4. Double press to save and leave the setting.

Values are saved to flash and survive power loss.

| Setting | Applies to |
|---|---|
| Max / Min Voltage (ADC) | Voltage at the pin, for all inputs |
| Max / Min Current (Node) | Current inputs (every input except PB12) |
| Max / Min Voltage (Node) | Voltage input (PB12) |

## Software

The firmware is written in C using STM32 HAL.

### Improvements (Tentative)
- Split the code into modules
- Control resistors individually
- Add PWM control
- Add overcurrent and overvoltage shutoff
- Send measurements to a PC over USB

## Versions

Mother Board **V1** with MOSFET Board **V2**.

## Hardware Improvements
- Test PWM switching
- Add a hardware emergency stop
- Add encoder decoupling caps and a button pull-down resistor
- Reduce and standardize the BOM
- Match Mother board resistor and capacitor footprints to their sizes
- Reduce capacitor count and size in the first power stage
- Consider a smaller STM32 with a GPIO expander