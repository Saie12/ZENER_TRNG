# ZENER_TRNG

**A compact Zener-avalanche True Random Number Generator module** — schematic, PCB, fabrication package and a full design book.

---

![Schematic — page 1](images/sch_page1.png)

![Schematic — page 2](images/sch_page2.png)

![PCB top view](images/pcb_top.png)

![3D render — front](datasheets/3D_ZENER_TRNG_2026-11-19.png)

![3D render — alternate view](datasheets/3D_ZENER_TRNG_2026-11-19(1).png)

---

## What it is

ZENER_TRNG extracts entropy from the **avalanche breakdown of reverse-biased Zener diodes**. Two independent noise channels are compared by a comparator; the resulting pulse train has unpredictable rising-edge timing, which a host MCU samples to produce random bits.

| | |
|---|---|
| **Entropy source** | 2× 24 V Zener diodes in avalanche breakdown, biased from a ~25 V rail generated on-board by a boost converter |
| **Differential architecture** | Two matched channels continuously compared — rejects common-mode environmental drift |
| **Analog front end** | Buffered (OA1/OA3), DC-decoupled and re-referenced to 2.5 V (OA2/OA4), then compared |
| **Digital output** | `CMP1` / `CMP2` pulse trains, plus a `2.5 V` reference tap |
| **Power input** | 5 V (`VBUS`) on the `J1` header |

## Board status

| Parameter | Value |
|---|---|
| Board | 2-layer FR-4, 60.1 × 60.1 mm, 1.6 mm, 1 oz copper |
| Nets | 36 signal nets routed + GND poured on both layers |
| GND stitching | 32 via-stitch |
| Components placed | 73 |
| Schematic | 2 pages, 88 components, ERC clean |
| 3D models | 71 / 73 placed parts bound (FID1–FID3 are bare-copper fiducials, unbound by design) |
| Folders | `symbols/`, `footprints/`, `3d-models/` (libraries live in the `.epro2`; see each README) |

**Verification at the current revision:**

| Check | Result |
|---|---|
| Schematic DRC | 0 violations |
| PCB DRC | **passed** |
| Unrouted nets | none |
| `viaInPad` / `netlessViaInPad` | 0 |
| `dangling` / `floatingIsland` / `netlessPour` | 0 |
| `powerNotPoured` / `singleLayerVia` | 0 |
| `widthUnderSpec` | 0 |
| Silkscreen designators off-axis | 0 (all aligned) |

Remaining PCB warnings are cosmetic or advisory only — parallel coupling on analog/feedback nets, designator size vs. net-class width, one collinear duplicate segment, and 45° bends flagged as "acute" by the DRC (45° routing is standard). None are electrical.

## Documentation

The full design book is in **`docs/index.html`** — a single, self-contained HTML book with a table of contents, covering:

1. Introduction & goals
2. System architecture (block diagram, the two-channel differential idea)
3. **Schematic analysis** — page 1 blocks, page 2 regions, and why the split
4. **Calculations** — boost converter duty/ripple/stress/feedback, Zener bias, 2.5 V reference bias, re-referencing networks, output dividers, thermal summary
5. **Component values & BOM** — the official fab BOM with every value and why it was chosen
6. **Connections & pinout** — every connector, IC and net, generated from the PCB netlist
7. **PCB layout** — stack, placement rules, routing rules, pours, stitching, DRC
8. **Design philosophy** — why each decision was made, trade-offs and honest limitations
9. Fabrication & assembly
10. Verification & bring-up test plan
11. 3D model
12. Bring-up and conditioning (von Neumann, health tests)

Open it directly in a browser:

```bash
xdg-open docs/index.html
```

or serve it:

```bash
cd docs && python3 -m http.server 8000
```

## Repository layout

```
ZENER_TRNG/
├── ZENER_TRNG-main.epro2        # EasyEDA Pro project (schematic + PCB)  ← source of truth
├── docs/
│   └── index.html               # the design book (schematics, PCB, calcs, BOM, pinout, philosophy)
├── images/
│   ├── sch_page1.png            # schematic page 1 screenshot
│   ├── sch_page2.png            # schematic page 2 screenshot
│   └── pcb_top.png              # PCB top view screenshot
├── 3d-models/
│   ├── board-3d.obj.zip         # 3D geometry export (OBJ), 71/73 parts bound
│   ├── manifest.json            # export metadata
│   └── README.md
├── symbols/                     # symbol library notes (libraries live in the .epro2)
│   └── README.md
├── footprints/                  # footprint library notes
│   └── README.md
├── fabrication/                 # Everything you send to a fab
│   ├── README.md                #   board spec, file map, assembly notes
│   ├── ZENER_TRNG_gerber.zip    #   official Gerber RS-274X set + drill files
│   ├── ZENER_TRNG_placement.csv #   official pick-and-place centroids
│   ├── ZENER_TRNG_bom.csv       #   official EasyEDA BOM (30 lines / 70 parts)
│   └── README.md                #   ordering notes
├── datasheets/                  # Component datasheets + 3D renders
├── src/                         # Manufacturing outputs + legacy CAD
├── third_party/rava8/           # Upstream RAVA8 reference images + paper (CC BY-SA 4.0)
├── Config_DesignRule_*.json     # Exported design-rule set
├── Config_LayerManager_*.json   # Exported layer/stackup config
├── Info_ImportChanges_*.csv     # Schematic→PCB import report
├── DESIGN_CHECKLIST.md          # Design checklist
├── ROUTING_PLAN.md              # Routing strategy & history
├── TRNG-BLOCK-GUIDE.txt         # Block-diagram design notes
├── LICENSE                     # MIT (new work)
└── NOTICE.md                    # Provenance and the ShareAlike constraint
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

**The work created in this repository is MIT licensed** — see [`LICENSE`](LICENSE).

This repository is a **derivative work** of the open-hardware
[RAVA8 RNG](https://github.com/gabrielguerrer/rava8_rng) by Gabriel Guerrero.
The original design is © Gabriel Guerrero and is released under
[CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/). Because CC BY-SA
has a ShareAlike requirement, a derivative cannot be relicensed to MIT without
the upstream author's permission.

Read [`NOTICE.md`](NOTICE.md) before redistributing. Practical options:

1. Keep the project under CC BY-SA 4.0 (safest, no permission needed).
2. Ask the upstream author for relicensing permission.
3. Replace the RAVA8-derived elements with original work, then MIT is clean.

The upstream backup tree (`rava8_rng-main_backup/`) has been removed from this
repository. Upstream RAVA8 reference images and the paper are kept under
`third_party/rava8/` for provenance only and remain CC BY-SA 4.0.

Datasheets are the property of their respective manufacturers and are included
here for design reference only.

## Contact / upstream

- Upstream project: <https://github.com/gabrielguerrer/rava8_rng>
- Upstream firmware: <https://github.com/gabrielguerrer/rava8_rng_firmware>
- Upstream driver: <https://github.com/gabrielguerrer/rava_driver_py>
- Design book: [`docs/index.html`](docs/index.html)
- Fabrication details: [`fabrication/README.md`](fabrication/README.md)
