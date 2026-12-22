# Notes: Préface (PDF 11-13, printed [v]-vii)

## What was done
- I read job.yml, the conventions, the survey entry, SKILL.md, scans.md and pitfalls.md.
- Pass 1: I looked at the three page images and wrote manifest.md. The entry is all prose:
  8 paragraphs, one italic word, four book titles, and a dated signature. It has no
  mathematics, displays, footnotes or figures (display count: 0 on each page).
- Pass 2: the prose comes from `./scan pagetext 11 13`, read against the page images,
  with zooms in `zoom/` (p11a, p12a, p13a-d). Page comments are at [v] (PDF 11), vi
  (PDF 12, in the middle of the paragraph "... posés depuis / longtemps") and vii (PDF 13,
  in the middle of "... d'autres connaissances / que celles ...").
- Pass 3: `./scan validate` is clean, and every reference has its target.
- The entry ends on PDF 13. PDF 14 (INDEX) is the next entry and is not touched.

## OCR corrections (the page shows the corrected form)
- PDF 11: "intérèt" → "intérêt" (zoom p11a).
- PDF 12: "paraÏtre" → "paraître"; "qu''elle", "qu''il" → "qu'elle", "qu'il"; "A ces" → "À ces"
  (zoom p12a shows the grave accent).
- PDF 13: "Lecons" → "Leçons"; "cependànt" → "cependant"; "m''ayant" → "m'ayant";
  "Hexer Lesesgue" → "Henri Lebesgue"; "vit" (folio) is "vii".
- Words hyphenated at line ends are joined (consa-crées, généralisa-tions, com-prendre,
  peu-vent, impor-tantes, fonc-tions, dévelop-pement, telle-ment, sup-pose, con-naître,
  précédem-ment). None of them is printed with a hyphen mid-line.

## Judgments for the reviewer
- **Signature** (PDF 13): set as an `attribution` with two `line`s, the date and the name.
  The original prints the date at the left in small type and the name at the right in
  small capitals. The small capitals are written in ordinary case: "Henri Lebesgue."
  The closing ornament is not transcribed.
- **Italics** (PDF 12): "<em>sommables</em>" is italic on the page. The comma after it
  looks italic too and is left outside the `em`.
- **Book titles** (PDF 13): the four italic titles are `pubtitle`. In
  "l'*Introduction* ...", the elided article "l'" is left outside the title. "d'une
  variable réelle" is part of the italic title, and so is "de l'École Polytechnique" in
  Jordan's title.
- **"Emile Borel"** (PDF 13, zoom p13c): no accent on the capital E, as printed (the same
  practice as "A" for "À" elsewhere in French printing of the time). Kept as printed.
- **French spacing**: following ch2, a colon has a no-break space before it (`&#xa0;:`,
  PDF 11 "élémentaire : mais", PDF 12 "importante : l'étude"). Semicolons are written with
  no space before them, though the print is uneven: some have a space ("réelle ;" on PDF 11,
  "long ;", "longueur ;", "originaux ;" on PDF 13) and some do not ("Leçons;" on PDF 11,
  "Facultés;" on PDF 13). This is a typographic choice, made the same way everywhere.
- **"1902-1903"** (PDF 11): printed with a hyphen, which I kept as a hyphen rather than an
  `ndash`.

## What looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
- The space before ";" in French prose: I dropped it everywhere, since the print is
  inconsistent. The space before ":" is a no-break space, as ch2 does.
- A preface's closing signature and date: `attribution` with one `line` each, small
  capitals in ordinary case.
