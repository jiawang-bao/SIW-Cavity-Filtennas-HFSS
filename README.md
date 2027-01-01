# SIW Cavity Filtennas and Dual-Polarized Slot Antennas

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC_BY--NC_4.0-E97826)](LICENSE.md) [![Citation guide](https://img.shields.io/badge/Citation-Papers-1674B8)](#publications)

For noncommercial use only. Please cite the [paper for each design you use](#publications).

Each of the **four papers** has its own Ansys HFSS project and illustrated guide. Three designs use annular, circular or square substrate-integrated waveguide (SIW) cavities for filtering. The fourth uses two nested cavities and orthogonal slots for dual polarization.

[Download all four projects, guides and drawings](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/archive/refs/heads/main.zip)

| Project guide | HFSS file | HFSS design | Paper |
| --- | --- | --- | --- |
| [Annular cavity](annular-cavity.md) | [loop.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/loop.aedt) | `step27` | [AWPL 2025](https://doi.org/10.1109/LAWP.2025.3563353) |
| [Dual-mode circular cavity](dual-mode-circular-cavity.md) | [filtenna_hfss2020.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/filtenna_hfss2020.aedt) | `filtenna` | [AWPL 2024](https://doi.org/10.1109/LAWP.2024.3408044) |
| [Square cavity and array](square-cavity-array.md) | [rectangle.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/rectangle.aedt) | `rectangle_array` or `rectangle` | [AWPL 2025](https://doi.org/10.1109/LAWP.2025.3604063) |
| [Dual-polarized nested radiators](nested-radiators.md) | [1111.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/1111.aedt) | `ok` | [MOTL 2025](https://doi.org/10.1002/mop.70132) |

The four projects contain **43 designs** saved in Ansys Electronics Desktop **2023 R1**. Start with the design names in the table. Run the models locally to generate solution data. The performance figures below come from the papers.

## [Annular cavity · Four resonances](annular-cavity.md)

Two concentric via rings define the annular cavity. An offset feed excites four TM and quasi-TM modes that share a half-moon slot. The measured −10 dB impedance band spans **17.29–22.58 GHz**. In `step27`, the single port is named `2`, so the input reflection appears as `S(2,2)`.

[![Exploded and top views of the annular cavity with two concentric via fences and an offset feed.](annular-filtenna.svg)](annular-cavity.md)

## [Circular cavity · Quasi-elliptic gain response](dual-mode-circular-cavity.md)

A curved slot couples to two cavity modes. A tuning post opposite the slot improves rejection below the passband. The measured −10 dB impedance band spans **26.58–28.86 GHz**. The project guide shows the four stages of the slot design.

[![Exploded and top views of the circular cavity with a feed post and a separate tuning post.](circular-siw-filtenna.svg)](dual-mode-circular-cavity.md)

## [Square cavities · Single element and linear arrays](square-cavity-array.md)

Open `rectangle` for one element or `rectangle_array` for the **1 × 8 array**. The paper reports a simulated broadside gain of **13.4 dBi at 30 GHz**. Set the inter-port phase increment `th` to **0°** for the broadside reference. The saved value is 145°.

[![Eight square cavities with shared via walls, rectangular slots and individual coaxial feeds.](rectangle-array.svg)](square-cavity-array.md)

## [Nested radiators · Dual polarization](nested-radiators.md)

Open **[1111.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/1111.aedt) → `ok`** for the **17 × 17 mm** antenna in [Fig. 4](https://doi.org/10.1002/mop.70132). Port 1 feeds the outer annular cavity and port 2 feeds the inner circular cavity. The measured −10 dB bands overlap from **26.26 to 29.17 GHz**. The [project guide](nested-radiators.md#inspect-both-polarizations) explains how to excite each port separately.

[![Exploded and top views of the dual-polarized RF-35 antenna with two orthogonal arc slots, two via fences and two SMPM feeds.](dual-polarized-setup.svg)](nested-radiators.md)

## Publications

Please cite the paper associated with each model, guide or drawing you use, including when you report simulation results. The [citation file](CITATION.cff) includes full author lists and publication details.

| Project or design | Corresponding paper |
| --- | --- |
| `loop.aedt` | [Flat-Gain, Single-Layer Annular Cavity Filtenna Based on TM and Quasi-TM Modes](https://doi.org/10.1109/LAWP.2025.3563353) |
| `filtenna_hfss2020.aedt` | [Single-Layer Millimeter-Wave Filtenna With Quasi-Elliptic Gain Response Under Dual-Mode Resonance](https://doi.org/10.1109/LAWP.2024.3408044) |
| `rectangle.aedt` · element and arrays | [Filtenna-Oriented Mode Control and Resonance Fusion in Square SIW Cavities for 5G Millimeter-Wave Applications](https://doi.org/10.1109/LAWP.2025.3604063) |
| `1111.aedt` | [Single-Layer Dual-Polarized Millimeter Wave Slot Antenna Using Nested Radiators Under Four Resonance Modes](https://doi.org/10.1002/mop.70132) |
