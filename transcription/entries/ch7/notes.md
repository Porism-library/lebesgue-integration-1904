# Notes: ch7, Chapitre VII. Les fonctions sommables (pp. 98-129, PDF 112-143)

## What was done

- Read the job, the book's conventions, the survey, the skill (SKILL.md, scans.md,
  pitfalls.md, identifiers.md, block-classes.md) and ch6.ptx as a model of house style.
- Pass 1: OCR of PDF 112-143 read in full; each page image viewed once; manifest written
  (`manifest.md`).
- Pass 2: prose from the OCR checked against the images line by line; every display and
  most inline formulas read from zooms (300-600 dpi, in `zoom/`). Written into
  `source/entries/ch7.ptx` only. No macros added to `main.ptx`. No figures.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: they match (the two displays printed in
  the footnote on PDF 120 are inline, see below).

## Renumbered divisions

The sections, printed in Roman numerals, become PreTeXt sections 7.1-7.7:

| printed | PreTeXt | xml:id |
|---|---|---|
| VII, § I. Le problème d'intégration | 7.1 | ch7-section-probleme-integration |
| VII, § II. La mesure des ensembles | 7.2 | ch7-section-mesure-ensembles |
| VII, § III. Les fonctions mesurables | 7.3 | ch7-section-fonctions-mesurables |
| VII, § IV. Définition analytique de l'intégrale | 7.4 | ch7-section-definition-analytique |
| VII, § V. Définition géométrique de l'intégrale | 7.5 | ch7-section-definition-geometrique |
| VII, § VI. La recherche des fonctions primitives | 7.6 | ch7-section-recherche-primitives |
| VII, § VII. La rectification des courbes | 7.7 | ch7-section-rectification-courbes |

(ch4 cites "Chapitre VII, § V" on PDF 59, per the survey: its target is
ch7-section-definition-geometrique.)

Targets other entries may want: "p. 109" of ch6 (PDF 106) points to
`ch7-p-chiffres-periodiques` (the set of numbers whose odd-rank digits are periodic).

## Conventions to add

- Numbered conditions and operations (1.-6., 1'.-3'., I.-II.) are a narrow `dl`, each
  item titled with the printed label; a reference to one is `xref text="custom"` with the
  bare label ("condition <xref>6</xref>").
- Script capitals: `\mathcal{A}`, `\mathcal{C}` (PDF 133, 138-140), `\mathcal{F}` (PDF 134,
  as ch6 does).
- Upper and lower envelopes of indetermination: `\overline{u}`, `\underline{u}` (PDF 135).
- Braces around a set inside a measure: `m\{E[...]\}` (PDF 126, 129, 132).
- A display printed inside a footnote is set inline (PreTeXt allows no `md` in `fn`), with
  a comment; `\displaystyle` is used for the integral with fraction limits (PDF 120).
- A word divided across a page turn is written whole before the page comment, and the
  comment says so (PDF 129/130, 133/134).
- Authors' names in small capitals in references (BOREL, LEBESGUE, PDF 139) in ordinary case.

## Judgments for the reviewer

1. PDF 112-113 and 117: the two problem statements ("nous nous proposons d'attacher ...")
   and their conditions are italic prose, not blocks: the first begins in the middle of a
   sentence ("C'est pourquoi nous nous proposons ..."), so it cannot be a block without
   splitting the sentence; the second is treated the same for consistency. The roman
   words inside them (condition 4's "et", "la mesure de E", "(0, 1)", "1") are left out of
   the `em`.
2. Italic statements set as paragraphs of their own, or at the head of a paragraph, are
   `theorem` (6) or `definition` (1) blocks (list in the manifest); italic statements in
   the middle of a sentence ("Donc, pour que ...", "on voit que l'intégrale indéfinie ...",
   "Ainsi lorsqu'une courbe ...") are `em`. Where the statement heads a paragraph that
   goes on in roman (PDF 125, 133), the roman part follows as its own paragraph.
   In the Borel theorem (PDF 118-119) "intérieur" and "fini" are roman in the original;
   PreTeXt sets the whole statement in its own style.
3. PDF 120, footnote 2: the display (S₁) with its left label, and the display
   "x₁ = kx, f₁(x) = kf(x)", are inline in the footnote (schema forbids `md` in `fn`).
4. Footnotes of several paragraphs are joined into one (PDF 117-118, 119, 120, 123, 139,
   143), as ch6 does.
5. PDF 121: in "m(α₁) + m(β₁) = m(AB) + ε₁" the sign before ε₁ prints as a long bar with
   only a trace of its upright stroke; in the line below, the "=" has lost its upper bar and
   the "+" signs are faint; likewise the "+" before m(α′ᵢ₊₂) further down. Read as + and =
   (the + signs of this page all print with weak uprights). Please confirm the first, since
   "−" would change the formula.
6. PDF 133: the sign in "m_{s,i}[E(φ)] _ Σ lᵢ m_l[...] = σ" is broken, only a low bar is
   printed. Supplied as ≧ (the inequalities being added are ≧, and the parallel display
   below has ≦), with an UNREADABLE comment. A reviewer should confirm.
7. PDF 119: subscripts of x₀ in "(α₁, x₀)" and "(x₀, β₁)", and the comma in the second,
   are blotted; supplied as the argument requires, with an UNREADABLE comment.
8. PDF 138-140: the script capital for the set common to the A_p (PDF 138) and for the
   complement of E (PDF 139-140) has a loop at the top; it is read as a script C, the same
   letter as the 𝒞 of PDF 133 (which has a differently drawn inner loop). If it is a script
   E it should be `\mathcal{E}`.
9. PDF 141: the set of points where σ′ₛ and z′ₛ vanish is read as Latin A (the crossbar is
   faint on the first occurrence, clear on the second), not Λ.
10. PDF 139-140: the function p(t) = √(x′² + y′² + z′²) is the Latin italic p (600 dpi),
    not ρ. The second p in "admet p(t) pour dérivée" (PDF 140) is broken; read as p.
11. Page references to other entries are printed text with `<!-- XREF -->`: p. 29, p. 30
    (ch2); p. 44, p. 46 (ch3); p. 55, p. 63 (ch4); p. 69, p. 82 (ch5); p. 92 (ch6, the
    page itself has no id); "les problèmes B, B', C, C'" (ch5). "page 94" (twice) is an
    `xref` to `ch6-definition-sommable`. "Chapitre I/II/III/V" are `xref`s to ch1, ch2,
    ch3, ch5.

## Looks wrong in the original (kept as printed)

- PDF 113, footnote 1: "Elle parait" (no circumflex, 600 dpi) and "ou mêmes continues".
- PDF 118, footnote: "ou d'une infinite dénombrable" (no accent on infinite, 600 dpi).
- PDF 124, last line: "E[α < f(x) > β]" for E[α < f(x) < β] (already in conventions.md).
- PDF 127: "soient σ″₂, Σ′₂ celles obtenues ...": Σ has one prime where the parallel σ″₁,
  Σ″₁ and the inequalities have two (600 dpi).
- PDF 129: the first series σ has upper limit −∞ (the second has +∞).
- PDF 134: the second footnote is marked (²) in the text but printed (¹) at the foot.
- PDF 136: "ε(b − a − 1)" (600 dpi); one might expect b − a + 1.
- PDF 140: "Σ lᵢ|aᵢ| = ε" (bars round aᵢ only), where elsewhere Σ|lₙ|aₙ.
- PDF 140: "de e_p" while the indices around it are n.
- PDF 142: "si l_{+∞} est de mesure non nulle", l for the set e_{+∞}.
- PDF 142: "f(x) est variation bornée", without "à".

## Faint marks, settled without a question

- PDF 114: a speck after the comma of (S).
- PDF 115: the separator in "ψᵢ(i = 0, 1, 2, ..., n)" after 2 prints like a semicolon; read
  as a comma.
- PDF 125: "E[α −− h < f(x) ...]": the minus prints doubled; read as one minus.
- PDF 130: a blot over the b of "sommable" in "fonction sommable quelconque".
- PDF 139: the radical in M√3(t₁ − t₀) is printed short, over 3 alone; kept so.

## Not settled / for a person

Items 5, 6 and 8 of the judgments above.
