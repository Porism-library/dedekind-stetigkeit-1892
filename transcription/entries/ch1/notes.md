# Notes: ch1, §. 1. Eigenschaften der rationalen Zahlen (PDF 17–19)

## What was done
- I read the Tesseract and library OCR of PDF 17–19 and checked every line of prose against zooms at about 280 dpi (`zoom/p17a`, `p17b`, `p18a`–`p18c`, `p19a`, `p19b`, `p19fn`). The maths comes from the zooms.
- I wrote `source/entries/ch1.ptx` from the heading "§. 1." to the end of law III, and included the footnote at the foot of PDF 19, which belongs to §. 1. The heading "§. 2." and its text on PDF 19 are left to ch2. Nothing needed to go in left-out.yml.
- Page comments are at page 5 (PDF 17), page 6 (PDF 18) and page 7 (PDF 19). The last two fall in the middle of a paragraph.
- `./scan validate`: clean. Every reference has its target.

## Counts
3 `fact` blocks, 2 footnotes, 0 displays (the pages print none), 0 figures, 6 `term`s.

## OCR errors corrected from the image (not misprints)
"vorausgeseßt"/"nüßliches"/"Gesezen" are vorausgesetzt / nützliches / Gesetzen (tz ligature). "J<" is Ich, "jelbst" is selbst, "78"/"72?"/"X"/"L" are *R*, "5"/"d" are *b*, "€"/"e" are *c*, "M"/"Tt" are Ist, "4,"/"Az" are *A*₁/*A*₂, "Jm"/"Jn" are Im/In, "tleiner" is kleiner, and "jede3mal" is jedesmal.

## Line-end hyphens joined
vornherein, darauf, merkwürdigen, Zusammenfassung, Subtraction, Vergleichungen, Beschränktheit, gewonnen, geometrischen, Eigenthümlichkeiten, behält, angedeutet, jedesmal, ausdrücken. Each is printed with the Fraktur double hyphen at a line end.

## Judgments for the reviewer
1. **Laws I–III as `fact` blocks** (PDF 19). The page prints them as paragraphs that begin "I.", "II.", "III.", which the text calls "Gesetze". Following the standing rule, they are marked up as blocks titled with the bare numeral, with ids `ch1-law-1` to `ch1-law-3`, so that later citations ("§. 1. II.") can link to them. I chose `fact`; `principle` or `proposition` would also work.
2. **Law I is split** (PDF 19). The printed paragraph I goes on, after "so ist a > c.", with a definition ("Wir wollen jedesmal ... b liegt zwischen den beiden Zahlen a, c."). Only the law went into the `fact`. The rest is a plain paragraph right after it, marked with a comment. The words are unchanged.
3. **Terms.** "größer" and "kleiner" (PDF 18–19) are letterspaced and defined ("heißt a größer als b, b kleiner als a"): `term`. "zwischen" (PDF 19) is defined in plain type ("dies kurz so ausdrücken: b liegt zwischen"): `term`. "Zahlkörpers" (PDF 18) is letterspaced. Dedekind defined it elsewhere, but this sentence says what the property consists of ("welche darin besteht, daß ..."), so it is a `term`, and so are "Vollständigkeit" and "Abgeschlossenheit", the names of that property. A reviewer may prefer `em` for Zahlkörpers and plain type for the other two, since this is a mention of a definition given in Dirichlet's book.
4. **Letterspaced name in footnote 1** (PDF 18). "P. G. Lejeune Dirichlet" is letterspaced, as names are in this typeface. I treated that as typography and left it plain.
5. **Minus sign.** Printed as a long dash between the letters ("a — b", PDF 18; "b — a", PDF 19), written `a - b`.
6. **"größer und kleiner sein"** (footnote, PDF 19) is printed as three words, and kept that way.

## Looks wrong in the original
Nothing.

## Unreadable
Nothing.

## Renumbered divisions
None. §. 1 is chapter 1.

## Conventions to add
- The numbered laws "I.", "II.", "III." (§§ 1, 2, 5) are `fact` blocks titled with the bare numeral, with ids `chN-law-K`. A citation such as "§. 1. II." is an `xref` to `ch1-law-2`, with `text="custom"` and the printed words.
- The minus sign, printed as a long dash in formulas, is `-`.
- `>` and `<` in maths are written `\gt` and `\lt`.
