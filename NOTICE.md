# NOTICE — provenance and licensing

## What this repository is

ZENER_TRNG is a derivative work built on the open-hardware
[RAVA8 RNG](https://github.com/gabrielguerrer/rava8_rng) by Gabriel Guerrero.
The upstream project is released under **Creative Commons
Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**.

The `LICENSE` file in this repository is the **MIT** license, applied to the
work created in this repository.

## Read this before redistributing

A derivative of a CC BY-SA 4.0 work **cannot be relicensed under MIT** unless
the original copyright holder grants permission. CC BY-SA 4.0 section 3(b)
requires that adaptations carry the same license (ShareAlike).

So, strictly speaking:

- The **RAVA8-derived portions** of this design (the Zener-avalanche entropy
  front-end architecture, borrowed from RAVA8) remain **CC BY-SA 4.0**.
- The **new work** in this repository — the boost converter, 2.5 V reference,
  the two-page re-layout, the PCB routing, the fabrication package and the
  documentation — is **MIT**.
- If you intend to publish the whole thing under MIT, you need permission from
  Gabriel Guerrero, or you need to replace every RAVA8-derived element with an
  original design.

Practical options:

1. **Keep CC BY-SA 4.0** for the project (safest, no permission needed).
2. **Ask the upstream author** for relicensing permission.
3. **Replace the derived elements** with original work, then MIT is clean.

This `NOTICE.md` travels with the code. Removing it would remove the only
record of the upstream provenance.
