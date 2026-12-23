# The Real Exponential Field Expanded by Semialgebraic Integrals and Restricted Periods Is Decidable

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v4  
**Permanent record:** https://mathpreprints.org/IRHYJ.GKMWZ  
**Preprint (Zenodo, v4):** https://doi.org/10.5281/zenodo.25563775  
**Zenodo (all versions):** https://doi.org/10.5281/zenodo.25163620  
**Hexagon:** https://hexagonmath.org/2612.01788  

## Summary

We prove that the first-order theory of the ordered real field expanded simultaneously by unrestricted exponentiation and all absolutely convergent parametric Kontsevich–Zagier semialgebraic integrals is decidable and effectively model complete, and establish uniform decidability and a complete recursive axiomatization for valid restricted period structures with exponentiation. The integral language includes the absolute convergence predicate over possibly unbounded domains, unrestricted real quantification over polynomial parameters, and arbitrary nesting of integral and exponential values as parameters; every formula in the integral or finite-volume language reduces effectively to an existential formula. Combining Miller's decidability criterion with effective comparison theory for variations of mixed Hodge structures, Mumford–Tate transversality, normal-crossings boundary regularization, and exponential transfer, we also decide the theory of the real exponential field expanded by elliptic integrals, uniform Weierstrass and modular functions on vertical strips up to the cusp, principal branches and polygonal continuations of all rational nonconfluent hypergeometric functions (including resonances) and polylogarithms, and convergent rational-exponent Feynman integrals.

## Repository Contents

- `paper/real_exponential_field_semialgebraic_integrals_periods_decidable_v4.pdf` — Manuscript (`v4`, 35 pages).
- `paper/real_exponential_field_semialgebraic_integrals_periods_decidable_v4.tex` — Standalone public LaTeX source (`v4`).
- `CITATION.cff` — Machine-readable citation metadata.
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`.
- Tagged Lean 4 companion: [`tree/v2.01/lean`](https://github.com/david44hello/paper_real-exponential-field-semialgebraic-integrals-periods-decidable/tree/v2.01/lean) (Apache License 2.0).
- Earlier releases: tags [`v1.01`](https://github.com/david44hello/paper_real-exponential-field-semialgebraic-integrals-periods-decidable/tree/v1.01) and [`v3`](https://github.com/david44hello/paper_real-exponential-field-semialgebraic-integrals-periods-decidable/tree/v3).

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_real-exponential-field-semialgebraic-integrals-periods-decidable/tree/v2.01/lean (checked with `lake comparator` using `nanoda` 0.4.32; registered on Palomar at https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000021&version=1 ). The one checked statement (the computable derivative cutoff and single-sample polynomial identity reduction on a connected real differential chart supplementing Theorem 2.1 and Section 4.1, showing equivalence with decidability of polynomial equality at any fixed initial state and an unconditional decision procedure at zero) is proved unconditionally using only Lean's three standard axioms. Implicit sample construction, analytic continuation, Miller's decidability criterion, variations of mixed Hodge structures, Mumford–Tate transversality, normal-crossings regularization, and the unconditional first-order decidability and model-completeness statements of Theorems 1.3–1.7, 2.1, 5.3, and 6.4 are not formalized as stated.

The Lean folder at tag `v2.01` also holds 30 supporting declarations listed in `lean/CLAIM_MAP.tsv`, separate from this single checked comparison.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-20 12:56:09 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980929** (`2026-12-20 13:23:47 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](timestamps/v4/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-23 11:46:15 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981310** (`2026-12-23 13:40:58 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
