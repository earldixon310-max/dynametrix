# FC-02 v1 — Result: NULL (publishable negative)

**Run:** 2026-06-15, single locked execution. **Verdict frozen:** `fc02v1_out/verdict.json`, sha256 `3a5434cb68bc2e5b62bd46dd5c07d70d091ea37debd4875c642c2c276d0c87ef`.
**Disposition:** **NULL** — the sealed relational descriptor R does **not** forecast which stable-regime items cross into instability, beyond pointwise content.

## Verdict
The combined gate `G ≥ max(0.03, q99)` did **not** clear:

| quantity | value |
|---|---|
| `G = AUC([v_i_pca⊕R]) − AUC([v_i_pca])` | **−0.0068** |
| baseline AUC (`v_i_pca`) | 0.5637 |
| full AUC (`v_i_pca ⊕ R`) | 0.5568 |
| shuffle null q99 | 0.0245 |
| gate = max(0.03, q99) | 0.030 |
| **disposition** | **NULL** (G < gate) |

R = Laplacian eigenmaps (`R_DIM=8`) of the symmetric kNN graph (`K_NN=10`) over the ρ=0 `mid_mean` `v_i_pca`. Even the **content** baseline barely forecasts destabilization (AUC 0.564 ≈ chance); R adds nothing — indeed slightly hurts — and does not clear its own shuffle null. For this transition and this descriptor, **relational structure beyond density does not forecast the paraphrase-stability transition.**

## Why this NULL is trustworthy (every axis tested or guarded, not asserted)
- **Substrate reproduced (hard-gated):** `stable@0 = 634`, `destabilize_by_ρ* = 483` (151 censored), ρ*=0.6 — identical to v0; capture aborts otherwise. OP curve 0.0615 (ρ=0) → 0.1465 (ρ=0.6).
- **Firewall (label-independence):** `v_i` stored, never used to build any label; labels from discrete answers only. Determinism self-check and want_mid-invariance both PASSED.
- **Content-independence:** clean `[v_i_pca]` vs `[v_i_pca⊕R]` nesting (one PCA, R from `v_i_pca` only), capacity-matched.
- **Relational-vs-density:** degree-preserving, pairing-exact shuffle; mixing target calibrated **empirically** on the real graph via two **over-dispersed** chains that **agreed** (from-original 0.0322 vs from-mixed 0.0312; `mean_retained 0.0319 ≤ ceil 0.0370`; `n_swaps = 10×|E| = 47360`); analytic value (0.0310) used only as a sanity bracket and matched.
- **Connectivity (ε-validity):** the real graph has **2 components** — so skipping all zero-eigenvalue modes (pinned `EIG_ZERO_TOL=1e-6`) was load-bearing, not hypothetical. Gap CLEAN: zero-modes at 1.06e-14, Fiedler at 0.30, component count ε-invariant across a decade. No component-indicator leaked into R or the null.
- **Covariate-independence:** transductive, applied consistently across PCA/R/shuffle; guarded against a silent inductive flip.
- **Provenance:** different-reasoner cold pass LOCK-CLEARED on the reviewed bytes (blocker #1, manifest v2 hashes); verdict byte-frozen.

## Scope — what this NULL does and does NOT say
- It is a result about **this candidate R** (kNN-graph spectral embedding of ρ=0 `mid_mean`) on **this substrate and transition** (Qwen2.5-7B-8bit, MMLU MCQ, paraphrase-stability under typo corruption). It is **not** a claim that no relational descriptor could ever forecast this transition, nor that relational structure is absent — only that this R adds no forecasting signal beyond content here.
- The single execution is the verdict; the frozen result is not to be re-run or shopped. Any new descriptor or transition requires a **new pre-registered single-execution** run.
- A notable incidental structural fact: the stable-regime `mid_mean` representations, k=10-graphed, split into **two disconnected components** — a real property of the representation geometry, though it carried no destabilization-forecasting signal.

## Bottom line
RTVP's first completed item-level test returns a **clean NULL**. The apparatus was built so that this answer is the substrate talking, not the instrument flattering itself: the gate could only fire on relational structure beyond density, and it didn't. A negative that the framework can stand behind.
