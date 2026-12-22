# Notes: ch1, Chapitre I. L'intégrale avant Riemann

PDF 15-28, printed pp. 1-14. Skill pdf-to-pretext 21ef988.

## What was done

- Pass 1: read the OCR text of PDF 15-28 and every page image; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch1.ptx`. Prose from the OCR checked against 300-dpi zooms of
  every paragraph and footnote; all mathematics from zooms (400-600 dpi for the limit on
  PDF 24, the series on PDF 26, the superscripts of E on PDF 26, the radical on PDF 22).
- Fig. 1 cropped with `./scan crop 16 105 242 175 145 1` (assets/ch1-figure-1.pdf/.svg); the
  crop box was read from a zoom of PDF 16 (pixels 220-580 × 505-805). Not redrawn. The crop
  itself was not viewed after cropping: a reviewer should check its edges.
- Pass 3: `./scan validate` is clean, every reference has its target.

Displays, counted page by page against the scan: p. 5 (PDF 19) 3, p. 6 (PDF 20) 4, p. 7
(PDF 21) 2, p. 9 (PDF 23) 2, p. 10 (PDF 24) 3, p. 12 (PDF 26) 1; 15 in all, 15 in the file.
Footnotes: 19, all present, with ids `ch1-fn-pN-K`.

## The catalog's page range

`source/main.ptx` (comment before the include) and the old placeholder said "printed pages
1-7". The chapter runs to p. 14 (PDF 28), as `job.yml` and the survey say; I was not allowed
to change the comment in main.ptx, which a later job should correct to "1-14".

## Judgments for the reviewer

1. **Book title on p. 1** (PDF 15): left out, with a comment; it is the book's title repeated.
2. **Section "1."** (PDF 15): the heading prints "1." for "I."; PreTeXt numbers the sections
   1.1 and 1.2; the printed label is in the Original comment.
3. **Equation (1) printed twice** (PDF 21 and PDF 24). The first is `number="yes"`
   (`ch1-eq-1`, shown 1.1). The second, inside the definition, restates the same equation
   with its sides exchanged and the same label (1); PreTeXt cannot repeat a number, so it is
   hand-tagged `\tag{1.1}` (`ch1-eq-1-bis`), the number the book's own numbering gives to (1).
   Every "(1)" in the text (PDF 22, 25, 26, 27, 28) is an `xref` to `ch1-eq-1`.
4. **Footnote marks after displays**: the "(²)" after the limit display on PDF 23 and after
   the series on PDF 26 are footnote marks (superscript figures in parentheses, as in the
   text), not equation numbers. The notes hang just after the display, with a comment.
5. **The italic definition on PDF 24** ("Une fonction f(x) a une intégrale ...") is set as
   its own italic paragraph with no heading: marked up as a `definition`
   (`ch1-definition-integrale`), per the standing rule. PreTeXt adds the heading.
6. **Italic statements inside sentences** (Cauchy's definitions of function, PDF 18, of
   continuity, PDF 18-19, of the integral, PDF 23; the conclusion on PDF 27-28; the problem
   "Trouver les fonctions F(x) ...", PDF 15) are `em` in the paragraph, as ch2 did for the
   similar statement of Riemann's definition. Each begins mid-sentence ("Pour Cauchy ...",
   "on voit que, ..."), except the problem on PDF 15, which stands as its own italic
   paragraph after a colon; it is a statement of a problem, not a theorem or definition, and
   was left as an italic paragraph. A reviewer may prefer a block for it.
7. **Fig. 1** (PDF 16) is printed in the middle of the sentence "représentant la fonction /
   donnée f(x)"; the figure follows the paragraph. Empty `caption`, as ch5 did (the page
   prints only "Fig. 1.").
8. **Radical in footnote 1 of p. 8** (PDF 22): the bar covers only x, with the ² outside.
   √x squared over x would not be −1 for x negative, so it is read as √(x²), like the
   +√x² printed with a full bar on PDF 18, 19 and 22. Comment in the source.
9. **Footnotes of two paragraphs** (footnote 1 of p. 4, PDF 18; footnote 2 of p. 12, running
   onto p. 13, PDF 26-27) are joined into one, since `fn` holds no `p`.
10. **"A l'époque"** (PDF 15) and **"A cause"** (footnote 2, PDF 21): capital A without its
    accent, kept.
11. **Upright capitals** F, S, K, L, X, E, Γ and the letter e of the set of discontinuities
    are plain math letters (French typography). φ is the open form, `\varphi`; η(ε) on PDF 19.
12. **α / a**: lower limits α (PDF 21, 24, 26), the interval (α, β) (PDF 22, 24), the
    exponent of E^α and the subscripts δ_{α₁}, Δ_{α₁} (PDF 27) are α by the fish-tail shape
    of the conventions; the limits a, b and the point a are Latin a.
13. **Superscript of E in footnote 1 of p. 12** (PDF 26): read as n (E^n), like E^n in the
    text above it; zoomed at 600 dpi.
14. **"2e Partie"** (footnote, PDF 16): the superscript e is written "2e", as other entries do.

## What looks wrong in the original (kept as printed)

- PDF 15: section heading "1." for "I." (kept in the Original comment).
- PDF 20: "maximum de a_{i−1} − a_i" (the difference is negative as printed; one expects
  a_i − a_{i−1}). Kept, with a comment.

## References

- Into the entry from other entries: ch2 cites footnote 2 of p. 4 (`ch1-fn-p4-2`) and
  footnote 1 of p. 9 (`ch1-fn-p9-1`); ch3 cites Fig. 1, p. 2 (`ch1-figure-1`); ch5 cites
  "page 13" twice for φ(x) (`ch1-p-fonction-phi`). Those entries now hold XREF comments
  that can become `xref`s to these ids.
- Inside the entry: "les deux Ouvrages cités page 2" (footnote 1 of p. 6, PDF 20) is an
  `xref` to `ch1-fn-p2-1` with the text "page 2"; "fig. 1" (PDF 16) to `ch1-figure-1`.
- To other entries: "la Note placée à la fin du Volume" (PDF 25) and "voir la Note"
  (PDF 27) are `xref`s to `note`.

## Renumbered divisions

- "1." (for I.) L'intégration des fonctions continues → section 1.1,
  `ch1-section-fonctions-continues`.
- "II." L'intégration des fonctions discontinues → section 1.2,
  `ch1-section-fonctions-discontinues`.

## Conventions to add

- A display printed again with an earlier label (the "(1)" of PDF 24): hand-tag it with the
  number PreTeXt gives the first (`\tag{1.1}`), and point every reference to the first.
- A footnote mark printed after a display, inside it: the `fn` follows the `md`, with a
  comment (as ch2 already did).
