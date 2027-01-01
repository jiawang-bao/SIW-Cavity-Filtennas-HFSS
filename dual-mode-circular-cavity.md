# Single-Layer Millimeter-Wave Filtenna With Quasi-Elliptic Gain Response Under Dual-Mode Resonance

[All three projects](README.md) · [Download the HFSS project](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/filtenna_hfss2020.aedt) · [View filtenna_hfss2020.aedt](filtenna_hfss2020.aedt) · [Read the paper](https://doi.org/10.1109/LAWP.2024.3408044)

Open **`filtenna`** for the final antenna in Fig. 2(d). A ring of 38 copper vias forms a circular substrate-integrated waveguide (SIW) cavity on an **11 × 11 mm** board. The feed excites two cavity modes, TM<sub>210</sub> and TM<sub>020</sub>, which radiate through the same curved slot. A smaller post opposite the slot improves rejection below the passband.

![Exploded and top views of the single-layer SIW filtenna. The blue feed post and teal tuning post lie inside the circular via fence.](circular-siw-filtenna.svg)

The top view follows the orientation of Fig. 1. In HFSS coordinates, the slot lies on the **+x** side, the feed post is at **(0, −1.7) mm** and the tuning post is at **(−4.1, 0) mm**. The exploded view separates the layers and simplifies the SMPM connector.

## How the slot and tuning post shape the response

![Four stages of the design from a rectangular slot to the curved slot with a tuning post. The feed stays in the same position throughout.](slot-evolution.svg)

The drawings illustrate the four stages in Fig. 2. The project contains one design, **Ant. IV**.

- **Ant. I** uses a rectangular slot opposite the feed.
- **Ant. II** curves the slot to lower the TM<sub>020</sub> resonance and bring the two passband resonances closer together.
- **Ant. III** rotates the slot by 90° to reduce radiation from the unwanted TM<sub>110</sub> mode.
- **Ant. IV** adds the tuning post to sharpen the lower band edge.

## Run the HFSS model

The file header identifies **Ansys Electronics Desktop 2023 R1**. The design uses HFSS Modal Network with a single wave port. The project includes report definitions. Generate the solutions locally.

1. Validate `filtenna`, solve **`Setup5`** at **26 GHz**, then run the discrete **`Sweep`** from **20 to 34 GHz**. It saves fields at 150 frequencies.
2. Open **S Parameter Plot 1** for `dB(S(1,1))`, **Realized Gain Plot 1** for broadside realized gain and **Antenna Params Plot 1** for radiation efficiency.
3. To compare with Fig. 9, add a separate discrete sweep at exactly **27 and 28 GHz** and save the fields. The saved **Realized Gain Plot 10** and **11** use approximately 27.047 and 28.081 GHz. For the new cuts, select `Infinite Sphere1`, set φ to 0° and 90°, and normalize the polarization patterns consistently with Fig. 9.

### Geometry and material notes

| Feature | Saved model |
| --- | --- |
| Substrate and copper | 1.0 mm RO4003 with 35 µm copper on each face |
| Via fence | 38 vias of radius 0.25 mm on a 5.0 mm radius |
| Curved slot | Inner radius `ra` = 3.0 mm, outer radius `rb` = 3.6 mm, straight cut at x = 2.5 mm |
| Feed and tuning posts | Radii of 0.40 and 0.20 mm, respectively |

The slot width *w*₁ in Fig. 1 is **`rb − ra` = 0.60 mm**. The HFSS variable `w1` is the 5 mm width of the box used to trim the annulus. Its half-width sets the straight cut.

The project and paper both specify εᵣ = 3.55. The project uses a loss tangent of **0.0027** for RO4003, while Section II-A gives **0.004 at 10 GHz**. Check this value when comparing gain and efficiency.

## Published results

| −10 dB impedance band | Frequency range | Fractional bandwidth |
| --- | ---: | ---: |
| Simulated | 26.13–28.54 GHz | 8.9% |
| Measured | 26.58–28.86 GHz | 8.2% |

The paper reports an average in-band gain of about **4.7 dBi** and sideband rejection above **25 dB** on the lower side and **14 dB** on the upper side. These results come from the paper. No new HFSS simulation was run for this repository.

## Citation

Jiawang Li, Lei Xiang, Yitong Shi, Xin Yu Wu, and Wei Hong, “Single-Layer Millimeter-Wave Filtenna With Quasi-Elliptic Gain Response Under Dual-Mode Resonance,” *IEEE Antennas and Wireless Propagation Letters*, vol. 23, no. 9, pp. 2797–2801, Sept. 2024. [doi:10.1109/LAWP.2024.3408044](https://doi.org/10.1109/LAWP.2024.3408044)
