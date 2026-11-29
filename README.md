# Emergent ΛSTM — Phase Exclusion on an SU(2) Lattice

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24184560.svg)](https://doi.org/10.5281/zenodo.24184560)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

**Emergent LambdaSTM: Phase Exclusion on an SU(2) Lattice — Vacua, Spectra, and a Candidate Metric**

Firoiu Florinel-Janu — independent researcher, Gura Padinii, Olt, Romania
ORCID: [0009-0003-5768-1337](https://orcid.org/0009-0003-5768-1337)

Preprint, v1, 13 November 2026 · **DOI: [10.5281/zenodo.24184560](https://doi.org/10.5281/zenodo.24184560)**

---

## Abstract The Phase Exclusion Principle (PhEP) — the postulate that no two neighbouring elements of a pregeometric SU(2) substrate may be fully synchronised, imposed as a restriction of configuration space rather than as an interaction — is  the single additional postulate introduced in the framework documented here. Emergent ΛSTM places SU(2) variables on the sites and links of a periodic hypercubic lattice, takes the standard. 

Hamiltonian of an adjoint lattice gauge–Higgs system, and restricts it to the domain C_PhEP in which the gauge-covariant overlap S of every link obeys S ≤ cos(2πε). We report what can be derived or computed from this starting point, and nothing more.

(i) The potential is bounded below by a floor, J(1 − cos 2πε) per link, attained by aone-parameter family of flat, fully saturated vacua.

(ii) In a suitable frame these vacua are spirals of the site field along a lattice diagonal. Around them the unconstrained fluctuation operator is exactly the plaquette Hessian, and its spectrum is obtained in closed form: D−1 massless branches of speed c = √(Kp/M), identical on every vacuum (a lattice Maxwell field), and 2(D−1) charged branches with the same dispersion displaced in momentum by the pitch of the spiral.

(iii) The spectrum tangent to the saturated constraints carries one soft branch, whichis uniaxial, blind along the spiral direction, and vacuum dependent; a closed form for it is found and verified numerically in D = 2, 3, 4.

(iv) The fluctuation space contains no elementary helicity ±2, so any emergent metric must be at least bilinear in the substrate fields.

(v) A gauge-covariant frame built from the link overlap turns PhEP into a minimum-length statement, but the resulting candidate metric has rank one on the vacuum, and a non-degenerate saturated frame costs energy.

A non-degenerate emergent metric, the emergence operator, and the closure of the dynamics on C_PhEP are open. The article also records a dimensional two-wall bracket, a coincidence of acceleration scales, one mechanism falsified by its own arithmetic, and one conjecture on topological cores.

STATUS. ΛSTM is an evolving theoretical research framework. This article documents its current conceptual and mathematical structure, together with the results that can be explicitly identified and assessed at the time of writing. The derivation of emergent geometry, the establishment of a fully consistent dynamical formalism, and the recovery of known physical theories or of quantitative observational predictions remain ongoing research objectives; none of them has been achieved. This work has not been peer reviewed. The author is an independent researcher; there is no institutional affiliation and no funding to declare.

CONTENTS OF THIS DEPOSIT. The article (PDF); a supplementary archive containing the Python scripts and raw output logs behind every computed number and every figure; and the LaTeX source with bibliography. Every computed number in the article is traceable to a script in the archive.

<!-- PASTE THE ABSTRACT FROM THE PAPER HERE, unchanged. -->

## The Phase Exclusion Principle

The Phase Exclusion Principle (PhEP) is the postulate that no two neighbouring
elements of a pregeometric SU(2) substrate may be fully synchronised.

This preprint studies the consequences of that single postulate on a lattice
with a Kogut–Susskind Hamiltonian: the structure of the resulting vacua, the
spectra it admits, and a candidate metric extracted from the substrate.

<!-- Two or three sentences in your own words on WHY exclusion rather than
     some other constraint, and what it buys you. -->

## Status and scope

This work is a preprint. It has **not** been peer reviewed.

The central goals of the programme — in particular the derivation of emergent
geometry — are **not achieved** here. What is offered is a constrained
configuration space, the vacua and spectra it produces, and a metric candidate,
stated as such. Claims are kept at the level the calculations support.

Criticism, counter-examples and failed replications are welcome; see *Contact*
below.

## What is in this repository

| Path | Contents |
| --- | --- |
| `paper/` | the preprint PDF |
| `latex/` | full LaTeX source |
| `supplementary/` | supplementary material (numerical runs, data) |

The same files are archived under the DOI above, which is the citable version
of record.

## Originality note
ΛSTM is built from a native core and from standard machinery, and this section
states which is which. The full audit is §12.2 of the preprint.

Native. The Phase Exclusion Principle itself, in its invariant group-distance
form $\tfrac{1}{2}\,\mathrm{Re}\,\mathrm{Tr}(U_i^{\dagger}U_j)\le\cos 2\pi\varepsilon$
on every link — and the strictly positive energy floor, which follows from it as a
theorem rather than being assumed. The granule as an $SU(2)$ rotor on
$L^{2}(SU(2))$ rather than a qubit, forced by the spinorial period. The invariant
edge density $1-S_\ell$ and the chord identity. The covariant frame $V_\mu(i)$
built from four factors, together with the discrimination of that convention
against its three-factor and adjoint rivals. The candidate metric
$g^{\mathrm{cand}}_{\mu\nu}$ obtained from it.

Imported. The lattice gauge apparatus: the Kogut–Susskind Hamiltonian, $SU(2)$
link variables, plaquette holonomy. Postulate 1 — the periodic hypercubic lattice —
is a computational specialisation, tagged [P] and imported; the underlying ontology
is relational and topological, and the lattice is scaffolding, not substrate. The
frame–metric relation $g_{\mu\nu}=\delta_{ab}\,\theta^{a}{}_{\mu}\theta^{b}{}_{\nu}$
is standard first-order (Cartan) formalism. The induced-gravity (Sakharov) route.
The Finkelstein–Rubinstein theorem. Berg–Lüscher normalisation.

Convergent — reached independently here, but with existing prior art, and
therefore counted as non-native: Chrono-Grid Dynamics (Eur. Phys. J. C, 2026)
arrives at the same class of architecture — discrete 3D network, spin-1/2 on sites,
dynamical $SU(2)$ edges, plaquette, Gauss law, a bilinear metric in a frame
extracted by SVD of spin correlations. Cited here as related work developed
independently, not as a source.

## Keywords

pregeometry · emergent spacetime · emergent gravity · lattice gauge theory ·
SU(2) · Kogut–Susskind Hamiltonian · constrained configuration space ·
phase exclusion principle · induced gravity · ΛSTM

## How to cite

```bibtex
@misc{firoiu_2026_lambdastm,
  author    = {Firoiu, Florinel-Janu},
  title     = {{Emergent LambdaSTM: Phase Exclusion on an SU(2) Lattice
               --- Vacua, Spectra, and a Candidate Metric}},
  year      = {2026},
  month     = nov,
  publisher = {Zenodo},
  version   = {v1},
  doi       = {10.5281/zenodo.24184560},
  url       = {https://doi.org/10.5281/zenodo.24184560}
}
```

## License

Text and figures: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Reuse freely, with attribution.

## Contact

Open an [issue](../../issues) in this repository for technical remarks,
corrections or questions.
