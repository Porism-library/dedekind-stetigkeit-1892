# Notes: preface (Vorwort), PDF 13-15

## What was done
- Pass 1: read the three page images and `./scan pagetext 13 15`; manifest written.
- Pass 2: the text checked line by line against 300-dpi zooms of every line of the three pages
  (zooms p13a-b, p14a-d, p15a-b). The whole Vorwort is one printed paragraph (no indented line
  after the first), so it is one `p`, with page comments where pages 2 and 3 begin.
- Pass 3: `./scan validate` clean; every reference has its target.

## OCR corrections (Fraktur misreadings; the page is right)
- "Saßes/Saß/Säße/stüßen/nüßlich/Nußen/auseinandergeseßt" are tz-ligature words: Satzes, Satz,
  Sätze, stützen, nützlich, Nutzen, auseinandergesetzt (PDF 13-15).
- "Ariom" is "Axiom" (Fraktur x), PDF 15. "folches" is "solches", "fich" is "sich", "jo" is "so",
  "3. B." is "z. B.", "(Clementen" is "Elementen", "entde>en" is "entdecken", "ersten3" is "erstens".

## Judgments for the reviewer
- **Title** (PDF 13): the page prints no "Vorwort" heading, only the book's title "Stetigkeit und
  irrationale Zahlen." over a rule. Title kept as "Vorwort" (contents, PDF 11; survey); the repeated
  book title is listed in `left-out.yml`. A reviewer might prefer to keep it in the entry.
- **Hyphenation**: line-end Fraktur double hyphens are joined into the word, since the continuation is
  lowercase: Unterrichte (PDF 13), Infinitesimalanalysis (PDF 13/14 and PDF 14; ch7 writes the
  different, capitalised compound "Infinitesimal-Analysis", which this text does not print),
  Differentialrechnung, Beweise, Geometrie, November (PDF 14), hervorzuheben, Zahlgrößen (PDF 15).
- **Letter-spaced names** (Durège, E. Heine, Crelle's, G. Cantor, Clebsch, Neumann; PDF 14-15) are
  left plain, as ch1 treats the spaced name of Dirichlet: typography for names in this typeface.
- **Citations**: the two article titles, printed in „ ... “, are `<articletitle>` (PreTeXt supplies the
  quotation marks); the journals are `<pubtitle>Crelle's Journal</pubtitle>, Bd. 74` (PDF 14) and
  `<pubtitle>Math. Annalen</pubtitle> von Clebsch und Neumann, Bd. 5` (PDF 15).
- **"§. 2 derselben"** (PDF 15) is a section of Cantor's paper, outside the book: plain text, no XREF.
- **"in §. 3"** (PDF 15) is `<xref ref="ch3" text="custom">§. 3</xref>`, a reference to the whole entry.
- **Terms**: none; the Vorwort defines no term ("eine wirkliche Definition von dem Wesen der
  Stetigkeit" only mentions one).

## Faint marks (kept at their sensible reading, with a comment)
- PDF 13: a speck on the line after "festen" (before "Grenzwerth"): not a full stop.
- PDF 14: a speck above the line after "oder" ("oder auch"), and a speck after "hinreichendes"
  (before "Fundament"): not marks.

## Left out
- PDF 13: the book's title repeated as a heading (left-out.yml). Page numbers 1-3 and the signature
  mark "1*" (PDF 15), as the rules ask.

## Looks wrong in the original
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- None needed. Possibly: letter-spaced personal names are typography (plain), as ch1 and this entry do.
