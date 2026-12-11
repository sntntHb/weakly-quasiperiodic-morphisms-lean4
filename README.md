# Proof of Conjecture 3.3.13.2 (Levé & Richomme, WORDS 2013) in Lean 4

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234819-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4819)
[![Verify Lean 4](https://github.com/sntntHb/weakly-quasiperiodic-morphisms-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/weakly-quasiperiodic-morphisms-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076062.svg)](https://doi.org/10.5281/zenodo.25076062)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) unconditional proof of **Conjecture 3.3.13.2** (Florence Levé & Gwénaël Richomme, *On Quasiperiodic Morphisms*, WORDS 2013, LNCS 8079, pp. 181–192; `arXiv:1304.6280` Section 6) as listed in Jean Néraud, *Ten Conferences WORDS: Open Problems and Conjectures* (`arXiv:1705.04055`, Section 3.3; `FORM-20735`).

## Main Results

Levé & Richomme (`arXiv:1304.6280`, Proposition 6.1) previously proved weak quasiperiodicity only under two extra assumptions: (1) $f^\omega(a)$ is aperiodic, and (2) all letters are growing. We remove **both** restrictions unconditionally:

1. **Conjecture 3.3.13.2 (`Form20735.conjecture_3_3_13_2`):** For every non-erasing morphism $f : \alpha \to \alpha^+$ prolongable on a letter $a$ ($f(a) = a s$, $s \ne \varepsilon$) such that $f(a)$ is not a power of $a$ and $f^\omega(a)$ is quasiperiodic, $f$ is **weakly quasiperiodic on infinite words** (there exists a non-quasiperiodic infinite word $\mathbf{w}$ such that $f(\mathbf{w})$ is quasiperiodic).
2. **Strengthened Ultimately Periodic Witness (`Form20735.conjecture_3_3_13_2_ultPer`):** The witness $\mathbf{w}$ can always be chosen ultimately periodic of the form $u v^\omega$ with non-empty finite words $u, v$:
   - **Aperiodic case (`case_aperiodic`):** Uses only that $a$ itself is growing ($|f^k(a)| \ge k + 1$), extracts two distinct return words $r_1, r_2$ to $a$ in $f^\omega(a)$, proves $r_1 r_2^\omega$ is non-quasiperiodic while $f^{|q|}(r_1 r_2^\omega)$ is $q$-quasiperiodic, and applies the iteration reduction lemma.
   - **Periodic case (`case_periodic`):** Takes the minimal positive period $m$ of $f^\omega(a)$ with period word $u$, proves $u a^\omega$ is non-quasiperiodic, shows $m \mid |f^m(u)|$ so $f^m(u a^\omega)$ is $f^m(a)$-quasiperiodic, and applies the iteration reduction lemma.

## Files

- [`Form20735WordsOpen.lean`](Form20735WordsOpen.lean) — 1,340-line standalone pure Lean 4 (`Init`-only) formalization (all main theorems audited to `[propext, Classical.choice, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier testing 9 morphism regimes (aperiodic/periodic, growing/non-growing, binary/ternary, injective/primitive-preserving).
- [`REPORT.md`](REPORT.md) — literature audit through Dec 2026, complete proof overview, and axiom audit.

## Verification

```bash
lean Form20735WordsOpen.lean
python3 verify_all.py
```
