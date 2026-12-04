# Conclusions High-Frequency Lexicon, Fixed Collocations & Guardrails

Extracted from the 7 classic traditional multiscale Conclusions (CMAME, SIAM,
JSC, IJSS, CNSNS, JCP). Use these authentic phrases while observing the hard
prohibitions and idiomatic polish rules below.

---

## 1. High-Frequency Verbs & Adjectives (高频动词与形容词)

### Verbs by Move
| Move | High-Frequency Group Verbs |
| :--- | :--- |
| **Background / Necessity** | `occur`, `vary`, `manifest`, `consider`, `take into account`, `bridge` |
| **Method & Contributions** | `develop`, `present`, `propose`, `establish`, `derive`, `design`, `incorporate`, `summarize`, `validate`, `overcome`, `resolve` |
| **Numerical Verification** | `show`, `demonstrate`, `substantiate`, `confirm`, `verify`, `capture`, `support`, `reduce`, `save` |
| **Engineering & Generality** | `analyze`, `compute`, `simulate`, `predict`, `encourage`, `apply`, `extend` |
| **Limitations & Future Work** | `focus on`, `concentrate on`, `remain`, `exploit`, `employ`, `enhance`, `improve`, `expand` |

### Signature Modifiers
- **Method & Model**: `novel`, `innovative`, `low-computational-cost`,
  `reliable and efficient`, `unified`, `higher-order`, `macro-micro
  correlative`, `recursive two-scale`, `well-balanced`, `two-stage`,
  `offline and online`, `space-time`, `multilevel`, `scalable`
- **Verification & Performance**: `stable and effective`, `stable and robust`,
  `high-accuracy`, `sufficient numerical accuracy`, `long-time`, `prohibitive`,
  `intractable`, `considerable practical value`, `scalable generality`
- **Physical / Structural Scope**: `highly heterogeneous`, `multiple spatial
  scales`, `three-level spatial hierarchy`, `orthogonal periodic
  configurations`, `diverse periodic configurations in different subdomains`,
  `multiscale random configurations`, `non-Gaussian random microstructure`,
  `time-dependent`, `time-variant`, `scale-separated`, `low-frequency`,
  `high-frequency`, `high-temperature`

---

## 2. Categorized Fixed Collocations (六大核心固定搭配库)

### A. Macro-Micro Engineering Necessity (Move 1)
- `Many dynamic thermo-mechanical coupled phenomena occur in highly heterogeneous materials, the properties of which vary across different spatial scales.`
- `The analysis and computation of material responses should not only consider the overall quantities that manifest at the macroscopic level, but also take into account the mesoscale and microscale responses in composite structures.`
- `Therefore, the development of reliable and efficient multiscale computational methods is of great theoretical significance and practical value in science and engineering, bridging the macroscale, mesoscale, and microscale.`

### B. Method Recap & Parallel Contributions (Move 2)
- `In this study/work, a novel / low-computational-cost [HOMS/HOTS/SOTS/SHTSP] computational methodology is developed for accurately and efficiently simulating [target problem].`
- `The main / pivotal contributions of this study are threefold / fourfold.`
- `First, novel macro-micro correlative formulations with higher-order correction terms are established for ...`
- `Second, local and global error estimates for the multiscale solutions are rigorously derived in the pointwise and integral senses to validate the local well-balanced property.`
- `Third, an efficient two-stage / space-time numerical algorithm with offline and online stages is designed to overcome the limitation of prohibitive computational cost, along with its convergence analysis.`
- `The SHTSP model naturally incorporates the advantages of AHM and micromechanical analysis, resulting in an explicit link across microscale, mesoscale, and macroscale characteristics.`

### C. Numerical Verification & Theory Synergy (Move 3)
- `The computational efficiency and accuracy of the presented [HOTS] approach are substantiated through [two 2D and two 3D heterogeneous structures / heterogeneous block, plate, cylindrical shell, and doubly-curved shallow shell examples].`
- `Numerical experiments show that the proposed [SOTS/HOTS] numerical method is stable and effective for multiscale problem (1).`
- `Furthermore, numerical results confirm that only [SOTS/HOTS] solutions can accurately capture the microscale oscillating information and provide sufficient numerical accuracy for engineering applications, which supports the theoretical results of this paper.`
- `On one hand, the numerical examples demonstrate that the [HOTS] approach accurately captures nonlinear coupled behaviors and remains stable and robust over long-time multiphysics simulations.`
- `On the other hand, compared with direct finite element calculation, the proposed method not only significantly reduces computer storage requirements, but also saves substantial computational time.`

### D. Large-Scale Engineering Utility & Generality (Move 4)
- `In actual engineering applications, it is scarcely possible to obtain reference FEM solutions for large-scale engineering problems. However, these complex large-scale problems can be effectively analyzed and computed using the proposed [SOTS/HOTS] method.`
- `Moreover, the high-accuracy solutions provided by the proposed method encourage its application to complicated thermal deformation and failure analysis of heterogeneous structures.`
- `The high numerical accuracy, low computational cost, and reliable performance of the proposed approach carry considerable practical value for large-scale engineering computation.`
- `The unified multiscale framework developed in this paper possesses scalable generality and can be extended to other transient or dynamic multiphysics coupled problems of heterogeneous structures with [periodic / hierarchical / random configurations].`

### E. Honest Scope Boundaries & Limitations (Move 5)
- `According to the numerical results in this paper, the proposed [SOTS] method is applicable to low-frequency dynamics. However, computing and simulating high-frequency dynamics remains a challenging problem.`
- `This study focuses on composite structures with scale separation. However, the proposed method still has several limitations.`
- `Despite some simplifying hypotheses adopted in this study to model the geometric and mechanical characteristics of composite structures, the proposed multiscale framework remains general for ...`

### F. Concrete Future Research Directions (Move 6)
- `Future work will focus on the theoretical convergence and stability proof of the fully discrete space-time numerical algorithm.`
- `Future work will also focus on extending the framework to more complex nonlinear problems, including thermal convection and radiation effects under high-temperature environments.`
- `Future work will target more complex nonlinear behaviors, including elasto-plastic analysis and crack growth under ultimate loading.`
- `Furthermore, the [HOTS] method will be extended to random composite materials and composite structures without scale separation, together with the corresponding two-stage numerical algorithm.`
- `Furthermore, the intrinsic parallel advantage of the [HOMS] method in the offline stage will be exploited to further enhance its computational efficiency.`

---

## 3. Strict Prohibitions & Corpus Grammar Guardrails (硬性禁令与语病纠偏)

### Hard Prohibitions (Zero-Tolerance Rules)

| Strictly Forbidden | Rule | Use Instead |
| :--- | :--- | :--- |
| Bold paragraph-opening subheadings (`**Summary.** ...`, `\textbf{Future work.}`) | Never insert bold run-in lead-in headers | Start every paragraph directly with natural academic prose and smooth transitions |
| `reconstruct`, `reconstructs`, `reconstructed`, `reconstructing`, `reconstruction(s)` | Strictly banned across all word forms | `capture`, `resolve`, `recover`, `compute`, `obtain`, `evaluate`, `simulate`, `predict` |
| Dashes (`—`, `---`, `–`, `--`, `\text{--}`, spaced ` - `) AND parenthetical clause substitutions (`(such as ...)`, `(which ...)`) | Both dashes and substituting `(...)` for dashes are banned | Restructure naturally with `including ...`, `involving ...`, `to` (numeric ranges), commas, semicolons, or clean sentence splits. Reserve `( )` strictly for acronyms (`(HOTS)`), problem numbers (`problem (1)`), or brief math notation. |

### Corpus-Derived Idiomatic English Polish

Preserve the group's authoritative cadence while automatically fixing minor
non-native slips seen in some published drafts:

| Avoid (Corpus Slip) | Use Instead (Journal-Grade Idiomatic English) |
| :--- | :--- |
| `should not only consider ..., but also should take into account` | `should not only consider ..., but also take into account` |
| `development of reliable and efficient multi-scale computational method is` | `the development of reliable and efficient multiscale computational methods is` |
| `by recursively two-scale analysis` | `by recursive two-scale analysis` |
| `precisely catch the nonlinear ... phenomena` | `precisely capture the nonlinear ... phenomena` |
| `mainly focuses exclusively on` (contradictory adverbs) | `focuses primarily on` or `focuses exclusively on` |
| `extension of more complex nonlinear problems` | `extension to more complex nonlinear problems` |
| `which support the theoretical results` (after a singular clause) | `which supports the theoretical results` (or `which confirms the theoretical findings`) |
| `economized the computational cost` | `substantially reduces computational cost` / `saves computational cost` |
| `researches in this area` | `studies in this area` / `research in this area` |
| `prolonged ... simulation` | `long-time ... simulation` |
| `off-line and on-line` / `multi-scale` / `point-wise` | Standardize consistently: `offline and online`, `multiscale`, `microscale`, `pointwise` |
