# Conclusions Rhetoric, Abstract Differentiation & Discipline Rules

Beyond basic structure, the 7 classic multiscale Conclusions follow distinct
rhetorical conventions that separate a strong, journal-ready Conclusions
section from a redundant copy of the Abstract.

---

## 1. Abstract vs. Conclusions Differentiation Contract (如何绝不照搬摘要)

The most common flaw in Conclusions is recycling the Abstract verbatim. Keep
these five structural boundaries sharp:

| Dimension | Abstract (Prospective Pitch) | Conclusions (Retrospective Synthesis & Horizon) |
| :--- | :--- | :--- |
| **Core Role** | Preview *what* the paper proposes and *how* it is constructed | Synthesize *what was proven and verified*, why it matters in large-scale engineering, where its boundaries lie, and *where it goes next* |
| **Content Allocation** | ~80% method, theory & algorithm; ~20% validation & value | ~45–55% recap + contributions; **45–55% theory-numerical synergy, memory/time savings, large-scale utility, limitations & future work** |
| **Theory-Numerical Link** | Mentions error analysis and numerical tests separately | Explicitly closes the loop: numerical results confirm that **only higher-order multiscale solutions capture microscale oscillations, which supports the theoretical results** |
| **Resource & Scale Framing** | Generic "reduced computational cost" | Explicit **dual savings** (both computer memory/storage and CPU time) + **large-scale DNS infeasibility** argument |
| **Limitations & Future Work** | **Never** included | **Essential** in top journals (candid scope boundary + 2–3 concrete upgrade directions) |
| **Voice** | Strictly **zero** `we / our / I` | Impersonal for SIAM; restrained `we / our` acceptable for CMAME, IJSS, JSC, CNSNS |

---

## 2. Four Concrete Future-Work Upgrade Axes (高质量展望词库思路)

In the 7 classic papers, future work is never vague ("we will study more
complex problems in the future"). Always select **2 to 3 concrete axes** that
logically follow from the manuscript's current scope:

1. **Higher-Complexity Physics & Nonlinearity**
   - Thermal **convection and radiation** effects under high-temperature
     environments (used in SIAM 2, SIAM 5, CNSNS 6).
   - **Elasto-plastic analysis** and **crack growth** under ultimate loading
     (used in JCP 7).
   - Extension of the unified framework to **other transient or dynamic
     multiphysics coupled problems** (electro-thermo-mechanical,
     hydro-mechanical, piezo-thermo-elastic).
2. **Relaxing Structural & Regime Assumptions**
   - Extending from **low-frequency dynamics** to **high-frequency dynamics**
     (used in CMAME 1).
   - Extending from **scale-separated periodic composites** to **composite
     structures without scale separation** or **random heterogeneous
     composites** (used in CNSNS 6).
3. **Advancing Discrete Numerical Theory**
   - Establishing rigorous **theoretical convergence and stability proofs** for
     the fully discrete space-time numerical algorithm (used in SIAM 2).
4. **High-Performance Parallel Acceleration**
   - Exploiting the **intrinsic / natural parallel advantage** of the
     multiscale method, particularly in the **offline stage** (independent
     unit-cell computations), to further accelerate large-scale simulations
     (used in SIAM 2, SIAM 5).

---

## 3. Zero-New-Material & Cross-Reference Discipline

- **Zero new citations**: None of the 7 classic Conclusions introduce new
  literature references.
- **Zero display equations, tables, or raw error dumps**: Do not repeat exact
  error tables, mesh DOF numbers, or figure indices unless the user explicitly
  requests quantitative recaps. Synthesize the physical and computational
  takeaways instead.
- **Permitted back-reference**: A brief reference to the main multiscale
  problem label (e.g., `multiscale problem (1)`) is idiomatic in CMAME, IJSS,
  and JSC conclusions when referring back to Section 2.

---

## 4. Voice & Tense Shift Discipline (语态与时态规范)

### Voice Selection by Journal
- **SIAM & strictly formal physics/math journals**: Strictly impersonal /
  passive voice (`In this study, a novel HOMS methodology is developed...`,
  `Future work will focus on...`). Avoid `we / our`.
- **CMAME, IJSS, JSC, CNSNS**: Either consistent impersonal voice OR restrained
  first-person plural (`In this paper, we develop...`, `we can analyze...`,
  `we plan to extend...`). Do not oscillate awkwardly back and forth within
  the same sentence.

### Tense Map Across the 6 Moves
| Move | Recommended Tense | Canonical Example |
| :--- | :--- | :--- |
| **Move 1: Engineering & macro-micro facts** | **Present simple** | `Many dynamic thermo-mechanical coupled phenomena occur...` |
| **Move 2: Method recap & contributions** | **Present simple** *(CMAME/SIAM/IJSS/JSC/JCP)* OR **Past simple** *(CNSNS)* — keep consistent inside Move 2! | `In this study, a novel HOMS methodology is developed... First, the coupled formulations are established...` |
| **Move 3: Numerical verification findings** | **Present simple** (`show`, `supports`) OR **Past simple** (`demonstrated`, `confirmed`) — match Move 2 cleanly | `Numerical experiments show that the proposed SOTS method is stable and effective...` |
| **Move 4: Large-scale utility & generality** | **Present simple** | `In actual engineering applications, it is scarcely possible to obtain reference FEM solutions...` |
| **Move 5: Honest scope boundaries** | **Present simple** | `This study focuses on composite structures with scale separation. However, high-frequency dynamics remains challenging.` |
| **Move 6: Future research directions** | **Future simple (`will`)** | `Future work will focus on... Furthermore, the intrinsic parallel advantage in the offline stage will be exploited...` |

---

## 5. Cohesion & Punctuation Discipline

- Chain ideas cleanly with logical transitions (`Therefore,`, `Furthermore,`,
  `Moreover,`, `On one hand, ... On the other hand, ...`, `However,`,
  `Additionally,`) and anaphoric noun phrases (`the proposed SOTS method`,
  `these complex large-scale problems`, `the unified multiscale framework`).
- **Never** use bold paragraph-opening subheadings (`**Limitations.** ...`) to
  replace natural topic sentences.
- **Never** use dashes (`—`, `---`, `–`, `--`, `\text{--}`, spaced ` - `) and
  **never** substitute parenthetical clauses `(...)` for dashes. Keep syntax
  clean using `including ...`, `involving ...`, commas, semicolons, and crisp
  two-sentence splits.
