# Notes: ch5, Chapitre V. La recherche des fonctions primitives (pp. 64-84, PDF 78-98)

## What was done

- Pass 1: read every page image (PDF 78-98) with the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch5.ptx`. Prose from the OCR, checked against the page images
  and 286-300 dpi zooms; mathematics from zooms, at 450-900 dpi for doubtful signs and
  subscripts. Page comments at each printed page start; an `Original` comment before each
  section, theorem, footnote, figure and the numbered equation.
- Figures: Fig. 2 (PDF 84) and Fig. 3 (PDF 85) cropped with `./scan crop` as
  `assets/ch5-figure-2` and `assets/ch5-figure-3` (boxes 122,305,146,129 and 110,186,150,124
  in points). Not redrawn.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays: 31 in the file, matching the count on the pages (78:1, 79:1, 80:1, 81:1, 82:2,
  83:1, 84:2, 87:3, 88:3, 90:8, 91:2, 92:3, 94:1, 95:1, 96:1). The formula set on its own
  line in footnote 1 of p. 70 (PDF 84) is an inline `m` with a comment, as ch2 does, since a
  footnote holds no display.

## Structure decisions (for the reviewer)

- Italic statements set as paragraphs of their own became `theorem`s: PDF 84 (accroissements
  finis analogue, with its display), 87, 89-90 (Scheeffer), 93, and the two propositions on
  PDF 94. The first of the two on PDF 94 begins after the colon on the same line as
  "voici les deux propositions que j'avais en vue :"; it was made a theorem like the second,
  which is a paragraph of its own (comment in the source).
- Italic statements inside running sentences are `<em>` (PDF 78, 79, 83, 85, 86, 88, 95, 97).
- PDF 96: "Pour qu'une fonction intégrable soit une fonction dérivée, il faut et il suffit ..."
  is set in **roman** as a paragraph of its own after "l'énoncé suivant :". It is kept as a
  plain paragraph, not a theorem, since the original does not set it as a statement.
  Reviewer: change to a theorem if the book's rule should cover it.
- The labelled problems A, B, C, A', B', C' (PDF 88) and D, D' (PDF 89) are narrow `dl`s
  inside the paragraphs that introduce them, each item titled with its label and with an
  `xml:id` (`ch5-problem-A`, ..., `ch5-problem-C-prime`, `ch5-problem-D-prime`). Every
  citation of a problem ("problème C'", "problèmes B' et C'", "questions B et B'",
  "problème C") is an `xref text="title"`. The labels are written with an ASCII apostrophe
  (A', B', ...).
- Equation (1) (PDF 90) is `number="yes"` (5.1 in the build), `ch5-eq-1`; "l'égalité (1)"
  on PDF 91 is an `xref` to it, so it prints the book's number.
- Figures have an empty `caption` (the original prints only "Fig. 2.", "Fig. 3.") and a
  French `description`. "(fig. 2)" and "(fig. 3)" in the text are `xref`s with the printed
  words as custom text.
- Footnote 2 of p. 65, footnote 1 of p. 70 and footnote 1 of p. 72 are set as several
  paragraphs in the original; each is made one `fn`, since `fn` holds no `p`.
- Footnote 3 of p. 66 runs onto p. 67; it is one `fn`.
- The footnote mark (1) of p. 65 is printed inside the display of Riemann's function; the
  note hangs just after the display.

## Cross-references

- PDF 83, "à la page 65": `xref` to `ch5-p-riemann-derivees` (the paragraph on p. 65 where
  the right and left limits of the difference quotient of Riemann's integral are found).
- PDF 90, "page 74": `xref` to `ch5-p-inegalite-milieu` (the paragraph with the inequality
  on p. 74).
- PDF 92, "page 63": `xref` to `ch4-p-chaine-intervalles`.
- PDF 92 and 93, "page 55" (the function ξ(x)): `xref` to `ch4-p-fonction-xi`.
- PDF 79, footnote "Voir p. 15": into ch2, kept as printed with
  `<!-- XREF: page 15 (PDF 29), ... ch2-section-proprietes-fonctions -->` (the paragraph
  defining (x) has no id).
- PDF 92 and 97, "page 13": into ch1 (PDF 27), kept as printed with an XREF comment (ch1
  is not yet transcribed).
- PDF 87, "au Chapitre VII": `xref` to `ch7`; PDF 89, "au Chapitre I": `xref` to `ch1`.
- PDF 95, "à la fin du Paragraphe précédent": `xref` to `ch5-section-fonctions-determinees`
  with the printed words.
- **PDF 95, "indiquée page 96"** (confirmed on a 600 dpi zoom): p. 96 is in Chapter VI and
  says nothing of this; the generalization of the integral to functions that become infinite
  is on p. 66 (PDF 80). The printed words "page 96" are kept, and the link leads to
  `ch5-p-generalisation` (p. 66). **Reviewer: confirm this target.**

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. (L'intégrale indéfinie) | 5.1 | ch5-section-integrale-indefinie |
| II. (Les nombres dérivés) | 5.2 | ch5-section-nombres-derives |
| III. (Fonctions déterminées par un de leurs nombres dérivés) | 5.3 | ch5-section-fonctions-determinees |
| IV. (Recherche de la fonction dont un nombre dérivé est connu) | 5.4 | ch5-section-recherche-fonction |
| V. (L'intégration riemannienne considérée comme l'opération inverse de la dérivation) | 5.5 | ch5-section-integration-riemannienne |

Within this entry, "Paragraphe précédent" (PDF 95) is the only reference to one of them.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 81, footnote 1 of p. 67: "les défi-tions du texte": the syllable "ni" is missing across
  the line break (zoom). Kept as "défitions".
- PDF 83: "le nombre dérivé inférieur de f(x) à gauche", where the sense is the derivate of
  the integral, not of f(x).
- PDF 84, footnote 1 of p. 70: "f(b) − f(a) = f'(ξ) b − a", with no parentheses round b − a.
- PDF 88: the inequality ends "≦ Λ_d[f₁(x) − f₁(x)]", with f₁ twice (900 dpi); the sense
  needs f₁ − f₂.
- PDF 95: "page 96" (see Cross-references).
- PDF 95: the integrand of both integrals is "Λ_d f(x)", while the paragraph before has
  Λ_d F(x) = f(x); the following sentence uses f for the function. Kept.
- PDF 96: "peu problable".
- PDF 82: "pour qu'on en conclut" (grammar as printed).

## Faint or broken marks (sensible reading kept, with a comment in the source)

- PDF 81: in r[f(x), x₀, x₀ + h] the separator after f(x) is small and could be a period;
  read as a comma. The same small mark appears in r[f(x), a, b] on PDF 85 (twice) and in
  r[f(x), α, β] on PDF 85; all are written with commas.
- PDF 81, footnote 3 (continuation): "Wiener Berichte. Bd. CVII": the mark after "Berichte"
  reads as a period where the other references have a comma. Kept as a period.
- PDF 82: "λ_d. Λ_d;" in the list of the four derivates: the mark after λ_d reads as a
  period; written as a comma.
- PDF 86: the second i of "inférieure" is broken (OCR "infér'eure").

## Glyph judgments

- ξA, ηA (PDF 82): Greek ξ and η, the limit lines of XA and YA.
- δ (PDF 87, 91-93): the curled δ of this typeface, written `\delta` (as ch4).
- The interval endpoints α, β (PDF 80, 83, 85, 86, 87, 92, 94) are Greek (fish tail);
  a, b of (a, b) are Latin. On PDF 90, "entre a et b qui annule φ_c": the a was checked at
  900 dpi and is Latin.
- Subscripts x_{α₂}, x_{α₃} (PDF 91) are Greek α.
- φ (PDF 90-94) is the open φ of the typeface, written `\varphi`.
- Upright capitals F, K, H, L, M, E, Z, and the points A, B, P, Q, X, Y, are ordinary math
  letters. The curve C is a math letter C.
- The upper and lower indefinite integrals (PDF 80) are printed with a bar over the whole of
  "F(x)" and under the whole of "F(x)"; written `\overline{F}(x)`, `\underline{F}(x)`, with
  the integrals in the conventions' Darboux form. The integrals on PDF 95 likewise.
- Σ at text size (εΣh, εΣ 1/2ⁿ, PDF 92-93) is `\Sigma`; the large signs (Σ(nx)/n², PDF 79,
  83; ∫Σ cos ℒ|x − a_p|/p² dx, PDF 79) are `\sum`.
- "lim" with "h = o" under it (PDF 96): the o is the old-style zero, written `\lim_{h=0}`.
- Strict < in the Lipschitz condition |r[f(x), α, β]| < M (600 dpi, PDF 87).
- The ellipsis "x₁, x₂, ...." (PDF 92) is `\dots` followed by the period.

## Conventions to add

- Labelled problems (A, B, C, A', ...) cited by label: a narrow `dl` with titled items, cited
  with `xref text="title"`; primes as ASCII apostrophes in the titles.
- Bars over or under a whole function letter with its argument (F(x) for the indefinite
  integrals par excès/par défaut): `\overline{F}(x)`, `\underline{F}(x)`.
- A figure printed with only its label ("Fig. 2."): an empty `caption`.

## Not settled

Nothing unreadable. Points for a reviewer: the target of "page 96" (PDF 95), and whether the
roman statement on PDF 96 should be a theorem.
