# SIW Cavity Filtennas

Three Ansys HFSS projects show how a substrate-integrated waveguide (SIW) cavity can filter and radiate through the same slot. Compare four resonances in an annular cavity, two resonances in a circular cavity, and a row of eight square cavities with independent feeds.

[Download all three projects and guides](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/archive/refs/heads/main.zip)

| Project guide | HFSS file | Open this design first | Paper |
| --- | --- | --- | --- |
| [Annular cavity](annular-cavity.md) | [loop.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/loop.aedt) | `step27` | [AWPL 2025](https://doi.org/10.1109/LAWP.2025.3563353) |
| [Dual-mode circular cavity](dual-mode-circular-cavity.md) | [filtenna_hfss2020.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/filtenna_hfss2020.aedt) | `filtenna` | [AWPL 2024](https://doi.org/10.1109/LAWP.2024.3408044) |
| [Square cavity and array](square-cavity-array.md) | [rectangle.aedt](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/rectangle.aedt) | `rectangle_array` or `rectangle` | [AWPL 2025](https://doi.org/10.1109/LAWP.2025.3604063) |

All three files have Ansys Electronics Desktop **2023 R1** headers. The projects contain 30 designs in total. Each guide identifies the relevant designs, reports and dimensions. Run the models locally to generate solution data. The performance figures below come from the papers.

## [Annular cavity · Four resonances](annular-cavity.md)

Two concentric via rings define the annular cavity. An offset feed excites four TM and quasi-TM modes that share a half-moon slot. The measured −10 dB impedance band spans **17.29–22.58 GHz**. In `step27`, the single port is named `2`, so the input reflection appears as `S(2,2)`.

[![Exploded and top views of the annular cavity with two concentric via fences and an offset feed.](annular-filtenna.svg)](annular-cavity.md)

## [Circular cavity · Quasi-elliptic gain response](dual-mode-circular-cavity.md)

A curved slot couples to two cavity modes. A tuning post opposite the slot improves rejection below the passband. The measured −10 dB impedance band spans **26.58–28.86 GHz**. The project guide shows the four stages of the slot design.

[![Exploded and top views of the circular cavity with a feed post and a separate tuning post.](circular-siw-filtenna.svg)](dual-mode-circular-cavity.md)

## [Square cavities · Single element and linear arrays](square-cavity-array.md)

Open `rectangle` for one element or `rectangle_array` for the **1 × 8 array**. The paper reports a simulated broadside gain of **13.4 dBi at 30 GHz**. Set the inter-port phase increment `th` to **0°** for the broadside reference. The saved value is 145°.

[![Eight square cavities with shared via walls, rectangular slots and individual coaxial feeds.](rectangle-array.svg)](square-cavity-array.md)

## Source revisions

The HFSS files and six figures match the original commits below. Each guide links to the files in this collection.

- [Flat-Gain, Single-Layer Annular Cavity Filtenna Based on TM and Quasi-TM Modes](https://github.com/jiawang-bao/Flat-Gain-Single-Layer-Annular-Cavity-Filtenna-Based-on-TM-and-Quasi-TM-Modes/commit/bb881be0056a275df94d6092b5728761a667a066)
- [Single-Layer Millimeter-Wave Filtenna With Quasi-Elliptic Gain Response Under Dual-Mode Resonance](https://github.com/jiawang-bao/Single-Layer-Millimeter-Wave-Filtenna-With-Quasi-Elliptic-Gain-Response-Under-Dual-Mode-Resonance/commit/00128d84eef7ac805d873bb626ead6c3f807a0fc)
- [Filtenna-Oriented Mode Control and Resonance Fusion in Square SIW Cavities for 5G Millimeter-Wave Applications](https://github.com/jiawang-bao/Filtenna-Oriented-Mode-Control-and-Resonance-Fusion-in-Square-SIW-Cavities-for-5G-mmWaveApplications/commit/525349f13038ca7894c6ab9fe4e5821c3d8a3cec)
