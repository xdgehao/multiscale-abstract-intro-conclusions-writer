# Fill-in-the-Blank Conclusions Templates by Journal Style

Adapt every bracketed slot `[...]` to the manuscript's exact physics, method,
validation geometries, limitations, and future directions.

> **Output Discipline**: Any section/paragraph labels (`Paragraph 1`, `Style 1`)
> below are outline notes only. **Never** output bold paragraph-opening
> subheadings in the actual manuscript. Also strictly avoid `reconstruct*` (all
> forms), any dashes (`—`, `---`, `–`, `--`, `\text{--}`, spaced ` - `), and
> any parenthetical clauses `(...)` substituting for dashes.

---

## Template 1: SIAM Ultra-Concise Single-Paragraph Style (~165–195 words)

*Best for SIAM MMS, SIAM SISC, and concise applied-math journals. Strictly
impersonal voice, zero fluff, straight to contributions, verification, and
concrete future work.*

> In this study, a novel `[low-computational-cost HOMS/HOTS/SOTS]`
> computational methodology is developed for accurately and efficiently
> simulating `[time-dependent nonlinear thermomechanical / thermoelectric
> coupling]` behaviors of `[heterogeneous shells / periodic composite
> structures]`. The main contributions of this study are threefold. First,
> novel `[macro-micro correlative / coupled]` formulations with higher-order
> correction terms are established for `[heterogeneous structures under
> orthogonal / periodic microscopic configurations]`. Second, local and global
> error estimates for the multiscale solutions are rigorously derived in
> detail. Third, an efficient `[two-stage / space-time]` numerical algorithm
> with offline and online stages is designed to overcome the limitation of
> prohibitive computational cost, `[along with its convergence analysis]`.
> Numerical results demonstrate that the proposed `[HOMS]` approach is stable,
> accurate, and efficient for `[time-variant nonlinear multiscale]` simulation
> of large-scale `[heterogeneous blocks and doubly-curved shells]`, supporting
> the theoretical results of this paper while substantially reducing
> computational cost. Future work will focus on `[the theoretical convergence
> and stability proof of the space-time numerical algorithm]`, as well as
> extending the framework to more complex nonlinear problems, including thermal
> convection and radiation effects under high-temperature environments.
> Furthermore, the intrinsic parallel advantage of the `[HOMS]` method in the
> offline stage will be exploited to further enhance its computational
> efficiency.

---

## Template 2: CMAME / CNSNS Classic Three-Paragraph Style (~280–340 words)

*Best for CMAME, CNSNS, IJNME, and comprehensive computational-mechanics
journals. Choose Variant 2A (CMAME macro-micro opening) or Variant 2B (CNSNS
direct technical opening + dual-angle validation).*

### Variant 2A (CMAME Engineering-Framed 3 Paragraphs)

- *Paragraph 1 (Macro-Micro Necessity, ~65 words)*:
  Many `[dynamic thermo-mechanical / nonlinear multiphysics]` coupled phenomena
  occur in highly heterogeneous materials whose properties vary across
  different spatial scales. The analysis and computation of material responses
  should not only consider the overall quantities manifesting at the
  macroscopic level, but also take into account the `[mesoscale and]`
  microscale local responses in composite structures. Therefore, the
  development of reliable and efficient multiscale computational methods is of
  great theoretical significance and practical value in science and
  engineering.

- *Paragraph 2 (Method Recap, Contributions & Validation, ~115 words)*:
  In this paper, we develop a `[SOTS/HOTS]` computational method for simulating
  and predicting `[dynamic thermo-mechanical performance]` of `[heterogeneous
  shell structures with orthogonal periodic configurations]`. The main
  contributions of this paper are the `[SOTS/HOTS]` multiscale formulation, the
  `[pointwise and/or explicit-rate global]` convergence results for the
  multiscale solutions, and the corresponding `[SOTS/HOTS]` numerical
  algorithm. Numerical experiments show that the proposed `[SOTS/HOTS]` method
  is stable and effective for multiscale problem `(1)`, and can be applied to
  simulate the coupled behaviors of `[heterogeneous block, plate, cylindrical
  shell, and doubly-curved shallow shell structures]`. Furthermore, numerical
  results confirm that only `[SOTS/HOTS]` solutions accurately capture the
  microscale oscillating information and provide sufficient numerical accuracy
  for engineering applications, which supports the theoretical findings of this
  paper.

- *Paragraph 3 (Large-Scale Impact, Honest Limitation & Future Work, ~120 words)*:
  In actual engineering applications, it is scarcely possible to obtain
  reference FEM solutions for large-scale structures. However, these complex
  large-scale problems can be effectively analyzed and computed using the
  proposed `[SOTS/HOTS]` method. Moreover, the high-accuracy solutions obtained
  by this method encourage its application to complicated thermal deformation
  and failure analysis of heterogeneous structures. According to the numerical
  results in this paper, the proposed method is applicable to `[low-frequency
  dynamics / scale-separated composites]`, whereas `[high-frequency dynamics /
  non-scale-separated structures]` remains challenging. Future work will focus
  on extending the proposed method to `[high-frequency dynamic analysis and
  stronger nonlinearities, including thermal radiation and convection]`. The
  unified multiscale framework developed in this paper can also be extended to
  other dynamic multiphysics coupled problems of heterogeneous structures with
  `[orthogonal periodic / hierarchical]` configurations.

### Variant 2B (CNSNS Technical-Direct 3 Paragraphs)

- *Paragraph 1 (Method Recap & Threefold Technical Contributions, ~105 words)*:
  This work presents an innovative `[higher-order three-scale (HOTS)]`
  computational method for effectively simulating `[nonlinear thermo-mechanical
  coupling]` problems of heterogeneous structures with `[three-level spatial
  hierarchy]`. The main contributions of this work are summarized as follows.
  Firstly, a high-accuracy `[HOTS]` computational model is established through
  recursive two-scale analysis across meso-micro and macro-meso scales.
  Secondly, a local error analysis of the proposed `[HOTS]` model is rigorously
  derived in the pointwise sense to validate its local well-balanced property.
  Thirdly, a two-stage numerical algorithm with offline and online stages is
  developed to efficiently compute the nonlinear physical responses of
  heterogeneous structures with complex multiscale configurations.

- *Paragraph 2 (Dual-Angle Verification, Storage/Time Savings & Generality, ~130 words)*:
  The computational efficiency and accuracy of the presented `[HOTS]` approach
  are substantiated through `[two 2D and two 3D heterogeneous structures]`. On
  one hand, the numerical examples demonstrate that the `[HOTS]` approach
  accurately captures nonlinear coupled phenomena in multiscale heterogeneous
  structures, and the corresponding algorithm remains stable and robust over
  long-time nonlinear multiphysics simulations. On the other hand, compared
  with direct finite element calculation, the proposed `[HOTS]` method not only
  significantly reduces computer storage requirements, but also saves
  substantial computational time. The high numerical accuracy, low
  computational cost, and reliable performance of the proposed approach carry
  considerable practical value for large-scale engineering computation.
  Additionally, the proposed multiscale framework exhibits scalable generality
  for nonlinear multiphysics problems of heterogeneous structures with
  multilevel spatial configurations.

- *Paragraph 3 (Explicit Limitation & Future Extensions, ~75 words)*:
  This study focuses on composite structures with scale separation, and the
  proposed method still has several limitations. Future work will concentrate
  on extending the framework to intricate nonlinear problems and random
  composite materials, including thermal radiation and convection effects under
  high-temperature environments. Furthermore, the `[HOTS]` method will be
  extended to composite structures without scale separation, together with the
  corresponding two-stage numerical algorithm.

---

## Template 3: IJSS / JSC / JCP Extended Single-Paragraph Style (~245–300 words)

*Best for IJSS, JSC, JCP, and journals favoring one cohesive, comprehensive
concluding paragraph combining engineering motivation, 3/4-fold contributions,
validation, and generality/future work.*

> Composite structures with `[multiscale periodic / random]` configurations are
> extensively applied in practical engineering, and their `[thermo-mechanical /
> mechanical]` responses depend strongly on both mesoscopic and microscopic
> characteristics. Accurate evaluation of these behaviors must consider not
> only overall macroscopic quantities, but also local microscale responses.
> Therefore, the development of reliable and efficient multiscale computational
> methods is of great theoretical significance and practical value for
> engineering practice. In this paper, a novel `[SOTS/HOTS/SHTSP]`
> computational method is developed for accurately and efficiently simulating
> `[target problem]` of composite structures with `[diverse periodic /
> multiscale random]` configurations. The main contributions of this work are
> threefold `[or fourfold]`. First, `[multiscale model / explicit
> micro-meso-macro linkage]`. Second, `[pointwise and/or integral-sense error
> analysis explaining local accuracy]`. Third, `[multilevel / offline-online
> numerical algorithm overcoming prohibitive computational cost]`. `[Fourth,
> applicability to non-Gaussian random microstructures.]` Numerical experiments
> confirm that the proposed method is stable and effective, accurately captures
> microscale oscillating information, and provides sufficient numerical
> accuracy for engineering applications, which supports the theoretical results
> of this paper. Despite some simplifying hypotheses adopted in modeling the
> geometric and physical characteristics of composite structures, the unified
> multiscale computational framework presented here is general and encourages
> application to complicated `[thermal deformation, failure, and strength]`
> analysis of large-scale engineering structures. Future work will focus on
> extending this framework to more complex nonlinear problems, including
> `[elasto-plastic analysis, crack growth under ultimate loading, or
> high-temperature thermal radiation and convection]`.
