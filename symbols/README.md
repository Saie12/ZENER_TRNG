# symbols/

Schematic symbol library for ZENER_TRNG.

The symbols live **inside** `../ZENER_TRNG-main.epro2` (EasyEDA Pro project).
They are not exported as a separate library by the EasyEDA CLI, so this folder
is the conventional home for them: export from EasyEDA
(Fabrication Output → Symbols) or via the EasyEDA API into this folder if you
publish a KiCad/Altium variant.

Symbol set used (71 placed parts, 73 components on the PCB):

| Family | Symbols | Examples |
|---|---|---|
| Resistors | R | R1-R14, R1A/B, R2A/B, R3A/B, R4A/B |
| Capacitors | C | C1-C7, CA-CU, CZ1-4, CO1-2 |
| Inductor | L | L1 (4.7 uH) |
| Diodes | D | D1-D10 (zener, Schottky, TVS, ESD) |
| MOSFET | Q | Q1 (SI2301) |
| ICs | U | U1 (MT3608), U3 (LM4040), U5 (TLV3202), U6/U7 (TLV9064) |
| Connectors | J | J1-J6 |
| Test points | TP | TP1-TP6 |
| Fiducials | FID | FID1-FID3 (bare copper) |
