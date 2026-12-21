# Notes: ch4, Chapitre IV. Les fonctions à variation bornée (pp. 49-63, PDF 63-77)

## What was done

- Pass 1: read every page image (PDF 63-77) with the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch4.ptx`. The prose comes from the OCR, checked line by line
  against 286-300 dpi zooms of the whole text block on each page. The mathematics comes from
  zooms, at 450-600 dpi for doubtful signs and subscripts. Page comments are at each printed
  page start, and an `Original` comment comes before each section, theorem and footnote.
- Pass 3: `./scan validate`: clean, and every reference has its target.
- Display count per page checked against the file: 38 displays (63:2, 64:2, 65:3, 66:3,
  67:6, 69:3, 70:2, 71:1, 72:6, 73:1, 74:1, 75:3, 76:3, 77:2).

## Structure decisions (for the reviewer)

- Italic statements set as paragraphs of their own became `theorem`s (PDF 65, 73, 74, 77).
  Italic statements that are part of a running sentence (after "la réciproque :", "cette
  propriété :", etc.) are kept as `<em>`, as ch2 does. The italic sentence "Supposons
  maintenant que ... soit la dérivée d'une fonction σ(t)." (PDF 76-77) is a hypothesis that
  opens a roman paragraph, so it is `<em>`. Its conclusion, "La longueur de l'arc est
  l'accroissement de la fonction σ.", is set apart and became a theorem (PDF 77).
- PDF 73: the theorem's last words "longueur de la courbe" are roman inside the italic
  statement. They are `<em>`, which sets them upright in the italic statement in the PDF.
- PDF 74, footnote 1: the memoir title is an `articletitle` (it is italic in the original).
  "Acta mathematica" and "Cours d'Analyse" are `pubtitle`s.

## Cross-references

- PDF 65, "les opérations effectuées à la page 30": points into ch2. The text is kept as
  printed, with `<!-- XREF: ... ch2-section-proprietes-integrale -->`, which is where the
  operations (sums, products, roots ...) are listed on p. 30.
- PDF 71, "(voir p. 51)": an `xref` to `ch4-theorem-limite-variation` (the statement on
  p. 51 about limits of functions of total variation ≦ M), with the text "p. 51".

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. (Les fonctions à variation bornée) | 4.1 | ch4-section-fonctions-variation-bornee |
| II. (Les courbes rectifiables) | 4.2 | ch4-section-courbes-rectifiables |

(The same treatment as ch2/ch3's roman sections. No reference elsewhere to these sections was seen.)

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 67: "j'emploie une division a₁, x₁, ..., xₙ, x₀". The first point prints as a₁
  (600 dpi), but the next clause has "a, x₁, ..., xₙ". Probably a misprint for a.
- PDF 68: "la contribution de (α₁, β₁) dans U": the page prints an upright capital U
  (600 dpi). Elsewhere the argument has u (or V). Kept as U.
- PDF 69: the denominators of the u series are "Kπ − π/2", "2Kπ − π/2", "3Kπ − π/2" (600 dpi),
  and the numerators are 1, 2, 2. Kept as printed.
- PDF 73: the vertices are "a, α₁, α₂, ..., α_p, b" (Greek α, 600 dpi, compared with the
  italic a just before). The next sentence has "a, t₁, t₂, ..., t_p, b".
- PDF 75: "dont la longueur √(δx₀² + δy₀² + δz₀²) diffère de ε δt₀ au plus de la quantité
  δt₀√(x₀'² + y₀'² + z₀'²)". The two quantities seem swapped for the sense. Kept as printed.

## Faint or broken marks (sensible reading kept, with a comment in the source)

- PDF 68: "(α; β)": the separator looks like a semicolon, but is read as a comma.
- PDF 69: "Σ[f(xᵢ) − f(xᵢ₋₁)]." The mark after the bracket is read as a comma.
- PDF 72: in s(x₀) = f(x₀ + 0) − f(x₀ − 0) the minus sign is faint.
- PDF 74, footnote 3: the o of "courbe" is broken (the OCR read "cuurbe").
- PDF 77: the relation in "ε δt_α ≧ |δσ(t_α) − ...|" is faint. It is read as ≧ (the angle
  opens to the left, with a double bar). **Reviewer: please confirm on the zoom**, since ≦/≧
  changes the sense (the sense requires ≧).
- PDF 77, footnote: the subscript of the first "(t_α, t_{α+1})" in "on déterminera" is faint,
  and is read as α.

## Glyph judgments

- δ (PDF 74-77: δ_x, δ, δx₀, δt₀, δσ): this typeface prints δ with a curled top, like ∂. It
  is written `\delta`, since these are projections and increments, not partial derivatives.
- K (PDF 69-70) is an upright capital in the print, and is written K.
- The total oscillation O (PDF 64) is upright in the print, and is written O.
- Σ: the text-size Σ of the print (Σλω_i, Σ|f(x_i) − ...|, ΣA, Σ(t₂ − t₁)...) is `\Sigma`.
  The large signs, with limits under them (φ(x), PDF 72) or set large (2∑ 1/(Kπ)^{3/2},
  PDF 70), are `\sum`.
- The sum ε Σ(t_{α+1} − t_α) etc.: the α subscripts are Greek (fish-tail shape, compared with
  a on the same page).
- The display on PDF 76 has a bar under the first integral and a bar over the second (the
  bars run across the integrand). It is written in the conventions' Darboux form,
  `\underline{\int_a^b}`, `\overline{\int_a^b}`.

## Conventions to add

- δ printed with a curled top (like ∂): write `\delta` (PDF 74-77).
- A Σ printed at text size: `\Sigma`. A large summation sign: `\sum`.
- K (an upright capital, as in "Kπ"): `K`.

## Not settled

Nothing unreadable. The one mark whose reading changes the mathematics is the faint ≧ on
PDF 77 (above).
