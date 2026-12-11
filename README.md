# Refutation of Claimed Theorems and Gap-Free Resolution for Fermat-Type PDDEs (`arXiv:2412.19338`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4730](https://img.shields.io/badge/unsolved--science-PR%20%234730-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4730)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990794.svg)](https://doi.org/10.5281/zenodo.24990794)
[![Verify Lean 4](https://github.com/sntntHb/fermat-pdde-refutation-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/fermat-pdde-refutation-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization and gap-free Nevanlinna-theoretic resolution for `arXiv:2412.19338` (*Solutions for certain Fermat-type PDDEs concerning an open problem of Xu and Wang*, `FORM-21040`).

## Main Results

1. **Complete Refutation of All Five Claimed Results as Stated (Theorems 2.1, 2.2, 2.3 & Corollaries 2.1, 2.2):**
   Every main theorem and corollary in Section 2 is stated for the difference operator $\Delta(f) = f(z+c) - f(z)$ (line 152 of `main.tex`). All five are false as stated on $\mathbb{C}^n$ ($n \ge 2$):
   - **Theorem 2.1 (all distinct $(m_1, m_2) \in \mathbb{N}^2$):** Refuted by $f(z) = z_1 + e^{2\pi i z_2}$ ($c = (1,1,0,\dots,0)$, $\alpha \equiv 1$, $\beta \equiv 2$), and for $m_1 = 1 < m_2$ with both $G$ and $\Delta(f)$ transcendental by $f(z) = z_1(1 - (\zeta - 1)^{m_2} e^{m_2 z_2}) + e^{z_2}$.
   - **Theorem 2.2 & Corollary 2.1 (all $m_1 \ge 2$):** Refuted by $f(z) = \frac{1}{2} z_1 + (\frac{1}{2} - \frac{1}{2^{m_1}}) z_2 + e^{2\pi i z_2}$ ($c = (1,1,0,\dots,0)$, $\varphi \equiv 1$), plus an explicit proof of the line 572–574 algebraic error $1 - 2(-1/2) = 2 \ne 1$.
   - **Theorem 2.3 & Corollary 2.2 (all $m_1 \ge 2$):** Refuted by $f(z) = \frac{1}{2} z_1 + \frac{1}{2^{m_1}}(z_2 - z_1) + e^{2\pi i(z_2 - z_1)}$ ($c = (2,1,0,\dots,0)$, $\varphi \equiv 1$).
2. **Audit & Complete Gap-Free Resolution of Xu–Wang Open Problem 1.1 (Shift Equations):**
   - Refutes the $\tau \ne 0$ necessity condition in Corollary 2.1 for $(\partial_{z_1} f)^2 + f(z+c) = 1$ via $f(z_1, z_2, z_3) = 1 - \frac{1}{4} z_1^2 + z_1 e^{z_2 + z_3} - e^{2(z_2 + z_3)}$ with $c = (0, \pi i, -\pi i)$ ($\tau = 0$).
   - Closes the fatal Nevanlinna-theory gap at lines 563–565 / 631–633 with a complete Clunie-type nonexistence proof for $m_1 \ge 3$ in both shift equations (1.4) and (1.5).

## Files

- [`FermatPDDERefutation.lean`](FermatPDDERefutation.lean) — 930-line standalone pure Lean 4 (`Init`-only) formalization (8 exported theorems audited to `[]`, `[propext]`, or `[propext, Quot.sound]`).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier (Lean hygiene, compilation, axiom audit, and complex-analytic numerical checks).
- [`REPORT.md`](REPORT.md) — complete technical report with the gap-free Nevanlinna-theoretic proof for $m_1 \ge 3$.

## Verification

```bash
python verify_all.py
```

Requires Lean 4 `v4.36.0` (or `LEAN_BIN` pointing to `lean`) and Python 3.10+.
