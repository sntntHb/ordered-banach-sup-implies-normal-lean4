# Resolution of Open Problem 3.2 (Ordered Banach Spaces)

[![Verify Lean 4](https://github.com/sntntHb/ordered-banach-sup-implies-normal-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/ordered-banach-sup-implies-normal-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311552.svg)](https://doi.org/10.5281/zenodo.25311552)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234977-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4977)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This directory contains a complete, self-contained, machine-checked affirmative resolution of **Open Problem 3.2 (Parts 1 and 2)** from:

> Jochen Glück, *Increasing sequences in ordered Banach spaces – New theorems and open problems*, Journal of Mathematical Analysis and Applications **551**(2) (2025), 129694 (`arXiv:2409.19768`, DOI: `10.1016/j.jmaa.2025.129694`).

## Problem Statement

Let $X$ be an ordered Banach space, i.e., a real Banach space equipped with a closed cone $`X_+`$ ($`0 \in X_+`$, $`\alpha X_+ + \beta X_+ \subseteq X_+`$ for $`\alpha, \beta \ge 0`$, and $`X_+ \cap (-X_+) = \{0\}`$). The partial order is $`x \le y \iff y - x \in X_+`$.

- **Open Problem 3.2(1):** If every increasing order-bounded sequence in $X$ has a supremum, does it follow that the cone $`X_+`$ is normal?
- **Open Problem 3.2(2):** Is the assumption that $`X_+`$ be normal redundant in Theorem 3.1 (the separable-space theorem)?

## Main Result

Both questions are answered **affirmatively**:

1. **Theorem (`open_problem_3_2_part1`):** If every increasing order-bounded sequence in an ordered Banach space $X$ has a supremum, then $`X_+`$ is normal.
2. **Corollary (`open_problem_3_2_part2`):** Consequently, the normality assumption on $`X_+`$ in Theorem 3.1 is redundant.

## Proof Overview

Assume for contradiction that $`X_+`$ is not normal:

1. **Unbounded order interval:** By completeness of $X$ and closedness of $`X_+`$, non-normality yields $`u \in X_+`$ such that the order interval $[0, u]$ is norm-unbounded.
2. **Scaled unbounded sequence:** Choose $`x_k \in [0, 2^{-(k+1)} u]`$ with $`\|x_k\| > k + 1`$ for every $`k \in \mathbb{N}_0`$.
3. **Positive linear map from $`\ell^\infty`$:** For each $`a \in \ell^\infty_+`$, the partial sums $`s_N(a) = \sum_{k=0}^{N-1} a_k x_k`$ form an increasing sequence in $`[0, \|a\|_\infty u]`$, so the supremum $`T_+(a) = \sup_N s_N(a) \in X_+`$ exists by hypothesis. Order-theoretic properties of suprema show $`T_+`$ is additive and positively homogeneous, with $`T_+(e_k) = x_k`$. Extending via $`L(a) = T_+(a^+) - T_+(a^-)`$ gives a positive linear operator $`L : \ell^\infty \to X`$.
4. **Closed graph and automatic continuity:** Using the order unit $`\mathbf{1} \in \ell^\infty_+`$, any $`c \in \ell^\infty`$ satisfies $`-\|c\|_\infty \mathbf{1} \le c \le \|c\|_\infty \mathbf{1}`$, hence $`-\|c\|_\infty L(\mathbf{1}) \le L(c) \le \|c\|_\infty L(\mathbf{1})`$. Closedness and pointedness of $`X_+`$ immediately imply that $L$ has closed graph. By the Baire Category / Closed Graph Theorem on $`\ell^\infty`$, $L$ is bounded: there exists $`C \ge 0`$ such that $`\|L(a)\| \le C`$ whenever $`\|a\|_\infty \le 1`$.
5. **Contradiction:** Evaluating on the basis vectors $`e_k`$ ($`\|e_k\|_\infty = 1`$) gives $`k + 1 < \|x_k\| = \|L(e_k)\| \le C`$ for all $`k \in \mathbb{N}_0`$, contradicting the Archimedean property.

## Files

- `SupImpliesNormal.lean`: Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) constructing $`\mathbb{Q}`$, $`\mathbb{R}`$ (with Cauchy completeness and least upper bounds), `OrderedBanachSpace`, $`\ell^\infty`$, the Closed Graph Theorem, and the complete proofs of `open_problem_3_2_part1` and `open_problem_3_2_part2`.
- `lean-toolchain`: `leanprover/lean4:v4.36.0`.
- `verify_all.py`: Portable Python 3 standard-library verification script checking algebraic invariants, file hygiene, Lean compilation, and `#print axioms`.
- `REPORT.md`: Detailed technical report.

## Verification

```bash
python3 verify_all.py
```

or directly with Lean 4.36.0:

```bash
lean SupImpliesNormal.lean
```
