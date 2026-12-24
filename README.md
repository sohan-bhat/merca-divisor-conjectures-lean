# merca-divisor-conjectures-lean

[![Palomar](https://data.palomar-registry.org/badges/PALOMAR-2026-12-23-000021.svg)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-23-000021) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25513189.svg)](https://doi.org/10.5281/zenodo.25513189)

Lean 4 proofs that settle Conjectures 2, 3, 4 and 5 of Merca's 2022 paper on the number of divisors modulo 4

| Conjecture | Result | Theorem in `Solution.lean` |
|---|---|---|
| 2 | false at p = 109, with a corrected formula | `conjecture2_false`, `conjecture2_corrected` |
| 3 | true | `conjecture3` |
| 4 | false for r = 1, 3, 5 and 7 | `conjecture4_false` |
| 5 | true | `conjecture5` |

`Challenge.lean` holds the statements, `Solution.lean` proves the statements, and `Merca.lean` holds the full proof.

The conjectures come from M. Merca, [Axioms 11 (2022), no. 7, 342](https://doi.org/10.3390/axioms11070342). The paper with the proof in ordinary writing is at https://doi.org/10.5281/zenodo.25513189

No mathematician has reviewed the proofs.

## Install

```
curl -sSf https://elan.lean-lang.org/elan-init.sh | sh
git clone https://github.com/sohan-bhat/merca-divisor-conjectures-lean
cd merca-divisor-conjectures-lean
lake exe cache get
```

## Commands

```
lake build
```
