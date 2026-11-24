# Quantum-Chemical Benchmark Datasets: Melatonin & Luzindole

**Author/Source:** Prof. Annia Galano  
**Calculations for:** *Quantum-Acoustic Solitons at T = 323.15 K* (Loh, Galano, Reiter, 2026)  
**Primary Temperature:** *T* = 323.15 K (unless noted otherwise for rate constants at 298.15 K)

---

## 1. Solvated Dipole Moments (*μ*<sub>0</sub>, Debyes)

### Table 1A. Extended vs. Folded Conformations Across Solvents
Solvent Models: Standard SMD implicit solvation continuum.

#### Melatonin
| Theoretical Level / Basis | Gas | Octanol (*ε* = 8.96) | Water (*ε* = 78.36) | Pentylethanoate (*ε* = 4.73) |
| :--- | :---: | :---: | :---: | :---: |
| **Extended Conformation** | | | | |
| PBE1PBE / aug-cc-pVDZ | 5.09 | 7.93 | 8.78 | 6.84 |
| SP aug-cc-pVTZ // PBE1PBE/aug-cc-pVDZ | 5.09 | 7.91 | 8.76 | 6.83 |
| SOGGA11X / aug-cc-pVDZ | 5.20 | 7.99 | 8.85 | 6.90 |
| SP aug-cc-pVTZ // SOGGA11X/aug-cc-pVDZ | 5.15 | 7.96 | 8.82 | 6.86 |
| **Folded Conformation** | | | | |
| PBE1PBE / aug-cc-pVDZ | 5.35 | 8.21 | 9.05 | 7.00 |
| SP aug-cc-pVTZ // PBE1PBE/aug-cc-pVDZ | 5.34 | 8.19 | 9.03 | 6.98 |
| SOGGA11X / aug-cc-pVDZ | 5.45 | 8.35 | 9.19 | 7.09 |
| SP aug-cc-pVTZ // SOGGA11X/aug-cc-pVDZ | 5.43 | 8.33 | 9.16 | 7.06 |

#### Luzindole
| Theoretical Level / Basis | Gas | Octanol (*ε* = 8.96) | Water (*ε* = 78.36) | Pentylethanoate (*ε* = 4.73) |
| :--- | :---: | :---: | :---: | :---: |
| **Extended Conformation** | | | | |
| PBE1PBE / aug-cc-pVDZ | 5.27 | 8.47 | 9.26 | 7.53 |
| SP aug-cc-pVTZ // PBE1PBE/aug-cc-pVDZ | 5.26 | 8.46 | 9.19 | 7.52 |
| SOGGA11X / aug-cc-pVDZ | 5.17 | 8.41 | 9.23 | 7.52 |
| SP aug-cc-pVTZ // SOGGA11X/aug-cc-pVDZ | 5.12 | 8.36 | 9.25 | 7.48 |
| **Folded Conformation** | | | | |
| PBE1PBE / aug-cc-pVDZ | 5.94 | 8.79 | 9.42 | 7.73 |
| SP aug-cc-pVTZ // PBE1PBE/aug-cc-pVDZ | 5.93 | 8.75 | 9.41 | 7.71 |
| SOGGA11X / aug-cc-pVDZ | 6.19 | 8.97 | 9.39 | 7.96 |
| SP aug-cc-pVTZ // SOGGA11X/aug-cc-pVDZ | 6.14 | 8.93 | 9.37 | 7.91 |

---

## 2. Oriented External Electric Field (OEEF) Response

### Table 1B. Melatonin OEEF Response in Pentylethanoate (SMD Continuum)
Applied Gaussian electric field parameter *Z* in units of 10<sup>−4</sup> a.u. (1 a.u. = 514.22 V/nm; *Z* = −20 to +150 spans −1.03 to +7.71 V/nm).

#### PBE1PBE / aug-cc-pVDZ
| Field Vector (*Z*) | Dipole Extended (D) | Dipole Folded (D) | Total *E*<sub>ext</sub> (Hartree) | Total *E*<sub>fold</sub> (Hartree) | Δ*E*<sub>ext–fold</sub> (kcal/mol) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| *Z* = 0 | 6.84 | 7.00 | −764.23489 | −764.22998 | −3.08 |
| *Z* = −20 | 5.20 | 5.40 | −764.23014 | −764.22508 | −3.17 |
| *Z* = +20 | 8.44 | 8.60 | −764.24087 | −764.23610 | −3.00 |
| *Z* = +50 | 10.86 | 11.02 | −764.25226 | −764.24767 | −2.88 |
| *Z* = +100 | 14.95 | 15.26 | −764.27764 | −764.27347 | −2.62 |
| *Z* = +150 | 19.19 | 19.82 | −764.31119 | −764.30783 | −2.11 |

#### SP aug-cc-pVTZ // PBE1PBE/aug-cc-pVDZ Geometries
| Field Vector (*Z*) | Dipole Extended (D) | Dipole Folded (D) | Total *E*<sub>ext</sub> (Hartree) | Total *E*<sub>fold</sub> (Hartree) | Δ*E*<sub>ext–fold</sub> (kcal/mol) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| *Z* = 0 | 6.83 | 6.98 | −764.40176 | −764.39613 | −3.54 |
| *Z* = −20 | 5.19 | 5.38 | −764.39703 | −764.39128 | −3.61 |
| *Z* = +20 | 8.43 | 8.59 | −764.40770 | −764.40222 | −3.44 |
| *Z* = +50 | 10.86 | 11.01 | −764.41900 | −764.41368 | −3.34 |
| *Z* = +100 | 14.96 | 15.26 | −764.44415 | −764.43935 | −3.01 |

#### SOGGA11X / aug-cc-pVDZ
| Field Vector (*Z*) | Dipole Extended (D) | Dipole Folded (D) | Total *E*<sub>ext</sub> (Hartree) | Total *E*<sub>fold</sub> (Hartree) | Δ*E*<sub>ext–fold</sub> (kcal/mol) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| *Z* = 0 | 6.90 | 7.00 | −764.90153 | −764.89651 | −3.15 |
| *Z* = −20 | 5.27 | 5.50 | −764.89674 | −764.89154 | −3.27 |
| *Z* = +20 | 8.48 | 8.67 | −764.90757 | −764.90269 | −3.06 |
| *Z* = +50 | 10.87 | 11.06 | −764.91899 | −764.91433 | −2.92 |
| *Z* = +100 | 14.90 | 15.21 | −764.94431 | −764.94011 | −2.63 |
| *Z* = +150 | 19.08 | 19.76 | −764.97769 | −764.97442 | −2.05 |

---

## 3. 1:1 Monomer-Water Complexation Energetics (*T* = 323.15 K)

### Table 1B (b). Enthalpies (Δ*H*) and Gibbs Free Energies (Δ*G*) in kcal/mol

#### Melatonin (Extended)
| Interaction Site | PBE1PBE Δ*H* | PBE1PBE Δ*G* | SOGGA11X Δ*H* | SOGGA11X Δ*G* |
| :--- | :---: | :---: | :---: | :---: |
| **O1** (Amide Carbonyl) | −2.98 | +7.01 | −1.98 | +7.87 |
| **O2** (Methoxy Oxygen) | −1.29 | +6.78 | −0.95 | +7.76 |
| **N1** (Indole NH) | −0.92 | +7.42 | −0.31 | +7.06 |
| **N2** (Amide NH) | −1.29 | +6.80 | −0.66 | +6.51 |

#### Luzindole (Extended)
| Interaction Site | PBE1PBE Δ*H* | PBE1PBE Δ*G* | SOGGA11X Δ*H* | SOGGA11X Δ*G* |
| :--- | :---: | :---: | :---: | :---: |
| **O1** (Amide Carbonyl) | −2.32 | +6.95 | −1.40 | +8.77 |
| **N1** (Indole NH) | −0.98 | +8.18 | −0.37 | +8.63 |
| **N2** (Amide NH) | −1.92 | +8.08 | −1.18 | +8.73 |

---

## 4. Solvation Partition Coefficients (log *P*)

### Table 2A. Calculated Octanol-Water Partition Coefficients
Experimental reference: log *P*<sub>exp</sub> = 1.18 ± 0.12 (Johns, *J. Bioanal. Biomed.* 2011).

| Level of Theory / Protocol | Melatonin (Ext) | Melatonin (Fold) | Luzindole (Ext) | Luzindole (Fold) |
| :--- | :---: | :---: | :---: | :---: |
| PBE1PBE / aug-cc-pVDZ | 0.87 | 0.63 | 2.59 | 2.56 |
| SP aug-cc-pVTZ (Adiabatic) | 0.95 | 0.76 | 2.66 | 2.71 |
| SP aug-cc-pVTZ (Vertical) | 1.19 | 1.18 | 3.12 | 2.93 |
| SOGGA11X / aug-cc-pVDZ | 0.68 | 0.78 | 2.52 | 1.87 |
| SP aug-cc-pVTZ (Adiabatic) | 0.80 | 0.94 | 2.61 | 2.02 |
| SP aug-cc-pVTZ (Vertical) | 1.12 | 1.13 | 3.06 | 3.11 |

---

## 5. Radical Scavenging Kinetics (QM-ORSA)

### Table 2B. Overall Rate Constants (*k*<sub>overall</sub>, M<sup>−1</sup> s<sup>−1</sup>) at *T* = 298.15 K
Methodology: `M05-2X / 6-311++G(d,p)` with IEF-PCM continuum (`RADII = UAHF`).  
Reference: A. Galano, *Phys. Chem. Chem. Phys.* 2011, **13**, 7178–7188.

| Radical Species | Benzene | Water |
| :--- | :---: | :---: |
| <sup>•</sup>OH | 2.23 × 10<sup>10</sup> | 1.85 × 10<sup>10</sup> |
| <sup>•</sup>OOH | 3.11 × 10<sup>2</sup> | 1.99 × 10<sup>1</sup> |
| <sup>•</sup>OO–CH=CH<sub>2</sub> | 5.22 × 10<sup>0</sup> | 7.34 × 10<sup>−1</sup> |
| <sup>•</sup>OO–CH<sub>2</sub>–CH=CH<sub>2</sub> | 1.72 × 10<sup>0</sup> | 4.26 × 10<sup>−2</sup> |
| <sup>•</sup>OO–CCl<sub>3</sub> | 4.40 × 10<sup>8</sup> | 1.40 × 10<sup>9</sup> |

---

## 6. NBO Intermolecular Charge Transfer Analysis

### Table 3. <i>n</i><sub>O</sub> → <i>σ</i><sup>*</sup><sub>C–I</sub> Perturbation Energy Scan
Methodology: `ωB97XD / Def2TZVP`.

| Interatomic Distance *r*<sub>I···O</sub> (Å) | *E*<sup>(2)</sup> (kcal/mol) | Partial Charge Unit-O (*e*) | Partial Charge Unit-I (*e*) |
| :---: | :---: | :---: | :---: |
| 2.8 | 1.51 | +0.01141 | −0.01138 |
| 2.9 | 1.51 | +0.01141 | −0.01138 |
| 3.0 | 1.54 | +0.01151 | −0.01148 |
