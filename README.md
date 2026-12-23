# The Carlen–Lieb–Reuvers (2016) Purity and Entropy Conjectures Are True for Fermionic Reduced Density Matrices

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v4  
**Permanent record:** https://mathpreprints.org/QELNQ.YEKHZ  
**Preprint (Zenodo, v4):** https://doi.org/10.5281/zenodo.25452018  
**Preprint (Zenodo, all versions):** https://doi.org/10.5281/zenodo.25159988  
**Preprint (Hexagon Math):** https://hexagonmath.org/2612.01753

## Abstract

We prove the sharp Carlen–Lieb–Reuvers (2016) purity and von Neumann entropy conjectures for the two-particle reduced density matrix (k = 2 and k = N - 2) of N-fermion states for every particle number N >= 3 and every separable one-particle Hilbert space H, establishing Tr(rho_k^2) <= C(N, k)^(-1) and S(rho_k) >= log C(N, k) for pure and mixed states together with unique pure Slater-determinant equality and explicit dimension-free pure-state linear stability. Simultaneously, we sharpen Christiansen's (2024) truncated two-body cumulant bound fivefold asymptotically to ||gamma_2^{Psi,T}||_HS^2 <= (N + 14) Delta for all N >= 2, resolve every proper cut 1 <= k <= N - 1 for 2 <= N <= 7, prove sharp three-particle bounds (k = 3, N - 3) for all N >= 1,000, and establish a self-contained proof for every fixed cut k >= 1 and all N >= N_0(k) with dimension-uniform pure-state stability. We also exhibit an explicit N = 4, d = 8 obstruction to an earlier single-particle diagonalization proof step of Majtey et al. (2016).

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_carlen-lieb-reuvers-fermionic-purity-entropy/tree/v2.01/lean (checked with `lake comparator` using `nanoda` 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000025&version=1 ). The one checked statement (a particle–hole identity for two pure states on finitely many orbitals, which gives Theorem 1.3(2), and for N ≥ 3 with at most three holes the exact purity deficit at every proper cut) is proved unconditionally using only Lean's three standard axioms. Theorems 1.1, 1.2, 1.3(1), 1.4, and 1.5 are not formalized as stated.

The Lean folder also holds a library of 12 supporting statements, listed in `lean/CLAIM_MAP.tsv` at tag `v2.01`.

## Files (`v4`)

- `carlen_lieb_reuvers_fermionic_purity_entropy_v4.pdf` — Preprint manuscript PDF (`v4`, 27 pages, 3 figures).
- `carlen_lieb_reuvers_fermionic_purity_entropy_v4.tex` — Complete standalone LaTeX source (`v4`, all 3 TikZ figures inline).
- `close_two.py` — Standalone Python 3 standard-library exact-rational certificate (`fractions.Fraction`) verifying all four `N = 6, 7` branches (`python3 close_two.py --test`; MD5 `ad68d2e1aed1305742052f44269e97c3`).
- `SHA256SUMS` — SHA-256 checksums for all tracked repository files.

The first version (`v1.01`) remains available at tag `v1.01`.

## Rights

© 2026 Dave Goel. All rights reserved for the paper, its LaTeX source, and `close_two.py` on `main`. The Lean 4 code at tag `v2.01` is licensed under the Apache License 2.0 (see `LICENSE` at that tag).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](timestamps/v4/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 05:09:13 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981282** (`2026-12-23 07:00:14 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
