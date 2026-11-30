# Quantum-Acoustic Solitons at 323 K

Simulation notebooks, visualization scripts, and quantum-chemical benchmark datasets accompanying the manuscript:

> **A bipartite quantum-acoustic architecture stabilizes multi-exciton solitons at 323 K**  
> **Authors:** Doris Loh, Annia Galano, and Russel J. Reiter  
> **Preprint (ChemRxiv):** [10.26434/chemrxiv.15009884/v5](https://doi.org/10.26434/chemrxiv.15009884/v5)

---

## Overview

This repository provides reproducible code and benchmark datasets supporting the bipartite quantum-acoustic stabilization framework at *T* = 323 K:

1. **Quantum-Chemical Parameterization (323.15 K):** DFT/SMD dipole moments, oriented external electric field (OEEF) scans up to 7.71 V/nm, explicit 1:1 H<sub>2</sub>O hydrogen-bond thermochemistry (`PBE1PBE` and `SOGGA11X` with `aug-cc-pVDZ`/`aug-cc-pVTZ`), vertical SMD log *P*<sub>vert</sub> partitioning, `M05-2X/6-311++G(d,p)` IEF-PCM QM-ORSA radical-scavenging kinetics (298.15 K), and ωB97XD/Def2TZVP NBO halogen-bond charge-transfer benchmarks (*r*<sub>I···O</sub> = 2.8–3.0 Å).
2. **Exact Spectral Quadrature & *M* = 3 Open-Quantum-System Dynamics:** Numerical quadrature of the viscoelastic-filtered bath spectral density (*γ*(*φ*, *T*)) and 136 × 136 composite exciton–phonon (*H*<sub>ex</sub><sup>(34)</sup> ⊗ *H*<sub>ph</sub><sup>(4)</sup>) Lindblad master equation trajectories for both biological α-helical and synthetic Click/FEx 3<sub>10</sub>-helical waveguides.
3. **Parameter Robustness & Spatial Localization:** Multidimensional phase diagrams of three-exciton coherence half-lives *τ*<sub>c</sub>(*φ*, *T*), vibrational Stark–polaron trap depths versus effective linactant dipole moment, and central defect dimer pinning fidelity (*P*<sub>15</sub> + *P*<sub>16</sub>, IPR).

---

## Repository Contents & Manuscript Mapping

*Note: Original notebook filenames are retained for Git history continuity; the table below maps each file directly to the corresponding figures and tables in the manuscript.*

| File | Manuscript Target | Description |
| :--- | :--- | :--- |
| `Figure1_DFT_SMD_Benchmarks.ipynb` | **Figure 1** (Sec. II.D) | Generates vector `Figure1.pdf` and 600 DPI `Figure1.png`: melatonin OEEF dipole/energy curves, 1:1 H<sub>2</sub>O H-bond enthalpies (melatonin vs. luzindole), vertical SMD log *P*<sub>vert</sub>, and NBO halogen-bond *E*<sup>(2)</sup> inset. |
| `Figure2_QuTiP_Soliton_Dynamics.ipynb` | **Figure 2** (Sec. III.B) | Generates vector `Figure2.pdf` and 600 DPI `Figure2.png`: electrostrictive pinning profile, *M* = 3 dimer spectrum, exact filtered spectral quadrature *γ*(*φ*, 323 K), and 136 × 136 QuTiP Lindblad master equation dynamics (*τ*<sub>c</sub> = 42.6 fs α-helix; 42.5 fs 3<sub>10</sub>-helix). |
| `Figure3_Parameter_Space_Robustness.ipynb` | **Figure 3** (Sec. III.B) | Generates vector `Figure3.pdf` and 600 DPI `Figure3.png`: 2D (*φ*, *T*) coherence phase diagram, single-quantum Stark–polaron trap depth and local barrier retention index vs. dipole moment, and cooperative three-exciton spatial localization fidelity (*P*<sub>15</sub> + *P*<sub>16</sub> = 0.88, IPR = 0.39). |
| `data/galano_dft_smd_oeef_nbo_benchmarks.md` | **Table I & Secs. II.D, IV.B, V.A** | Summary tables of all DFT/SMD, OEEF (melatonin and luzindole), 1:1 H<sub>2</sub>O H-bond, vertical log *P*, QM-ORSA, and NBO halogen-bond computational benchmarks. |

---

## Software Requirements & Usage

All notebooks are self-contained and tested in **Google Colab** (Python 3.10+). To run locally, install the required scientific Python packages:

    pip install numpy scipy matplotlib qutip

Each notebook can be executed top-to-bottom to reproduce the numerical tables and export publication-ready PDF/PNG figures.

---

## Citation

If you use these simulation scripts or benchmark datasets, please cite the manuscript and repository:

> D. Loh, A. Galano, and R. J. Reiter, "A bipartite quantum-acoustic architecture stabilizes multi-exciton solitons at 323 K," *ChemRxiv* (2026), https://doi.org/10.26434/chemrxiv.15009884/v5.

> D. Loh, A. Galano, and R. J. Reiter, "Quantum-Acoustic-Solitons-323K: Simulation scripts and DFT/SMD/OEEF/NBO datasets," GitHub (2026), https://github.com/Loh-Doris-Research/Quantum-Acoustic-Solitons-323K.

---

## License & Contact

* **Code & Data Availability:** Openly available on GitHub and permanently archived on Zenodo for peer review and reproducibility. Python simulation notebooks are licensed under the MIT License; benchmark datasets are licensed under CC-BY-4.0.
* **Corresponding Author:** Doris Loh — [lohdoris23@gmail.com](mailto:lohdoris23@gmail.com) | ORCID: [0000-0002-1693-4081](https://orcid.org/0000-0002-1693-4081)
