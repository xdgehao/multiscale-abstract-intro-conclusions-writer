---
name: multiscale-conclusions-writer
description: >-
  Write, structure, and polish Section Conclusions for traditional multiscale
  computational mechanics papers (SOTS, HOTS, HOMS, SHTSP, asymptotic
  homogenization, multiphysics coupling, and nonlinear multiscale algorithms)
  in the signature style of top journals (CMAME, SIAM, JCP, IJSS, JSC, CNSNS).
  Use when the user asks to draft, rewrite, polish, or outline a Conclusions
  section for a multiscale/composite computational paper.
---

# Multiscale Paper Conclusions Writer

This skill distills the structural archetypes, journal-specific formats,
6-move logical flow, fixed collocations, high-frequency lexicon, and rigorous
self-critique/future-work patterns of the research group's 7 classic
traditional multiscale Conclusions published in CMAME, SIAM, JCP, IJSS, JSC,
and CNSNS.

## Reference Files & Templates (Load On Demand)

- **6-move architecture, length budgets & journal style matrix**:
  [conclusions-structure-and-journal-styles.md](./references/conclusions-structure-and-journal-styles.md)
- **Abstract vs. Conclusions differentiation, limitation/future-work catalog & tense/voice rules**:
  [rhetoric-and-differentiation.md](./references/rhetoric-and-differentiation.md)
- **High-frequency lexicon, fixed collocations & idiomatic polish guardrails**:
  [lexicon-and-collocations.md](./references/lexicon-and-collocations.md)
- **Fill-in-the-blank templates by target journal style**:
  [templates-by-journal.md](./examples/templates-by-journal.md)

---

## Hard Constraints (Zero-Tolerance Output Rules)

Always enforce these strict rules across **every** generated or polished
Conclusions section:

1. **No bold paragraph lead-in subheadings**: Never start paragraphs with bold
   run-in titles or labels (e.g., do NOT write `**Summary.** ...`,
   `**Limitations and future work.** ...`, or `\textbf{Future work.}` in
   LaTeX). Every paragraph must be pure, continuous academic prose.
2. **Strictly ban `reconstruct` and all morphological variants**: Never use
   `reconstruct`, `reconstructs`, `reconstructed`, `reconstructing`,
   `reconstruction`, or `reconstructions`. Use authentic group alternatives
   such as `capture`, `resolve`, `recover`, `compute`, `obtain`, `evaluate`,
   `simulate`, or `predict`.
3. **No dashes AND no parenthetical clause substitutions**: Never use em-dashes
   (`—`, `---`), en-dashes (`–`, `--`, `\text{--}`), or spaced hyphens (` - `)
   anywhere in the manuscript text. Furthermore, **do NOT replace dashes with
   parenthetical clauses `(...)`** (e.g., avoid `(such as ...)` or explanatory
   asides in parentheses). Restructure naturally with `including ...`,
   `involving ...`, commas, semicolons, or clean sentence splits. Reserve
   parentheses strictly for acronym definitions (`(HOTS)`), equation/problem
   references (`problem (1)`), or brief math tokens. (Standard word-internal
   compound hyphens such as `higher-order`, `three-scale`, `low-frequency`, and
   `large-scale` are allowed.)

---

## Step 1: Select Journal Archetype & Collect Paper Inputs

Determine the target journal style (or default to **CMAME/CNSNS 3-paragraph**
when unspecified) and inspect the manuscript (`.tex` / Abstract / Numerical
Examples) to gather:

1. **Journal Layout Archetype**:
   - **Style 1 — SIAM Compact Single-Paragraph** (~160–195 words, 1 paragraph,
     strictly impersonal/passive voice, skips generic background, straight into
     method + threefold contributions + validation + future work).
   - **Style 2 — CMAME / CNSNS Structured Three-Paragraph** (~270–350 words,
     3 balanced paragraphs separating summary/contributions, numerical
     validation/engineering impact, and honest limitations/future work).
   - **Style 3 — IJSS / JSC / JCP Extended Single-Paragraph** (~240–300 words,
     1 cohesive paragraph opening with the classic 3-sentence macro-micro
     necessity hook, followed by contributions, validation, engineering value,
     and generality/future work).
2. **Core Paper Inputs**:
   - Target physical problem, spatial scale hierarchy, and proposed method
     acronym (`SOTS`, `HOTS`, `HOMS`, `SHTSP`, etc.).
   - The 3 (or 4) core pillars: multiscale model, theoretical error analysis
     (pointwise and/or global explicit-rate), and numerical algorithm
     (offline-online / space-time / multilevel).
   - Validated numerical test geometries/scenarios (e.g., 2D/3D, blocks,
     plates, cylindrical shells, doubly-curved shells, random microstructures).
   - Key honest scope limitations (e.g., low-frequency dynamics, scale
     separation, simplifying geometric/constitutive assumptions).
   - Concrete future work axes (e.g., thermal convection/radiation,
     elasto-plasticity/crack growth, non-scale-separated composites,
     high-frequency dynamics, algorithm stability/convergence proofs, offline
     parallelization).

---

## Step 2: Compose the 6-Move Conclusion

Read [conclusions-structure-and-journal-styles.md](./references/conclusions-structure-and-journal-styles.md)
and assemble the section using the **6 functional moves**:

1. **Move 1 — Macro-Micro Engineering Necessity** *(Included in CMAME, IJSS,
   JSC, JCP; omitted in SIAM & CNSNS)*:
   - State the heterogeneous multiscale physical context -> emphasize capturing
     both macroscopic overall quantities and mesoscopic/microscopic local
     responses -> conclude the significance of reliable multiscale methods.
2. **Move 2 — Method Recap & Threefold/Fourfold Contributions** *(Mandatory)*:
   - Summarize the proposed multiscale method in 1 crisp sentence, then present
     its 3 (or 4) pillars in parallel order: `First(ly), [model/formulation].
     Second(ly), [pointwise/global error analysis]. Third(ly), [offline-online
     / space-time / multilevel numerical algorithm].`
3. **Move 3 — Synthesized Numerical Verification & Theory Support** *(Mandatory)*:
   - Summarize validated geometric/structural classes without repeating raw
     result tables or listing new figures.
   - Emphasize stability, long-time robustness, **dual resource savings** (both
     memory/storage and computational time vs. direct FEM), and the signature
     claim that **only higher-order multiscale solutions accurately capture
     microscale oscillating information, supporting the theoretical results of
     the paper**.
4. **Move 4 — Large-Scale Engineering Utility & Framework Generality**:
   - Highlight that reference FEM is scarcely feasible for practical
     large-scale engineering problems, whereas the proposed method enables
     high-accuracy deformation/failure analysis and extends naturally to other
     transient/nonlinear multiphysics problems.
5. **Move 5 — Candid Scope Boundaries & Limitations** *(Highly recommended for
   CMAME, CNSNS, JCP)*:
   - State current theoretical or physical boundaries honestly and crisply
     (e.g., low-frequency regime, scale-separation assumption, simplifying
     modeling hypotheses).
6. **Move 6 — Concrete Future Research Directions**:
   - Specify 2–3 concrete upgrade directions: richer high-temperature/nonlinear
     physics (convection, radiation, elasto-plasticity, fracture), breaking
     current regime/scale assumptions, discrete algorithm convergence/stability
     proofs, and exploiting intrinsic offline parallelization.

---

## Step 3: Enforce Abstract Differentiation, Voice & Tense Discipline

Consult [rhetoric-and-differentiation.md](./references/rhetoric-and-differentiation.md):

1. **Zero Abstract Copy-Paste**: Rephrase achievements retrospectively and
   devote **40–55% of the Conclusion** to theory-numerical synergy, large-scale
   engineering utility, honest limitations, and concrete future work (elements
   absent from the Abstract).
2. **Zero New Material**: Never introduce new citations, new display equations,
   new tables, or unmentioned numerical metrics in Conclusions.
3. **Journal-Matched Voice & Consistent Tense**:
   - Use strictly impersonal/passive voice for SIAM (and optionally JCP);
     restrained `we` is acceptable for CMAME/IJSS/JSC/CNSNS when consistent.
   - Keep tense clean: present simple for universal multiscale facts,
     generality, and current limitations; present or past simple consistently
     for paper achievements and numerical verification; future simple (`will`)
     for future work.

---

## Step 4: Final Quality & Hard-Constraint Self-Check

Consult [lexicon-and-collocations.md](./references/lexicon-and-collocations.md)
and run this final verification pass before delivering the text:

1. **Word budget & layout match**: SIAM (~160–195w, 1 para), CMAME/CNSNS
   (~270–350w, 3 paras), or IJSS/JSC/JCP (~240–300w, 1 para).
2. **All essential moves present**: Contributions (3/4-fold), numerical
   validation supporting theory, storage + time savings, engineering impact /
   generality, honest limitation, and concrete future work.
3. **Idiomatic polish**: Automatically eliminate known corpus quirks
   (`not only ... but also should`, missing articles before singular countable
   nouns, `recursively two-scale`, `catch phenomena`, `mainly focuses
   exclusively`, `extension of` instead of `extension to`, `researches`,
   subject-verb disagreement after `which`). Keep `offline/online`,
   `multiscale`, `microscale`, `pointwise`, and US/UK spelling consistent.
4. **Hard-Constraint Compliance Pass (Mandatory Final Scan)**:
   - Confirm **zero** bold paragraph-opening subheadings (`**...**` or
     `\textbf{...}` lead-ins).
   - Confirm **zero** occurrences of `reconstruct*` in any form.
   - Confirm **zero** dashes (`—`, `---`, `–`, `--`, `\text{--}`, spaced ` - `)
     and **zero** parenthetical clauses `(...)` substituting for dashes.
