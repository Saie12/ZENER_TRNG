# ZENER_TRNG

A Zener-avalanche true random number generator in a small module. It builds its own 25 V rail and its own 2.5 V reference, runs two noise channels through a comparator, and gives a host MCU a pulse train it can turn into bits. The repo holds the EasyEDA project, the fabrication files and a design book that walks through the whole design.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Documentation](https://img.shields.io/badge/Docs-online-blue.svg)](https://saie12.github.io/ZENER_TRNG/)
[![EasyEDA](https://img.shields.io/badge/EasyEDA-pro-1E1E1E.svg)](https://easyeda.com/)

---

![3D render, front view](datasheets/3D_ZENER_TRNG_2026-11-19.png)

![3D render, alternate view](datasheets/3D_ZENER_TRNG_2026-11-19(1).png)

![PCB layout, top view](images/pcb_top.png)

![Schematic, page 1](images/sch_page1.png)

![Schematic, page 2](images/sch_page2.png)

<sub>Top: the two 3D renders and the PCB layout. Below: the two schematic pages.</sub>

---

## What it is

ZENER_TRNG takes its entropy from the avalanche breakdown of reverse-biased Zener diodes. Two independent channels are compared by a comparator, and the rising edges of the resulting pulse train have timing that is hard to predict from outside. A microcontroller samples those edges and turns them into random bits.

| | |
|---|---|
| Entropy source | 2× 24 V Zener diodes in avalanche breakdown, biased from a rail the board makes itself |
| Architecture | Two matched channels compared continuously, so slow drift that hits both channels cancels |
| Analog front end | Buffered, DC-decoupled and re-referenced to 2.5 V before comparison |
| Outputs | `CMP1` and `CMP2` pulse trains, plus a 2.5 V reference tap |
| Power | 5 V on the `J1` header |

## Where the board stands

| Parameter | Value |
|---|---|
| Board | 2-layer FR-4, 60.1 × 60.1 mm, 1.6 mm, 1 oz copper |
| Nets | 36 signal nets routed, GND poured on both layers |
| GND stitching | 32 vias between the two pours |
| Components placed | 73 |
| Schematic | 2 pages, 88 components, ERC clean |
| 3D models | 71 of 73 parts bound. FID1 to FID3 are bare-copper fiducials and stay unbound by design |
| Libraries | `symbols/`, `footprints/`, `3d-models/`. The actual libraries live inside the `.epro2` |

Checks at the current revision:

| Check | Result |
|---|---|
| Schematic DRC | 0 violations |
| PCB DRC | passed |
| Unrouted nets | none |
| `viaInPad`, `netlessViaInPad` | 0 |
| `dangling`, `floatingIsland`, `netlessPour` | 0 |
| `powerNotPoured`, `singleLayerVia` | 0 |
| `widthUnderSpec` | 0 |
| Silkscreen designators off-axis | 0, all aligned |

The remaining PCB warnings are cosmetic or advisory: parallel coupling on analog and feedback nets, designator size against the net-class width, one collinear duplicate segment, and 45 degree bends flagged as "acute" by the DRC. None of them affect fabrication.

## The design book

The full book is `docs/index.html`, a single self-contained HTML file with a table of contents. It covers:

1. Introduction and goals
2. System architecture, including the two-channel differential idea
3. Schematic analysis: what sits on each page and why the split falls there
4. Calculations: boost duty, ripple, switch stress, feedback divider, Zener bias, the 2.5 V reference, re-referencing networks, output dividers, thermal summary
5. Component values and the fab BOM, with the reason behind each value
6. Connections and pinout, generated from the PCB netlist
7. PCB layout: stack, placement order, routing rules, pours and stitching, track widths and the current calculation, a controlled impedance check, and DRC
8. Design philosophy: the reasoning behind each decision, the trade-offs, and the limits worth knowing
9. Fabrication and assembly
10. Verification and the bring-up test plan
11. 3D model
12. Bring-up and conditioning, including the von Neumann debias and health tests
- Appendix A: net map
- Appendix B: file map

Every equation is rendered from LaTeX to a high-resolution image, so it prints and displays the same way in any browser. The block diagrams are Mermaid and click to zoom and pan.

Read it straight from the repo, or serve the folder:

```bash
xdg-open docs/index.html
# or
cd docs && python3 -m http.server 8000
```

To read it online, turn on GitHub Pages once: Settings → Pages → Deploy from a branch → `master` / `/docs`. The book is then at `https://saie12.github.io/ZENER_TRNG/`. Pages on a private repository needs a paid plan, so on a private repo the local copy above is the reliable option.

## Repository layout

```
ZENER_TRNG/
├── ZENER_TRNG-main.epro2        # EasyEDA Pro project, the source of truth
├── docs/
│   ├── index.html               # the design book
│   ├── .nojekyll                # Pages serves the folder verbatim
│   ├── vendor/                  # Mermaid, so the diagrams work offline
│   └── images/
│       ├── sch_page1.png sch_page2.png pcb_top.png
│       ├── equations/           # the 28 equation images
│       └── datasheets/          # cropped datasheet pages used in Chapter 4.7
├── images/
│   ├── sch_page1.png
│   ├── sch_page2.png
│   └── pcb_top.png
├── 3d-models/
│   ├── board-3d.obj.zip
│   ├── manifest.json
│   └── README.md
├── symbols/
│   └── README.md
├── footprints/
│   └── README.md
├── fabrication/
│   ├── README.md
│   ├── ZENER_TRNG_gerber.zip
│   ├── ZENER_TRNG_placement.csv
│   ├── ZENER_TRNG_bom.csv
│   └── README.md
├── datasheets/
├── Config_DesignRule_*.json
├── Config_LayerManager_*.json
├── Info_ImportChanges_*.csv
├── DESIGN_CHECKLIST.md
├── ROUTING_PLAN.md
├── TRNG-BLOCK-GUIDE.txt
└── LICENSE
```

## Fabrication

Upload `fabrication/ZENER_TRNG_gerber.zip` to your fab, with the spec in `fabrication/README.md`. For PCBA, add the BOM and the placement file as well.

> Through-hole headers are not machine-placed. `J1` to `J6` are through-hole pin headers and need hand-soldering after the board arrives. The BOM and placement file cover the SMD parts only.

## Notes for fabrication

- Minimum trace and space is 0.203 mm, above the 0.2 mm floor most fabs quote.
- Surface finish: HASL lead-free or ENIG. 1 oz copper, 1.6 mm FR-4.
- Flying-probe test data is inside the Gerber zip.
- The board outline is stored as a polyline. If it is ever redrawn as a rectangle object again, the manufacture export will refuse to run, because the readback only resolves an outline given as line segments.

## License

MIT. See [LICENSE](LICENSE). You can use, modify and distribute the design, including commercially, as long as the copyright notice stays with it.

Datasheets belong to their manufacturers and are included for design reference.

## Contact

- Design book: [`docs/index.html`](docs/index.html) or the [online version](https://saie12.github.io/ZENER_TRNG/)
- Fabrication: [`fabrication/README.md`](fabrication/README.md)
