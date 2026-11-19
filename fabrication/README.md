# ZENER_TRNG — Fabrication Package

True-hardware random number generator module. Exported from EasyEDA Pro.
Board revision: `9c2c23c`+ (see git history).

## Board specification

| Parameter | Value |
|---|---|
| Layer count | 2 (outer copper only, no inner plane) |
| Board size | 60.1 × 60.1 mm (2367.2 mil square) |
| Board thickness | 1.6 mm FR-4 |
| Copper weight | 1 oz (35 µm) outer |
| Minimum trace / space | 0.203 mm / 0.203 mm |
| Minimum drill | 0.3 mm (verify against `Drill_PTH_Through.DRL`) |
| Surface finish | HASL (lead-free) or ENIG |
| Solder mask | green (top + bottom) |
| Silkscreen | white (top + bottom) |
| Impedance control | not required |

## Files in this folder

| File | Use |
|---|---|
| `ZENER_TRNG_gerber.zip` | **Upload to the fab.** Complete RS-274X set. |
| `ZENER_TRNG_placement.csv` | Pick-and-place centroid file for assembly. |
| `ZENER_TRNG_bom.csv` | Bill of materials with MPN / LCSC columns. |

### Gerber zip contents

| File | Layer |
|---|---|
| `Gerber_TopLayer.GTL` | top copper |
| `Gerber_BottomLayer.GBL` | bottom copper |
| `Gerber_TopSolderMaskLayer.GTS` | top solder mask |
| `Gerber_BottomSolderMaskLayer.GBS` | bottom solder mask |
| `Gerber_TopSilkscreenLayer.GTO` | top silkscreen |
| `Gerber_BottomSilkscreenLayer.GBO` | bottom silkscreen |
| `Gerber_TopPasteMaskLayer.GTP` | top solder paste (stencil) |
| `Gerber_BoardOutlineLayer.GKO` | board outline / routing |
| `Drill_PTH_Through.DRL` | plated through-holes |
| `Drill_PTH_Through_Via.DRL` | via drills |
| `FlyingProbeTesting.json` | netlist for electrical test |

## Verification status

| Check | Result |
|---|---|
| Schematic DRC | 0 violations |
| PCB DRC | passed |
| Nets | 37, all routed |
| Board ↔ schematic | linked |
| Board outline | polyline (complete readback) |

## Assembly notes

- **30 line items / 70 parts** in the official EasyEDA BOM. `FID1`–`FID3` (fiducials) and `TP1`–`TP6` (probe pads) are **bare copper features, not purchased parts** — they are not in the BOM.
- **Through-hole parts, hand-solder after delivery:** `J1` (1×4 header), `J2` (1×1), `J3` (1×5), `J4`, `J5`, `J6` (1×3 each). These are not machine-placed by SMD-only assembly services.
- **`U5`, `U6`, `U7`** are SOIC parts placed by machine; `U6`/`U7` are the same TLV9064IDR ordered twice.
- **`U1`** (MT3608 boost) and **`U3`** (LM4040 2.5 V reference) are the two primary ICs.
- Power input is `VBUS` / 5 V on `J1.4`; ground on `J1.3`.

## Ordering

1. Upload `ZENER_TRNG_gerber.zip` to the fab with the specification table above.
2. For PCBA, add `ZENER_TRNG_bom.csv` + `ZENER_TRNG_placement.csv`.
3. Exclude the through-hole headers from the PCBA order unless the fab offers THT assembly.
