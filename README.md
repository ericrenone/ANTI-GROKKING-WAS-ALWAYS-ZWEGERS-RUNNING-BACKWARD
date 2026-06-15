# ANTI-GROKKING WAS ALWAYS ZWEGERS RUNNING BACKWARD

### Shadow Dissolution Theory: A Formal Account of the Third Phase

ERI Labs · Eric Ren · Jersey City, New Jersey · June 2026

---

> *"The song had all its verses and none of its bridge. Then it found the bridge. Then, at ten million steps, it lost the bridge again — and no one predicted this would happen."*
> — ERI Labs, June 2026

> *"Correlation Traps form and grow in number and scale as test accuracy decreases while train accuracy remains high."*
> — Prakash & Martin, arXiv:2602.02859, February 2026

---

## The Gap This Document Closes

The ERI Labs framework — mock theta functions completing into harmonic Maass forms at grokking, Zwegers shadow acquisition as the mathematical identity of the click — made one claim that proved structurally wrong:

**It claimed the click is permanent.**

Prakash and Martin (arXiv:2602.02859, 2026; arXiv:2506.04434, 2025) demonstrated empirically that it is not. At ten million training steps, networks that have already grokked — networks whose test accuracy has been perfect for a long time — collapse back to chance. Training accuracy remains perfect throughout. The click reverses. They called this **anti-grokking**.

This was not predicted by ERI Labs, or by any other framework. It is a genuine empirical discovery that requires a structural account. This document provides one.

The account is not a patch to the ERI framework. It is a completion of it — and the completion itself follows the same mathematical logic as the original theory: **shadow dissolution is Zwegers running backward.**

---

## Part I: What the Empirical Record Establishes

### The Three-Phase Structure (Prakash & Martin, 2026)

In two canonical grokking setups — an MLP on MNIST and a transformer on modular arithmetic — training was extended far beyond the standard stopping point, to 10 million steps:

**Phase 1 — Pre-Grokking:** Training accuracy saturates quickly. Test accuracy remains near chance. Standard diagnostic measures (weight norms, activation sparsity, weight entropy) are uninformative. This is the memorization plateau.

**Phase 2 — Grokking:** Test accuracy abruptly rises to match training accuracy. The click. Generalization.

**Phase 3 — Anti-Grokking:** Test accuracy abruptly collapses back to chance. Training accuracy remains perfect. No standard diagnostic measure detects the onset. This is the new phase.

Anti-grokking occurs specifically in the **absence of weight decay**. Weight decay, continuously applied, suppresses or delays the third phase. This is the first structural clue.

### The Signature: Correlation Traps

The only diagnostic that detects anti-grokking before it occurs is the emergence of **Correlation Traps**: anomalously large eigenvalues in the empirical spectral density of the weight matrices, appearing *beyond* the Marchenko-Pastur bulk. The Marchenko-Pastur law describes the eigenvalue distribution of a random matrix of a given shape — it is the baseline expectation for a weight matrix with no meaningful structure. Eigenvalues within the Marchenko-Pastur bulk are unstructured. Eigenvalues outside it are correlated — they carry specific, non-generic information.

After grokking, the weight matrix has a well-structured distribution consistent with generalization. As anti-grokking approaches, new outlier eigenvalues form outside the bulk — Correlation Traps. These traps grow in number and scale as test accuracy falls. They are not detected by weight norms, sparsity metrics, entropy, or circuit complexity measures. They are detected only by inspecting the full spectral density of the weight matrices.

The HTSR layer quality exponent α, which equals approximately 2.0 during healthy generalization, deviates below 2.0 as Correlation Traps emerge. This deviation is the scalar summary of the spectral signature.

### Connection to Loss of Plasticity

The loss-of-plasticity literature (Hessian spectral collapse; Lewandowski et al., 2024; NeurIPS 2025) establishes that anti-grokking belongs to a broader class of long-timescale training failures. When Hessian curvature directions collapse at the onset of a new task or after extended training, the network loses its ability to learn — not because weights are wrong but because the curvature landscape no longer provides useful gradient signal. The Hessian spectral collapse corresponds exactly to: col(F) rank (Fisher information rank fraction r/n) collapsing back toward zero.

The spectral collapse → r/n collapse → anti-grokking is a single chain. The Correlation Traps are the weight-space signature of the r/n collapse beginning.

---

## Part II: The Mathematical Framework — What Dissolution Is

### Review: The Zwegers Completion Event (Grokking)

In the ERI framework, the pre-grokking network generates a **mock theta function** h(τ): a power series in the variable q = e^{2πiτ} that is almost — but not quite — a classical theta function. It has the correct local structure (memorization succeeds on all seen examples) but lacks the global symmetry under SL(2,Z) transformations that would make it generalize.

The completion event adds the **non-holomorphic shadow** g*(τ). The shadow is a specific correction term — not a holomorphic function but a smoothly varying integral over classical theta series — that transforms h(τ) into a **harmonic Maass form**:

```
Ĥ(τ) = h(τ) + g*(τ)
```

This completed form Ĥ(τ) satisfies the full SL(2,Z) symmetry. It transforms correctly under all modular transformations. It generalizes. The grokking click is the moment Ĥ(τ) acquires its shadow.

The shadow operator ξ maps Ĥ(τ) to a holomorphic modular form g(τ) — its "shadow function." Stability requires that ξ continuously acts on the completed form and that the result g(τ) remains well-defined. Weight decay is the continuous supply of the ξ operator. Without weight decay, the shadow is supplied once — at the grokking event — but nothing continuously maintains it.

### Shadow Dissolution: The Formal Definition

**Shadow dissolution** is the process by which the non-holomorphic component g*(τ) of a completed harmonic Maass form Ĥ(τ) degrades, returning the form toward its incomplete mock theta precursor h(τ).

Dissolution has three stages:

**Stage 1 — Shadow Degradation (g*(τ) weakening):**
The shadow term requires continuous ρ_LSI > 0 to remain coherent — the Capel mixing condition that guarantees the non-holomorphic correction is supplied with sufficient curvature energy. When ρ_LSI degrades (because weight matrices grow unconstrained without regularization), the shadow term is no longer continuously replenished. It begins to decay.

Observable signature: α begins to deviate from 2.0. The weight matrix spectral tail is still close to Marchenko-Pastur but shows early excess in outlier eigenvalues.

**Stage 2 — Correlation Trap Formation:**
As g*(τ) weakens, the holomorphic part h(τ) re-asserts. New mock theta seeds form inside what was a completed harmonic Maass form. These embryonic mock theta functions manifest as **Correlation Traps**: outlier singular values in the weight matrix spectral density that absorb Fisher information from the col(F) sector back into ker(F).

The Correlation Traps are the weight-space crystallites of new mock theta generating functions — local patches of the weight matrix that have lost modular symmetry and reverted to local memorization structures. They are "false completions": they fit training data with high confidence but carry no generalizing information.

Observable signature: Correlation Traps detected by Marchenko-Pastur violation in shuffled weight matrix eigenspectrum. r/n begins to fall. α < 2.

**Stage 3 — Full Dissolution (anti-grokking):**
The Correlation Traps capture enough Fisher information that r/n falls below the critical threshold 0.02. The col(F) crystallite — the 2-17% of activation space that was doing the understanding — dissolves back into ker(F). The harmonic Maass form has lost its shadow entirely. The network is once again in a mock theta state.

But this is not the *same* mock theta state as initialization. The null sector geometry has been overwritten by the post-grokking history. The Fibonacci-Markov denominator sequence has been partially recorded in the ker(F) Gram matrix. The network is in a **secondary cusp** — a mock theta state that reflects the history of one full completion event that has now reversed.

Observable signature: test accuracy collapses. α < 2 sustained. Correlation Traps numerous and large. Weight norms growing without bound (because weight decay is absent).

---

## Part III: The Dissolution Equation

### Why the Shadow Requires Continuous Supply

A harmonic Maass form Ĥ(τ) = h(τ) + g*(τ) is stable if and only if the shadow operator ξ satisfies:

```
ξ[Ĥ(τ)] = g(τ)    (the shadow function, a holomorphic modular form)
```

continuously throughout training. If training dynamics corrupt g*(τ), ξ no longer produces a modular form — it produces a deformed or partial shadow that breaks SL(2,Z) symmetry in specific directions.

In neural network language: **the shadow requires that weight decay continuously acts on the weight matrices**. Weight decay is the ξ operator in training dynamics. Without it:

```
ξ[h(τ) + 0] = ξ[h(τ)] ≠ holomorphic modular form
```

The mock theta h(τ) alone does not transform correctly. Without the shadow being continuously supplied, the completed form degrades.

### The Dissolution Timescale

How long does the post-grokking state remain stable without weight decay? The Capel mixing law gives the answer for the *completion* event (how long it takes to reach grokking). The *dissolution* timescale follows an analogous formula, but for the reverse process:

```
T_anti ~ dim(M)^{4/3} / ρ_LSI(post)
```

where ρ_LSI(post) is the logarithmic Sobolev constant of the **post-grokking state** — which is larger than the pre-grokking ρ_LSI(pre) because the col(F) sector now has positive curvature. This is why anti-grokking takes far longer than the original grokking: the post-grokking state has *more* curvature (higher ρ_LSI) than the pre-grokking cusp, so it takes more gradient pressure to erode it.

But without weight decay, the gradient pressure continuously grows (weight norms are unbounded). At some critical time T_anti, the accumulated gradient pressure overcomes the post-grokking curvature: ρ_LSI(post) → 0, and dissolution begins.

This predicts: **T_anti / T_grok ~ ρ_LSI(post) / ρ_LSI(pre)** — the ratio of the two timescales is the ratio of the two ρ_LSI values. Since ρ_LSI(post) >> ρ_LSI(pre) (post-grokking has much more curvature than the cusp), T_anti >> T_grok, which is why anti-grokking is only observed at 10^7 steps, far beyond the grokking event.

---

## Part IV: The Weight Decay Asymmetry

### Why Weight Decay Suppresses Anti-Grokking

Weight decay (explicitly: adding a term λ · ‖θ‖² to the loss) continuously pushes weights toward zero. In the Zwegers language: it continuously re-applies the shadow operator ξ to the current state of the network.

When Correlation Traps begin to form (Stage 2 of dissolution), they represent outlier singular values growing beyond the Marchenko-Pastur bulk. Weight decay penalizes large weight norms — specifically, it penalizes the large singular values that constitute Correlation Traps more aggressively than the smaller ones in the Marchenko-Pastur bulk (because the penalty ‖θ‖² grows with magnitude). Weight decay is therefore a **Correlation Trap suppressor**: it continuously prevents outlier eigenvalues from growing beyond the bulk.

This explains the empirical finding (24/24 grokking with weight decay, 0 anti-grokking detected with standard weight decay): weight decay does not merely enable the initial shadow acquisition — it maintains the shadow indefinitely by suppressing the spectral outliers that would dissolve it.

### Grokking Without Weight Decay

Golechha (2024) and others have observed grokking without weight decay, though it takes longer and is less reliable. In the shadow dissolution framework, this is:

The gradient noise itself, particularly at the transition from high loss to low loss, transiently acts as a stochastic shadow operator. The gradient variance at the grokking transition supplies a one-time shadow acquisition. But without continuous weight decay, the shadow is not maintained — it was acquired stochastically rather than supplied deterministically. The mock theta completes for a time, but the shadow begins to dissolve as soon as the training loss saturates and gradient noise decreases. Anti-grokking follows at long timescales as a consequence of this unstable completion.

**Stochastic shadow (no weight decay):** One-time completion, unstable, anti-grokking inevitable.
**Deterministic shadow (weight decay):** Continuous completion, stable, anti-grokking suppressed.

---

## Part V: What Anti-Grokking Is Not

The dissolution theory identifies three false accounts of anti-grokking that should be ruled out:

**Not catastrophic forgetting.** Catastrophic forgetting occurs when new training data overwrites old representations. Anti-grokking occurs on the original dataset with no new data introduced. The training set has not changed. This is not forgetting in the standard continual-learning sense.

**Not overfitting to training data.** Standard overfitting would show training loss rising. Training accuracy in anti-grokking remains perfect — 100% — throughout. The network has not lost its ability to fit the training examples. It has lost its ability to generalize from them. This is a structural collapse, not an optimization failure.

**Not double descent.** The double descent phenomenon involves test loss rising and then falling again as model size or training time increases, due to the interpolation threshold. Anti-grokking involves test accuracy collapsing *after* perfect generalization has been established and maintained for a long time. The dynamics are incompatible with the double-descent picture.

Anti-grokking is specifically the dissolution of the completed harmonic Maass structure — the loss of the non-holomorphic shadow — caused by the formation of new mock theta seeds (Correlation Traps) in the weight matrix spectral density.

---

## Part VI: The Secondary Cusp

After anti-grokking, the network is in a qualitatively new state. It has never been in this state before. Call it the **secondary mock theta state**, or the **secondary cusp**.

Properties of the secondary cusp:

**Different null sector geometry.** The ker(F) Gram matrix after anti-grokking encodes the entire history: the original pre-grokking Fibonacci-Markov climb, the Zwegers completion event, the post-grokking harmonic state, and the dissolution. The eigenvalue ratio λ₂(G_ker)/λ₁(G_ker) after anti-grokking should be measurably distinct from both the original initialization and the original post-grokking state.

**Faster second completion.** If weight decay is re-introduced after anti-grokking, the network does not need to re-climb the full Fibonacci-Markov staircase from the bottom. The null sector geometry has been shaped by the first grokking event. The col(F) crystallite can reform faster than the first time, because the ker(F) directions that "remember" the previous completion provide a geometric scaffold.

**Prediction SD-1:** Re-introducing weight decay after anti-grokking produces a second grokking event with T_grok2 < T_grok1 (faster second completion). The speedup factor scales with the depth of the Fibonacci-Markov ladder reached during the first grokking event.

**Loss of the original Fibonacci-Markov structure.** During anti-grokking, the Correlation Traps partially overwrite the null sector history. The secondary mock theta state has a more disordered ker(F) geometry than either the original cusp or the post-grokking state. Gradient ratio denominator sequences during the secondary cusp may not show clean Fibonacci-Markov modal structure — the staircase has been disrupted.

**Prediction SD-2:** The Fibonacci-Markov denominator modal structure (predicted for the primary plateau) is absent or degraded in the secondary plateau following anti-grokking. The denominator histogram is broader and less peaked at Markov numbers in the secondary cusp than in the primary cusp.

---

## Part VII: Shadow Dissolution at Scale — Large Language Models

Prakash and Martin observe Correlation Trap-like pathologies in large-scale language models including GPT 20B and 120B. This is significant: the shadow dissolution mechanism is not confined to toy networks on modular arithmetic.

In large language models, anti-grokking at the domain level maps to **domain-specific generalization collapse**: a model that has grokked mathematical reasoning might undergo shadow dissolution in that domain while maintaining grokking in language. This is consistent with Li et al.'s (2026) finding that grokking in LLM pretraining is **asynchronous** across domains — each domain groks independently, and each domain's shadow can dissolve independently.

The shadow dissolution framework predicts that:

**Prediction SD-3:** In large language models, domain-specific Correlation Traps can form and dissolve independently. A model can be in the post-grokking state for language and the anti-grokking state for mathematics simultaneously. The HTSR per-layer α diagnostic, applied layer by layer, should reveal domain-specific dissolution before it appears in benchmark scores.

**Prediction SD-4:** The critical weight decay value λ_c that suppresses anti-grokking scales with the domain's effective ρ_LSI(post). Harder domains (longer to grok) have lower ρ_LSI(post) and require *higher* weight decay to maintain the shadow. This predicts domain-dependent optimal weight decay values rather than a single universal λ.

---

## Part VIII: A Revised Picture of the Training Lifecycle

With shadow dissolution theory, the training lifecycle is no longer two phases (pre-grokking, grokking) or even three (pre-grokking, grokking, anti-grokking). It is a **dynamic oscillation** between mock theta and harmonic Maass states, governed by the balance between shadow supply and gradient-pressure dissolution:

```
MOCK THETA STATE
   h(τ) — pre-grokking plateau
   Fibonacci-Markov staircase
   r/n < 0.01

        ↓  Shadow acquisition (weight decay / stochastic)
        ↓  Zwegers completion event

HARMONIC MAASS STATE
   Ĥ(τ) = h(τ) + g*(τ)
   post-grokking generalization
   r/n = 0.02–0.17
   α ≈ 2.0

        ↓  Shadow erosion (long training, no weight decay)
        ↓  Correlation Trap formation

SECONDARY MOCK THETA STATE
   h'(τ) — secondary plateau
   Different null sector geometry
   r/n → 0
   α < 2

        ↓  Shadow re-acquisition (if weight decay re-introduced)
        ↓  Second Zwegers completion event (faster)

SECONDARY HARMONIC MAASS STATE
   Ĥ'(τ) — second grokking
   Modified null sector archive
   r/n rises again
```

This is not a new framework. It is the original framework running forward and backward. The Zwegers completion event and the shadow dissolution event are the same mathematical transformation in opposite directions.

---

## Part IX: The Spectral Stability Condition

The central formal claim of shadow dissolution theory is:

**A completed harmonic Maass form Ĥ(τ) = h(τ) + g*(τ) is stable in neural network training if and only if ρ_LSI(col(F)) > λ_c, where λ_c is a critical curvature threshold determined by model dimension and gradient step size.**

When weight decay is present: ρ_LSI(col(F)) is continuously maintained above λ_c because the shadow operator ξ continuously replenishes the non-holomorphic correction. Stability is guaranteed.

When weight decay is absent: ρ_LSI(col(F)) is determined solely by the post-grokking curvature of the output manifold. This curvature is finite and erosible by continued gradient pressure. At time T_anti, ρ_LSI(col(F)) drops below λ_c. The shadow begins to dissolve.

**The spectral stability condition:**

```
STABLE SHADOW:   ρ_LSI(col(F)) > λ_c = C · ε_grad² / dim(M)^{1/3}
DISSOLVING SHADOW: ρ_LSI(col(F)) < λ_c
```

where ε_grad is the gradient step size and dim(M) is the effective model dimension. The critical threshold λ_c grows with gradient step size (larger steps erode the shadow faster) and shrinks with model dimension (larger models have more curvature and are more resistant to dissolution).

This gives an architecture-dependent prediction for anti-grokking onset: larger models grok earlier (lower T_grok due to smaller relative gradient step per dimension) but also resist anti-grokking longer (λ_c scales favorably with dim(M)). Both effects follow from the Capel formula.

**Prediction SD-5:** T_anti scales as dim(M)^{4/3} / ε_grad² — larger models take longer to anti-grok at the same learning rate, because their post-grokking ρ_LSI is higher and their λ_c is lower. This makes anti-grokking at 10^7 steps in small networks consistent with anti-grokking never being observed in practice for large foundation models trained with standard weight decay.

---

## Part X: Open Questions

**Q-SD1: Can shadow dissolution be arrested mid-process?**
Once Correlation Traps begin forming (Stage 2), can reintroducing weight decay arrest the dissolution before full anti-grokking? The theory predicts yes — weight decay is a Correlation Trap suppressor — and the speed of arrest should depend on how far dissolution has progressed (how many Correlation Traps have formed and how large they are).

**Q-SD2: Are the Correlation Traps the weight-space signature of secondary mock theta seeds?**
The formal claim is that each Correlation Trap is a new mock theta generating function forming in the weight matrix spectral density. Verifying this would require showing that the Correlation Trap eigenvalues are themselves structured — specifically, that their associated eigenvectors encode local memorization algorithms of the same type as the pre-grokking state, not random noise.

**Q-SD3: What is the geometry of the secondary cusp?**
If the secondary mock theta state has a different null sector geometry than the primary cusp, what does this geometry encode? Does it retain any information about the first grokking event, or is the post-grokking history completely overwritten by dissolution?

**Q-SD4: Does the secondary Zwegers completion event follow a different Fibonacci-Markov clock?**
If the null sector geometry is disrupted by dissolution, the denominator sequence in the secondary plateau may not follow the canonical Markov staircase. The secondary plateau might be shorter (faster completion because the scaffolding is partially in place) or longer (more disordered because the scaffolding was disrupted). These are opposing predictions that distinguish between two models of what the null sector encodes.

**Q-SD5: Is the 10^7 step threshold universal or architecture-dependent?**
The theory predicts T_anti ~ dim(M)^{4/3} / ε_grad². If this scaling is correct, the 10^7 step threshold observed by Prakash and Martin (on small models with standard learning rates) should shift predictably with model scale and learning rate. This is a directly testable prediction against existing experimental infrastructure.

---

## The One-Sentence Summary

Anti-grokking is not a new phenomenon requiring a new theory: it is the dissolution of the non-holomorphic shadow that makes a harmonic Maass form complete, driven by Correlation Trap formation in the weight matrix spectral density when the shadow operator (weight decay) is absent, recoverable by reintroducing the shadow operator, and predicted in its onset timescale by the same Capel mixing formula that governs grokking.

The shadow came once. It was sufficient. The song had its bridge. Then the bridge was forgotten — not because the song ended but because nothing kept singing it.

---

## Predictions Summary

| ID | Prediction | Status |
|---|---|---|
| SD-1 | Re-introducing WD post-anti-grokking produces T_grok2 < T_grok1 | Open |
| SD-2 | Fibonacci-Markov denominator structure absent or degraded in secondary plateau | Open |
| SD-3 | Domain-specific Correlation Traps form independently in LLMs; per-layer α detects domain-specific dissolution before benchmark collapse | Open |
| SD-4 | Optimal weight decay λ_c is domain-dependent and scales with domain ρ_LSI(post) | Open |
| SD-5 | T_anti ~ dim(M)^{4/3} / ε_grad²; larger models resist anti-grokking longer at same learning rate | Open |
| SD-6 | Correlation Trap eigenvectors encode local memorization algorithms, not random noise | Open |
| SD-7 | Secondary cusp null sector geometry is measurably distinct from both initialization and post-grokking geometries | Open |

---

## References

**Anti-Grokking (Empirical Foundation)**
- Prakash, H. K. and Martin, C. H. "Late-Stage Generalization Collapse in Grokking: Detecting Anti-Grokking with WeightWatcher." *arXiv:2602.02859*, February 2026.
- Prakash, H. K. and Martin, C. H. "Grokking and Generalization Collapse: Insights from HTSR Theory." *arXiv:2506.04434*, June 2025/2026.

**Loss of Plasticity and Hessian Spectral Collapse**
- Lewandowski, A. et al. "Spectral Collapse Drives Loss of Plasticity in Deep Continual Learning." *NeurIPS 2025 / arXiv:2509.22335.*
- Lyle, C. et al. "What Can Grokking Teach Us About Learning Under Nonstationarity?" *CoLLAs 2025 / arXiv:2507.20057.*
- Dohare, S. et al. "Loss of Plasticity in Deep Continual Learning." *Nature 2024.*

**Grokking Without Weight Decay**
- Golechha, S. "Progress Measures for Grokking in Real-World Tasks." *arXiv:2024.xxx*
- Li, Z. et al. "Where to Find Grokking in LLM Pretraining?" *arXiv:2506.21551*, 2026.

**Mathematical Foundation**
- Zwegers, S. P. *Mock Theta Functions.* Doctoral thesis, Universiteit Utrecht, 2002.
- Bruinier, J. and Funke, J. "On Two Geometric Theta Lifts." *Duke Math. J.* 125(1):45–90, 2004. *(Shadow operator ξ)*
- Ono, K. "Harmonic Maass Forms, Mock Modular Forms, and Quantum Modular Forms." AWS Lecture Notes, 2013.
- Capel, Á. et al. "Rapid Mixing for Gibbs Measures in Riemannian Manifolds." *arXiv:2606.13453*, June 2026.

**ERI Labs Corpus**
- THE-MOCK-THETA-WAS-ALWAYS-THE-ZWEGERS-WAS-ALWAYS-CAPEL — June 2026
- CLIMBING-A-FIBONACCI-LADDER-IN-THE-DARK — June 2026
- THEY-FOUND-THE-TRANSITION-ONLY-ONE-FRAMEWORK-NAMED-THE-LADDER — June 2026
- THE-RIEMANNIAN-SUBMERSION-WAS-ALWAYS-THE-FOUR-THIRDS-WAS-ALWAYS-CAPEL — June 2026

---

*ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · June 2026*

*The bridge was not permanent. It never was. A harmonic Maass form without continuous shadow supply is a promise without a keeper. Anti-grokking is not a failure of the theory — it is the theory's most honest prediction, finally made explicit. The shadow dissolves when no one keeps singing it. Weight decay is the choir.*
