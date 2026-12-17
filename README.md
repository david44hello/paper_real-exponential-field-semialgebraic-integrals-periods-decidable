# The Real Exponential Field Expanded by Semialgebraic Integrals and Restricted Periods Is Decidable

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v2` (First version: December 13, 2026; This version: December 17, 2026)  
**Preprint:** [Zenodo (latest version): 10.5281/zenodo.25163620](https://doi.org/10.5281/zenodo.25163620) ([v2: 10.5281/zenodo.25345426](https://doi.org/10.5281/zenodo.25345426)) | [Hexagon 2612.01788](https://hexagonmath.org/2612.01788)

## Summary

We prove that the first-order theory of the ordered real field expanded simultaneously by unrestricted exponentiation and all absolutely convergent parametric Kontsevich–Zagier semialgebraic integrals is decidable and effectively model complete, and establish uniform decidability and a complete recursive axiomatization for valid restricted period structures with exponentiation. The integral language includes the absolute convergence predicate over possibly unbounded domains, unrestricted real quantification over polynomial parameters, and arbitrary nesting of integral and exponential values as parameters; every formula in the integral or finite-volume language reduces effectively to an existential formula. Combining Miller's decidability criterion with effective comparison theory for variations of mixed Hodge structures, Mumford–Tate transversality, normal-crossings boundary regularization, and exponential transfer, we also decide the theory of the real exponential field expanded by elliptic integrals, uniform Weierstrass and modular functions on vertical strips up to the cusp, principal branches and polygonal continuations of all rational nonconfluent hypergeometric functions (including resonances) and polylogarithms, and convergent rational-exponent Feynman integrals. Elementary steps of the proofs are verified in Lean.

## Repository Contents

- `paper/real_exponential_field_semialgebraic_integrals_periods_v2.pdf` — Manuscript (`v2`, 35 pages; MD5 `1a792e3c665ff510baa8c684d6932285`)
- `paper/real_exponential_field_semialgebraic_integrals_periods_v2.tex` — Public LaTeX source (MD5 `a2089ed7b26453c2e08fee4602f156eb`)
- `CITATION.cff` — Machine-readable citation metadata
- `SHA256SUMS` — SHA-256 checksums for tracked files on `main`

## Formal Verification Companion

Elementary steps of the proofs are formalized in Lean 4 at the tagged companion [`tree/v2.01/lean`](https://github.com/david44hello/paper_real-exponential-field-semialgebraic-integrals-periods-decidable/tree/v2.01/lean) (Apache-2.0).

## Rights

- Manuscript (`main`): Copyright © Dave Goel 2026–now. All rights reserved.
- Formal verification code (tag `v2.01`): Licensed under the Apache License, Version 2.0 (see `LICENSE` at tag `v2.01`).
