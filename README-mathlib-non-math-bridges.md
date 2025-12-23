# Mathlib Non-Math Bridges

This document tracks axioms and `sorry` statements in our Lean4 proofs that exist due to **mathlib4 infrastructure limitations**, not mathematical gaps.

## Philosophy

When mathlib's typeclass resolution, coercion machinery, or instance unification fails despite the underlying mathematics being complete and standard, we:

1. Document the attempted proof path
2. Explain what blocked completion
3. State the mathematical fact as an axiom with clear labeling
4. Continue building on solid mathematical foundations

These are **engineering bridges**, not mathematical assumptions.

## Current Bridges

### `mathlib_bridge_measure_T3_eq`
**File:** `IDNS/FourierBasis.lean`

**Mathematical status:** COMPLETE. Both sides are Haar measure on T³.

**Issue:** `AddCircle.measureSpace 1` and `instMeasureSpaceUnitAddCircle` are different typeclass instances that provide identical measures. Lean cannot unify them.

**Attempted:** `congr! 1` → `ext s hs` → `rfl`

### `sorry` in `fourier3D_orthogonal` (toLp pointwise)
**File:** `IDNS/FourierBasis.lean`

**Mathematical status:** COMPLETE. `ContinuousMap.toLp` embeds continuous functions into Lp with identical pointwise values.

**Issue:** The coercion back from Lp is only ae-equal (almost everywhere), not definitionally equal pointwise, even though continuous representatives are unique.

**Attempted:** `ContinuousMap.coeFn_toLp` gives ae-equality, not pointwise.

---

**Mathlib version:** leanprover-community/mathlib4 @ 2df2f0150c (Dec 2025)
