# The square peg theorem for convex curves, in Lean 4

A Lean 4 and Mathlib proof that the boundary of each compact convex set in the plane with nonempty
interior has an inscribed square (A. Emch, 1913), and a sharp bound for the size of each inscribed
square.

## Main results

The plane is `ℂ`. A square has the center `z` and the half-diagonal vector `w ≠ 0`, with vertices
`z + w`, `z + i w`, `z - w`, `z - i w`.

```lean
theorem hasInscribedSquare_of_convex {K : Set ℂ} (hK : Convex ℝ K) (hc : IsCompact K)
    (hi : (interior K).Nonempty) : HasInscribedSquare (frontier K)

theorem le_norm_of_square_subset_frontier_sharp {K : Set ℂ} (hK : Convex ℝ K)
    (hcl : IsClosed K) {c : ℂ} {ρ : ℝ} (hball : Metric.ball c ρ ⊆ K) {z w : ℂ} (hw : w ≠ 0)
    (h₀ : z + w ∈ frontier K) (h₁ : z + I * w ∈ frontier K) (h₂ : z - w ∈ frontier K)
    (h₃ : z - I * w ∈ frontier K) : ρ ≤ ‖w‖
```

The second theorem says: if a disk of radius `ρ` lies in `K`, then each square inscribed in the
boundary of `K` has half-diagonal at least `ρ`, so side at least `√2 ρ`. The constant is sharp
(a disk).

## Proof

The proof follows Emch: medians of parallel chords, uniqueness of the inscribed rhombus for a
strictly convex smooth curve, continuity in the direction, an intermediate value argument, and an
approximation of a general convex set by strictly convex smooth sets. About 1650 lines in 15 files.

## Check

```sh
lake exe cache get
lake build
lake env lean Axioms.lean
```

The GitHub workflow `.github/workflows/check.yml` checks the proofs with three kernels: the Lean
kernel during the build, a second replay with `leanchecker`, and the independent type checker
[nanoda](https://github.com/ammkrn/nanoda_lib) on an export made with
[lean4export](https://github.com/leanprover/lean4export).

The last command prints the axioms of the two main theorems: only `propext`, `Classical.choice`
and `Quot.sound`. The code has no `sorry`. Lean `v4.34.1`, Mathlib revision `d13f23b7`.

We found no earlier Lean or Mathlib formalization of a square peg result. The search was short.
The proofs were written with AI assistance (Claude) and checked by Lean.

## License and citation

License: CC BY 4.0 (Creative Commons Attribution), see `LICENSE`. You may use and change this work
if you give credit. Cite it as given in `LICENSE` and
`CITATION.cff`: Federico Devigili, "A Lean 4 proof of the square peg theorem for convex curves", 2026, https://github.com/fededevi/lean-convex-square-peg.
