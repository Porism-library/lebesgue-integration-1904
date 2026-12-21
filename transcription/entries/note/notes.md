# Notes: Note. Sur les ensembles de nombres (entry `note`)

Printed pp. 130-136, PDF 144-150, in `source/entries/note.ptx` (root `appendix`, `xml:id="note"`).

## What was done

- Pass 1: read every page image (PDF 144-150) beside the OCR text (`./scan pagetext`);
  manifest in `manifest.md`.
- Pass 2: prose from the OCR, checked against zooms of every paragraph and every footnote
  (zooms in `zoom/`); all mathematics read from the zooms, relation signs and doubtful marks
  at 600 dpi. Entry runs from the heading "NOTE. / SUR LES ENSEMBLES DE NOMBRES." to "FIN."
  (the Table des matières follows on PDF 151).
- Pass 3: `./scan validate` is clean; every reference has its target.
- Counts: 3 sections, 8 propositions, 1 display (PDF 145; the only display in the entry,
  counted page by page), 10 footnotes, 1 page comment per printed page (130-136).
- No macros added; no figures.

## Structure and judgments for the reviewer

- **Propositions I-VIII** are `proposition` blocks with the bare numeral as `title`. The text
  calls them "proposition" (II, PDF 146), "propriété" (V, PDF 149) and "théorème" (VII, VIII,
  footnote PDF 150); "proposition" was chosen for all eight. The argument after each is plain
  paragraphs (no "Démonstration" is printed), so no `proof`.
- **Statement extents.** Each statement is the italic run after the numeral. IV, V and VI
  are followed by " — " and the proof in roman in the same paragraph; the dash is left out
  with the run-in head (PDF 148, 149). I (PDF 144) is a sentence that runs on in roman:
  "... E¹ *existe,* c'est le principe de Balzano-Weierstrass." The statement ends at
  "existe," (comma kept in the statement) and the following paragraph begins with
  "c'est le principe". The parenthesis "(c'est-à-dire comprenant une infinité de points)" is
  roman inside the italic statement of I; PreTeXt sets the whole statement italic (comment in
  the source).
- **Paragraph across p. 131/132** (PDF 145-146): the first line of p. 132, "Lorsqu'un dérivé
  contient...", is not indented, so it is kept in the paragraph that ends p. 131.
- **Footnotes of several paragraphs** joined into one `fn`: p. 133 fn 2 (three paragraphs,
  PDF 147) and p. 136 fn 1 (two paragraphs, PDF 150).
- **"Chapitre I"** (twice, PDF 144) is an `xref` to `ch1` with the printed words; the first
  reads "à la fin du Chapitre I", i.e. the end of that chapter, but no finer target was
  chosen.
- **"FIN."** (PDF 150) is kept as a last paragraph of section III.
- The survey says the Note is set in smaller type; that is not marked (comment at the top of
  the file).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| Note, § I. — Les ensembles dérivés | section 1 of the appendix | `note-section-ensembles-derives` |
| Note, § II. — Les nombres transfinis | section 2 of the appendix | `note-section-nombres-transfinis` |
| Note, § III. — Les ensembles réductibles et les ensembles parfaits | section 3 of the appendix | `note-section-ensembles-reductibles-parfaits` |

The Table des matières (`contents.ptx`) has `XREF` comments for these three sections; these
are their ids. Proposition ids: `note-proposition-I` ... `note-proposition-VIII`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 144: "Balzano-Weierstrass" (for Bolzano).
- PDF 146: "En opérant ainsi. on fait correspondre": a period before a lowercase word
  (600 dpi).
- PDF 146: "la correspondance peut être établie entre les premiers dérivés entre A¹, A², ...
  et B₁, B₂, ....": "entre" twice; B with subscripts where A and all other derived sets have
  superscripts.
- PDF 148, footnote 2: "ne peut correspondre a un nombre" (a without grave accent).
- PDF 148, footnote 1: "les ensembles A^α" with a superscript, where the text writes A_α.
- PDF 148: "nous poserons A_α = A(a, b, c, ...)" as printed (letters a, b, c, not A_a, ...).
- PDF 149: E₁ (subscript 1) four times in the paragraph on reducible sets, where elsewhere
  the derived set is E¹. Kept as printed.
- PDF 150: "iutervalle" (turned n).
- PDF 147: "dans l'application P un A^α" (no "sur" before P): kept.

## Faint or broken marks (kept at their sensible reading, commented in the source)

- PDF 144: closing parenthesis after "infinité de points" faint.
- PDF 145: subscript of the first e in the display A₁ = A(e₁, e₂, ...) broken; read 1.
- PDF 147: "correspon_dre" with a broken d; read "correspondre".
- PDF 147 fn 2: "transfinis, on lira": a comma (600 dpi).
- PDF 148 and 150: stray vertical marks before "ils" and before "non": not transcribed.
- PDF 149: denominator of ½ (extremities of δ₁) broken; read 2.
- PDF 150: "les b_i": the i of the subscript has no dot; read i.

## Glyphs settled

- PDF 148, proposition V: "(α > 1)" is a bare strict > (600 dpi).
- PDF 149: "β < α" strict <.
- PDF 150: the chain a < a₁ < a₂ ... < M < ... < b₂ < b₁ < b: all strict < (600 dpi); no
  sign between a₂ and the dots, as printed.
- δ is the typeface's curled δ (as in ch4), written `\delta`. γ in E^γ (PDF 146) and the
  limit point γ (PDF 149) has the open Y-like shape of γ.
- Script E (PDF 145): `\mathcal{E}_i`.

## Conventions to add

- Ordinal suffix on a symbol ("ω^{ième}", "α^{ième}"): `\omega^{\text{ième}}`, as other
  entries already write `^{\text{ième}}`.
- Run-in proposition numbered in roman with the statement in italics: `proposition` with the
  bare numeral as `title`; the " — " after the statement dropped with the run-in head.
