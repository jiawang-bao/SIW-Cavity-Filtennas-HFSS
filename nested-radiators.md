# Single-Layer Dual-Polarized Millimeter Wave Slot Antenna Using Nested Radiators Under Four Resonance Modes

[All projects](README.md) · [Download rectangle.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/rectangle.aedt) · [Read the paper](https://doi.org/10.1002/mop.70132)

Open **`rectangle.aedt` → `step24`** to inspect the two concentric via fences, the central post and the two curved slots. This is the closest geometry among the 30 designs in the collection. **None of the saved designs matches Fig. 4 exactly.** The published antenna uses orthogonal slots for dual polarization. Both slots in this HFSS design face the same side of the board.

![Top views at the same scale. The published 17 mm board has orthogonal slots. The 19 mm board in step24 has both slots on the same side.](nested-radiators.svg)

The two views use a common scale. The left drawing follows Fig. 4, with unlabelled arc radii estimated from the figure. The right drawing uses the saved HFSS dimensions. Both show the internal vias and feed posts through the top copper.

## Match the ports by cavity

The paper and `step24` number the ports in opposite order. Use the cavity to identify the feed when comparing field plots.

| Cavity | Paper, Figs. 4–5 | HFSS, `rectangle.aedt` → `step24` | Modes in the paper | Measured −10 dB band |
| --- | --- | --- | --- | --- |
| Outer annular | Port 1, horizontal polarization | Port 2 at (0, −5.1) mm | TM<sub>410</sub> and TM<sub>510</sub> | 26.26–29.56 GHz |
| Inner circular | Port 2, vertical polarization | Port 1 at (0, −1.1) mm | TM<sub>010</sub> and TM<sub>110</sub> | 26.09–29.17 GHz |

The measured bands overlap from **26.26 to 29.17 GHz**. The paper reports an average gain of **5.1 dBi** and isolation above **20 dB** in the passband. These values describe the published prototype. No new HFSS simulation was run for this guide.

## Compare the saved geometry with Fig. 4

| Feature | Published antenna | `rectangle.aedt` → `step24` |
| --- | --- | --- |
| Board | 17 × 17 mm | 19 × 19 mm |
| Substrate | 1 mm RF-35 | 1 mm Rogers RO4003 |
| Via fence radii, inner / outer | 4.0 / 8.2 mm | 3.5 / 9.0 mm |
| Center post diameter | 1.14 mm | 1.10 mm |
| Slot widths, inner / outer | 0.75 / 2.00 mm | 0.75 / 1.00 mm |
| Slot orientation | Inner slot below the center, outer slot to the right | Both slots on the +y side |

To inspect the saved design in Ansys Electronics Desktop, expand `step24` in the Project Manager. Under **Excitations**, select ports `1` and `2` to locate the two feeds. For a frequency sweep covering both published bands, validate and solve `Setup5` and its discrete `Sweep` (20–36 GHz, 150 points). A direct comparison with the prototype would require changing the geometry and material as well as matching the port labels.

## Two-port designs in the collection

These are the original previews stored in the HFSS files. Two projects use the name `step24` for different layouts.

| [rectangle.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/rectangle.aedt) · `step24` | [loop.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/loop.aedt) · `step24` | [loop.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/loop.aedt) · `step25` |
| :---: | :---: | :---: |
| ![Two circular via fences with a center post and two aligned slots.](rectangle-step24.jpg) | ![Three concentric via fences with slots offset by a quarter turn.](loop-step24.jpg) | ![Three concentric via fences with slots on opposite sides.](loop-step25.jpg) |
| 19 × 19 mm · Two via fences | 33 × 33 mm · Three via fences | 30 × 30 mm · Three via fences |

The third project, [filtenna_hfss2020.aedt](dual-mode-circular-cavity.md), contains one single-port design.

## Citation

Li Jiawang, Lei Xiang, Yitong Shi, and Huimin Liu, “Single-Layer Dual-Polarized Millimeter Wave Slot Antenna Using Nested Radiators Under Four Resonance Modes,” *Microwave and Optical Technology Letters*, vol. 67, no. 2, e70132, 2025. [doi:10.1002/mop.70132](https://doi.org/10.1002/mop.70132)
