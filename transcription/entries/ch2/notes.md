# Notes: ch2 (§. 2. Vergleichung der rationalen Zahlen mit den Puncten einer geraden Linie)

## What was done
- Read PDF 19-21 (page images and `./scan pagetext`), zoomed every paragraph of the entry
  (zooms in `zoom/`: p19a, p20a-d, p21a) and transcribed from the zooms.
- The entry runs from the heading "§. 2." (lower half of PDF 19) to "des jetzigen." (top of
  PDF 21). The text above the heading on PDF 19 is the end of §. 1 (ch1), and the text
  below "des jetzigen." is §. 3 (ch3). Because the word-coverage check counted the end of
  §. 1 on PDF 19 (laws I-III of §. 1 and its footnote) against this entry, those two pieces
  are listed in `left-out.yml`. They are ch1's text and already transcribed in
  `source/entries/ch1.ptx`, so nothing of ch2 is left out.
- Page comments: page 7 (PDF 19), 8 (PDF 20), 9 (PDF 21).
- Laws I-III follow conventions.md: `fact` with bare numeral as `title`, ids ch2-law-1..3.
  The clause "und man sagt, daß q zwischen den Puncten p und r liegt" belongs to the
  sentence of law I and stays in it (conventions.md names this very place).
- "Den Gesetzen I, II, III des vorigen Paragraphen": ch1 already holds ch1-law-1..3, so each
  numeral is an `xref text="custom"` to them; "die Gesetze I, II, III des jetzigen" link to
  ch2-law-1..3.
- `./scan validate`: clean, every reference has its target.

## Readings
- The origin is an italic letter *o* (PDF 20, three times), not a zero (the OCR reads "0"
  once): written `<m>o</m>`.
- Fraktur J in "Ist", "In jedem", "Individuum" written I per conventions.md.
- "Gesetze", "entgegengesetzten", "jetzigen" (tz ligature; OCR "Geseze", "jeßigen").
- "be-/stimmten" (PDF 20, line end, Fraktur double hyphen) joined as "bestimmten".
- No displays on any of the three pages (count 0 = 0). No footnote in this entry (the
  footnote on PDF 19 belongs to §. 1).

## Judgments for the reviewer
- Terms (PDF 20): <q>rechts</q> and <q>links</q> (the two directions are named by these
  words) marked `<term>` inside `<q>`; "zwischen" in law I ("man sagt, daß q zwischen ...
  liegt"); "Anfangspunct" and "Nullpunct" (two names for the chosen point o);
  "entsprechende Punct" ("welcher als der der Zahl a entsprechende Punct bezeichnet werden
  kann"). "Längeneinheit" is not marked (used, not defined). A reviewer may prefer fewer.
- The `Original` comment records the printed title with its final full stop; the `title`
  omits it.

## Looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
None.
