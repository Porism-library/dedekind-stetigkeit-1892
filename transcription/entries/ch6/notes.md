# Notes: ch6, §. 6. Rechnungen mit reellen Zahlen

## What was done

- Read job.yml, conventions.md, the skill (SKILL.md, scans.md, pitfalls.md), and ch4/ch5
  for the house style of these chapters.
- Read PDF 31-34 from the page images with `./scan pagetext` beside them; every line with
  mathematics read on 300-dpi zooms (`zoom/p31a`, `p31b`, `p32a`-`p32d`, `p33a`-`p33d`,
  `p34a`).
- Wrote `source/entries/ch6.ptx`: five paragraphs, one display, page comments for pages
  19-22.
- `./scan validate`: clean, every reference has its target.

The entry starts at "§. 6." on PDF 31 (the text above, ending "Was zu beweisen war.", is
§ 5 in ch5.ptx) and ends with "... was hier jedoch nicht weiter ausgeführt werden kann."
on PDF 34, before "§. 7.". Nothing left out; no left-out.yml.

## Counts

Displays: PDF 31: 0, PDF 32: 1, PDF 33: 0, PDF 34: 0. File: 1 `md`.
Footnotes 0, figures 0, blocks 0. Terms 10, em 3.

## Judgments for the reviewer

- **a_1 + b_1 ≧ c** (PDF 31, last paragraph, line 3): the page prints ≧ (two bars under
  the angle), checked on zoom p31b; kept as `\geqq`. (It is also what the definition
  needs: c is in C_1 when some a_1 + b_1 is at least c.)
- **The relations on PDF 32**: c_1 ≦ α + β, a_1 ≦ α, b_1 ≦ β, a_1 + b_1 ≦ α + β,
  c_2 < α + β, c_2 ≧ α + β, each read on zoom p32a.
- **½p** (PDF 32): printed as a small solidus fraction ¹/₂ before p; written
  `\tfrac{1}{2}p` per conventions.
- **√2.√3 = √6** (PDF 32): full stop on the line between surds, `\cdot` per conventions;
  short surds cover the single digit.
- **Terms** (decided by the sentence):
  - "unter der Summe α + β ... diejenige Zahl γ versteht" (PDF 32): "Summe" printed
    spaced; it is the definition of the sum of reals, so `term`.
  - "der Begriff eines Intervalls, d. h. ..." (PDF 32): spaced, `term`.
  - "so heiße A ein endliches Intervall" (PDF 33): plain type, `term`.
  - "die untere und obere (oder die kleinere und größere) Grenze ... genannt werden
    können" (PDF 33): "Grenze" spaced. Marked as five `term`s (untere, obere, kleinere,
    größere, Grenze) since the alternative names are interleaved; a reviewer may prefer
    `term` on "Grenze" alone.
  - "sie liege innerhalb des Intervalls A" (PDF 33): "innerhalb" spaced, `term`.
  - "so heiße A ein Stück von B" (PDF 33): plain, `term`.
  - "hervorgebracht" is not marked (defined earlier, ch4/ch5).
- **Spaced words as emphasis**: "veränderlichen Größen", "Functionen", "Grenzwerthe"
  (PDF 34) are named, not defined, here: `em`.
- **The general theorem in quotation marks** (PDF 33, „Ist die Zahl λ ... liegende Zahl
  wird."): printed as the start of an indented paragraph, inside „...", and the
  paragraph goes on with "Die abschreckende Schwerfälligkeit ...". Not set off as a
  theorem, and the author presents it only as a phrasing ("in die Form eines allgemeinen
  Satzes einkleiden") whose clumsiness he then criticises; kept as `<q>` inside the
  paragraph rather than a `theorem`. Reviewer may decide otherwise.
- **λ** (PDF 33) is the Greek letter (as in § 4); **L** is italic Latin.
- **Ellipses** ". . ." after α, β, γ and A, B, C (PDF 33): `\dots`.
- **α vs a** (PDF 32-33): a, a' in the definition of interval and a_1, a_2 (rational
  bounds) are Latin a; α_1, α_2 (the limits) and α are Greek, read on zooms p32d, p33a.
- Hyphenated line ends joined: Ein-theilung, Arith-metik, Loga-rithmen, De-finitionen,
  liegen-den, nachzu-weisen, Stetig-keit, voll-kommenste. "Elementar-Arithmetik" is
  hyphenated mid-line (Fraktur double hyphen) and keeps its hyphen.
- "resp." and "z. B." kept as printed.

## Faint marks

None of consequence.

## Looks wrong in the original

Nothing found.

## Renumbered divisions

None.

## Conventions to add

- A statement quoted in „..." in running prose (here PDF 33; also the Satz on PDF 34 in
  § 7) is kept as `<q>` in the paragraph, not a theorem block, unless reviewers decide
  otherwise.
- Ellipsis ". . ." in mathematics is `\dots`.
