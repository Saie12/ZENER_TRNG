# footprints/

PCB footprint library for ZENER_TRNG.

Footprints live **inside** `../ZENER_TRNG-main.epro2`. The EasyEDA CLI does not
export them as a standalone library, so this folder is the conventional home;
export from EasyEDA (Fabrication Output → Footprints) or via the API if you
publish a KiCad/Altium variant.

Footprint set (73 components on the PCB):

| Family | Footprints | Examples |
|---|---|---|
| Resistors | R0805, R0805x2 | R1-R14 |
| Capacitors | C0805, C1206, C1210 | C1/C2/C5 (22 uF), C3/C4/CA/CM2 (100 nF), CO1-CU/CH/CBB/CM1/CC/CZ1-4 (1 uF / 10 nF) |
| Inductor | IND-SMD_L4.0-W4.0 | L1 |
| Diodes | SOD-123, SOD-323, SMA | D1-D3/D7-D9, D5/D6, D4, D10 |
| MOSFET | SOT-23-3 | Q1 |
| ICs | SOT-23-6, SOT-23-3, SOIC-8, SOIC-14 | U1, U3, U5, U6, U7 |
| Connectors | HDR-TH 1X1 / 1X3 / 1X4 / 1X5, PINHD-1X1L | J1-J6 |
| Test points | TESTPOINT-SMD_1P | TP1-TP6 |
| Fiducials | Mark-Poin | FID1-FID3 |

Board: 2-layer, 60.1 x 60.1 mm, 1.6 mm FR-4, 1 oz copper.
