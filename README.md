# Inverse binary entropy — explicit one-line approximation

**DOI:** 10.5281/zenodo.25581924 - https://zenodo.org/records/25581924

An explicit one-line approximation to the inverse binary entropy function
h^-1(y), y in [0,1], p in [0, 1/2]: a multiplicative Lambert-W asymptotic
backbone times a rational correction in sqrt(1-y), seven fitted constants
and one pinned constant.

- **Certified maximum absolute error ≤ 6.5e-8** over [0,1]
  (interval arithmetic with analytic tails; measured max 5.89e-8)
- Maximum relative error 1.36e-4 over the whole range, including tiny p
- Strictly positive on (0,1], exact at y=1, strictly increasing
- ~23 ns/eval in C — about 7.5x faster than two Newton steps from Smith's
  estimate, and more accurate (4.3e-7); three Newton steps reach 4.9e-11
  if iteration is acceptable

Best previously published explicit formula we are aware of: inverting
h ≈ (4p(1-p))^(3/4), maximum error 3.35e-3 — this formula is roughly
50,000x more accurate.

Preprint: Moshe Barak, 23 December 2026. ORCID 0009-0002-5772-2058.
License: CC BY 4.0.

AI disclosure: AI tools were used for literature search, fitting,
verification code, and drafting. All numerical claims were checked by the
accompanying scripts.
