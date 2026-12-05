# ZENER_TRNG

**A compact Zener-avalanche True Random Number Generator module.**

---

![Top 3D render — front](datasheets/3D_ZENER_TRNG_2026-11-19.png)

![Top 3D render — alternate view](datasheets/3D_ZENER_TRNG_2026-11-19(1).png)

---

This repository is a **derivative work** of the open-hardware
[RAVA8 RNG](https://github.com/gabrielguerrer/rava8_rng) by Gabriel Guerrero,
reworked into a standalone analog entropy module. The original design is
© Gabriel Guerrero and is released under
[CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/) — this
derivative is distributed under the same license (ShareAlike).

> **Attribution:** based on *RAVA: An Open Hardware True Random Number
> Generator* — IEEE Access, DOI [10.1109/ACCESS.2023.3327325](https://ieeexplore.ieee.org/document/10295491).

## What it is

ZENER_TRNG extracts entropy from the **avalanche breakdown of reverse-biased
Zener diodes**. Two independent noise channels are compared by a comparator;
the resulting pulse train has unpredictable rising-edge timing, which a host
MCU samples to produce random bits.

| | |
|---|---|
| **Entropy source** | 2× 24 V Zener diodes in avalanche breakdown, biased from a 25 V rail generated on-board by a boost converter |
| **Differential architecture** | Two matched channels continuously compared — rejects common-mode environmental drift |
| **Analog front end** | Buffered (OA1/OA3), DC-decoupled and re-referenced to 2.5 V (OA2/OA4), then compared |
| **Digital output** | `V_CMP` pulse train, plus a `2.5 V` reference tap |
| **Power input** | 5 V (`VBUS`) on the `J1` header |

## Board status

| Parameter | Value |
|---|---|
| Board | 2-layer FR-4, 60.1 × 60.1 mm, 1.6 mm |
| Layout | Single-sided, 60×60, connectors on the four edges |
| Nets | **36 signal nets routed** + GND poured on both layers |
| GND stitching | 32 via-stitch (trimmed from 64 for cost) |
| Components placed | 73 (on the PCB) |
| Schematic | 2 pages, 88 components, ERC clean |
| 3D models | 71/71 placed parts bound |

**Verification at the current revision:**

| Check | Result |
|---|---|
| Schematic DRC | 0 violations |
| PCB DRC | **passed** |
| Nets | 36 signal nets routed + GND poured both layers |
| `dangling` / `floatingIsland` / `netlessPour` | 0 |
| `powerNotPoured` / `viaInPad` / `singleLayerVia` | 0 |
| `widthUnderSpec` / `netlessViaInPad` | 0 |
| Silkscreen designators rotated off-axis | **0** (aligned) |

Remaining warnings are cosmetic or advisory, none electrical:

| Warning | Count | Nature |
|---|---:|---|
| Parallel coupling (< 3×W) | 27 | adjacent signal traces on analog/feedback nets — advisory |
| Designator size vs. net-class width | 6 | cosmetic |
| Duplicate segment (collinear overlap) | 1 | redundant copper, mergeable |
| 45° bends flagged as acute traps | 5 | false positive — 45° routing is standard |
| Non-orthogonal (127.4°) | 1 | cosmetic, any angle manufactures fine |

Silkscreen is clean: all designators upright, none over a pad, none off the
outline. Silk positions come from `pcb silk-plan`, which places each label in
a legal slot (measured text extents, clearance to pads/bodies/other labels/
board edge) rather than nudging the old coordinates.

## Repository layout

```
ZENER_TRNG/
├── ZENER_TRNG-main.epro2        # EasyEDA Pro project (schematic + PCB)  ← source of truth
├── fabrication/                 # Everything you send to a fab
│   ├── README.md                #   board spec, file map, assembly notes
│   ├── ZENER_TRNG_gerber.zip    #   official Gerber RS-274X set + 2 drill files
│   ├── ZENER_TRNG_placement.csv #   official pick-and-place centroids
│   ├── ZENER_TRNG_bom.csv       #   official EasyEDA BOM (30 lines / 70 parts)
│   └── README.md                #   ordering notes
├── datasheets/                  # Component datasheets (vendor licensed)
│   ├── 3D_ZENER_TRNG_*.png      #   3D board renders
│   └── *.pdf                    #   MT3608, LM4040, SS34, SI2301, TLV9064, …
├── docs/                        # Assembly & inspection notes
├── images/                      # Figures used by the docs
├── src/                         # Manufacturing outputs + legacy CAD
├── Config_DesignRule_*.json     # Exported design-rule set
├── Config_LayerManager_*.json   # Exported layer/stackup config
├── Info_ImportChanges_*.csv     # Schematic→PCB import report
├── DESIGN_CHECKLIST.md          # Design checklist
├── ROUTING_PLAN.md              # Routing strategy & history
├── TRNG-BLOCK-GUIDE.txt         # Block-diagram design notes
├── RAVA_An_Open_Hardware_*.pdf  # Upstream reference paper
├── rava8_rng-main_backup/       # Backup of the upstream project tree
├── LICENSE.md                   # CC BY-SA 4.0
└── README.md
```

## Fabrication package

Upload `fabrication/ZENER_TRNG_gerber.zip` to your fab with the spec in
`fabrication/README.md`. For PCBA, also add the BOM and placement files.

> ⚠️ **Through-hole headers are not machine-placed.** `J1`–`J6` are all
> through-hole pin headers — hand-solder them after the board arrives.
> The BOM and placement file cover the SMD parts only.

## Notes for fabrication

- Minimum trace/space 0.203 mm — above the 0.2 mm floor of most fabs.
- Surface finish: HASL (lead-free) or ENIG. 1 oz copper, 1.6 mm FR-4.
- Flying-probe test data is included in the Gerber zip.
- The board outline is stored as a polyline. If it is ever redrawn as a
  rectangle object again, the manufacture export will refuse to run — the
  readback only resolves an outline given as line segments.

## License

This project is licensed under
[CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/).
You are free to share and adapt it, including commercially, provided you
give appropriate credit and distribute derivatives under the same license.

Datasheets are the property of their respective manufacturers and are
included here for design reference only.

## Contact / upstream

- Upstream project: <https://github.com/gabrielguerrer/rava8_rng>
- Upstream firmware: <https://github.com/gabrielguerrer/rava8_rng_firmware>
- Upstream driver: <https://github.com/gabrielguerrer/rava_driver_py>
- Fabrication details: [`fabrication/README.md`](fabrication/README.md)
