# Flat-Gain, Single-Layer Annular Cavity Filtenna Based on TM and Quasi-TM Modes

[All three projects](README.md) · [Download the HFSS project](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/loop.aedt) · [View loop.aedt](loop.aedt) · [Read the paper](https://doi.org/10.1109/LAWP.2025.3563353)

Start with **`step27`** in `loop.aedt`. This design uses the **5.1 mm feed offset** shown in Fig. 2 of the paper. Two concentric rings of copper vias form an annular substrate-integrated waveguide (SIW) cavity on a 19 mm circular board. An offset post excites the cavity, and a half-moon slot in the top copper radiates the signal.

![Exploded and top views of the annular filtenna. The blue feed post sits opposite the curved slot between two concentric via fences.](annular-filtenna.svg)

The top view follows the orientation of Fig. 2. In HFSS coordinates the feed is at **(0, −5.1) mm** and the slot lies on the **+y** side. The exploded view separates the layers and simplifies the SMPM connector.

## How the four modes share one slot

The inner via ring brings the TM<sub>110</sub> and TM<sub>210</sub> resonances closer together. The offset feed introduces two more resonances, quasi-TM<sub>110</sub> and quasi-TM<sub>210</sub>. All four modes couple the same feed to the same radiating slot through parallel paths.

![Two cavity cross sections show how the inner via ring reduces the mode spacing. Four branches link a common feed and slot at 17.00, 18.11, 20.25 and 21.45 GHz.](cavity-modes.svg)

The left panel compares the **unfed, unslotted cavities** in Fig. 1. The right panel gives the **field-plot frequencies of the complete filtenna** in Fig. 3. Both sets of values come from the paper.

## Run the HFSS project

The project header identifies Ansys Electronics Desktop **2023 R1**. The paper describes simulations in HFSS 2020 R1. The file contains 13 designs and their definitions. All are marked unsolved.

1. Open a local copy of `loop.aedt`, select `step27` and validate the design. Run `Setup6` at 17 GHz, then run `Sweep` from 13 to 26 GHz. The discrete sweep saves fields at 250 frequencies.
2. Open **S Parameter Plot 1** for the input reflection coefficient. The only wave port is named **`2`**, so HFSS reports **`dB(S(2,2))`** for the quantity labeled S₁₁ in Fig. 5.
3. Open **Realized Gain Plot 1** for total broadside realized gain. For the normalized patterns in Fig. 6, add discrete solutions with saved fields at **17.51, 18.36, 19.72 and 22.23 GHz**. Use **Realized Gain Plot 5** as a template for the φ = 0° and 90° cuts on `Infinite Sphere1`.

### Which design to open

| Design | What to inspect | Saved sweep or mode search |
| --- | --- | --- |
| `step27` | Input match, gain and radiation patterns | 13–26 GHz, 250 points |
| `step28` | Same antenna with an internal sheet, `Circle2`, for plotting the electric field | 13–26 GHz, 250 points |
| `step30` | Circular cavity with the outer via ring only | 15 eigenmodes from 6 GHz |
| `step31` | Annular cavity with both via rings | 15 eigenmodes from 5 GHz |
| `step29`, `step34` | Feed offset increased to 5.4 mm | 16–22 GHz, 100 points and 13–26 GHz, 60 points, respectively |
| `step24`, `step25` | Two-port variants | 14–23 GHz, 50 points each |

The [two-port design previews](nested-radiators.md#two-port-designs-in-the-collection) distinguish `step24` and `step25` in this file from `step24` in `rectangle.aedt`.

The project also retains `step32`, `step33`, `dual_beam`, `FILTER` and `FILTER1`. To compare the two eigenmode designs, run `Setup1` in each and identify the modes by their field distributions.

### Geometry and material notes

| Feature | Saved in `step27` | Paper |
| --- | --- | --- |
| Substrate | Rogers RO3003 | F4B |
| Dielectric properties | εᵣ = 3.0, tan δ = 0.0013 | Same nominal values |
| Core and copper | 1.0 mm core, 35 µm copper on each face | Same thicknesses |
| Via ring radii | 9.0 mm outer, 3.5 mm inner | Same radii in Fig. 2 |
| Slot | Inner radius `ra1` = 5.4 mm, outer radius `rb1` = 7.4 mm | Fig. 2 gives d₅ = 5.5 mm and width w₁ = 2.0 mm |

The structural drawing uses the saved model dimensions. The slot ends are cut at `y = w2 = 3.898 mm`.

## Published results

| −10 dB impedance band | Frequency range | Fractional bandwidth |
| --- | ---: | ---: |
| Simulated | 16.83–21.58 GHz | 24.73% |
| Measured | 17.29–22.58 GHz | 26.54% |

Section II-C reports the bandwidths above. Table II lists a **peak gain of 5.8 dBi**. No new HFSS solve was performed for this repository.

## Citation

Jiawang Li and Hanieh Aliakbari, “Flat-Gain, Single-Layer Annular Cavity Filtenna Based on TM and Quasi-TM Modes,” *IEEE Antennas and Wireless Propagation Letters*, vol. 24, no. 11, pp. 4172–4176, Nov. 2025. [doi:10.1109/LAWP.2025.3563353](https://doi.org/10.1109/LAWP.2025.3563353)
