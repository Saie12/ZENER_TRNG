# ZENER_TRNG

**A compact, single-sided Zener-avalanche True Random Number Generator module.**

This repository is a **derivative work** of the open-hardware
[RAVA8 RNG](https://github.com/gabrielguerrer/rava8_rng) by Gabriel Guerrero,
reworked into a standalone analog entropy module. Original design is
© Gabriel Guerrero and is released under
[CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/) — this
derivative is distributed under the same license (ShareAlike).

> **Attribution:** based on *RAVA: An Open Hardware True Random Number
> Generator* — IEEE Access, DOI [10.1109/ACCESS.2023.3327325](https://ieeexplore.ieee.org/document/10295491).

---

## What it is

ZENER_TRNG extracts entropy from the **avalanche breakdown of reverse-biased
Zener diodes**. Two independent noise channels are compared by a comparator;
the resulting pulse train has unpredictable rising-edge timing, which a host
MCU samples to produce random bits.

- **Entropy source:** 2× 24 V Zener diodes in avalanche breakdown, biased from
  a 25 V rail generated on-board by a boost converter.
- **Differential architecture:** two matched channels continuously compared —
  rejects common-mode environmental drift.
- **Analog front end:** buffered (OA1/OA3), DC-decoupled and re-referenced to
  2.5 V (OA2/OA4), then compared.
- **Digital output:** `V_CMP` pulse train, plus a `2.5 V` reference tap.
- **Single-sided, 2-layer, 60 × 50 mm** — chosen so the board stays in the
  cheapest fab tier and is hand-solderable.

## Repository layout

```
ZENER_TRNG/
├── ZENER_TRNG-main.eprj2          # EasyEDA Pro project (schematic + PCB)
├── Config_DesignRule_*.json      # Exported design-rule set
├── Config_LayerManager_*.json    # Exported layer/stackup config
├── Info_ImportChanges_*.csv      # Schematic→PCB import report
├── src/                          # Manufacturing outputs + legacy CAD
│   ├── rng_rava.sch/.brd         #   original RAVA8 CAD sources
│   ├── rng_rava_gerber.zip       #   Gerber bundle
│   ├── rng_rava_top_bom.csv      #   BOM
│   ├── rng_rava_top_cpl.csv      #   pick & place
│   └── CAMOutputs/               #   Gerber / drill / assembly
├── datasheets/                   # Component datasheets (license: vendors)
├── docs/                         # Assembly & inspection notes
├── images/                       # Figures used by this README
├── TRNG-BLOCK-GUIDE.txt          # Block-diagram design notes
├── RAVA_An_Open_Hardware_*.pdf   # Upstream reference paper
├── LICENSE.md                    # CC BY-SA 4.0
└── README.md
```

## Design status

| Area | Status |
|---|---|
| Schematic | Complete, ERC clean |
| Footprints assigned | Yes |
| 3D models | Assigned on all connectors and ICs |
| PCB placement | 68/68 placed, single border I/O |
| Clearances | ≥ 1.00 mm pad-to-pad, ≥ 2.00 mm to board edge |
| Routing / copper pour | **Not started** |
| DFM / IPC review | Placement stage only |

## License

This project is licensed under
[CC BY-SA 4.0](http://creativecommons.org/licenses/by-sa/4.0/).
You are free to share and adapt it, including commercially, provided you
give appropriate credit and distribute derivatives under the same license.

## Contact / upstream

- Upstream project: <https://github.com/gabrielguerrer/rava8_rng>
- Upstream firmware: <https://github.com/gabrielguerrer/rava8_rng_firmware>
- Upstream driver: <https://github.com/gabrielguerrer/rava_driver_py>
