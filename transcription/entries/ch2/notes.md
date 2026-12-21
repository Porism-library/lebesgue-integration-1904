# Notes: ch2, Chapitre II. La définition de l'intégrale donnée par Riemann (pp. 15-35, PDF 29-49)

## What was done

- I read the conventions, the survey, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, numbering.md) and the glyph reference.
- Pass 1: I wrote `manifest.md`.
- Pass 2: I wrote the whole chapter, from the heading on PDF 29 to the closing ornament on PDF 49, in `source/entries/ch2.ptx`.
  - The prose comes from the OCR, checked against the close-ups.
  - The mathematics comes from the close-ups and zooms.
- The close-ups for PDF 29, 35, 37 and 41 are broken: each is a tiny crop of a single letter. I read these four pages from 300-dpi zooms of the whole page instead (`zoom/p29a-c`, `p35a-c`, `p37a-c`, `p41a-d`).
- Pass 3: `./scan validate` is clean, and every reference has its target. Displays per page agree with the scan: 29:2, 30:3, 32:3, 33:1, 34:1, 35:1, 36:2, 37:1, 38:3, 39:2, 40:1, 43:1, 44:1, 45:2, 46:5, 47:2, 48:4. Two more displays are printed inside footnotes (PDF 31, 49); they are discussed under judgments.
- No macros were added, and there are no figures.

## Glyph checks (which line settled each page)

- **≦ / ≧ / < / >**:
  - PDF 32: `zoom/z32c`, display l₁ ≦ l₂ ≦ L₂ ≦ L₁; `z32a`, (l ≦ L).
  - PDF 33: `z33a`, display l_i ≦ l'_j ≦ …; `z33b`, footnote (x ≧ x₀); `z33c`, (x > x₀).
  - PDF 34: `z34a`, |x| < 1; `z34c`, x < −1; `z34d`, x > 1.
  - PDF 37: zoom `p37a`, α_j ≦ A_i + nλ_jΩ; `p37b`, ε > 0.
  - PDF 39: `z39b` and `z39c`, both ≦.
  - PDF 40: `z40b`, ε > 0.
  - PDF 48: `z48a` and `z48b`, ≦ and ≧.
  - PDF 36 (≧ under the Σ display), 45 ((b−a)l display, ≦) and 46 (b > a), 47 (b > a), 41 (ε > 0) were read on the 2× close-ups. The double bars are distinct there.
- **a / α**:
  - PDF 35 (`p35c`): a_p and b_p have the stemmed a, while the limit point α has the fish-tail α.
  - PDF 36-37 (`p37a`, `p37b`): α₁, α₂, α_j are fish-tail α; (a, b) are stemmed a.
  - PDF 40: the digits a₁, a₂, a₃ of Z are stemmed a, compared on the close-up with the (a, b) on the same page.
  - PDF 41 (`p41d`): the footnote's a₁, a₂ are stemmed a.
  - PDF 42: the intervals α_n in the footnote are fish-tail α.
- **x / χ**: χ is on PDF 29 (`p29b`), 45 and 48. It descends below the baseline, as the reference shows.
- **0 / o**: every o in the formulas is the upright old-style zero, written 0. For example, x = 0 on PDF 36, f(x₀ + 0) on PDF 33, and λ₀ = 0 on PDF 34.
- **φ**: φ (PDF 33, 34, 44, 45, 48) is the open-loop Greek letter with a stroke through it. It is written `\varphi` throughout.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| II. § I. — Propriétés relatives aux fonctions | 2.1 | ch2-section-proprietes-fonctions |
| II. § II. — Conditions d'intégrabilité | 2.2 | ch2-section-conditions-integrabilite |
| II. § III. — Propriétés de l'intégrale | 2.3 | ch2-section-proprietes-integrale |
| II. § IV. — Intégrales par défaut et par excès | 2.4 | ch2-section-integrales-defaut-exces |

The chapter itself makes no reference to its own sections by number.

## What looks wrong in the original (kept as printed, each zoomed)

- PDF 32, last line: "si k est assez grand, δ_i; est contenu dans δ'_j" (`zoom/z32b`). The argument and the next display need δ_k. The subscript i and the semicolon are clearly printed.
- PDF 35: "ou pourrait trouver" (`p35c`), where "on pourrait" is meant.
- PDF 38: "Pour que L tende vers une limite déterminée" (`z38a`). The capital L is clear, but the sum S is meant.
- PDF 38: "puisque S̄ − S tend vers zéro". The second S has no bar under it (`z38b`). In the line above, the same expression is printed S̄ − S̲.
- PDF 40: "mais elles ne met pas en évidence".
- PDF 31, footnote 2: "J'ai déja dit" is printed without the grave accent.

## Judgments for the reviewer

1. **PDF 43, Riemann's series**:
   - Transcription: f(x) = (x)/1 + (2x)/4 + (3x)/9 + ….
   - The problem: the first and third signs print as a bar with a small dot where the upright stroke of a + should be (`zoom/z43c`, `z43d`, at 1200 dpi). The middle sign is a whole +. On a quick look the worn signs read as −.
   - Why +: I read them as worn +, because of the dot remnant. This also agrees with the series of p. 15 (PDF 29, all +), and with the oscillation π²/8n² stated just below (twice π²/16n²).
   - **This changes the mathematics; please confirm on the scan.**
2. **Footnote marks printed inside a display** (PDF 30 "f((2p+1)/2n − 0) (²)", PDF 48 "∫φ = −1 (¹).").
   - The problem: a display cannot hold a `fn`.
   - What I did: the footnote follows the display in the same paragraph.
   - Consequence: its mark prints at the start of the line after the display, and on PDF 48 the final period follows the note.
3. **Displays inside footnotes** (PDF 31, footnote 3; PDF 49, footnote 1).
   - The problem: the schema refuses `md` inside `fn`. I tried it, and validation fails with "element md not allowed here".
   - What I did: these two formulas are inline `<m>`, each with a comment.
   - The PDF 49 footnote's second paragraph ("Les mêmes relations…") and the PDF 32/33 footnote's "Sauf avis contraire…" line are run into the single `fn`. A footnote holds no `p`.
4. **Bars over integrals.**
   - General case: following the conventions, the bar goes over the integral sign: `\overline{\int_a^b} f(x)\,dx`.
   - PDF 48, values display: the bar of "∫ f + φ" runs over the whole of "f + φ", and no parentheses are printed. To keep its reach, these two are written `\overline{\int f + \varphi}` and `\underline{\int f + \varphi}` (comment in the source).
   - PDF 48, the inequalities: there the bars likewise run over "∫(f + φ)". Since the parentheses are printed, the convention form `\overline{\int}(f+\varphi)` is used.
5. **S̄_i, Σ̄_j, Σ̄'_j (PDF 39).** The bar is printed over the letter together with its index, and is written `\overline{S_i}`.
6. **Italic statements set apart** (PDF 35, 39-40, 41, 43, 44, 46) are `theorem` blocks. Italic definitions and results run into a paragraph stay `em`.
7. **The last statement on PDF 49** ("Tout nombre compris …") is printed in roman type, run into its paragraph. It is kept as plain text, not as a theorem.
8. **PDF 48, footnote 2.** "Borel, Leçons sur les séries divergentes, p. 5)." A small comma-like speck follows the 5 (`z48c`). I read it as a speck and left it out. If it is a broken figure, the page number would be longer. Please check.
9. **PDF 29, footnote 1.** The year is 1873 (`p29c`). The OCR read 1853. The memoir title is an `articletitle`. *Bulletin des Sciences mathématiques* and *Œuvres de Riemann* are `pubtitle`.
10. **PDF 37.** The first n of "nλ_jΩ" is a damaged letter (it looks like ñ). It is read as n, which matches the n in the display below it.
11. **PDF 40, "S̲ et|S̄".** There is a stray vertical stroke before S̄ and a loose bar below the line. Both are printing marks and are not transcribed.
12. **Words with "ième"** (i^ième, i + 1^ième, m^ième) are set as `<m>i^{\text{ième}}</m>`, because PreTeXt has no superscript in text.
13. **Space before a colon.** The no-break space before ":" is kept (`&#xa0;:`), as scans.md asks.
14. **References to other entries.**
   - "note 2, p. 4" (PDF 31) is ch1, PDF 18, with an XREF comment.
   - "note 1, p. 9" (PDF 35) is ch1, PDF 23, with an XREF comment.
   - "Voir p. 109" (PDF 43) is ch7, PDF 123, with an XREF comment.
   - Page references inside this chapter are `xref`s with the printed words.

## Conventions to add

- **φ**: the open-loop phi with a vertical stroke (PDF 33, 34, 44, 45, 48) is written `\varphi`. ψ is `\psi` (PDF 34-35, 48). η (PDF 36, 41-42) is `\eta`.
- **≧** (greater than over a double bar, PDF 33, 36, 48) is written `\geqq`. This mirrors the existing `\leqq` rule.
- **Barred sums**: S̄, S̲ are `\overline{S}`, `\underline{S}`. When the bar covers the index too, it is `\overline{S_i}`.
- **A bar over an integral that reaches over an unparenthesized integrand sum**: the bar covers the whole expression, `\overline{\int f + \varphi}`, so that its reach is kept.
- **Footnote mark printed inside a display**: the `fn` follows the `md` in the same paragraph.
- **Display printed inside a footnote**: `<m>` with a comment, because the schema refuses `md` in `fn`.
