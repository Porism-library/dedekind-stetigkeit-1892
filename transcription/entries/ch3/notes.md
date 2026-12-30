# Notes: ch3, §. 3. Stetigkeit der geraden Linie (PDF 21-24)

## What was done
- I read PDF 21-24 from the page images, with `./scan pagetext` as a guide to the words, and
  zoomed in on every place where I doubted a mark. The prose is Fraktur, written in ordinary
  letters as `conventions.md` asks. The OCR's errors were fixed from the image: "Bon" is
  Von, "jhon" schon, "benußten" benutzten, "Gesetze" not "Geseze", "Jn"/"Jm"/"J<" are
  In/Im/Ich, "da3" is das, "foll" soll.
- I put in page comments for pages 9, 10, 11 and 12.
- `./scan validate`: clean, and every reference has its target.
- The page has no displays, figures or tables (I counted 0 displays on each page, and the
  file has 0).

## Judgments for the reviewer
- **The principle as an `axiom`** (PDF 23): the paragraph in quotation marks („Zerfallen
  alle Puncte ...“) has no heading. On PDF 24 the text calls it "ein Axiom", so I marked it
  up as an `axiom` (`ch3-principle`), with the printed quotation marks kept as `<q>`.
  PreTeXt will add the heading "Axiom 3.1", which the original does not print.
- **Terms**:
  - `commensurabel` (PDF 21): defined by the "d. h." clause that follows it.
  - `gemeinschaftliches Maß` (PDF 21): "ein sogenanntes ..." with its explanation.
  - `Stetigkeit` (PDF 22): letter-spaced, and introduced by "wie wir gleich sagen wollen".
  - I did not make "incommensurabel" a term: it is not defined here, only used.
- **Spaced type kept as stress, `<em>`**: "aller" (PDF 23), "nicht" (PDF 24).
- **Line-end hyphens**:
  - "Stetig-keit" (PDF 22) is written Stetigkeit, as the entry spells it elsewhere.
  - "Punct-Individuen" (PDF 24, at a line end) keeps its hyphen, because PDF 21 prints
    "Punct=Individuen" with a hyphen in mid-line.
- **The footnote** is attached to "gleichartige", before the closing ")." (the mark is
  printed "gleichartige*).").
- **"im vorigen Paragraphen"** (PDF 23) and the like are plain words with no number. I left
  them as text, not as an `xref` to ch2.

## Faint or broken marks (kept at the sensible reading)
- PDF 22: there is a speck high after "Grund", before the comma. I read it as "Grund,"
  (there is a comment in the source).
- PDF 23: there is a speck at mid-height between "das" and "Wesen". It is not a comma, so I
  left it out.
- PDF 24: there is a stray mark before "Hat überhaupt". It is noise, so I left it out.

## Looks wrong in the original
Nothing.

## Unsettled
Nothing.

## Renumbered divisions
None.

## Conventions to add
- An unheaded principle that the text calls an axiom is an `axiom` block, with its printed
  quotation marks kept as `<q>` (PDF 23).
- Letter-spaced (gesperrt) words are `<term>` where the sentence names or defines the word,
  and `<em>` otherwise.

## Left out
Nothing beyond the neighbouring entries: §. 2's last lines on PDF 21, and §. 4 from its
heading on PDF 24. So there is no left-out.yml.
