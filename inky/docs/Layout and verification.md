# SENSOR-GUARD AI 2.0   /   Layout and design-rule report

Revision A, 24 December 2026. Results apply to the saved layout after updating the USB receptacle land and board-edge alignment.

| Check | Final result |
|---|---|
| Outline | 100.00 × 80.00 mm rectangle, nominal 1.6 mm thick |
| Schematic | 0 errors, 0 warnings before placement and after final edits |
| PCB design rules | 0 errors, 0 warnings, including shorts, spacing, drill, courtyard and silk checks |
| Connectivity | All 45 connected nets routed, 0 open connections |
| Schematic parity | 0 discrepancies, 0 footprint errors |
| Routing | 439 segments, 1315.3 mm of track, 168 through vias including 81 ground vias |
| Population | 101 footprints including 10 bare test pads. 91 fitted components, 30 purchasing lines |
| Purchasing snapshot | All lines stocked for five boards. USD 37.3892 per board, USD 186.95 for five before attrition, assembly, fabrication, taxes and transport. No orders placed. |
| Libraries | 19 local land patterns. 18 package models referenced by all 91 fitted components. Symbol pin sets checked against pads. |
| Visualization | Assembly image reviewed. Binary glTF 2.0 export contains 98 meshes and 191 nodes. |

## Physical arrangement and return paths

| Layer | Function |
|---|---|
| L1, F.Cu | All components, primary paths, front ground fill and stitching. The four connector-to-divider inputs, multiplexer-to-buffer connection and USB data paths use this layer. |
| L2, In1.Cu | One connected ground plane. No signal routing or intentional splits. Clearances around holes and non-ground vias remain. |
| L3, In2.Cu | AVDD on the left, 3V3 on the right, local VBUS area at J9 and secondary routing including SPI and control lines. |
| L4, B.Cu | Secondary signals including sensor, test and control fan-out. Connected ground fill. |

The left bank holds the protected attenuators, followed by the analog switch, buffer and converter. The MCU sits between the ADC and USB. Power enters at the right and is monitored near the top edge. The humidity sensor has free space at the lower right. Headers use through-hole assembly. There are no mounting holes or defined enclosure constraints.

The 2.5 V reference also supplies the four bias resistors. This makes a distributed analog net. The highest impedance input nodes have local shunt capacitors. The buffer drives the ADC through R15. Keep SPI and address lines quiet during conversion. Verify digital feedthrough into the divided inputs and reference. L4 traces can cross L3 power boundaries. Use slow edges where possible and check return currents during EMC review.

## Rules and observed routes

- Nominal signal class width 0.18 mm, supply class width 0.40 mm. Global width floor 0.15 mm. Class clearance 0.16 mm, board minimum 0.15 mm. Fill clearance 0.21 mm. Within a footprint the ordinary pad-to-pad minimum is 0.15 mm.
- VBUS and REG traces are 0.40 mm. AVDD, 3V3, FUSED and V5 use about 0.30–0.40 mm with narrower escapes at small pins. Both power branches are locally bypassed.
- Minimum through drill 0.30 mm, via diameter 0.60 mm, annular ring 0.15 mm, hole clearance 0.25 mm and hole-to-hole clearance 0.50 mm. Same-footprint mechanical hole clearance is 0.20 mm. Copper-to-edge clearance is 0.50 mm. Confirm USB plated slot capability.
- Minimum silkscreen clearance 0.15 mm, text height 0.80 mm, stroke 0.125 mm. Solder mask expansion 0.05 mm and minimum mask web 0.10 mm. Verify mask registration for the 0.50 mm pitch packages.
- USB FS D+ measures 22.4 mm and D− 21.3 mm including the reversible receptacle connections. Both stay on L1 with zero vias. The 1.1 mm difference represents about 7 ps for an assumed 6 ps/mm. Full-speed bit time is 83.3 ns. Pair spacing varies. Length comparison alone cannot verify nominal 90 Ω differential impedance. Confirm dielectric stack, copper thickness, soldermask and geometry with a field solver before release.
- For 35 µm external copper, resistivity 17.2 nΩ·m and a 0.30 mm trace of 30 mm length, calculated resistance is 49 mΩ. At 100 mA this example drops about 4.9 mV and dissipates 0.49 mW, excluding vias, leads and connectors. Stack materials are uncommitted. No field, current-density or thermal simulation was performed.

## Check scope

These checks cover geometry and defined electrical rules. They do not certify the transfer function, manufacturing yield, sensor noise, USB compliance, thermal margins or software operation. See the design review and measurement budget for qualification tasks. Below are the saved checker summaries, including categories outside the automatic checks.

~~~
ERC report (2026-12-24T16:50:52, Encoding UTF8)
Report includes: Errors, Warnings

***** Sheet /

 ** ERC messages: 0  Errors 0  Warnings 0

 ** Ignored checks:
    - Global label only appears once in the schematic
    - Four connection points are joined together
    - SPICE model issue
    - Assigned footprint doesn't match footprint filters
** Drc report for inky-pcb.kicad_pcb **
** Created on 2026-12-24T16:50:48 **
** Report includes: Errors, Warnings **

** Found 0 DRC violations **

** Found 0 unconnected pads **

** Found 0 Footprint errors **

** Ignored checks **
    - Footprint has no courtyard defined
    - Track endpoint not centered on via
    - Tuning profile track geometries
    - Footprint doesn't match symbol's footprint filters
    - Footprint component type doesn't match footprint pads

** End of Report **
~~~
