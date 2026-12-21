# Notes: Chapter VI (ch6), L'intégrale définie à l'aide des fonctions primitives

Printed pp. 85-97, PDF 99-111. Skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read every page image (PDF 99-111) beside the OCR text. Wrote `manifest.md`.
- Pass 2: wrote `source/entries/ch6.ptx`. Prose comes from the OCR, checked against the
  images. Mathematics comes from zooms (300-600 dpi). PDF 104's text layer is sideways
  garbage (survey), so that page was read from the image alone.
- Pass 3: `./scan validate` is clean, and every reference has a target.

Contents: 3 sections, 6 unnumbered theorems, 1 definition, 18 displays and 16 footnotes.
There are no figures.

Displays per page, counted against the scan: PDF 99: 1 (two lines); 100: 3 (two are of two
lines); 101: 2; 102: 2 (Φ of two lines); 103: 0; 104: 4; 105: 1; 106: 0; 107: 3; 108: 1;
109: 1; 110-111: 0.

## Renumbered divisions

None. Sections I, II, III become 6.1, 6.2, 6.3, which is PreTeXt's own book numbering:
- I. → 6.1 `ch6-section-recherche-directe`
- II. → 6.2 `ch6-section-proprietes-derivees`
- III. → 6.3 `ch6-section-integrale-deduite`

## Conventions to add

- **Script F** (𝓕, the primitive in the proofs on PDF 100, 101, 107, 109): a script capital
  with flourishes. Written `\mathcal{F}`, following `\mathcal{L}` for the script L.
- **Λ as an operator**: in r[F(x), x, x+h] = ΛF(x) (PDF 100, 103), the operator is an upright
  Λ with no base bar. It is not Δ (checked at 600 dpi, PDF 103). Written `\Lambda`.
- **Duhamel's integral** I_a^b (PDF 107, 109) is a roman capital I with limits, not an
  integral sign (600 dpi). Written `\mathrm{I}_a^b`.
- **≧** (PDF 109, "f ≧ s_n"): `\geqq`, as the existing rule says.
- **Titles of memoirs** (Darboux, *Sur les fonctions discontinues*; Lebesgue, *Sur
  l'approximation des fonctions*, *Sur les séries trigonométriques*) are set in italics.
  Following ch5's use for Baire's thesis, they are `<pubtitle>` and not `<articletitle>`. The
  book should pick one.
- French colon: `&#xa0;:`, as in ch5. In the footnote on PDF 102, "Weierstrass: toute" is
  printed with no space before the colon, and it is kept that way.

## Judgments for the reviewer

- **Theorem blocks** (standing rule): these italic statements are `theorem`s, and PreTeXt
  adds a heading the original does not print.
  - PDF 99: the theorem on uniformly convergent series. Its second italic paragraph, "Sa
    fonction primitive ...", is the second `p` of the statement.
  - PDF 100: "Lorsqu'une fonction dérivée ...".
  - PDF 101: "si des fonctions dérivées f_n ...". It begins with a lower-case letter after
    "Nous pouvons dire aussi :".
  - PDF 103: Darboux's theorem. The proof runs on in the same paragraph in the original and
    is a plain paragraph here.
  - PDF 105: "Deux fonctions dérivées ne peuvent se traverser ...".
  - PDF 109-110: "Lorsque des fonctions intégrables f_n ...".

  Italic statements that are part of a running sentence stay as `em`:
  - PDF 102: "toute fonction continue est une fonction dérivée".
  - PDF 106: "Une dérivée ne peut pas être discontinue en tout point,".
  - PDF 107: Duhamel and Serret's definition, after "Pour ces auteurs".
- **Definition** (PDF 108): "Une fonction bornée f(x) est dite sommable ..." is a
  `definition`, with "sommable" (roman in the italic) as its `term`.
- **Page references inside the entry** are `xref`s with the printed words:
  - "page 85" → `ch6-theorem-series-uniformes`.
  - First "page 86" → `ch6-theorem-series-positives`. "De celle de la page 86" names a
    proposition.
  - The later "page 86" ×2 → `ch6-p-demonstration-series`. They refer to the proof:
    "calquerons la démonstration", "les notations de cette page 86".
  - "page 87" → `ch6-p-raisonnement`.
  - "page 90" → `ch6-p-fonction-phi`.
  - "page 94" → `ch6-definition-sommable`.
- **References to other entries** are printed words with an XREF comment:
  - p. 82 and p. 83: ch5.
  - p. 79: ch5, Baire's thesis.
  - p. 78: ch5.
  - p. 43: ch3, groupe intégrable.
  - p. 63: ch4.
  - p. 109: ch7.
- **f(x. α)** (PDF 101): the separator prints as a period at 600 dpi. It is read as a comma,
  as in "f(x, α)" in the text around it. A comment marks it.
- **Radical in footnote 3, p. 96** (PDF 110): the sign has no overline, but it is as tall as
  the bracketed term, and the text says "ce radical". It is read as covering
  1 + (x² sin 1/x)'. A comment marks it.
- **Footnotes of several paragraphs** are merged into one, since `fn` holds no `p`:
  footnote 2, p. 94 (PDF 108); footnote 2, p. 96 and footnote 3, p. 96 (PDF 110).
- **Footnote 3 of p. 89** runs on to p. 90. A comment marks the page turn inside the footnote.

## Faint marks (kept at the sensible reading, with a comment)

- PDF 99: a speck after "fonction dérivée." in the theorem is not punctuation.
- PDF 100: a speck under the minus sign in ε(b − a).
- PDF 107, 108: the commas after (a+b)/2 and after x² sin 1/x² print as raised dots.
- PDF 107: the first absolute-value bar of |r[F(x), x₀, x₀ + h]| is broken.
- PDF 102 footnote: a speck between "approximation" and "des". It is ignored.

## What looks wrong in the original (kept as printed)

- PDF 100, end of p. 86: there is no period after "au plus égale à 𝓕(x)", and p. 87 begins
  a new paragraph.
- PDF 100: "qui s'annule par x = a" ("pour" is used elsewhere in the sentence).
- PDF 105: "pour lesquelles f(x) est différent de A". The argument is about f′(x). At
  600 dpi no prime is printed.
- PDF 107: "donc F₁(x) a une dérivée nulle". The function is F everywhere else, and the
  subscript 1 is clearly printed.

## Could not settle

Nothing unreadable.
