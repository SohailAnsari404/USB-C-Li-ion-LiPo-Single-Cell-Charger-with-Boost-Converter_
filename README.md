# USB-C Li-ion/LiPo Single-Cell Charger with Boost Converter

A two-layer PCB, designed in KiCad, that charges and protects one Li-ion/LiPo cell and boosts it to a switch-selectable 5 V or 12 V.

![3D view of the board](Assembled_View/Isometric_view.png)

**Status:** design complete; not yet manufactured or tested.

## Features
- USB-C input (with 5.1 kΩ CC resistors) or 5 V input pads
- TP4056 linear charger, set to about 600 mA
- Red LED while charging, green LED when full
- Battery protection with DW01A and FS8205A dual MOSFET
- MT3608 boost converter with 5 V / 12 V slide switch

## How it works
```
USB-C 5 V → TP4056 charger → single cell ← DW01A + FS8205A protection
                                  ↓
                        MT3608 boost converter → 5 V or 12 V output
```

## Output voltage
The MT3608 holds its feedback pin at 0.6 V, so the output is set by the resistor divider: Vout = 0.6 × (1 + R_top / R7), with R7 = 1 kΩ.

| Switch position | R_top | Output (calculated) |
|---|---|---|
| 5 V | R1 ∥ R2 = 7.5 kΩ | 5.1 V |
| 12 V | R1 = 20 kΩ | 12.6 V |

Set the switch **before** connecting a load.

## Schematic
![Schematic](Schematic/Schematic.png)

[Schematic as PDF](Schematic/LiPo%20charger%20with%20boost%20circuit.pdf)

## PCB layout
![Top view](Assembled_View/Top_view_PCB.png)
![Copper layers](Copper_layers/Both_layer_copper.png)

## Known limitations
- The boost converter is always enabled, so it slowly drains the cell even with no load. Disconnect the cell for storage.
- There is no load-sharing circuit. A load drawing power during charging can stop the TP4056 from detecting a full battery.
- Battery temperature sensing is disabled (TEMP tied to ground).

## Planned improvements
- Add an on/off switch on the boost converter's EN pin
- Add load sharing

---
Designed by **Sohail**
