# Single-Layer Dual-Polarized Millimeter Wave Slot Antenna Using Nested Radiators Under Four Resonance Modes

[All projects](README.md) · [Download 1111.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/1111.aedt) · [View the project file](1111.aedt) · [Read the paper](https://doi.org/10.1002/mop.70132)

Open **`1111.aedt` → `ok`** in Ansys Electronics Desktop. Choose the lowercase name **without a number**. This two-port design matches the board dimensions, RF-35 substrate, slot widths and feed locations in Fig. 4 of the paper.

![Exploded and top views of the 17 mm board. Port 1 sits to the right of the center and feeds the outer cavity. Port 2 sits below the center and feeds the inner cavity.](dual-polarized-setup.svg)

The top view uses the HFSS coordinate system. Rotate it **180°** to match Fig. 4. The port numbers stay the same. The drawing shows the buried vias and posts through the copper. The exploded view separates the layers and simplifies the SMPM connectors.

## Ports and resonances

Each feed excites two modes in its own cavity. The two curved slots are perpendicular, with each slot opposite its feed.

| HFSS port | Cavity and polarization | Feed center (x, y) in mm | Modes near 27 and 29 GHz | Measured −10 dB band |
| --- | --- | --- | --- | --- |
| 1 · `Circle1_1` | Outer annular · horizontal | (+6.15, 0) | TM<sub>410</sub> and TM<sub>510</sub> | 26.26–29.56 GHz |
| 2 · `Circle1` | Inner circular · vertical | (0, −1.15) | TM<sub>010</sub> and TM<sub>110</sub> | 26.09–29.17 GHz |

The measured bands overlap from **26.26 to 29.17 GHz**. The paper reports an average gain of **5.1 dBi** and isolation above **20 dB** in the passband. These values come from the published prototype. No new HFSS solve was performed for this guide.

## Inspect both polarizations

1. Open a working copy of `1111.aedt` in AEDT 2023 R1 or a compatible version. Select **`ok`** under Project Manager. Check the two wave ports and the `Rad1` radiation boundary, then validate the design.
2. Solve **`Setup5`** at 26 GHz and run **`Sweep`**. The discrete sweep saves fields at 50 equally spaced frequencies from 26 to 30 GHz. For Figs. 5, 8 and 9, add a separate discrete sweep with field saving at **27 and 29 GHz**. The original grid skips both exact frequencies.
3. For Fig. 7, plot `dB(S(1,1))` and `dB(S(2,2))` for reflection and `dB(S(2,1))` for port coupling.
4. For field and radiation plots, use **Edit Sources** to select one port at a time. The saved excitation is **1 W on port 1 and 0 W on port 2**. Swap the powers to inspect port 2. Keep the phases at 0°. Use `Infinite Sphere1` for the φ = 0° and 90° cuts.

## Geometry in `ok`

| Feature | Saved dimensions |
| --- | --- |
| Board and stack | 17 × 17 mm, 1 mm Taconic RF-35 (εᵣ = 3.5, tan δ = 0.0018), 35 µm copper on each face |
| Inner and outer fences | 30 vias at a radius of 4.0 mm and 36 vias at 8.2 mm. Each via is 0.40 mm in diameter. |
| Center post | 1.14 mm diameter |
| Inner slot | Radii 1.50 and 2.25 mm, width 0.75 mm, trimmed at y = +0.75 mm |
| Outer slot | Radii 4.80 and 6.80 mm, width 2.00 mm, trimmed at x = −4.50 mm |

The slot widths are `rb − ra` and `rb1 − ra1`. The variables `w1` and `w2` control the straight cuts in HFSS. Their names differ in meaning from the width labels in Fig. 4.

## Other designs in 1111.aedt

The file contains **13 designs**. Use `ok1` through `ok5` to inspect other two-port variants. The eigenmode designs `ok6` and `ok7` have no wave ports. The remaining designs are `ok8`, `step27`, `step28`, `FILTER` and `FILTER1`.

## Two-port designs in the collection

For comparison, [the earlier drawing](nested-radiators.svg) shows Fig. 4 alongside `rectangle.aedt` → `step24`. That 19 mm design has aligned slots and reverses the port numbers. The previews below come from the other project files. Use **`1111.aedt` → `ok`** for the dual-polarized antenna above.

| [rectangle.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/rectangle.aedt) · `step24` | [loop.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/loop.aedt) · `step24` | [loop.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/loop.aedt) · `step25` |
| :---: | :---: | :---: |
| ![Two circular via fences with a center post and two aligned slots.](rectangle-step24.jpg) | ![Three concentric via fences with slots offset by a quarter turn.](loop-step24.jpg) | ![Three concentric via fences with slots on opposite sides.](loop-step25.jpg) |
| 19 × 19 mm · Two via fences | 33 × 33 mm · Three via fences | 30 × 30 mm · Three via fences |

## Citation

Li Jiawang, Lei Xiang, Yitong Shi, and Huimin Liu, “Single-Layer Dual-Polarized Millimeter Wave Slot Antenna Using Nested Radiators Under Four Resonance Modes,” *Microwave and Optical Technology Letters*, vol. 67, no. 2, e70132, 2025. [doi:10.1002/mop.70132](https://doi.org/10.1002/mop.70132)
