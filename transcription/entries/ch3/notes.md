# Notes: ch3, Chapitre III. Définition géométrique de l'intégrale (pp. 36-48, PDF 50-62)

## What was done

- Read the job, the conventions, the survey, ch2's notes and review, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md).
- Pass 1: `manifest.md`.
- Pass 2: the whole chapter, from the heading on PDF 50 to the closing ornament on PDF 62, in `source/entries/ch3.ptx`. The prose comes from the OCR, checked against the page images. The mathematics comes from zooms (in `zoom/`).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays per PDF page agree with the scan: 52:1, 53:2, 54:1, 58:3, 59:1, 60:2, 61:4, 62:1 (15 in all). The two formulas set on their own lines in footnote 1 of p. 36 (PDF 50) are inline `<m>`, with a comment, because `md` is not allowed in `fn` (the same as ch2).
- 15 footnotes, 2 sections, 1 theorem. No figures, no new macros.

## Glyph checks

- **≦ / <, > / ≧**:
  - PDF 53 display `α_j ≦ A_i + 2lλ_j` (`z53d`). The sign is faint: an angle with a broken double bar under it, read as ≦ (comment in the source). It is not a bare <.
  - PDF 53, `c > 2λ_j` (`z53c`): a bare >.
  - PDF 58, `0 ≦ x ≦ 1, 0 ≦ y ≦ 1` (`z58c`): all ≦.
  - PDF 60, `y f(x) ≧ 0 et 0 ≦ y² ≦ ‾f(x)‾²` (`z60b`, `z60c`): ≧, ≦, ≦.
- **a / α**: the a_i of the Peano–Hilbert displays (PDF 58, `z58a`, `z58b`) and the digits a_1, a_2, …, a_{2n} on PDF 59 (`z59a`) are stemmed italic a. The α_j, α'_j (PDF 53) and α_n (PDF 57, `z57b`, `z57c`) are fish-tail α.
- **ψ** (PDF 51, `z51c`; PDF 52): the characteristic function of E is ψ.
- **θ / τ**: θ on PDF 54-55 and 58-59. The letter on PDF 55 line 2 ("décroissante de τ", `z55a`) is τ.
- **Script 𝒜, ℬ** (PDF 53, `z53e`): script capitals A and B, written `\mathcal{A}`, `\mathcal{B}`.
- **0**: every old-style o in the formulas is written 0.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| III. § I. — La mesure des ensembles | 3.1 | ch3-section-mesure-ensembles |
| III. § II. — Définition de l'intégrale | 3.2 | ch3-section-definition-integrale |

The chapter makes no reference to its own sections by number.

## References

- "Dans le premier Chapitre" (PDF 50): `xref` to ch1, with link text "premier Chapitre".
- "(p. 39)" (PDF 55): `xref` with text "p. 39" to `ch3-p-divisions`. This is the paragraph (pp. 38-39) that introduces the divisions Δ_j.
- References to other entries are written as printed, each followed by an XREF comment:
  - "note 1, p. 26" (PDF 51): ch2's footnote on "enfermé", PDF 40.
  - "la page 23" (PDF 53): ch2, PDF 37, `ch2-p-comparons`.
  - "l'ensemble Z (p. 26)" (PDF 55) and "de la page 26" (PDF 58): ch2, PDF 40, `ch2-p-ensemble-z`.
  - "Chapitre VII, § V" (PDF 59): ch7.
  - "fig. 1, p. 2" (PDF 59): ch1, PDF 16.
  - "(p. 34)" (PDF 61): ch2, PDF 48.

## What looks wrong in the original (kept as printed, each zoomed)

- **PDF 54, `e(E) = e_e(E)`** (`z54a`). It is printed this way. The parallel linear case on PDF 52 has `e(E) = e_i(E) = e_e(E)`.
- **PDF 54, the second curve** is printed `x = (2t/π) sin²(π²/4t)` (`z54c`). It is transcribed as printed. I did not check whether this formula traces the same set as sin t.
- **PDF 60, `S̲ − S̄ tend vers zéro`** (`z60a`). The lower sum comes first; ch2 writes S̄ − S̲. Either order tends to zero.
- **PDF 59, footnote**: "Trans. of the Amer. Mat. Soc." ("Mat.", not "Math."), as printed.
- **PDF 58, footnote**: "Bd XXXVI" has no period, while "Bd. XXXVIII" has one. Both kept.

## Judgments for the reviewer

1. **Faint marks, sensible reading kept, with a comment in the source:**
   - PDF 52: the display ends in ";" or ":" (`z52c`). Read as ";".
   - PDF 54: "(o. 1)". The separator looks like a point (`z54e`). Read as the comma of the interval (0, 1).
   - PDF 60, footnote: no final period after "rayon fini". None was added.
2. **PDF 61, the italic sentence "Nous retrouvons ainsi les intégrales de M. Darboux et nous avons leur signification géométrique."** It is set as a paragraph of its own, in italics. I kept it as an `<em>` paragraph, because it is a concluding remark rather than a statement. Please check this against the rule that italic statements set apart become blocks.
3. **PDF 62, the italic statement "Pour qu'une fonction bornée f soit intégrable …"** is a `theorem` (ch3-theorem-integrable-mesurable), and its display I = ∫ f dx is inside it. The letter J is upright in the original, inside the italic text. In the source it is plain text, so PreTeXt's italic theorem style will slant it.
4. **PDF 56, footnote 1.** Bernstein's theorem is set as a separate italic paragraph inside the footnote. A `fn` holds no block, so it is run into the footnote as `<em>`. The multi-paragraph footnotes on PDF 50, 51 and 59 are likewise run into one `fn`.
5. **Bars over integrals (PDF 61, 62).**
   - On the page, the bar spans "∫ f_1 dx", "∫ − f_2 dx" and so on.
   - Following conventions.md, they are written `\overline{\int} f_1\,dx` and `\underline{\int} f_1\,dx`.
   - Ī and I̲ are `\overline{I}` and `\underline{I}`.
6. **PDF 60, `‾f(x)‾²`.** The overline covers f(x), with the exponent outside it (`z60c`). It is a vinculum for (f(x))², written `\overline{f(x)}^{2}`.
7. **PDF 51, footnote 1.** "t. I^er de la 2^e édition" is written "t. Ier de la 2e édition", because PreTeXt has no superscripts in text.
8. **Small capitals for cited authors** (Peano, Hilbert, Osgood, Lebesgue; PDF 58-59) are in ordinary case. The article titles are `articletitle` and the journals `pubtitle`.
9. **PDF 53, `α'_j + β_j = R`.** The second term has no prime (`z53f`). This is mathematically right (outer extent of the complement plus inner extent of E), so it is not a misprint.
10. **PDF 57, "P = α_1 × α_2 × …".** The second × is slightly misshapen in the print and is read as ×.
11. **No-break space before ":"**, as in ch2.

## Conventions to add

- ψ (the characteristic function of a set, PDF 51-52) is `\psi`. θ is `\theta` and τ is `\tau` (PDF 54-55).
- Script capitals 𝒜 and ℬ (limits of A and B, PDF 53) are `\mathcal{A}` and `\mathcal{B}`.
- I̲ and Ī (PDF 61-62) are `\underline{I}` and `\overline{I}`, like S̲ and S̄.
- The overlined base with an exponent, ‾f(x)‾² (PDF 60), is `\overline{f(x)}^{2}`.
