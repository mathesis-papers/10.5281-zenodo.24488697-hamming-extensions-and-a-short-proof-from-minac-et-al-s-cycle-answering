# Hamming extensions and a short proof from Mináč et al.'s cycle answering Nguyen and Tân's primeness question

**Authors:** Haobo Ma, Wenlin Zhang

Using the cycle example of Mináč, Muller, Nguyen and Tân (2022, Corollary 2.5), we give a short negative answer to Nguyen and Tân's Question 4.17 (arXiv:2508.10348v1, Section 4.3, p. 19): Γ(Z/8Z,{1,−1}) = C₈ is prime, connected and anti-connected, with adjacency nullity two. More generally, C_n has these graph properties for n ≥ 5 and is singular exactly when 4 divides n. Extending Chen's binary polynomial construction with the tensor spectrum described by Sander, we realize every Hamming graph H(d,q) over a prime-power alphabet as a subgroup-unit Cayley graph of a Frobenius group algebra. For d ≥ 2, except (d,q)=(2,2), it is prime and anti-connected; it is singular exactly when q divides d, with nullity binomial(d,d(q−1)/q)(q−1)^(d(q−1)/q). These examples also answer Question 2.20 of arXiv:2603.21239v1 negatively. Finally, a short proof of Hendrickson's duality answers the supercharacter-axiom question in Remark 2.2 of the first source affirmatively.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.24488698](https://doi.org/10.5281/zenodo.24488698)
- Concept DOI: [https://doi.org/10.5281/zenodo.24488697](https://doi.org/10.5281/zenodo.24488697)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [nguyen-tan-unitary-cayley-prime-zero-eigenvalue](https://mathesis-omega-research.apps.chrono-ai.fun/papers/nguyen-tan-unitary-cayley-prime-zero-eigenvalue?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Hamming extensions and a short proof from Mináč et al.'s cycle answering Nguyen and Tân's primeness question. Mathesis, version 2. https://doi.org/10.5281/zenodo.24488698

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Lemma (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2eae85555e169007ff5548c46eb63cd2408f877f/D5/S3/ArithUnits/NguyenTanUnitaryCayleyPrimeSpectrum.lean#L669) | No public receipt |
| Theorem (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2eae85555e169007ff5548c46eb63cd2408f877f/D5/S3/ArithUnits/NguyenTanUnitaryCayleyPrimeSpectrum.lean#L669) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2eae85555e169007ff5548c46eb63cd2408f877f/D5/S3/ArithUnits/NguyenTanUnitaryCayleyPrimeSpectrum.lean#L669) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2eae85555e169007ff5548c46eb63cd2408f877f/D5/S3/ArithUnits/NguyenTanUnitaryCayleyPrimeSpectrum.lean#L669) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/2eae85555e169007ff5548c46eb63cd2408f877f/D5/S3/ArithUnits/NguyenTanUnitaryCayleyPrimeSpectrum.lean#L669) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
