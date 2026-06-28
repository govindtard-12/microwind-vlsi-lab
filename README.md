# VLSI CMOS Layout Designs — Microwind

A set of CMOS layout designs created in **Microwind 3.1**, progressing from basic logic gates to a memory cell. Built as part of VLSI / IC design coursework.

## Tool

- **Software:** [Microwind 3.1](http://www.microwind.org/) — student-edition layout/SPICE simulation tool for CMOS IC design
- **File format:** `.MSK` (Microwind native mask/layout format — plain text, opens directly in Microwind)

> To view or simulate any file here, open it in Microwind via **File → Open**. GitHub will only show the raw text, not the rendered layout (see note at the bottom).

## Layer Legend

| Code | Layer |
|------|-------|
| `NW` | N-Well (PMOS body) |
| `DN` | N+ Diffusion (NMOS source/drain) |
| `DP` | P+ Diffusion (PMOS source/drain) |
| `PO` | Polysilicon (transistor gate) |
| `ME` | Metal (interconnect) |
| `CO` | Contact (metal–diffusion / metal–poly via) |

## Circuits

| File | Circuit | I/O | Notes |
|------|---------|-----|-------|
| `inverter.MSK` | Inverter (NOT) | `Vin → Vout` | 2T — base building block for everything below |
| `nand.MSK` | 2-input NAND | `A, B → Y` | 4T static CMOS |
| `nor.MSK` | 2-input NOR | `A, B → Y` | 4T static CMOS |
| `and.MSK` | 2-input AND | `A, B → Y` | NAND + Inverter, 6T |
| `or.MSK` | 2-input OR | `A, B → Y` | NOR + Inverter, 6T |
| `TG.MSK` | Transmission Gate | `A → B`, control `C / C'` | Inverter generates `C'` from `C`, feeds a single TG (pass transistor pair) |
| `MUX_2to1.MSK` | 2:1 MUX (static CMOS) | `A, B, S, S' → Y` | Conventional AOI-based mux — larger transistor count |
| `TG_MUX_2to1.MSK` | 2:1 MUX (transmission-gate) | `A, B, S, S' → Y` | Same function as above, built from 2 TGs instead — far fewer transistors, good comparison pair with `MUX_2to1.MSK` |
| `Half_Adder.MSK` | Half Adder (main) | `A, B (+ A', B') → Sum, Carry` | Full static CMOS implementation using true + complemented inputs |
| `Half_Adder2.MSK` | Half Adder (alt.) | `A, B, S/S' → Y` | Compact transmission-gate based variant — same TG-mux structure reused to generate the Sum path |
| `6T_SRAM.MSK` | 6T SRAM Cell | `WL, Bit, Bit' ↔ A, B` | Classic cross-coupled inverter pair + 2 access transistors |

## Suggested repo structure

```
vlsi-cmos-layouts/
├── README.md
├── gates/
│   ├── inverter.MSK
│   ├── nand.MSK
│   ├── nor.MSK
│   ├── and.MSK
│   └── or.MSK
├── combinational/
│   ├── TG.MSK
│   ├── MUX_2to1.MSK
│   ├── TG_MUX_2to1.MSK
│   ├── Half_Adder.MSK
│   └── Half_Adder2.MSK
└── memory/
    └── 6T_SRAM.MSK
```
*(Flat structure works fine too — folders just make it easier to navigate as the repo grows.)*

## Note on previewing layouts

`.MSK` is a Microwind-specific format, so GitHub will render it as plain text, not as a layout image. For a better portfolio presentation, export a screenshot/PNG of each layout from Microwind (**File → Export → Image**) and drop them in an `images/` folder, linking them next to each entry above.

## Author

**Govind Tard** — B.Tech ECE, Central University of Rajasthan (CURAJ)
