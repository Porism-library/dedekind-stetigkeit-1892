# Notes: ch4, §. 4. Schöpfung der irrationalen Zahlen (PDF 24-29)

## What was done
- I read PDF 24-29 from the page images, with `./scan pagetext` (both readings) as a guide to the
  words. I zoomed into every paragraph that has mathematics and every display. I wrote the Fraktur
  prose in ordinary letters, as `conventions.md` asks. I fixed the OCR's errors from the image:
  "lezten" is letzten, "Jn"/"Jst" are In/Ist, "Da3" is Das, "feine" is keine, "tleifffte" is
  kleinste, and "4" is λ.
- The entry runs from the "§. 4." heading on PDF 24 to the end of the paragraph "Hieraus ergiebt
  sich endlich noch Folgendes …" on PDF 29, just before the "§. 5." heading.
- I added page comments for pages 12 to 17 (PDF 24 to 29).
- Displays: PDF 25 prints 3 and PDF 26 prints 6, so 9 in all. The file has 9 `<md>`. The other
  pages have none. The punctuation after each display is kept as printed: commas after
  t' = Du − λt, after t'² − … = 0 and after y = …, and a full stop after y² − D = ….
- `./scan validate`: clean, and every reference has its target.

## References to other entries
- "In §. 1" (PDF 24) is an `xref` to `ch1`, with the printed text.
- "(III)" (PDF 24) is an `xref` to `ch1-law-3`, with text "III" inside the printed parentheses.
- "(§. 1. II.)" (PDF 28) is an `xref` to `ch1-law-2`, with text "§. 1. II.".
  The ch1 file already holds both targets, so I used direct xrefs rather than XREF comments.

## Judgments for the reviewer
- **Terms** (letter-spaced, where the sentence defines the word):
  - "Schnitt" (PDF 24): "wollen wir … einen Schnitt nennen".
  - "irrationale Zahl" (PDF 26): the creation of the new number.
  - "verschieden", "ungleich" (PDF 27): "sehen … als verschieden oder ungleich an, wenn …".
  - "reellen" (PDF 27): "aller reellen, d. h. aller rationalen und irrationalen Zahlen".
  - "größer", "kleiner" (PDF 28): "sagen wir, daß α größer als β, daß β kleiner als α ist".
    Only these two words are spaced; "als" is not, so it stays outside the term.
- **Letter-spaced words kept as stress, `<em>`**:
  - "die" ("nur die charakteristische Eigenschaft") and "außerdem" (PDF 24).
  - "kleinste" (PDF 25).
  - "kleiner" and "erschaffen" (PDF 26).
  - "verschieden" ("ebenfalls verschieden von einander", PDF 28). This follows the definition on
    PDF 27, so I took the spacing here as stress, not a new term. The reviewer may prefer `<term>`.
  - "Comparativs" (PDF 28).
- **No theorem block** for "folgendes Resultat: Wird ein Schnitt …" (PDF 29). The page runs it on
  inside the paragraph and does not set it apart, so I left it as prose.
- **The classes B_1, B_2** on PDF 27-28 are italic Latin B, not Fraktur 𝔅. Fraktur 𝔅 belongs to §. 7
  only.
- **Paragraphing**: the paragraph "Da hiermit alle Fälle erschöpft sind …" (PDF 28) carries over to
  PDF 29 ("Gerade bei solchen Untersuchungen …"). The first line of PDF 29 is not indented.
- **Hyphenated words at line ends** are joined: Ein-theilung, folg-lich, hervor-gebracht,
  ver-wandelt, ent-weder, voll-ständig, ent-haltene, vor-findet, her-vorgebracht, ver-schieden,
  an-gehört, Sorg-fältigste.

## Faint or broken marks (kept at the sensible reading)
- PDF 25: a reader's pen stroke crosses the "n" of the letter-spaced "kleinste". The word is
  certain, and there is a comment in the source.
- PDF 27: a speck over the "i" of "einander". It is noise, so I left it out.
- PDF 28: a dot under "was" / over "Dies" at mid-line. It is noise, so I left it out.
- PDF 28: the subscript 2 of the first b'_2 in case 3) is printed heavier. It is still a 2.

## Looks wrong in the original
Nothing.

## Unsettled
Nothing.

## Renumbered divisions
None.

## Conventions to add
- A citation of a whole § in another entry ("In §. 1") is an `xref` to that chapter's id, with
  `text="custom"` and the printed words. A bare law numeral in parentheses ("(III)") is an `xref`
  to the law with the numeral as its text.

## Left out
Nothing but the neighbouring entries: the end of §. 3 at the top of PDF 24, and §. 5 from its
heading on PDF 29. The signature mark "2" at the foot of PDF 29 is a printer's mark. There is no
left-out.yml.
