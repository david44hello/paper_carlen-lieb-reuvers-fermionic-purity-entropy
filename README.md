# The Carlen–Lieb–Reuvers (2016) Purity and Entropy Conjectures Are True for Fermionic Reduced Density Matrices

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (First version: December 13, 2026; This version: December 20, 2026; registry link added; mathematics unchanged)  
**Preprint links:**
- Zenodo (`v3`): [https://doi.org/10.5281/zenodo.25452018](https://doi.org/10.5281/zenodo.25452018) ([latest version: 10.5281/zenodo.25159988](https://doi.org/10.5281/zenodo.25159988))
- Hexagon: [https://hexagonmath.org/2612.01753](https://hexagonmath.org/2612.01753) (`hexagon:2612.01753`)

## Abstract

We prove the sharp Carlen–Lieb–Reuvers (2016) purity and von Neumann entropy conjectures for the two-particle reduced density matrix (k = 2 and k = N - 2) of N-fermion states for every particle number N >= 3 and every separable one-particle Hilbert space H, establishing Tr(rho_k^2) <= C(N, k)^(-1) and S(rho_k) >= log C(N, k) for pure and mixed states together with unique pure Slater-determinant equality and explicit dimension-free pure-state linear stability. Simultaneously, we sharpen Christiansen's (2024) truncated two-body cumulant bound fivefold asymptotically to ||gamma_2^{Psi,T}||_HS^2 <= (N + 14) Delta for all N >= 2, resolve every proper cut 1 <= k <= N - 1 for 2 <= N <= 7, prove sharp three-particle bounds (k = 3, N - 3) for all N >= 1,000, and establish a self-contained proof for every fixed cut k >= 1 and all N >= N_0(k) with dimension-uniform pure-state stability. We also exhibit an explicit N = 4, d = 8 obstruction to an earlier single-particle diagonalization proof step of Majtey et al. (2016). Key deductions and supporting results are verified in Lean.

## Lean 4 Formalization

Only the particle–hole identity and purity-deficit theorem was checked locally with `lake comparator` using `nanoda 0.4.32` (zero custom axioms) and registered on Palomar at [`PALOMAR-2026-12-18-000025`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000025&version=1). The Lean library at tag `v2.01` also proves twelve supporting results:  
[https://github.com/david44hello/paper_carlen-lieb-reuvers-fermionic-purity-entropy/tree/v2.01/lean](https://github.com/david44hello/paper_carlen-lieb-reuvers-fermionic-purity-entropy/tree/v2.01/lean)

## Files (`v3`)

- `carlen_lieb_reuvers_fermionic_purity_entropy_v3.pdf` — Preprint manuscript PDF (`v3`, 27 pages, 3 figures; MD5 `2cb3a171326e1754862874f3635c5de0`).
- `carlen_lieb_reuvers_fermionic_purity_entropy_v3.tex` — Complete standalone LaTeX source (`v3`, all 3 TikZ figures embedded inline; MD5 `e0f4513b7440dd5d17c5f366e54496bb`).
- `close_two.py` — Standalone Python 3 standard-library exact-rational certificate (`fractions.Fraction`) verifying all four `N = 6, 7` branches (`python3 close_two.py --test`; MD5 `ad68d2e1aed1305742052f44269e97c3`).
- `SHA256SUMS` — SHA-256 checksums for all tracked repository files.

The first version (`v1.01`) remains available at tag `v1.01`.

## Rights

© 2026 Dave Goel. All rights reserved for the paper, its LaTeX source, and `close_two.py` on `main`. The Lean 4 code at tag `v2.01` is licensed under the Apache License 2.0 (see `LICENSE` at that tag).
