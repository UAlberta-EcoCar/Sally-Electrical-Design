MOSFET_RCD_LoadBank - LTspice simulation package
================================================

Files
-----
MOSFET_RCD_LoadBank.asc
    Editable graphical LTspice schematic derived from your supplied Draft2.asc.

MOSFET_RCD_LoadBank.cir
    Equivalent hand-written SPICE netlist; open it directly in LTspice if preferred.

MOSFET_RCD_LoadBank_models.lib
    GSGN0648 VDMOS approximation and Diodes Inc. SBR1U200P1 model.

Circuit
-------
- 48 V high-side DC bus.
- Two GSGN0648 MOSFETs in parallel.
- 39 ohm external series gate resistor (from KiCad R17).
- Gate driver pulse is 0 to 10 V relative to VOUT/source, not relative to ground.
- RCD snubber: 68 nF capacitor, 10 kohm resistor, SBR1U200P1 diode.
- Load: 0.8 uH in series with 10 ohm.
- Default switching: 20 kHz, 50% duty cycle; edit FSW and DUTY in the .cir file.

Model fidelity
--------------
SBR1U200P1 is the manufacturer's published SPICE subcircuit (two-diode model).
Its subcircuit pin order is anode, cathode.

Good-Ark does not appear to publish a GSGN0648 SPICE model with the datasheet.
The supplied VDMOS card is an engineering approximation based on the published
65 V rating, 7.1 mOhm typical / 8.5 mOhm maximum RDS(on) at VGS=10 V, 1.6 V
typical threshold, 975 pF Ciss, 280 pF Coss, 30 pF Crss, 0.8 ohm gate
resistance and 27 ns body-diode reverse-recovery time. Some capacitance values
are inferred/approximated because the datasheet does not provide a complete
small-signal model table. Do not treat it as a vendor-qualified model.

Notes about the uploaded files
------------------------------
- The KiCad schematic uses 10 kohm for the snubber resistor (R16). The earlier
  Draft2.asc used 13 kohm; this package uses the KiCad value. Change RSNUB to
  13k if you intended to keep the earlier draft value.
- The KiCad NMOS symbols appear to connect the gate and source nets together.
  This simulation does not reproduce that apparent short; it models the intended
  independently driven high-side MOSFET gates using a floating VGS source.
- The earlier Draft2.asc used a 60 V voltage source for the gate network. Here,
  the drive is defined as 10 V VGS relative to the source, which is the relevant
  MOSFET gate rating quantity. The absolute gate voltage will follow VOUT + 10 V
  while the pulse is high.
- FSW=20 kHz and DUTY=50% are test defaults, not values established by the
  supplied schematic. Set them to your intended operating conditions.

What to plot in LTspice
-----------------------
- V(VOUT): switched output / source voltage.
- V(GATE,VOUT): actual gate-to-source voltage.
- V(DRAIN,VOUT): MOSFET VDS stress.
- V(SNUB): snubber-node voltage.
- I(LLOAD): load current.

The .meas statements report peak VDS, VGS, and load current for the transient run.
