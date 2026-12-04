---
name: multiscale-abstract-intro-writer
description: >-
  Write, structure, and polish academic paper Abstracts and Introductions in the
  signature style of the multiscale computational mechanics research group (SOTS,
  HOTS, stochastic homogenization, nonlinear multiphysics coupling, and
  multiscale scientific machine learning). Use when the user asks to draft,
  rewrite, polish, or outline an Abstract, Keywords, or Section 1 Introduction
  for a multiscale/composite/computational-mechanics/SciML paper.
---

# Multiscale Paper Abstract & Introduction Writer

This skill distills the rhetorical structure, paragraph-by-paragraph logic,
word-count discipline, fixed collocations, and high-frequency academic lexicon
of the research group's classic papers in multiscale computation, composite
structures, multiphysics coupling, and physics-informed / data-driven multiscale
learning.

## Reference Files & Templates (Load On Demand)

- **Abstract structure, moves & length budgets**:
  [abstract-guide.md](./references/abstract-guide.md)
- **Introduction paragraph-by-paragraph blueprints (by track)**:
  [introduction-paragraph-blueprint.md](./references/introduction-paragraph-blueprint.md)
- **Advanced rhetoric, citation patterns, gap closure, symbol & tense rules**:
  [rhetoric-and-argumentation.md](./references/rhetoric-and-argumentation.md)
- **High-frequency lexicon, fixed collocations & style guardrails**:
  [lexicon-and-collocations.md](./references/lexicon-and-collocations.md)
- **Fill-in-the-blank templates by research track**:
  [templates-by-track.md](./examples/templates-by-track.md)

---

## Hard Constraints (Zero-Tolerance Output Rules)

Always enforce these three strict rules across **every** generated or polished
Abstract and Introduction:

1. **No bold paragraph lead-in subheadings**: Never start paragraphs with bold
   run-in titles or labels (e.g., do NOT write `**Engineering background.** ...`,
   `**Literature review.** ...`, or `\textbf{Motivation.}` in LaTeX). Every
   paragraph must be pure, continuous academic prose with smooth transitional
   openings.
2. **Strictly ban `reconstruct` and all morphological variants**: Never use
   `reconstruct`, `reconstructs`, `reconstructed`, `reconstructing`,
   `reconstruction`, or `reconstructions`. Instead, use authentic group
   alternatives such as `capture`, `resolve`, `recover`, `compute`, `obtain`,
   `evaluate`, `assemble`, `simulate`, or `predict` (and noun forms `capture`,
   `resolution`, `recovery`, `computation`, `evaluation`, `prediction`).
3. **No dashes AND no parenthetical clause substitutions**: Never use em-dashes
   (`—`, `---`), en-dashes (`–`, `--`, including `\text{--}`), or spaced
   hyphens (` - `) anywhere in the generated manuscript text. Furthermore, **do
   NOT replace dashes with parenthetical clauses `(...)`** (e.g., avoid
   `(such as ...)` or long aside explanations in parentheses). Instead,
   integrate examples seamlessly into the syntax using participial/prepositional
   phrases (`involving ...`, `including ...`), commas, semicolons, or split
   into two cohesive sentences linked with anaphoric shells (`Under such
   conditions, ...`). Reserve parentheses strictly for acronym definitions
   (e.g., `higher-order three-scale (HOTS)`), inline item markers `(i)`, or
   brief math notation (`n=2,3`). (Standard word-internal compound hyphens such
   as `higher-order`, `three-scale`, and `temperature-dependent` are allowed.)

---

## Step 1: Identify Research Track & Collect Paper Inputs

Before drafting, classify the target manuscript into one of three group tracks
(or a hybrid) and extract/confirm the core technical elements from the user's
prompt or manuscript (`.tex` / outline):

1. **Track A — Analytical & Numerical Multiscale PDE Modeling**
   (e.g., SOTS, HOTS, nonlinear/transient multiphysics coupling, curvilinear
   shells, nonlocal gradient elasticity).
2. **Track B — Stochastic Multiscale Modeling & Property/Strength Prediction**
   (e.g., random microstructures, material parameter uncertainties, STAHM,
   SHTSP, Monte Carlo / multilevel preprocessing).
3. **Track C — Multiscale + Scientific Machine Learning / Deep Learning**
   (e.g., HOMSDRM, HOMSPIRNN, wavelet-neural networks, meshfree PDE solvers,
   offline database + surrogate modeling).

Verify you have the following key inputs (if critical items are missing, ask the
user briefly or inspect the workspace `.tex` file first):
- Target engineering sector(s) and extreme physical operating conditions.
- Spatial scale hierarchy (two-scale / three-scale / random / curvilinear) and
  governing physical problem (thermoelectric, thermomechanical, heat transfer,
  nonlocal elasticity, etc.).
- Core proposed method name and acronym (e.g., `HOTS`, `SOTS`, `SHTSP`,
  `HOMSPIRNN`).
- Key technical innovations (modeling derivation, correction terms, decoupling,
  boundary treatment, preprocessing/ML architecture, error estimates,
  offline-online algorithm).
- Numerical test scope (2D/3D, high-contrast, porous, shell geometries, and
  headline speedup/accuracy metrics if Track C data-driven).
- Section-by-section manuscript organization (Section 2 through Section 5/6).

---

## Step 2: Draft the Abstract & Keywords

Read [abstract-guide.md](./references/abstract-guide.md) and follow the
**6-Move Abstract Architecture**:

1. **Move 1 — Positioning / Bottleneck & Method Proposal** (1–2 sentences):
   - Use **Direct Proposal** (`This study/paper proposes a novel ...`) for
     classical multiscale extensions, or **Bottleneck-First** (`Prohibitive
     computational cost and ... remain critical bottlenecks ...`) for papers
     targeting sharp computational/ML barriers.
2. **Move 2 — Core Innovation Framing** (optional 1 sentence or integrated):
   - Explicitly anchor the primary contributions (`The key contributions /
     innovative advancements of this work lie in ...`).
3. **Move 3 — Theoretical Modeling & Mechanism** (2–3 sentences):
   - State the mathematical/computational derivation (multiscale asymptotic
     analysis, Taylor series, recursive two-scale, higher-order correction
     terms, auxiliary cell functions, local physical balance) or the ML/data
     pipeline (database -> wavelet preprocessing -> network / PIRNN + AD).
4. **Move 4 — Theoretical Error / Convergence Analysis** (1 sentence):
   - Mandatory for Track A and PDE-based Track C: pointwise error comparisons
     (2-scale vs. LOTS vs. HOTS), explicit-rate integral-norm error estimates,
     or rigorous convergence proofs under reasonable hypotheses.
5. **Move 5 — Numerical Algorithm & Efficiency Strategy** (1 sentence):
   - Specify offline-online stages, FEM-FDM decoupling, preprocessing multilevel
     strategy, or meshfree spacetime solving.
6. **Move 6 — Numerical Validation & Impact Elevation** (1–2 sentences):
   - Report 2D/3D validation demonstrating accuracy, efficiency, robustness, or
     long-time stability (include concrete quantitative metrics for Track C
     surrogate papers). Close with a unifying value sentence (`This framework
     offers a unified / scalable and robust tool for ...`).

### Abstract Length & Style Constraints
- **Length**: **150–220 words** (6–9 sentences) for Track A / Track B / PDE
  Track C; **220–280 words** (8–10 sentences) for data-driven Track C with
  quantitative metrics.
- **Format**: Single cohesive paragraph; zero citations; avoid display math;
  define key method acronyms once at first use.
- **Voice & Tense**: Predominantly present tense (`proposes`, `is established`,
  `demonstrate`); **never use first-person pronouns (`I`, `we`, `our`)** in the
  Abstract.
- **Keywords**: Provide **4–6** semicolon-separated noun phrases capturing
  physical problem, scale/structure, method, theoretical analysis, and
  algorithm.

---

## Step 3: Draft Section 1 Introduction (Paragraph by Paragraph)

Read [introduction-paragraph-blueprint.md](./references/introduction-paragraph-blueprint.md)
and build a **5- to 7-paragraph funnel** tailored to the chosen track:

- **Paragraph 1 — Engineering Background & Practical Significance** (~100–160 words):
  Industry context -> multiscale composite structure & extreme service loads ->
  prohibitive cost of direct full-resolution simulation -> theoretical
  significance and practical value.
- **Paragraph 2 — Mathematical/Physical Challenges OR First-Layer Classical Review**
  (~120–180 words):
  - *Track A (PDE-heavy)*: Governing PDEs on $\Omega$, oscillating/discontinuous
    coefficients ($0<\varepsilon\ll 1$), strong coupling/nonlinearity/4th-order
    obstacles, failure of linear tools (e.g., Laplace transform).
  - *Track B / C / Method-comparison*: Survey of classical analytical/numerical
    or two-scale multiscale methods (AHM, HMM, VMS, MsFEM, LOD) and their first
    layer of limitations.
- **Paragraphs 3–4 — Layered Literature Review & Progressive Gap Funnel**
  (~150–220 words per paragraph):
  - **Never merge distinct literature domains into one paragraph.** Split into
    logical layers:
    1. Classical / general multiscale (or traditional FEM/ML) studies.
    2. Closer sub-field (reiterated homogenization, nonlinear multiscale,
       curvilinear coordinates, or deep-learning PDE solvers / neural
       operators).
    3. Research group's prior lineage (e.g., Cui / Dong / Guan et al.'s SOTS,
       HOTS, STAHM, HOMSDRM) -> sharp, honest pivot identifying the exact
       unsolved obstacles of the current problem.
  - Close each review layer with a clear contrast pivot (`However,`,
    `Nevertheless,`, `Even so,`) and finish the funnel with a decisive gap
    statement (`In summary, ... remains insufficient` / `To the best of our
    knowledge, ...`).
- **Penultimate Paragraph — Present Work, Methodology & Contributions**
  (~130–240 words):
  - State the paper's objective and how it resolves every gap raised above.
  - Use **Narrative Roadmap** (`Firstly, ... Further, ... Afterwards, ...`) for
    Track A/B derivations, or **Enumerated Contributions** (`The major
    contributions are summarized as follows. First, ... Second, ... Third, ...`)
    for Track C / hybrid frameworks.
- **Final Paragraph — Paper Organization & Notation Convention** (~100–160 words):
  - Open with `The rest of this paper is organized as follows.` (or `The
    remainder of this paper is organized as follows.`).
  - Summarize Section 2 through the final Conclusions section concisely.
  - **Signature closing sentence** (include whenever index/tensor notation is
    used): `Throughout this paper, the Einstein summation convention over
    repeated indices is adopted for notational simplicity.`

---

## Step 4: Rhetoric, Consistency & Journal-Polish Self-Check

Consult [rhetoric-and-argumentation.md](./references/rhetoric-and-argumentation.md)
and [lexicon-and-collocations.md](./references/lexicon-and-collocations.md),
and run this final verification pass before delivering the text:

1. **Abstract ↔ Introduction Two-Level Zoom & Closure**:
   - Every major pillar in the Abstract is mirrored in the Introduction without
     copy-pasting sentences (Abstract = executive outcome; Intro = mechanism &
     specific schemes).
   - Strict **1-to-1 Gap-to-Contribution closure**: every obstacle raised in
     the literature review is explicitly solved in the *Present Work* paragraph.
2. **Credibility & Reviewer Preemption**:
   - Paragraph 1 includes at least one **concrete physical/engineering anchor**
     (e.g., realistic load magnitude, specific material, or experimental scale).
   - When closely related methods or prior group works exist, include a crisp
     **surgical differentiation** (`The present method differs from them in
     that ...` / `yet ...`) preempting reviewer comparison questions.
3. **Citation Pattern & Tense Shift Discipline**:
   - Vary literature review patterns (chronological milestones, rapid taxonomic
     roster, two-branch categorization) instead of flat author-by-author lists.
   - Enforce tense discipline: present simple for Abstract, universal facts,
     and current paper; present perfect for broad trends/gaps; past simple for
     named/dated prior works.
4. **Mathematical Symbol Discipline**:
   - Zero PDE symbols/equations in the Abstract (statistical metrics like $R^2$
     and $L^1$ permitted only in Track C2 data-driven papers).
   - Zero numbered display equations in Section 1; allow only minimal inline
     tokens ($\Omega$, $0<\varepsilon\ll 1$, coordinate ratios, $C^0/C^1$).
5. **Authentic Group Phrasing, Hyphenation & Idiomatic Polish**:
   - Use signature collocations naturally without mechanical repetition; chain
     sentences with anaphoric noun shells (`These composite structures`, `Under
     such circumstances`, `Motivated by the above challenges`).
   - Keep compound hyphens (`higher-order`, `three-scale`,
     `temperature-dependent`, `high-contrast`, `well-balanced`,
     `offline-online`) and US/UK spelling 100% consistent; eliminate non-native
     pitfalls (`researches` -> `studies/investigations`, `can not` -> `cannot`,
     `in details` -> `in detail`, `featuring with` -> `featuring`).
   - Insert clear semantic citation placeholders (e.g., `[CITE: Bensoussan_AHM]`)
     when no `.bib` file is attached.
6. **Hard-Constraint Compliance Pass (Mandatory Final Scan)**:
   - Confirm **zero** bold paragraph-opening subheadings (`**...**` or
     `\textbf{...}` lead-ins).
   - Confirm **zero** occurrences of `reconstruct*` (`reconstruct`,
     `reconstructed`, `reconstructing`, `reconstruction`, etc.).
   - Confirm **zero** dashes (`—`, `---`, `–`, `--`, `\text{--}`, or spaced
     ` - `) and **zero** parenthetical clause substitutions (`(...)` used to
     replace dashes or insert long examples/asides).
