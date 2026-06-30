# Simple PCB – LED Torch Circuit

A simple through-hole PCB designed in Altium Designer as a first end-to-end hardware project. The board powers an LED through a DC barrel jack, a tactile push button, and a current-limiting resistor.

## Circuit Description

The circuit is a basic series loop. A 5V DC adapter plugs into the barrel jack (J1). When the push button (SW1) is pressed, current flows through the 100Ω resistor (R1) and lights up the LED (DS1). Releasing the button breaks the circuit and the LED turns off.

With a 5V supply, the resistor limits current to approximately 30mA, which is sufficient to drive a standard red LED.

## Schematic

| Designator | Component | Part Number | Description |
|---|---|---|---|
| J1 | DC Barrel Jack | PJ-002A | Through-hole right-angle DC power jack, 2.5A, 2mm centre pin |
| SW1 | Tactile Switch | B3F-1000 | Omron 6mm through-hole SPST momentary push button |
| R1 | Resistor | MFR-25FBF52-100R | 100Ω axial through-hole resistor, 0.25W, 1% tolerance |
| DS1 | LED | UR502DC | Red through-hole LED |

## PCB Details

- **Layers:** 2 (Top and Bottom copper)
- **Board size:** Approximately 50mm × 30mm
- **Mounting:** All through-hole components
- **Routing:** Auto-routed using Altium's built-in router
- **DRC:** Passes with 0 warnings and 0 violations

## Project Structure

```
Simple_PCB/
├── Simple_PCB.PrjPcb          # Altium project file
├── Simple_PCB.SchDoc           # Schematic document
├── Simple_PCB.PcbDoc           # PCB layout document
├── Project Outputs for Simple_PCB/  # Gerber and drill files (manufacturing)
└── README.md
```

## Manufacturing Files

The `Project Outputs for Simple_PCB` folder contains all files needed to fabricate the board:

- Gerber files for copper layers, silkscreen, solder mask, paste mask, and board outline
- NC Drill file for through-hole drilling

These can be zipped and uploaded directly to a PCB manufacturer such as JLCPCB, PCBWay, or Eurocircuits.

## Tools Used

- **Altium Designer Professional 26.7.1**
- Components sourced via Altium's Manufacturer Part Search and Altium Content Vault

## Purpose

This project was built as a learning exercise to practise the full PCB design workflow in Altium Designer: schematic capture, component selection, footprint assignment, board layout, routing, design rule checking, and Gerber file generation.

## Licence

This project is shared for educational purposes. Feel free to use, modify, and learn from it.
