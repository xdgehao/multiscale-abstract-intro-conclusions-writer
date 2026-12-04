# Conclusions Architecture, Length Budgets & Journal Style Matrix

Derived from 7 classic traditional multiscale Conclusions published by the
research group across CMAME, SIAM, JSC, IJSS, CNSNS, and JCP, this guide maps
**which modules to start from**, **how to arrange paragraphs**, and **how to
adapt length and tone to the target journal**.

---

## 1. Journal Style & Layout Matrix (7 篇经典范文期刊规律对照)

| Journal Style | Examples in Corpus | Paragraph Layout | Target Word Count | Move 1 (Macro-Micro Hook)? | Voice | Signature Emphasis |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **SIAM (Applied Math / MMS / SISC)** | Conclusions 2, 5 | **1 compact paragraph** (6–8 sentences) | **160–195 words** | **Omit** (open directly with method) | Strictly impersonal / passive | Threefold contributions (`First,... Second,... Third,...`), rigorous error/convergence, high-temperature radiation/convection + **intrinsic offline parallel advantage** |
| **CMAME (Computational Mechanics)** | Conclusions 1 | **3 balanced paragraphs** (~65w / ~110w / ~125w) | **280–320 words** | **Include** (P1 dedicated to macro-micro necessity) | Restrained `we / our` acceptable | Only SOTS/HOTS captures microscale oscillations supporting theory; large-scale DNS infeasibility; **honest frequency-regime boundary** + multiphysics extension |
| **CNSNS (Nonlinear Dynamics / Multiphysics)** | Conclusions 6 | **3 balanced paragraphs** (~110w / ~135w / ~75w) | **290–340 words** | **Omit** (P1 opens with method + `Firstly/Secondly/Thirdly`) | Mix of impersonal & `we` | Dual-angle numerical validation (`On one hand... On the other hand...` highlighting **storage + time savings**); **honest scale-separation limitation** + non-scale-separated & random composite future work |
| **IJSS / JSC (Solids & Scientific Computing)** | Conclusions 3, 4 | **1 extended paragraph** (9–11 sentences) | **240–290 words** | **Include** (opens with 3-sentence macro-micro hook) | Restrained `we / our` acceptable | Macro-meso-micro bridge; pointwise/integral error analysis; thermal deformation & failure analysis; unified framework generality |
| **JCP (Computational Physics / Stochastic)** | Conclusions 7 | **1 extended paragraph** (10–11 sentences) | **260–310 words** | **Include** (microstructure + experimental/empirical gap hook) | Impersonal / passive | **Fourfold contributions** (including non-Gaussian random microstructures); explicit simplifying-hypothesis caveat; elasto-plasticity & crack growth future work |

---

## 2. The 6 Functional Moves (结论从哪六部分入手)

Every traditional multiscale Conclusion is assembled from **5 to 6 ordered
moves**. Adjust Move 1 and paragraph breaks according to the target journal
above.

### Move 1: Engineering & Macro-Micro Necessity Hook (Optional: CMAME, IJSS, JSC, JCP; ~55–75 words)
Used when the journal values engineering framing at the start of Conclusions:
- **Classic 3-Sentence Multiscale Syllogism** (CMAME, JSC, IJSS):
  1. *Physical occurrence*: Complicated dynamic/coupled phenomena occur in
     highly heterogeneous materials whose properties vary across distinct
     spatial scales.
  2. *Dual-scale demand*: Accurate analysis and computation must not only
     capture overall macroscopic quantities, but also account for mesoscopic
     and microscopic local responses.
  3. *Significance conclusion*: Therefore, developing reliable and efficient
     multiscale computational methods is of great theoretical significance and
     practical value in science and engineering (bridging the macroscale,
     mesoscale, and microscale).
- **Stochastic / Strength Variant** (JCP):
  1. Composite mechanical properties depend strongly on both mesoscopic and
     microscopic characteristics, making property determination and strength
     prediction non-trivial.
  2. Existing research relies heavily on experimental tests and empirical
     formulae.
  3. Therefore, reliable and efficient theoretical and numerical methods are
     of great importance for engineering practice.

### Move 2: Method Recap & Threefold/Fourfold Contributions (Mandatory: 7/7 papers; ~75–110 words)
1. **Opening Recap Sentence**:
   > "In this study/paper/work, a novel/low-computational-cost **[SOTS/HOTS/HOMS/SHTSP]** computational method is developed/presented for accurately and efficiently simulating **[target physical problem]** of **[composite/heterogeneous structures]**."
2. **Parallel Contribution Enumeration** (Strict canonical 1-2-3 order):
   - **Pillar 1 (Multiscale Mathematical Formulation)**: Higher-order coupled
     formulations with correction terms / macro-micro correlative models /
     recursive two-scale analysis across meso-micro and macro-meso scales.
   - **Pillar 2 (Theoretical Error / Local Balance Analysis)**: Pointwise local
     error analysis validating the local well-balanced property, and/or global
     integral-norm error estimates with explicit convergence rates.
   - **Pillar 3 (Efficient Numerical Algorithm)**: Two-stage offline-online /
     space-time / multilevel numerical algorithm overcoming prohibitive
     computational cost (plus discrete convergence/stability analysis if
     proven).
   - *(Optional Pillar 4 for specialized/stochastic papers like JCP)*:
     Applicability to non-Gaussian random microstructures or explicit
     cross-scale mechanical linkage.
   - *Compact Alternative (CMAME/IJSS/JSC)*: When space is tight, condense the
     three pillars into one tight noun-phrase list: `"The main contributions of
     this paper are the [SOTS/HOTS] approximate formulation, the [pointwise
     and/or explicit-rate global] error analysis, and the corresponding
     [SOTS/HOTS] numerical algorithm."`

### Move 3: Synthesized Numerical Verification & Theory Support (Mandatory: 7/7 papers; ~60–115 words)
Synthesize what the numerical experiments prove **without dumping raw numbers,
tables, or figure numbers**:
1. **Validated Scope & Stability**: Confirm stability, robustness, and
   long-time effectiveness across concrete structural geometries (`heterogeneous
   block, plate, cylindrical shell, and doubly-curved shallow shell`; `two 2D
   and two 3D heterogeneous structures`).
2. **Theory-Numerical Confirmation (Signature Claim)**:
   > "Furthermore, numerical results show that only **[SOTS/HOTS]** solutions can accurately capture the microscale oscillating information and provide sufficient numerical accuracy for engineering applications, which supports the theoretical results of this paper."
3. **Dual Resource Savings (Memory + Time)** *(Strongly recommended, CNSNS/SIAM)*:
   > "On one hand, the numerical examples demonstrate that the **[HOTS]** approach accurately captures nonlinear coupled behaviors and remains stable and robust over long-time simulations. On the other hand, compared with direct finite element calculation, the proposed method not only significantly reduces computer storage requirements, but also saves substantial computational time."

### Move 4: Large-Scale Engineering Utility & Framework Generality (6/7 papers; ~45–75 words)
Elevate the method from test cases to real-world engineering impact:
1. **DNS-Infeasibility Contrast**:
   > "In actual engineering applications, it is scarcely possible to obtain reference FEM solutions for large-scale engineering problems. However, these complex large-scale problems can be effectively analyzed and computed using the proposed **[SOTS/HOTS]** method."
2. **Downstream Engineering Applications**:
   > "Moreover, the high-accuracy solutions provided by the proposed method encourage its application to complicated thermal deformation and failure analysis of heterogeneous structures."
3. **Scalable Framework Generality**:
   > "The unified multiscale framework developed in this paper possesses scalable generality and can be extended to other transient/dynamic multiphysics coupled problems of heterogeneous structures with **[same periodic/hierarchical/random class]**."

### Move 5: Candid Scope Boundaries & Limitations (CMAME, CNSNS, JCP; ~25–45 words)
State **1–2 precise mathematical or physical boundaries** honestly right before
future work (preempts reviewer pushback and signals scholarly maturity):
- *Frequency boundary (CMAME)*: Currently applicable to low-frequency dynamics;
  high-frequency dynamics remains challenging.
- *Scale-separation boundary (CNSNS)*: Currently focuses on composite
  structures with scale separation; non-scale-separated structures require
  further extension.
- *Modeling assumptions (JCP)*: Acknowledges simplifying geometric and
  mechanical hypotheses while affirming framework generality.

### Move 6: Concrete Future Research Directions (SIAM, CMAME, CNSNS, JCP; ~40–65 words)
Close with **2–3 specific, technically grounded next steps** (never generic
platitudes):
1. **Complex High-Temperature / Nonlinear Physics**: Thermal convection and
   radiation under high-temperature environments; elasto-plasticity and crack
   growth under ultimate loads.
2. **Relaxing Current Assumptions**: High-frequency dynamic regimes; composite
   structures without scale separation; stochastic / random heterogeneous
   composites.
3. **Discrete Numerical Theory**: Theoretical convergence and stability proofs
   for the fully discrete space-time numerical algorithm.
4. **Parallel Computing Acceleration**: Exploiting the intrinsic parallel
   advantage of the multiscale method in the offline stage to further boost
   computational efficiency.

---

## 3. Three-Paragraph Split Recipes (For CMAME / CNSNS Style)

When using the recommended **3-paragraph layout**, pick one of two clean
paragraph groupings:

- **Recipe A (CMAME Engineering-Framed Split)**:
  - **Paragraph 1**: Move 1 (Macro-micro engineering necessity, ~65 words).
  - **Paragraph 2**: Move 2 + Move 3 (Method recap, 3-fold contributions,
    numerical stability/geometries, micro-oscillation capture supporting
    theory, ~115 words).
  - **Paragraph 3**: Move 4 + Move 5 + Move 6 (Large-scale DNS infeasibility,
    deformation/failure utility, frequency/scope limitation, concrete future
    extensions & generality, ~120 words).

- **Recipe B (CNSNS Technical-Direct Split)**:
  - **Paragraph 1**: Move 2 (Method recap + `Firstly,... Secondly,...
    Thirdly,...` technical contributions, ~105 words).
  - **Paragraph 2**: Move 3 + Move 4 (2D/3D validation via `On one hand... On
    the other hand...` covering accuracy/stability + storage/time savings,
    engineering value, scalable generality, ~130 words).
  - **Paragraph 3**: Move 5 + Move 6 (Explicit scope limitation + concrete
    future physical, structural, and algorithmic extensions, ~75 words).
