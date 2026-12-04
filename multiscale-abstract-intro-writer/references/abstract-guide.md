# Abstract Writing Blueprint & Length Discipline

Derived from 11 classic papers of the multiscale computational mechanics
research group, this guide specifies **where to start**, **how to structure
every sentence**, and **how to control length** when drafting an Abstract.

---

## 1. Length & Structural Metrics (篇幅与结构指标)

| Paper Track | Target Word Count | Sentence Count | Paragraph Format | Quantitative Metrics |
| :--- | :--- | :--- | :--- | :--- |
| **Track A: Multiscale PDE / SOTS / HOTS** (Thermoelectric, Thermomechanical, Shells, Nonlocal) | **150–215 words** (sweet spot: ~175–195) | 6–9 sentences | Single paragraph, no citations, no display equations | Qualitative accuracy & cost reduction (unless highlighting a key benchmark) |
| **Track B: Stochastic Multiscale / Strength Prediction** (SHTSP, STAHM) | **180–215 words** | 6–8 sentences | Single paragraph | Qualitative + structural load/uncertainty scope |
| **Track C1: Physics-Informed Multiscale DL Solvers** (HOMSDRM, HOMSPIRNN) | **165–200 words** | 7–9 sentences | Single paragraph | Qualitative accuracy, high-contrast/3D/porous scope |
| **Track C2: Data-Driven Surrogate / Wavelet-NN** (Full-field prediction) | **220–280 words** | 8–10 sentences | Single paragraph | **Mandatory**: speedup factor (2D/3D), $R^2$, relative $L^1$/$L^2$ error, noise perturbation error |

### Empirical Corpus Reference (11 Group Papers)
- Shortest: Curvilinear SOTS Shell (~152 words, 7 sentences); Nonlinear Curvilinear Shell (~157 words, 6 sentences).
- Median: Nonlinear Thermoelectric (~175 words); Wavelet-Learning STAHM (~183 words); HOMSPIRNN (~190 words).
- Standard Upper Bound: SHTSP (~205 words); Nonlocal HOTS (~205 words); Dynamic HOTS (~218 words).
- Data-Driven Benchmark Outlier: Wavelet-NN Thermal Field (~274 words, 10 sentences — extra ~70 words solely for quantitative benchmark reporting).

---

## 2. The 6-Move Abstract Architecture (摘要从哪六部分入手)

Every group Abstract is constructed from **6 modular moves** in strict logical
order. Word-share percentages below sum to 100%.

### Move 1: Opening Positioning — Problem Bottleneck & Proposed Method (1–2 sentences, ~15–25%)

Choose **one of two canonical opening styles**:

- **Pattern 1A — Direct Proposal (Preferred for Track A & mature frameworks, 6/11 papers)**:
  Open directly with the proposed method, target physical problem, and structural
  complexity.
  > *Template*: "This study/paper proposes/develops a novel/innovative **[Method Name (ACRONYM)]** tailored for / to analyze **[target multiphysics/multiscale problem]** of **[composite/heterogeneous structures]** featuring **[key physical/geometric characteristics, e.g., temperature-dependent material properties / orthogonal periodic configurations / multiple spatial scales]**."

- **Pattern 1B — Bottleneck-First Opening (Preferred for Track B, Track C, and 3-scale upgrades, 5/11 papers)**:
  Sentence 1 pinpoints 1–3 acute technical bottlenecks; Sentence 2 immediately
  introduces the proposed solution.
  > *Template*: "**[Bottleneck 1]** and **[Bottleneck 2]** constitute/remain major challenges/bottlenecks restricting **[existing class of methods]** for **[target problem]**. In this work/paper, an innovative **[Method Name (ACRONYM)]** is developed/proposed to overcome **[these limitations]** and efficiently **[simulate/predict target response]**."

### Move 2: Innovation / Contribution Anchoring (Optional 1 sentence, ~10–15%, or fused with Move 3)

Used when the paper has 2–4 distinct methodological pillars that reviewers must
spot immediately:
- **Two-Pillar Anchor** (Papers 1, 6):
  > "The innovative advancements / key contributions of this work lie in the establishment of **[Contribution 1: higher-order multiscale formulation]**, along with **[Contribution 2: global error estimation with explicit convergence rates]**."
- **Inline Enumerated Pillars** (Papers 4, 10):
  > "The main contributions of this work are as follows. First, ... Second, ... Third, ..."
  > OR "Four major features characterize the present study: (i) ... (ii) ... (iii) ... (iv) ..."

### Move 3: Mathematical / Computational Modeling Mechanism (2–3 sentences, ~30–40%)

This is the **substantive heart** of the Abstract. Explain *how* the formulation
works without writing formulas:

- **For Track A (Multiscale PDE / SOTS / HOTS)**:
  1. State the derivation engine: *"By employing/virtue of multiscale asymptotic analysis [and Taylor series expansion / recursive two-scale analysis / reiterated homogenization]..."*
  2. Name the scale components: auxiliary cell functions (meso/micro), higher-order correction terms, upscaled equivalent material parameters, and macroscopic homogenized equations.
  3. Highlight physical/mathematical fidelity: *"which maintains the local balance of [heat quantity and electric charge / energy and momentum]"* or *"decouples the original fourth-order equations into second-order multiscale systems, relaxing continuity requirements"*.
- **For Track B (Stochastic Multiscale)**:
  1. Describe geometric & material uncertainty modeling (modified RVE generation, Weibull probabilistic model, stochastic asymptotic homogenization).
  2. Describe cross-scale mechanical/strength coupling (strength anisotropy, constituent yielding criteria, tension/bending/torsion analytical solutions).
- **For Track C (Multiscale + ML/DL)**:
  1. *PDE-solver branch (HOMSDRM / HOMSPIRNN)*: Multiscale decomposition mitigates the Frequency Principle -> decoupled macro homogenized PDEs & micro cell PDEs serve as physical constraints -> improved DRM / meshfree PIRNN solves subproblems -> automatic differentiation assembles higher-order multiscale solutions.
  2. *Data-driven surrogate branch (Wavelet-NN)*: High-fidelity database via multiscale modeling & FEM (background grid + padding) -> wavelet transform preprocessing (dimensionality reduction, feature extraction, noise filtering) -> optimized neural architecture (e.g., SE block, spatial attention, residual connections).

### Move 4: Theoretical Error / Convergence Analysis (1 sentence, ~10–15%)

Mandatory for Track A and PDE-based Track C (omit only for purely data-driven
surrogate papers like Paper 7):
- **Pointwise comparison style** (3-scale / HOTS):
  > "Pointwise error analysis compares conventional two-scale, low-order three-scale (LOTS), and HOTS solutions, theoretically demonstrating the local well-balanced property and the necessity of higher-order correction terms."
- **Explicit-rate global / integral-norm style** (SOTS / nonlinear / curvilinear):
  > "Moreover, global integral-norm error estimates with explicit convergence rates are rigorously derived for the higher-order multiscale solutions."
- **DL solver convergence style** (HOMSDRM / HOMSPIRNN):
  > "Moreover, rigorous theoretical convergence analysis / error estimates are established for the proposed [ACRONYM] under proper assumptions."

### Move 5: Numerical Algorithm & Efficiency Architecture (1 sentence, ~10–15%)

Explicitly state the computational workflow that delivers speed and stability:
> "Furthermore/Moreover, an efficient **[two-stage numerical algorithm featuring offline and online stages / space-time FEM-FDM algorithm with decoupling technique / preprocessing multilevel strategy / FEM-Monte Carlo algorithm]** is presented/elaborated in detail."

### Move 6: Numerical Validation & Closing Value Statement (1–2 sentences, ~15–20%)

- **Sentence 6A — Validation**:
  > "Finally, **[2D and 3D / representative / extensive]** numerical experiments [covering high-contrast composites, 3D composites, and porous/shell structures] are conducted/carried out to verify/demonstrate **[not only exceptional numerical accuracy and long-time stability, but also significantly reduced computational cost]**."
  - *(For Track C2 data-driven papers, insert 2–3 sentences with exact speedup ranges, $R^2$, relative $L^1$/$L^2$ errors, and noise-perturbation robustness.)*
- **Sentence 6B — Impact / Generality Elevation** (used in 8/11 papers):
  > "This study offers a unified / scalable and robust **[computational framework/tool]** that enables accurate and efficient **[target multiphysics]** simulation of large-scale practical composite structures [and naturally degenerates to classical Cartesian/cylindrical cases as special limits]."

---

## 3. Keywords Convention

Provide **4–6 keywords** separated by semicolons (`;`), ordered from physical
problem -> multiscale methodology -> theoretical/algorithmic highlight:
1. Target physical problem / composite type (e.g., `Nonlinear dynamic coupled thermomechanical problems`)
2. Geometric/scale feature (e.g., `Three-scale heterogeneous structures` / `Orthogonal periodic configurations`)
3. Core method name (e.g., `Higher-order three-scale computational method` / `Multiscale asymptotic analysis`)
4. Theoretical highlight (e.g., `Error estimation` / `Local well-balanced analysis` / `Convergence estimation`)
5. Algorithm / ML module (e.g., `Two-stage numerical algorithm` / `Physics-informed randomized neural network`)

---

## 4. Abstract Style Rules (Quick Check)

- **No first person**: Never write `we`, `our`, or `I`. Use `This study/paper/work`, `The proposed method`, or passive voice (`is established`, `are derived`, `are conducted`).
- **Present tense default**: Use present simple (`proposes`, `establishes`, `is presented`, `demonstrate`) throughout.
- **Zero fluff**: Every sentence must carry a concrete technical noun phrase; never spend more than 1 sentence on generic background.
- **Acronym hygiene**: Introduce every acronym once in parentheses at first appearance; do not introduce acronyms that are never reused in the Abstract.
