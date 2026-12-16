# Technical Report: Resolution of Open Problem 3.2 (FORM-20522)

## Target Problem

- **Source:** Jochen Glück, *Increasing sequences in ordered Banach spaces – New theorems and open problems*, J. Math. Anal. Appl. **551**(2) (2025), 129694 (`arXiv:2409.19768`, DOI: `10.1016/j.jmaa.2025.129694`).
- **Specific Open Problem:** Open Problem 3.2 (`op:sup-implies-normal`), Parts (1) and (2) — strictly disjoint from Section 6 ("Weakly convergent increasing sequences").
  - **Part (1):** If every increasing order-bounded sequence in an ordered Banach space $X$ has a supremum, does it follow that the cone $`X_+`$ is normal?
  - **Part (2):** Is the assumption that $`X_+`$ be normal redundant in Theorem 3.1 (the separable-space theorem)?
- **Resolution Status:** `SOLVED_COMPLETE` (both Parts (1) and (2) resolved affirmatively).

## Mathematical Proof Summary

Let $X$ be an ordered Banach space (real Banach space with a closed pointed convex cone $`X_+`$) such that every increasing order-bounded sequence in $X$ has a supremum. Suppose for contradiction that $`X_+`$ is not normal.

1. **Unbounded order interval (`exists_unbounded_order_interval`):** Non-normality yields sequences $`0 \le a_n \le b_n`$ with $`\|a_n\| > (n+1) 2^{n+1} \|b_n\|`$. Pointedness gives $`\|b_n\| > 0`$. Setting $`b'_n = 2^{-(n+1)} \|b_n\|^{-1} b_n`$ and $`a'_n = 2^{-(n+1)} \|b_n\|^{-1} a_n`$, the series $`u = \sum_{n=0}^\infty b'_n`$ converges in $X$ by completeness, $`u \in X_+`$ and $`a'_n \le b'_n \le u`$ by closedness of $`X_+`$, and $`\|a'_n\| > n + 1`$. Thus $[0, u]$ is norm-unbounded.
2. **Scaled unbounded sequence (`exists_unbounded_scaled_seq`):** For each $`k \in \mathbb{N}_0`$, choose $`z_k \in [0, u]`$ with $`\|z_k\| > (k+1) 2^{k+1}`$ and set $`x_k = 2^{-(k+1)} z_k \in [0, 2^{-(k+1)} u]`$, so $`\|x_k\| > k + 1`$.
3. **Positive linear map $`L : \ell^\infty \to X`$:** For $`a \in \ell^\infty_+`$, the partial sums $`s_N(a) = \sum_{k=0}^{N-1} a_k x_k`$ are increasing and lie in $`[0, \|a\|_\infty u]`$. By hypothesis, $`T_+(a) = \sup_N s_N(a) \in X_+`$ exists. Standard order arguments yield $`T_+(a + b) = T_+(a) + T_+(b)`$, $`T_+(c a) = c T_+(a)`$ for $`c \ge 0`$, and $`T_+(e_k) = x_k`$. Extending by $`L(a) = T_+(a^+) - T_+(a^-)`$ gives a positive linear map $`L : \ell^\infty \to X`$ with $`L(e_k) = x_k`$.
4. **Closed graph and boundedness (`closed_graph_bounded`):** For any $`c \in \ell^\infty`$, $`\|c\|_\infty \mathbf{1} \pm c \in \ell^\infty_+`$, so positivity gives $`\|c\|_\infty L(\mathbf{1}) \pm L(c) \in X_+`$. If $`s_n \to a`$ in $`\ell^\infty`$ and $`L(s_n) \to y`$ in $X$, applying this to $`c_n = s_n - a \to 0`$ and passing to the limit using closedness and pointedness of $`X_+`$ yields $y = L(a)$. Hence $L$ has closed graph. A self-contained Baire Category / Closed Graph proof on $`\ell^\infty`$ yields $`C \ge 0`$ such that $`\|L(a)\| \le C`$ whenever $`\|a\|_\infty \le 1`$.
5. **Contradiction:** Choosing $k > C$ and testing $`a = e_k`$ ($`\|e_k\|_\infty = 1`$) gives $`k + 1 < \|x_k\| = \|L(e_k)\| \le C < k + 1`$, a contradiction.
6. **Part (2) (`open_problem_3_2_part2`):** Since every ordered Banach space satisfying the supremum hypothesis automatically has a normal cone, the normality hypothesis in Theorem 3.1 is redundant.

## Formalization & Verification

- **File:** `SupImpliesNormal.lean` (3,915 lines, standalone pure Lean 4 `v4.36.0`, `Init`-only, zero external imports).
- **Self-contained foundation:** Includes full constructions from first principles of $`\mathbb{Q}`$, $`\mathbb{R}`$ (Cauchy completion of $`\mathbb{Q}`$, Archimedean property, Cauchy completeness, least upper bound property via bisection), `OrderedBanachSpace`, $`\ell^\infty`$ (`LInf`, with norm via `Real.exists_sSup` and completeness), and the Closed Graph Theorem.
- **Axioms verified via `#print axioms`:**
  - `OrderedBanachSupNormal.open_problem_3_2_part1`: `[propext, Classical.choice, Quot.sound]`
  - `OrderedBanachSupNormal.open_problem_3_2_part2`: `[propext, Classical.choice, Quot.sound]`
- **Compile time:** ~8s on Lean `v4.36.0` (zero errors, zero warnings).
- **Independent Python verification:** `verify_all.py` (stdlib-only) checks exact rational scaling invariants, Closed Graph iteration identities, file hygiene, and runs the Lean 4 compiler check.
