# Notes: ch7, §. 7. Infinitesimal-Analysis (printed pp. 22-24, PDF 34-36)

## What was done
- Read job.yml, conventions.md, the skill (SKILL.md, scans.md, pitfalls.md) and ch5/ch6 for house style.
- Prose from `./scan pagetext 34 36`, checked line by line against zooms of every paragraph
  (zooms p34a-c, p35a-e, p36a-d). All mathematics read from the zooms.
- Entry runs from the heading "§. 7. / Infinitesimal=Analysis." (PDF 34, below the end of §. 6)
  to "... darzulegen." (PDF 36). There is no entry after it.
- Page comments for pages 22 (PDF 34), 23 (PDF 35), 24 (PDF 36).
- `./scan validate`: clean, every reference has its target.

## Counts
- Displays: 0 on PDF 34, 0 on PDF 35, 0 on PDF 36; file has 0.
- Terms: Grenzwerth (PDF 34, set spaced as the definition), oberen Grenzwerth (PDF 36),
  untere Grenzwerth (PDF 36).
- Cross-references: two to §. 5, law IV, written as printed with XREF comments.

## Judgments for the reviewer
- **Quoted theorems (PDF 34, 35).** The two Sätze ("Wächst eine Größe x beständig ...",
  "Läßt sich in dem Aenderungsprocesse ...") are printed in quotation marks inside running
  paragraphs, introduced by "lautet folgendermaßen:", not set off as theorems. I kept them as
  `<q>` inside the paragraph, as ch6 does with its quoted general theorem (PDF 33). A reviewer may
  prefer `theorem` blocks under the standing rule about unheaded theorems. If so, the first is
  followed by its proof ("Ich beweise ihn ..."), and the second's proof begins
  "Diese Umkehrung ...".
- **References to §. 5. IV. (PDF 34 "(§. 5. IV.)", PDF 35 "der Satz IV in §. 5").** Written as
  printed, each followed by `<!-- XREF: ch5, §. 5. IV. -->`, following conventions.md ("citing a
  law"). The target exists as `ch5-law-4`. In the second the printed words are "Satz IV in §. 5",
  so the comment follows "§. 5".
- **Terms.** "Grenzwerth" on PDF 34 is set spaced (gesperrt) in the defining sentence "sich einem
  festen Grenzwerth α nähert, wenn ...". Only that word is marked `term`, not "nähert". "oberen
  Grenzwerth" ("welche ich den ... nennen will") and "untere Grenzwerth" ("heiße der ...") are in
  plain type and marked `term` from the sentence.
- **a vs α.** Following conventions.md: the value of x at a moment is italic a ("den Werth a",
  "x > a − δ", "z. B. a + δ", PDF 35; "z. B. a − δ", PDF 36). Everything else is α. I compared
  the shapes on the zooms and they agree with the conventions.
- **Relations read on zooms:** x < α₂, x ≧ α₁ (PDF 34); α₁ < x < α, δ > 0, x > a − δ, x < a + δ,
  x ≦ α₂, x > α₁ (PDF 35); x ≧ β₁, x ≧ β₂, x < β₂, x < α + ε, x > β − ε, x < α − ε, x > β + ε,
  α > β, α₂ ≧ β₁, α = β (PDF 36).
- **Fraktur classes.** 𝔄₁, 𝔄₂, 𝔅₁, 𝔅₂ and ℜ are Fraktur here (classes of reals; the system of
  reals), as `\mathfrak`.

## Faint marks (kept at their sensible reading, comment in the source)
- PDF 34: a raised speck between "jeden" and "gegebenen". Not a hyphen, so read "jeden gegebenen".
- PDF 35: a speck before "stets" ("in der Folge stets"). Not a mark.

## Hyphenation joined at line ends
be-leuchtet (PDF 34); In-finitesimal-Analysis, an-gebbaren, dop-pelte, ein-treten (PDF 35);
aufzuneh-mende, Grenz-werth (twice), posi-tive, zwi-schen (PDF 36). The Fraktur double hyphen
inside "Infinitesimal=Analysis" is written as a hyphen, following conventions.md.

## Looks wrong in the original
Nothing.

## Left out
- PDF 36, below the text: a library date stamp "APR 25 1922". It is not the book's, and the
  OCR (`./scan pagetext`) has no text for it, so it is not in left-out.yml.

## Renumbered divisions
None.

## Conventions to add
- An unheaded theorem quoted inline ("lautet folgendermaßen: „...“") is kept as `<q>` in the
  paragraph (ch6 and ch7 both do this). Reviewers should confirm this, or change both entries to
  `theorem`.
