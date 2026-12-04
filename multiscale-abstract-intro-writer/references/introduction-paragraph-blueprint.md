# Introduction Paragraph-by-Paragraph Blueprint

Across all 11 classic papers in the research group, Section 1 (`Introduction`)
follows a disciplined **5- to 7-paragraph inverted funnel**:

`Broad Engineering Context -> Physical/Mathematical Bottleneck -> Layered Literature Review -> Group Lineage & Exact Research Gap -> Present Work & Contributions -> Paper Organization + Einstein Convention`

---

## 1. Track-Specific Paragraph Maps

| Paragraph | Track A1: PDE / Nonlinear / Curvilinear (P1, P6, P9) | Track A2: 3-Scale / Nonlocal / Shell (P2, P10, P11) | Track B: Stochastic Multiscale (P3, P4) | Track C: Multiscale + SciML / DL (P4, P5, P7, P8) |
| :--- | :--- | :--- | :--- | :--- |
| **P1** | Engineering background + extreme loads + DNS cost + significance | Engineering background + extreme loads + DNS cost + significance | Engineering background + random/hierarchical structure + DNS cost + significance | Engineering background + multiscale heterogeneity + DNS/experiment cost + significance |
| **P2** | Governing PDEs on $\Omega$, $0<\varepsilon\ll 1$, nonlinearity & failure of Laplace transform | Escalation to 3-scale / nonlocal size effects / curvilinear geometry & limits of 2-scale / classical continuum | Lit Review L1: Classical analytical/numerical or 2-scale multiscale methods (AHM, HMM, VMS, MsFEM) & 1st-order/2-scale limits | Lit Review L1: Classical numerical & multiscale methods (AHM, HMM, VMS, MsFEM, LOD, Cui's group) & mesh/RVE-reuse limits |
| **P3** | Lit Review L1: Classical multiscale methods (AHM, HMM, VMS, LOD) + Cui's group SOTS/HOTS + coordinate/scale gap | Lit Review L1: Reiterated homogenization & 3-scale / nonlocal multiscale methods + coordinate-coupling & effective-property-only limits | Lit Review L2: 3-scale reiterated homogenization + group's STAHM/HOTSM + stochastic/nonlinearity dual obstacles | Lit Review L2: ML/DL evolution (PINN, DRM, DGM, DEM, RNN/ELM or CNN/U-Net/Neural Operators) |
| **P4** | Lit Review L2: Nonlinear multiphysics multiscale studies + group's HOTS gap (optional P5 split for 7-para papers) | Group's prior SOTS/HOTS lineage + exact remaining difficulties (e.g., strong coupling, 4th-order $C^1$, mixed BCs) | Present work, hybridization rationale & objective (or enumerated contributions) | Lit Review L3: Multiscale DL / wavelet-NN limitations (Frequency Principle, high-contrast/discontinuous, gradient descent, data-hungry) + exact gap |
| **P5** | Present work & technical roadmap (`Firstly... Further... Afterwards...`) | Present work & objective (`In this work... The aim of this paper is...`) | Paper organization (`Section 2... Section 5`) + Einstein summation convention | Present work & **enumerated contributions** (`First,... Second,... Third,... Fourth,...`) |
| **P6** | Paper organization + Einstein summation convention | Paper organization + Einstein summation convention | *(5-paragraph complete)* | Paper organization + Einstein summation convention *(omit Einstein if pure ML without index PDEs)* |

*(Note: When a paper covers BOTH nonlinear multiphysics AND three-scale reiterated homogenization—like Paper 9—split the literature review into 3 paragraphs so the Introduction reaches 7 clean paragraphs, each staying focused on one single theme.)*

---

## 2. Detailed Paragraph-by-Paragraph Writing Guide

### Paragraph 1: Engineering Background, Multiscale Nature & Practical Significance
- **Target length**: **100–160 words** (4–6 sentences).
- **Mandatory 4-Step Micro-Arc**:
  1. **Broad Industrial Adoption**: Composites / heterogeneous structures are widely applied in aviation, aerospace, civil, hydraulic, nuclear, automotive, or electronic packaging industries owing to superior thermal-mechanical properties (or specific merits vs. traditional homogeneous materials).
  2. **Extreme Operating Environment & Physical Phenomenon**: Zoom into the specific service condition—e.g., high-speed flight aerodynamic heating, post-Moore's law 3D packaging with heat flux up to $1\ \mathrm{kW/cm^2}$, drastic temperature variation in $\mathrm{MgB}_2$ superconducting bulks, thermal expansion mismatch causing warping/cracking/delamination, or micro/nano size effects.
  3. **Multiscale Structure & Direct Simulation Bottleneck**: Point out the distinct constituent properties and multi-order-of-magnitude spatial scales -> direct full-resolution numerical simulation (FEM/FDM/FVM/BEM) requires extremely fine meshes and incurs prohibitive computational cost.
  4. **Significance Anchor (Closing Sentence)**:
     > "Therefore / Consequently / Accordingly, developing efficient and high-accuracy multiscale computational methods for [target problem] carries great theoretical significance and practical value, and has attracted extensive attention from researchers and engineers."

---

### Paragraph 2: Mathematical/Physical Challenges OR Classical Method Bottlenecks
- **Target length**: **120–180 words** (4–7 sentences).
- **Variant 2A — Governing Math & Computational Obstacles (Use for Track A PDE papers like P1, P6, P9)**:
  1. State the physical laws (first law of thermodynamics, Fourier's law, charge conservation, continuum mechanics) and domain $\Omega \subset \mathbb{R}^n$ ($n=2,3$).
  2. Identify unknown fields (e.g., displacement, temperature $u^\varepsilon$, electric potential $\phi^\varepsilon$) and temperature-dependent / high-contrast coefficients parameterized by small periodic length $0 < \varepsilon \ll 1$ (or $\xi$).
  3. Enumerate **two distinct obstacles**:
     - *Multiscale oscillation obstacle*: highly oscillatory / sharply discontinuous coefficients demand exceptionally refined space-time discretization, yielding unaffordable overhead especially in transient problems.
     - *Analytical/algorithmic obstacle*: classical linear techniques such as the **Laplace transform** are inapplicable due to nonlinear temperature-dependent coefficients and nonlinear coupling terms (e.g., Joule heating).
  4. Close with urgency: *"Hence, it is urgent to develop efficient computational techniques for..."*

- **Variant 2B — Escalation to Complex Physics / Scales (Use for P2, P10)**:
  - Introduce the specific advanced physical/geometric regime (3-scale hierarchical composites; micro/nano size effects observed via nanoindenters/AFM requiring Eringen's stress-gradient + Aifantis' strain-gradient nonlocal theory).
  - Explain why classical continuum theory or conventional two-scale methods fail (`Firstly, ... Secondly, ...`).

- **Variant 2C — Classical Numerical / Multiscale Survey (Use for Track B & Track C like P3, P4, P5, P7, P8, P11)**:
  - Briefly summarize classical analytical/experimental/numerical approaches or canonical two-scale multiscale methods:
    `AHM -> numerical homogenization -> HMM -> VMS -> MsFEM -> GMsFEM -> LOD -> computational homogenization`.
  - Introduce the group's foundational contribution (`Cui's group has systematically developed...`) where appropriate.
  - Pivot with `Nevertheless / However` to expose the first-level limitation (1st-order accuracy loss, Cartesian-only periodicity, mesh dependence & curse of dimensionality, or repeated costly RVE simulations with poor data reuse).

---

### Paragraphs 3–4: Layered Literature Review & Research Gap Funnel
- **Target length**: **150–230 words per paragraph**.
- **Golden Rule of the Group**: Organize the literature review into **2 to 3 thematic layers**, moving strictly from **general -> closer -> closest (group's own prior work)**, and end **every single layer** with a crisp limitation pivot!

#### Layer Templates by Domain
1. **Classical PDE / Thermoelectric / Nonlinear Multiscale Literature**:
   - Either cite milestones chronologically (`In 1992 and 2006, ... In 2005, ... In 2014 and 2021, ...`) or group thematically (steady/transient nonlinear heat, G-convergence, FGM, VAM, ceramic-matrix composites).
   - **Pivot**: `"However, the abovementioned computational methods are only applicable for homogeneous materials / two-scale periodic structures and cannot capture..."`

2. **Three-Scale & Reiterated Homogenization Literature (Track A/B 3-scale papers)**:
   - Always anchor with **Bensoussan et al.** (reiterated homogenization), followed by convergence proofs (Trucu, Holmbom), hierarchical composites (Ramírez-Torres, Dimitrienko, Rodríguez, Nascimento), and iterated two-scale expansion (Cao).
   - **Signature Critique (Group's Classic Argument)**:
     1. Most studies only predict **effective macroscopic material parameters**, rather than full-field oscillating local responses.
     2. Improper coordinate assumptions ($y = x/\varepsilon$, $z = y/\varepsilon = x/\varepsilon^2$) fail to **completely decouple mesoscale and microscale coupling effects** (unlike the group's independent-scale coordinates $y = x/\varepsilon_1$, $z = x/\varepsilon_2$).

3. **Deep Learning / ML PDE & Material Surrogate Literature (Track C papers)**:
   - Trace the concise arc: classical ML (POD, SVM, PSO) -> neural PDE solvers (`PINN`, `DRM`, `DGM`, `DEM`) -> specialized enhancement (`RNN/ELM` least-squares without gradient descent, or `U-Net / CNN / Neural Operators / Wavelet-NN`).
   - **Signature Critique**:
     - For PDE solvers: **Frequency Principle** (slow convergence on high-frequency micro-oscillations), restricted to continuous or low-contrast coefficients, lack of higher-order correctors, or heavy gradient-descent optimization cost (even in prior `HOMSDRM`).
     - For material surrogates: heavy reliance on massive labeled data (**data-hungry**), high training cost on high-dimensional oscillatory images, neglect of material-parameter randomness, or clear distinction from discretization-invariant neural operators (state explicitly `"The present method differs from them: ..."`).

4. **Group's Prior Lineage -> Exact Remaining Gap (The Final Pivot)**:
   - Cite the group's own prior SOTS / HOTS / STAHM / HOMSDRM works concisely and positively (`"Cui's research team pioneered the higher-order three-scale (HOTS) framework... By introducing higher-order correction terms, microscale oscillations can be captured accurately."`).
   - Immediately deliver the **decisive gap**:
     - State **2–3 explicit reasons** why prior group methods cannot be directly reused (`Three major difficulties remain: first, ... second, ... third, ...` OR `On one hand, ... On the other hand, ...`).
     - Conclude with the gap-closing sentence:
       > "In summary / All in all / To the best of our knowledge, sufficient studies on **[exact target problem]** remain lacking/insufficient. Therefore, it is theoretically and practically meaningful / necessary to develop..."

---

### Penultimate Paragraph: Present Work, Technical Roadmap & Contributions
- **Target length**: **130–240 words**.
- **Choose the matching presentation format**:

#### Format A — Narrative Objective + Technical Roadmap (Track A & Track B: P2, P3, P9, P10, P11)
1. **Opening**: `"This paper aims to develop/construct an accurate and efficient [Method Name (ACRONYM)] for [target problem]."` or `"Motivated by the above challenges, this paper extends [SOTS/HOTS] to..."`
2. **Stepwise Technical Walkthrough**: Use `"Firstly, ... Further, ... Afterwards, ..."` to trace modeling -> error/local-balance analysis -> numerical algorithm (e.g., offline-online, FEM-FDM decoupling, homogeneous Dirichlet cell BCs, Monte Carlo/multilevel preprocessing).
3. **Distinctive Value Highlight**: Note generality/unification (`"Notably, the present theory naturally degenerates to classical Cartesian and cylindrical homogenization results as special limiting cases"`) and computational savings.

#### Format B — Explicit Enumerated Contributions (Track C & Hybrid Frameworks: P4, P7, P8)
1. **Opening**: `"To tackle these challenges / To address [Bottleneck 1, 2, 3], this paper proposes/develops [Method Name (ACRONYM)], which combines the respective strengths of [Component A] and [Component B]."`
2. **Contribution List**: `"The major/main contributions of this work are summarized as follows. First, [Contribution 1]. Second, [Contribution 2]. Third, [Contribution 3]. Fourth, [Contribution 4]."`
3. **Optional Performance Teaser** (Track C2): One crisp sentence highlighting standout empirical capability (e.g., reaching superior accuracy with only 25% of training samples).

---

### Final Paragraph: Paper Organization & Notation Convention
- **Target length**: **100–170 words**.
- **Strict Canonical Template**:
  > "The rest/remainder of this paper/article is organized as follows. **Section 2** [presents/sets up the governing equations for ... and derives the higher-order multiscale computational model / describes multiscale modeling and database construction]. **Section 3** [establishes pointwise / global integral-norm error estimates with explicit convergence rates / elaborates the two-stage offline-online numerical algorithm / constructs the proposed ML-PDE framework]. **Section 4** [presents the numerical algorithm ... / conducts comprehensive numerical examples to verify the accuracy, efficiency, robustness, and applicability of the proposed method]. *(Include **Section 5** if 6 sections total.)* Finally, **Section 5 (or 6)** draws the main conclusions and points out promising directions for future research. **Throughout this paper, the Einstein summation convention over repeated indices is adopted for notational simplicity.**"

- **Note on the Einstein Summation Sentence**:
  - Present in **9 out of 10** complete Introductions in the corpus!
  - Always include it for PDE / asymptotic homogenization / continuum mechanics papers; omit it only if the manuscript is a purely data-driven deep-learning architecture paper that does not use index notation (like Paper 7).
  - Keep Section summaries slightly richer (1–2 sentences per major section) when there is a key algorithmic trick (e.g., Newmark + $\delta$-scheme decoupling, auxiliary variable decoupling of 4th-order PDEs, three merits of wavelet preprocessing).
