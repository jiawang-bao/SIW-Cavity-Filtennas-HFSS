# Filtenna-Oriented Mode Control and Resonance Fusion in Square SIW Cavities for 5G Millimeter-Wave Applications

[All projects](README.md) · [Download the HFSS project](https://github.com/jiawang-bao/SIW-Cavity-Filtennas-HFSS/raw/refs/heads/main/rectangle.aedt) · [View the project file](rectangle.aedt) · [Read the paper](https://doi.org/10.1109/LAWP.2025.3604063)

Open **`rectangle_array`** in [rectangle.aedt](rectangle.aedt) for the **1 × 8 linear array** studied in Fig. 9. Eight square substrate-integrated waveguide (SIW) cavities share via walls on a 49 × 7 mm board. Each cavity has its own coaxial feed and a rectangular radiating slot.

![Exploded view of the eight-port array with a slotted copper lid, shared via walls, shorting posts and coaxial feeds. The inset shows the dimensions of one cavity.](rectangle-array.svg)

The central shorting post shifts the TE<sub>110</sub> resonance toward the TE<sub>210</sub> resonance. The offset slot couples to both modes, so the cavity provides a bandpass response and radiates through the same aperture. The array uses a 1 mm Rogers RO4003 substrate with 35 µm copper on each face.

The drawing follows the HFSS geometry. The layers are separated for clarity, the connectors are simplified, and blue identifies the copper feed posts.

## Choose a design

[rectangle.aedt](rectangle.aedt) contains 16 HFSS designs saved in Ansys Electronics Desktop 2023 R1. These three are the starting points for the rectangular-slot models.

| Design name in HFSS | Geometry | Adaptive frequency | Discrete sweep |
| --- | --- | --- | --- |
| `rectangle_array` | 1 × 8 array, 6 mm pitch | 30 GHz | 20–36 GHz, 150 points |
| `rectangle` | 7 × 7 mm single element | 26 GHz | 22–36 GHz, 150 points |
| `rectagle3` | 1 × 10 array, 6 mm pitch | 30 GHz | Single-frequency solution only |

The single element has a shorting-post radius of 0.53 mm. In the eight-element array it is 0.55 mm. Both use a 4.0 × 0.6 mm slot.

The two-port `step24` in this file has aligned slots. For the dual-polarized antenna with orthogonal slots, open [`1111.aedt` → `ok`](nested-radiators.md).

## Inspect the 30 GHz scan

1. Open `rectangle_array`, run the validation check and solve `Setup5`. For frequency-dependent results, also run `Sweep`. The project includes report definitions. Generate the solution data locally.
2. In **Edit Sources**, inspect the eight 1 W excitations. Port 1 has zero phase. Each successive port adds the postprocessing variable `th`, so port 8 has phase `7*th`. The saved value of `th` is **145°**. This is the phase increment between ports. Set `th` to **0°** for an in-phase broadside reference.
3. Open **Realized Gain Plot 9** for the 30 GHz pattern. To create the cut manually, select `Setup5 : LastAdaptive` and `Infinite Sphere1`, then plot `dB(RealizedGainTotal)` against `Theta` at `Phi = 90°`. In this project, ports 1 through 8 run along the negative y-axis.
4. Open **S Parameter Plot 1** to compare S₁₁ with the active reflection coefficients at ports 1–4. **Realized Gain Plot 1** shows the frequency response in a fixed direction (θ = 30°, φ = 90°).

The paper reports a simulated broadside gain of **13.4 dBi** at 30 GHz and less than **2.2 dB** scan loss at ±45° for the eight-element array. These values are reference results from the paper. No new HFSS solve was run for this repository.

## Additional 1 × 10 array

![Plan view of the ten-element array on a 61 × 7 mm board, showing the positions of the slots, internal via walls, central posts and feeds.](ten-port-array.svg)

The separate `rectagle3` design uses a 61 × 7 mm board with 3.8 × 0.55 mm slots. Its ten feeds lie along the x-axis and use a symmetric, nonuniform excitation. The drawing overlays the internal conductors on the top view. The design name preserves the spelling in the project.

## Citation

Jiawang Li and Yu Yan Cao, “Filtenna-Oriented Mode Control and Resonance Fusion in Square SIW Cavities for 5G Millimeter-Wave Applications,” *IEEE Antennas and Wireless Propagation Letters*, vol. 24, no. 11, pp. 4167–4171, Nov. 2025. [doi:10.1109/LAWP.2025.3604063](https://doi.org/10.1109/LAWP.2025.3604063)
