# Manifest: ch1, Chapitre I. L'intégrale avant Riemann

Printed pages 1-14, PDF 15-28 (PDF = printed + 14). Root element `chapter`, `xml:id="ch1"`.

## 1. Front matter

None in the entry. p. 1 (PDF 15) prints the book's title ("Leçons sur l'intégration et la
recherche des fonctions primitives.") above the chapter heading, then "CHAPITRE I." and
"L'INTÉGRALE AVANT RIEMANN." in spaced small capitals. The book title is the book's, not the
chapter's: it is left out, with a comment.

## 2. Divisions

| printed | page | PreTeXt | xml:id |
|---|---|---|---|
| 1. — L'intégration des fonctions continues. (printed "1.", for I.) | 1 (PDF 15) | section 1.1 | `ch1-section-fonctions-continues` |
| II. — L'intégration des fonctions discontinues. | 7 (PDF 21) | section 1.2 | `ch1-section-fonctions-discontinues` |

The chapter ends on p. 14 (PDF 28), four italic lines; ch2 begins on p. 15 (PDF 29).

## 3. Numbered and unnumbered items

| item | page | class | xml:id |
|---|---|---|---|
| Fig. 1 (label only, no caption) | 2 (PDF 16) | figure | `ch1-figure-1` |
| display (1) F(β) − F(α) = ∫ | 7 (PDF 21) | `md number="yes"` (1.1) | `ch1-eq-1` |
| display (1) restated, ∫ = F(β) − F(α) | 10 (PDF 24) | `md`, hand tag `\tag{1.1}` | `ch1-eq-1-bis` |
| Definition (italic, no heading) "Une fonction f(x) a une intégrale ..." | 10 (PDF 24) | `definition` | `ch1-definition-integrale` |
| Series f(x) = sin 1/(x − x₁) + ... with footnote mark (²) — not a number | 12 (PDF 26) | `md` unnumbered | — |

Displays per page, numbered ones included: p. 5: 3 (the continuity inequality, a₀ = a, ...,
and S = ...); p. 6: 4; p. 7: 2; p. 9: 2; p. 10: 3; p. 12: 1. 15 in all.

Footnotes (numbering restarts on each page): p. 2 (1); p. 3 (1); p. 4 (1, 2); p. 5 (1);
p. 6 (1, 2); p. 7 (1, 2); p. 8 (1, 2); p. 9 (1, 2); p. 11 (1, 2); p. 12 (1, 2 — runs onto
p. 13); p. 13 (1, 2). Ids: `ch1-fn-pN-K`.

Targets cited from other entries: footnote 2 of p. 4 (`ch1-fn-p4-2`, cited by ch2), footnote
1 of p. 9 (`ch1-fn-p9-1`, cited by ch2), Fig. 1 p. 2 (`ch1-figure-1`, cited by ch3), the
function φ(x) of p. 13 (`ch1-p-fonction-phi`, cited twice by ch5).

## 4. Numbering

Book: chapter-prefixed numbering, display (1) becomes (1.1).

## 5. Macros and notation

No macros needed. Conventions: ≦ `\leqq`, ≧ `\geqq`, ε `\varepsilon`, α vs a by shape, old-style
zero written 0, upright capitals (F, S, K, L, E, X) as plain math letters. φ is the open form
`\varphi`. η(ε) on p. 5.

## 6. Bibliography

None; citations in footnotes (Goursat, Humbert, Picard, Borel) with `pubtitle`.

## 7. Figures

Fig. 1 (PDF 16): curve Γ, y = f(x), axes O x, O y, points A, B, C, abscissas a, b, c, strip
δᵢ with heights lᵢ, Lᵢ. Cropped `./scan crop 16 105 242 175 145 1` → `assets/ch1-figure-1`.

## 8. Render risks

None special.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original

- Section heading "1." for "I." (PDF 15), kept in the Original comment.
- "maximum de a_{i−1} − a_i" (PDF 20): printed in that order (negative). Kept.
- "S(X) + K = K + ∫_a^X ..." (PDF 21): printed so. Kept.

## 11. Judgments

See notes.md.
