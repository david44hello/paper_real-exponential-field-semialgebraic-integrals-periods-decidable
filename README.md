# The Real Exponential Field Expanded by Semialgebraic Integrals and Restricted Periods Is Decidable

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v3` (First version: December 13, 2026; This version: December 20, 2026 UTC; mathematics unchanged since `v2`, Palomar registry link added)
**Preprint:** [Zenodo (latest version): 10.5281/zenodo.25163620](https://doi.org/10.5281/zenodo.25163620) ([v2: 10.5281/zenodo.25345426](https://doi.org/10.5281/zenodo.25345426)) | [Hexagon 2612.01788](https://hexagonmath.org/2612.01788)

## Summary

We prove that the first-order theory of the ordered real field expanded simultaneously by unrestricted exponentiation and all absolutely convergent parametric Kontsevich–Zagier semialgebraic integrals is decidable and effectively model complete, and establish uniform decidability and a complete recursive axiomatization for valid restricted period structures with exponentiation. The integral language includes the absolute convergence predicate over possibly unbounded domains, unrestricted real quantification over polynomial parameters, and arbitrary nesting of integral and exponential values as parameters; every formula in the integral or finite-volume language reduces effectively to an existential formula. Combining Miller's decidability criterion with effective comparison theory for variations of mixed Hodge structures, Mumford–Tate transversality, normal-crossings boundary regularization, and exponential transfer, we also decide the theory of the real exponential field expanded by elliptic integrals, uniform Weierstrass and modular functions on vertical strips up to the cusp, principal branches and polygonal continuations of all rational nonconfluent hypergeometric functions (including resonances) and polylogarithms, and convergent rational-exponent Feynman integrals. Key deductions and supporting results are verified in Lean.

## Repository Contents

- `paper/real_exponential_field_semialgebraic_integrals_periods_decidable_v3.pdf` — Manuscript (`v3`, 35 pages; MD5 `73dd7433bdec90358f3533d26752d4cd`)
- `paper/real_exponential_field_semialgebraic_integrals_periods_decidable_v3.tex` — Public LaTeX source (MD5 `908be2208b1ed3d8386d7a9ef27be524`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Formal Verification Companion

Key deductions and supporting results are formalized in Lean 4 at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_real-exponential-field-semialgebraic-integrals-periods-decidable/tree/v2.01/lean) (Apache-2.0). The single theorem compared with `lake comparator` using `nanoda 0.4.32` and registered on Palomar at [`PALOMAR-2026-12-18-000021`](https://palomar-registry.org/entry?id=PALOMAR-2026-12-18-000021&version=1) (December 18, 2026) covers only the computable single-sample identity test on a real differential chart; supporting declarations at `v2.01` remain separate from that single registered comparison.

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-20 12:56:09 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980929** (`2026-12-20 13:23:47 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
