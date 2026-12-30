# Notes: ch5, §. 5. Stetigkeit des Gebietes der reellen Zahlen

## What was done

- Read job.yml, conventions.md, the skill (SKILL.md, scans.md, pitfalls.md), and the
  neighbouring entries ch1, ch2, ch4 for the law markup already in use.
- Read PDF 29-31 from the page images and the OCR text; every line of mathematics and
  every Fraktur/italic letter read on 300-dpi zooms (`zoom/p29a`, `p30a`-`p30d`,
  `p31a`-`p31c`).
- Wrote `source/entries/ch5.ptx`: one intro paragraph, laws I-IV as `fact` blocks
  (ids `ch5-law-1` ... `ch5-law-4`), the proof of IV as a `proof` inside the fact.
- `./scan validate`: clean, every reference has its target.

The entry starts at the "§. 5." heading on PDF 29 (the text above is § 4, in ch4.ptx) and
stops at "Was zu beweisen war." on PDF 31, before "§. 6.". Nothing left out; no
left-out.yml needed.

## Counts

Displays on PDF 29: 0, PDF 30: 0, PDF 31 (this entry's part): 0. File: 0.
Footnotes 0, figures 0. Facts 4, proof 1, terms 2.

## Judgments for the reviewer

- **R vs ℜ, A vs 𝔄** (PDF 30-31): read on zooms. ℜ and 𝔄₁, 𝔄₂ throughout, except
  where the proof speaks of the rational cut: (A₁, A₂), "des Systems R", "daß A₁ ... und
  A₂" (PDF 30), "gehört c der Classe A₁" and "der Classe A₂" (PDF 31, lines 2 and 5),
  which are italic Latin, as the argument needs.
- **Law IV** (PDF 30) is called "Satz" in the text, not a law; marked as a `fact` titled
  IV like I-III, following the conventions' rule for the numbered laws, with
  "Beweis." as `proof` (PreTeXt prints "Beweis" under `xml:lang="de"`). "Was zu beweisen
  war." kept as the proof's last sentence.
- **Law I** (PDF 30): the sentence "Wir wollen sagen, daß die Zahl β zwischen ... liegt."
  is a separate sentence of the printed paragraph, so it follows the fact as a plain `p`
  (conventions: numbered laws), with `zwischen` as `term` (as in ch1, ch2).
- **Law III** (PDF 30): its last clause "und wir sagen, daß diese Zerlegung durch die Zahl
  α hervorgebracht wird" is part of the law's sentence, so it stays inside the fact;
  `hervorgebracht` marked `term` (a definition, extending § 4's use to real numbers).
  ch4 did not mark "hervorbringt" as a term; reviewer may wish to harmonize.
- **"Stetigkeit"** (PDF 30) is printed in spaced type; it was defined in § 3 (ch3 has the
  `term`), so here it is `em`.
- "den Definitionen des vorhergehenden Paragraphen" (PDF 30) has no printed label; left
  as plain text, no xref.

## Faint marks

- PDF 29, first line of the section: a mid-height speck between "nun" and "das", and a
  low speck after "reellen" in the next line; not punctuation, omitted (comments in the
  source).

## Looks wrong in the original

Nothing found.

## Renumbered divisions

None.

## Conventions to add

- A numbered statement called "Satz" in the text and printed like the laws (IV., § 5)
  is a `fact` titled with its numeral, and its "Beweis." is a `proof` inside it.
