# Notes: Table des matières (entry `contents`, printed pp. 137-138, PDF 151-152)

## What was done

- Read the OCR (`./scan pagetext 151 152`), which is mostly garbage on the leaders and
  page numbers, and transcribed every line from the page images and 300-dpi zooms
  (`zoom/a.png` to `zoom/e.png`). Every page number was read on a zoom.
- Wrote `source/entries/contents.ptx`: one two-column `tabular` (entry, page), then
  "Fin de la table des matières." and the printer's colophon.
- `./scan validate`: clean, every reference has its target.
- No macros added, no figures, no displays (0 on each page, 0 in the file).

## Judgments for the reviewer

1. **Form.** A `tabular` with one row per line of the list. Leaders (dot rows) dropped;
   small capitals (Préface, Index, Chapitre, Note) set in ordinary case; chapter titles
   `<em>` (italic in the original); the bold of the section lines not kept (typography).
   Blank lines between groups became `bottom="minor"` rules. A bare `tabular` takes no
   `xml:id`, so the table has none.
2. **Links.** The page numbers of the Préface, of each chapter and of the Note are
   `<xref text="custom">` to those entries (`preface`, `ch1`-`ch7`, `note`), with the
   printed number as link text. The page numbers of sections are printed text with an
   `<!-- XREF: page N (PDF M), id -->` comment, as the job's rule for targets inside other
   entries asks; the ids of the sections of ch2-ch7 are named (they exist now), those of
   Ch. I and the Note are described, since those files have no section ids yet. A later
   pass could turn these into xrefs.
3. **Index line** (PDF 151): page "viii" left unlinked; the book has no entry for the
   one-page Index (PDF 14) — main.ptx only has a comment for it. Comment in place.
4. **Column head "Pages."** is printed on both pages; transcribed once, as the header
   row, with a comment at the page break (PDF 152).
5. **Roman page numbers** "v", "viii" are printed in small capitals; written lowercase.
6. **Colophon** (PDF 152, foot of page, under a rule): "34043 Paris. — Imprimerie
   GAUTHIER-VILLARS, quai des Grands-Augustins, 55." It is on this entry's page and is
   printed text (not a running head, page number or signature mark), so it is kept as a
   last paragraph, with the capitals of GAUTHIER-VILLARS in ordinary case. The reviewer may
   prefer to drop it. The stray "O" below it on PDF 152 is a library mark/blemish, left out.
7. **Placement.** The original prints the table at the end of the book; main.ptx puts the
   entry in the frontmatter (as laid out before this job). Not changed.

## Looks wrong in the original (kept as printed, both confirmed on zooms)

- PDF 151: Ch. II § II "Conditions d'intégrabilité" — page 22; the section heading is on
  p. 23 (PDF 37). Comment in place.
- PDF 151: Ch. VI titled "L'intégration définie à l'aide des fonctions primitives"; the
  chapter heading (p. 85) and the Index have "L'intégrale définie". Comment in place.

## Renumbered divisions

None.

## Conventions to add

- Table des matières: a `tabular` (entry, page), chapter/entry page numbers as
  `xref text="custom"` to the entry, section page numbers as text with XREF comments;
  small capitals in ordinary case; leaders dropped.
