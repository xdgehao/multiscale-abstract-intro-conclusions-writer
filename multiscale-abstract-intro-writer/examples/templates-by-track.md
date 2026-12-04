# Fill-in-the-Blank Templates by Research Track

Use these structural skeletons as rapid starting blueprints when drafting a new
paper, adapting every bracketed slot `[...]` to the manuscript's exact physics,
mathematics, and numerical results while respecting the anti-repetition zoom
contract between Abstract and Introduction.

> **Output Discipline**: The bold paragraph labels (`P1`, `P2`, ...) below are
> outline annotations only. **Never** output bold paragraph-opening subheadings
> in the actual manuscript. Also strictly avoid `reconstruct*` (all forms), any
> dashes (`—`, `---`, `–`, `--`, `\text{--}`, or spaced ` - `), and any
> parenthetical clauses `(...)` used as substitutes for dashes in the generated
> prose.

---

## Template A — Track A: Multiscale PDE / SOTS / HOTS / Nonlinear / Curvilinear

### Abstract Skeleton (~175–205 words, 6–8 sentences)
> This study proposes a novel `[Method Name (ACRONYM)]` tailored for `[target
> time-dependent/nonlinear/coupled multiphysics problem]` of `[composite /
> heterogeneous shell structures]` featuring `[temperature-dependent material
> properties / multiple spatial scales / orthogonal periodic configurations]`.
> The key contributions of this work lie in the establishment of a
> `[high-accuracy multiscale formulation incorporating higher-order correction
> terms]`, along with `[pointwise / global integral-norm error estimates with
> explicit convergence rates]`. By virtue of `[multiscale asymptotic analysis /
> recursive two-scale analysis and Taylor series expansion]`, `[two classes of
> auxiliary cell functions / macro-meso-micro correlative solutions]` and
> homogenized macroscopic equations are rigorously constructed, which
> `[maintain the local balance of ... / preserve local energy and momentum
> conservation / relax C^1 continuity requirements]`. `[Pointwise comparisons
> among two-scale, LOTS, and HOTS solutions / Global error estimates]`
> theoretically demonstrate `[the local well-balanced property and high
> computational precision]`. Furthermore, an efficient `[two-stage offline-online
> / space-time FEM-FDM decoupled]` numerical algorithm is elaborated in detail.
> Finally, `[2D and 3D / representative]` numerical experiments are conducted to
> showcase the `[exceptional numerical accuracy, long-time stability, and
> significantly reduced computational cost]` of the proposed method. This study
> offers a unified and robust computational framework for `[large-scale
> multiphysics simulation of practical heterogeneous structures]` `[and
> degenerates naturally to classical Cartesian/cylindrical formulations as
> special limiting cases]`.
>
> **Keywords:** `[Target multiphysics problem]`; `[Composite / geometric
> configuration]`; `[Method Name (ACRONYM)]`; `[Error estimation / Local
> well-balanced analysis]`; `[Two-stage / Space-time numerical algorithm]`

### Introduction Skeleton (6 Paragraphs, ~950–1150 words)
- **P1 (Background + Anchor + Cost + Significance, ~130w)**:
  `[Composite/heterogeneous structures]` are widely deployed in `[aerospace /
  electronic packaging / civil engineering]` owing to `[superior properties]`.
  In practical service, these structures operate under `[extreme coupled loads
  + concrete anchor: e.g., heat flux up to 1 kW/cm^2 or MgB_2 magnetization]`,
  inducing pronounced `[nonlinear / two-way coupled / size-dependent]`
  responses across multiple spatial scales. Direct full-resolution numerical
  simulation requires exceptionally refined meshes and incurs prohibitive
  computational overhead. Therefore, developing efficient and high-accuracy
  multiscale computational methods for `[target problem]` carries great
  theoretical significance and practical value.
- **P2 (Governing Math Obstacles OR Scale/Physics Escalation, ~150w)**:
  Within the continuum mechanics framework, the governing equations for
  `[target problem]` are formulated over domain $\Omega \subset \mathbb{R}^n$
  ($n=2,3$) with small periodic scale parameter $0 < \varepsilon \ll 1$.
  `[State unknown fields and oscillating/nonlinear coefficients.]` Two severe
  challenges arise: firstly, `[highly oscillatory / sharply discontinuous
  coefficients demand ultra-fine space-time discretization]`; secondly,
  `[nonlinearity / strong coupling / 4th-order operators render classical linear
  tools such as the Laplace transform inapplicable]`. Hence, novel multiscale
  techniques are urgently required.
- **P3 (Lit Review L1 — Classical Multiscale & Sub-field, ~180w)**:
  Over the past decades, numerous multiscale methods have been developed,
  including AHM, numerical homogenization, HMM, VMS, MsFEM, GMsFEM, and LOD.
  `[Survey closest sub-field: e.g., chronological PDE studies OR Bensoussan's
  reiterated homogenization OR curvilinear/nonlocal multiscale works.]`
  However, most existing approaches suffer from `[Limitation 1: e.g., Cartesian
  periodicity / effective parameters only / coupled coordinate assumption
  y=x/\varepsilon, z=x/\varepsilon^2 / homogeneous materials only]`.
- **P4 (Lit Review L2 — Group's Prior Lineage -> Exact Gap, ~170w)**:
  Recently, Cui's research group systematically developed `[SOTS / HOTS]`
  methods by introducing higher-order correction terms to accurately capture
  microscale oscillatory fields across `[prior applications]`. Nevertheless,
  these previous multiscale algorithms cannot be directly applied to `[target
  problem]` due to `[Obstacle 1]`, `[Obstacle 2]`, and `[Obstacle 3]`. In
  summary, multiscale modeling targeting `[exact problem]` remains insufficient.
- **P5 (Present Work & Technical Roadmap, ~160w)**:
  Motivated by the above challenges, this paper aims to construct `[Method Name
  (ACRONYM)]` for `[target problem]`. Firstly, `[asymptotic / decoupling /
  curvilinear modeling step]`. Further, `[pointwise / explicit-rate
  integral-norm error analysis step]`. Afterwards, `[offline-online / FEM-FDM
  decoupled / Dirichlet-BC numerical algorithm step]`. Notably, `[highlight
  unification, stability, or limiting-case degeneration]`.
- **P6 (Paper Organization + Einstein Convention, ~130w)**:
  The rest of this paper is organized as follows. Section 2 `[governing
  equations & multiscale derivation]`. Section 3 `[error estimation OR numerical
  algorithm]`. Section 4 `[numerical algorithm OR numerical experiments]`.
  `[Section 5 if 6-section structure.]` Finally, Section 5 (or 6) draws the main
  conclusions and points out promising directions for future investigations.
  Throughout this paper, the Einstein summation convention over repeated indices
  is adopted for notational simplicity.

---

## Template B — Track B: Stochastic Multiscale Modeling & Strength/Property Prediction

### Abstract Skeleton (~185–210 words, 6–7 sentences)
> Stochastic multiscale modeling and analysis for `[strength / effective
> property prediction]` of composite structures with complex multiscale random
> configurations remain challenging due to `[high-dimensional geometric and
> material uncertainties, nonlinear characteristics, and repeated RVE
> evaluations]`. In this paper, a `[Method Name (ACRONYM)]` is developed to
> overcome these computational limitations across microscale, mesoscale, and
> macroscale. Based on `[stochastic asymptotic homogenization theory and
> micromechanical analysis]`, `[ACRONYM]` models `[random structural
> heterogeneities and material uncertainties via modified RVE generation and
> Weibull / probabilistic models]` and establishes `[higher-order stochastic
> multiscale formulations with mesoscopic and microscopic auxiliary cell
> functions]`. `[Highlight physical fidelity: e.g., strength anisotropy,
> interface debonding / matrix cracking criteria, or local stress/strain
> resolution.]` Moreover, `[a preprocessing multilevel strategy / FEM-Monte
> Carlo numerical algorithm / background grid and padding strategy]` is proposed
> to greatly relieve computational burden. Finally, `[3D / extensive]` numerical
> experiments demonstrate the outstanding accuracy, robustness, and efficiency
> of the developed `[ACRONYM]` model.

### Introduction Skeleton (5 Paragraphs)
- **P1**: Random heterogeneous composites in `[aviation / aerospace / civil]` ->
  specific constituent/microstructure hierarchy (e.g., cement paste, fibers +
  ITZ, random inclusions with varying morphology/size/orientation/clustering) ->
  DNS cost -> significance.
- **P2**: Classical analytical/numerical & 2-scale multiscale methods (Mori-Tanaka,
  AHM, HMM, VMS, MsFEM) -> 1st-order integral-vs-pointwise gap for nonlinear
  micro-oscillating fields; repeated RVE simulations.
- **P3**: 3-scale reiterated homogenization + group's `HOTSM / STAHM` lineage ->
  dual stochastic-nonlinear obstacles (`On one hand, ... On the other hand, ...`)
  -> `To the best of our knowledge, sufficient studies on ... are still lacking.`
- **P4**: Present work (`This paper aims to develop [ACRONYM]...`), explaining
  why existing assumptions (statistical periodicity / deterministic parameters)
  break down and how `[HOTSM + micromechanical / preprocessing multilevel +
  FEM-Monte Carlo]` resolves them.
- **P5**: Paper organization (`Section 2 ... Section 5`) + Einstein summation
  convention.

---

## Template C — Track C: Multiscale + Scientific Machine Learning / Deep Learning

### Abstract Skeleton
- **C1 (Physics-Informed PDE Solver, ~170–200 words)**:
  `[Prohibitive computational cost / Low efficiency and low accuracy]` and the
  `Frequency Principle` constitute critical bottlenecks restricting
  neural-network-based solvers for multiscale problems. This work develops an
  innovative `[Method Name (ACRONYM)]` to efficiently and accurately solve
  `[target multiscale PDE]` for composite materials featuring `[highly
  oscillatory, discontinuous, and high-contrast coefficients]`. Inheriting the
  respective advantages of higher-order multiscale modeling and `[improved DRM /
  meshfree PIRNN]`, the proposed framework first decomposes the complicated
  multiscale PDE into decoupled macroscopic homogenized equations and
  low/high-order microscopic unit-cell problems, thereby mitigating the
  Frequency Principle. `[Improved DRM / PIRNN without gradient descent]` is then
  employed to solve the resulting subproblems `[with hard-constraint boundary
  treatments]`, and automatic differentiation assembles the final higher-order
  multiscale solutions. Moreover, rigorous theoretical convergence analysis is
  derived under reasonable hypotheses. Finally, 2D and 3D numerical experiments
  covering `[high-contrast composites and porous materials]` verify the high
  accuracy, computational efficiency, and scalability of `[ACRONYM]`.
- **C2 (Data-Driven Surrogate / Wavelet-NN, ~230–275 words)**:
  Bottleneck (`balancing efficiency, full-field accuracy, and data efficiency`)
  -> propose `[Wavelet-NN / Integrated Framework]` -> Step 1: high-fidelity
  multiscale database (background grid + padding) -> Step 2: wavelet
  preprocessing (dimensionality reduction, feature extraction, noise filtering)
  -> Step 3: optimized deep network (`SE block, SAM, residual connections`) ->
  **Quantitative validation block** (2D/3D speedup ranges, average $R^2$,
  relative $L^1$/$L^2$ error, Gaussian input & parameter-perturbation errors) ->
  closing scalability & generalization sentence.

### Introduction Skeleton (6 Paragraphs)
- **P1**: Engineering background + composite multiscale heterogeneity + extreme
  thermal/mechanical loads + DNS cost -> significance.
- **P2**: Classical numerical & multiscale methods (FEM, FVM, FDM, AHM, HMM,
  VMS, MsFEM, LOD, Cui's group) -> limitations (mesh dependence, curse of
  dimensionality, repeated RVE simulations with poor historical data reuse).
- **P3**: ML/DL evolution (`PINN, DRM, DGM, DEM` -> `RNN/ELM` least-squares
  advantage; OR `SVM/POD -> CNN/U-Net/Neural Operators`, two-branch
  categorization).
- **P4**: Multiscale DL specific bottlenecks (**Frequency Principle**,
  continuous/low-contrast limitation, lack of higher-order correctors,
  gradient-descent slowness of prior `HOMSDRM`, OR data-hungry &
  high-dimensional training cost) + **surgical differentiation** (`The present
  method differs from them in that ...`).
- **P5**: Present work + **explicit enumerated contributions** (`To tackle these
  challenges, this paper develops [ACRONYM]. The major contributions are
  summarized as follows. First, ... Second, ... Third, ... Fourth, ...`) +
  optional standout data-efficiency teaser (for Track C2).
- **P6**: Paper organization (`Section 2 ... Section 5/6`) + Einstein summation
  convention *(include for Track C1 PDE solvers; omit for Track C2 pure ML
  surrogates without index tensor notation)*.
