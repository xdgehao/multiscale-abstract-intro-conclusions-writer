# Advanced Rhetoric, Argumentation, Citation & Cohesion Rules

Beyond macro-structure and vocabulary, the 11 classic papers share a set of
subtle rhetorical, logical, and stylistic disciplines that give the group's
manuscripts their authoritative CMAME/JCP/SIAM-level polish. Apply these rules
in every draft and revision.

---

## 1. Abstract ↔ Introduction Consistency & Two-Level Zoom Contract

Never copy-paste sentences between the Abstract and Section 1 Introduction, yet
maintain **100% logical alignment**:

- **Parallel Pillars**: Every major claim in the Abstract (modeling method,
  error analysis, numerical algorithm, validation scope) must appear in the
  Introduction's *Present Work* and *Paper Organization* paragraphs—never leave
  an unmentioned pillar in either section.
- **Two-Level Zoom (Anti-Repetition Rule)**:
  - **Abstract = Executive Architecture** (compact, outcome-oriented, no scheme
    micro-details): e.g., *"an efficient space-time numerical algorithm
    consisting of offline and online stages is elaborated."*
  - **Introduction = Mechanism + Specific Ingredients** (unpack *how* it works):
    e.g., *"the Newmark scheme and $\delta$-scheme are employed for the
    elastic-dynamics and transient heat conduction problems, respectively; by
    introducing a decoupling method, the coupled system is decomposed into two
    subsystems."*

---

## 2. Four Literature Review Citation Patterns (文献综述四大组织范式)

Choose the citation syntax that fits each review paragraph instead of repeating
"Author A did X. Author B did Y.":

1. **Chronological Milestone Parade (时间轴演进法)** — *Best for classical PDE
   numerical schemes or ML history*:
   > "In 1992 and 2006, Allegretto et al. established ... In 2005, Akrivis and
   > Larsson proposed ... In 2014 and 2021, Sun, Li, and Gao systematically
   > developed ... In 2019 and 2023, Shi and Yang developed ..."
   > *(Or broader eras: "Since the 1990s, ... After the 2000s, ..." / "Early
   > attempts ... date back to 1998. Later, ... Afterwards, ...")*

2. **Rapid Taxonomic Roster (流派清单速览法)** — *Best for situating the paper
   within the broad multiscale or SciML landscape in 1 sentence*:
   - Multiscale canonical sequence: `asymptotic homogenization method (AHM),
     numerical homogenization, heterogeneous multiscale method (HMM),
     variational multiscale method (VMS), multiscale finite element method
     (MsFEM), generalized multiscale finite element method (GMsFEM), and
     localized orthogonal decomposition (LOD)`.
   - SciML PDE canonical sequence: `physics-informed neural network (PINN),
     deep Ritz method (DRM), deep Galerkin method (DGM), deep energy method
     (DEM), and deep mixed residual method`.
   - **Rule**: Name-drop the family in 1 crisp sentence, then devote the
     paragraph's word budget exclusively to the **closest competing paradigm**.

3. **Two-Branch Categorization (二分法归类)** — *Best for sprawling applied
   literature (e.g., ML for composites)*:
   > "Recently, deep-learning-based material performance prediction has
   > attracted wide attention, which can be divided into two main branches:
   > prediction of equivalent material parameters, and direct prediction of
   > physical field responses."

4. **Surgical Differentiation & Self-Critique (精准切割术 — 预判审稿人质疑)** —
   *Essential when a closely related method or the group's own previous paper
   already exists*:
   - **Differentiating from close external competitors**:
     > "Existing wavelet-enhanced deep-learning architectures and neural-operator
     > frameworks adopt different embedding strategies ... **The present method
     > differs from them in that** offline one-level Haar wavelet transform is
     > applied only to input conductivity fields ... It builds a fixed-grid
     > cross-resolution field-to-field surrogate specially for high-contrast
     > random composites, rather than a general-purpose discretization-invariant
     > neural operator."
   - **Differentiating from the group's own prior work**:
     > "The previously proposed HOMSDRM combines higher-order multiscale theory
     > and the deep Ritz method, **yet** it still adopts gradient-descent
     > optimizers and its efficiency needs further enhancement."

---

## 3. Five Gap-Argumentation Engines (把研究缺口论证到滴水不漏)

1. **Concrete Physical / Engineering Anchor in Paragraph 1 (具体物理量化锚点)**
   Avoid generic "composites are widely used" openings by injecting **at least
   one concrete real-world anchor**:
   - A quantitative physical load: *"localized heat flux densities can reach up
     to $1\ \mathrm{kW/cm}^2$"*
   - A specific engineering material & failure mechanism: *"drastic temperature
     variation during magnetization causes sharp changes in specific heat and
     thermal conductivity of $\mathrm{MgB}_2$ superconducting bulks"*, or
     *"fiber-reinforced concrete containing cement paste, fibers with weak
     interfacial transition zones (ITZs), and macro components"*
   - A concrete experimental motivation: *"size-dependent scaling effects
     uncovered by nanoindenters and atomic-force microscopes (AFMs)"*

2. **Orthogonal Multi-Obstacle Enumeration (正交痛点分层)**
   Structure the research gap into **2 or 3 non-overlapping dimensions** (e.g.,
   computational cost + microscale accuracy + theoretical/PDE/optimizer
   obstacle):
   - Two dimensions: `Firstly, ... Secondly, ...` or `On one hand, ... On the
     other hand, ...`
   - Three dimensions: `Three major difficulties remain: first, ...; second,
     ...; third, ...`

3. **Strict 1-to-1 Gap-to-Contribution Closure (痛点-创新点一一对应闭环)**
   Every obstacle enumerated in the literature review MUST map directly to a
   mechanism in the *Present Work* paragraph—and no contribution should appear
   unmotivated.
   - *Example (Nonlocal 4th-order HOTS)*: Gap = (1) 2-scale cell cost, (2)
     missing finest micro-oscillations, (3) 4th-order PDE needing $C^1$ basis
     -> Contribution = (1–2) unified micro-meso-macro HOTS + (3) auxiliary
     variable decoupling into 2nd-order $C^0$ FEM systems.
   - *Example (HOMSPIRNN)*: Gap = (1) Frequency Principle, (2) high contrast /
     oscillation accuracy, (3) gradient-descent inefficiency -> Contribution =
     (1) higher-order multiscale decomposition, (2) hard-constraint BCs, (3)
     meshfree least-squares PIRNN without gradient descent + (4) convergence
     proof.

4. **Signature Multiscale Mathematical Distinctions (课题组标志性深层论点)**
   Use these razor-sharp technical arguments whenever applicable:
   - **Integral-sense vs. Pointwise oscillation accuracy**: Classical 1st-order
     AHM may share similar integral-sense errors with 2nd-order solutions, yet
     still fails to capture steep microscopic oscillating stress/flux fields
     needed for nonlinear/strength/damage analysis.
   - **Effective properties vs. Full-field resolution**: Many homogenization
     studies stop at upscaling effective macroscopic parameters and cannot
     resolve or capture local microscale field responses.
   - **Coupled vs. Decoupled three-scale coordinates**: Classical reiterated
     homogenization assumes $y = x/\varepsilon, z = y/\varepsilon =
     x/\varepsilon^2$, failing to completely decouple meso-micro scale
     interactions, whereas independent coordinates $y = x/\varepsilon_1, z =
     x/\varepsilon_2$ resolve distinct scale ratios.

5. **Special Limiting-Case Generalization (退化包容性升华)**
   Whenever a new model generalizes a classical geometry, physics, or order,
   explicitly highlight it in both the Abstract and Introduction:
   > "Notably, the proposed formulation degenerates naturally to well-known
   > Cartesian-coordinate and cylindrical-coordinate homogenization results as
   > special limiting cases."

---

## 4. Mathematical Symbol & Equation Discipline (符号与公式克制法则)

- **Abstract**: Use **zero** PDE variables, domains, or display equations
  (express mathematics in crisp prose). The **only** exception is concise
  statistical metrics in Track C2 data-driven papers (e.g., $R^2 > 0.9988$,
  relative $L^1$ error $< 5\%$).
- **Introduction**: **Never** include numbered display equations (save full
  governing equations for Section 2). Permit only minimal, purposeful inline
  symbols:
  - Domain & small scale parameter: $\Omega \subset \mathbb{R}^n\ (n=2,3)$,
    $0 < \varepsilon \ll 1$ (or $\xi$).
  - Target field names (only in PDE-oriented P2): $u^\varepsilon(x,t)$,
    $\phi^\varepsilon(x,t)$.
  - Scale coordinates (only when critiquing reiterated homogenization):
    $y=x/\varepsilon, z=x/\varepsilon^2$ vs. $y=x/\varepsilon_1, z=x/\varepsilon_2$.
  - Continuity / material / scheme tokens: $C^0$, $C^1$, $\delta$-scheme,
    $\mathrm{MgB}_2$, $1\ \mathrm{kW/cm}^2$.

---

## 5. Tense Shift, Cohesion Chains & Method Naming Rules

### Tense Shift Discipline (时态切换规范)
| Section / Rhetorical Role | Mandatory Tense | Example |
| :--- | :--- | :--- |
| **Abstract** (all moves) | **Present simple** | `This paper proposes...`, `is established`, `demonstrate` |
| **Intro — Engineering facts & problem nature** | **Present simple** | `Composite materials are widely deployed...`, `exhibits strong nonlinearity` |
| **Intro — Broad research trends & ongoing gaps** | **Present perfect** | `Over the past decades, numerous methods have been developed...`, `has attracted extensive attention` |
| **Intro — Named / dated prior studies** | **Past simple** | `In 2005, Akrivis and Larsson proposed...`, `Bensoussan et al. constructed...`, `Cui et al. developed...` |
| **Intro — Present paper & Section roadmap** | **Present simple** | `This paper aims to...`, `Section 2 derives...`, `Section 5 draws conclusions.` |

### Anaphoric Cohesion & Sentence Rhythm (衔接链与句式节奏)
- Chain adjacent sentences via **anaphoric noun shells** (`These composite
  structures`, `Such extreme working conditions`, `Under such circumstances`,
  `To overcome these drawbacks`, `Motivated by the above challenges`, `Despite
  considerable progress`). Never insert bold paragraph-opening lead-in titles
  to substitute for natural transitions.
- Use clean classical academic syntax without dashes or parenthetical asides:
  **never use dashes** (`—`, `---`, `–`, `--`, `\text{--}`, or spaced ` - `),
  and **never use parentheses `(...)` as a substitute for dashes** to insert
  examples or explanatory clauses. Instead, integrate clauses smoothly via
  `involving ...`, `including ...`, commas, semicolons, or split into two
  cohesive sentences (`Under such conditions, ...`). Reserve parentheses
  strictly for acronyms (`(HOTS)`), inline markers `(i)`, and compact math
  notation (`(n=2,3)`).
- Alternate **front-loaded complex sentences** (25–35 words, starting with
  `Benefiting from...`, `Driven by...`, `By virtue of...`, `Within the
  continuum mechanics framework, ...`, `Compared with...`) with **short
  decisive takeaway sentences** (12–18 words, e.g., `Hence, novel computational
  techniques are urgently required.`).

### Transparent Method Acronym Formula (方法缩写命名规律)
Follow the group's compositional naming pattern `[Order/Stochastic] + [Scale] +
[Core Method/Goal]`:
- `SOTS` (Second-Order Two-Scale)
- `HOTS` / `HOTSM` (Higher-Order Three-Scale [Method])
- `SHTSP` (Stochastic Higher-order Three-scale Strength Prediction)
- `STAHM` (Stochastic Three-scale Asymptotic Homogenization Method)
- `HOMSDRM` (Higher-Order Multiscale Deep Ritz Method)
- `HOMSPIRNN` (Higher-Order Multiscale Physics-Informed Randomized Neural Network)
