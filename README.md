<p align="center"><img src="images/banner.png" alt="Compact 3-element Yagi-Uda antenna at 2.05 GHz" width="100%"></p>

# Compact 3-Element Yagi-Uda Antenna · 2.05 GHz

**Design, full-wave simulation (ANSYS HFSS 15) and build documentation**
by **Eng. Hussein Al-Saadi**

A three-element copper-wire Yagi-Uda antenna (reflector, driven dipole, one director) that matches a 50 Ω coaxial feed **directly**, without a matching network, while keeping the boom only 0.375 λ long.

---

## Key results (HFSS simulation)

| Parameter | Value |
|---|---|
| Design frequency | 2.05 GHz (resonance ≈ 2.04 GHz) |
| S11 at 2.05 GHz / minimum | ≈ −27 dB / ≈ −30 dB |
| −10 dB bandwidth | ≈ 1.89 – 2.14 GHz (≈ 250 MHz, ≈ 12 %) |
| Minimum VSWR | ≈ 1.07 (VSWR < 2 over the band) |
| Input impedance at 2.05 GHz | ≈ 47 + j3 Ω |
| Peak gain | 7.75 dBi (7.5 – 8.3 dBi in band) |
| Radiation efficiency | ≈ 100 % (copper wires) |
| Total efficiency in band | > 90 % |
| Polarization | Linear; cross-pol > 60 dB below co-pol |
| Size | 54.8 mm × 72.4 mm (0.375 λ × 0.495 λ) |

> These figures come from simulation of an ideal wire model. The boom, connector and balun were not part of the model, so a built antenna may need small tuning (see the build catalogue).

---

## Design

<p align="center"><img src="images/design/geometry_and_feed.png" width="85%" alt="Antenna geometry and feed region"></p>

The starting point was the 0.4 λ-boom design of NBS Technical Note 688 (Viezbicke, 1976). That design is optimized for maximum gain, so its input resistance is far below 50 Ω. The geometry was moved in favour of matching:

- reflector lengthened to **0.495 λ** and moved to **0.225 λ**
- director shortened to **0.395 λ** and moved closer, to **0.150 λ**
- driven dipole kept at **0.460 λ** to cancel the input reactance

| Element | × λ | mm @ 2.05 GHz |
|---|---|---|
| Reflector length | 0.495 | 72.39 |
| Driven dipole length | 0.460 | 67.27 |
| Director length | 0.395 | 57.76 |
| Reflector → driven spacing | 0.225 | 32.90 |
| Driven → director spacing | 0.150 | 21.94 |
| Wire radius / feed gap | — | 1.00 / 1.00 |

Every dimension is an HFSS variable written in terms of λ, so the whole model rescales by changing `f0` only. See [`design/hfss_variables.txt`](design/hfss_variables.txt) and [`design/dimensions_2p05GHz.csv`](design/dimensions_2p05GHz.csv).

---

## Results

| | |
|---|---|
| <img src="images/results/s11.png" alt="S11"><br>**S11** — below −10 dB from 1.89 to 2.14 GHz | <img src="images/results/vswr.png" alt="VSWR"><br>**VSWR** — minimum ≈ 1.07 |
| <img src="images/results/input_impedance.png" alt="Input impedance"><br>**Input impedance** — ≈ 47 Ω, reactance crosses zero at ≈ 2.04 GHz | <img src="images/results/gain_vs_freq.png" alt="Gain"><br>**Gain vs frequency** — main-beam direction (θ = 90°, φ = 0°) |
| <img src="images/results/total_efficiency.png" alt="Total efficiency"><br>**Total efficiency** (radiated / incident power) | <img src="images/results/radiation_efficiency.png" alt="Radiation efficiency"><br>**Radiation efficiency** — ≈ 100 %; values just above 1 are solver tolerance (±0.5 %) |
| <img src="images/results/pattern_3d.png" alt="3D pattern"><br>**3D gain pattern** (dB) — main lobe toward the director (+x) | <img src="images/results/polarization.png" alt="Polarization"><br>**Polarization** — co-pol (Gain θ) vs cross-pol (Gain φ) |

---

## HFSS model in brief

1. Driven Modal solution, units in mm, variables as in `design/hfss_variables.txt`.
2. Four copper cylinders along Z: reflector, two halves of the driven dipole, director.
3. A 2 mm × 1 mm sheet in the XZ plane fills the 1 mm gap → **50 Ω lumped port**, integration line from the lower arm to the upper arm.
4. Vacuum air box with 0.3 λ clearance on every side → **Radiation** boundary.
5. Adaptive solution at 2.05 GHz (max 20 passes, ΔS = 0.02) and a **Fast** sweep 1.8 – 2.3 GHz, 5 MHz step, fields saved.
6. Infinite sphere, 2° steps, for patterns, gain and efficiency.

Screenshots of every dialog with its values are in [`images/hfss-setup/`](images/hfss-setup/).

---

## Build catalogue (Arabic)

[`docs/Yagi-Uda-Build-Catalogue-AR.pdf`](docs/Yagi-Uda-Build-Catalogue-AR.pdf) — a 12-page illustrated guide for building the antenna: working principle, dimensioned drawings, bill of materials, cutting and drilling, feed soldering with a λ/4 sleeve balun, VNA testing and trimming, annotated simulation results, the 16 HFSS setup screens, and a troubleshooting table.

---

## Repository structure

```
design/        HFSS variables and the dimension table
docs/          build catalogue (PDF, Arabic)
images/
  design/      geometry and feed-region drawings
  results/     HFSS result plots
  hfss-setup/  annotated setup screenshots, in build order
```

---

## References

- H. Yagi, "Beam transmission of ultra short waves," *Proc. IRE*, vol. 16, no. 6, pp. 715–740, 1928.
- C. A. Balanis, *Antenna Theory: Analysis and Design*, 4th ed., Wiley, 2016.
- P. P. Viezbicke, "Yagi antenna design," NBS Technical Note 688, 1976.

---

## License

© 2026 Hussein Al-Saadi. **All rights reserved.** This repository is shared for viewing and portfolio purposes only; no part of it may be copied, modified or reused without written permission. See [LICENSE](LICENSE).
