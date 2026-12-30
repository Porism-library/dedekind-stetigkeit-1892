# Transcription conventions: Stetigkeit und irrationale Zahlen

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/dedekind-stetigkeit-1892-glyphs.png`.

## Glyphs

- **Fraktur text**: The book is set in Fraktur throughout. That is its typeface, so the text is written in ordinary letters, with s for the long s (ſ), and the spelling of the time stays (Theil, daß, Punct). Fraktur has one capital for I and J: write the letter the word is spoken with (Ist, In, Individuum, Infinitesimal; Jedermann). The Fraktur double hyphen (=), at line ends and in compounds such as Zahl=Individuen and Infinitesimal=Analysis, is written as an ordinary hyphen. Fraktur letters used as mathematical symbols (ℜ, 𝔄) keep their font. (see PDF 17, 34)
- **raised point / products**: A raised decimal point (8·41) would be written as an ordinary point on the line, 8.41. This book prints no decimal fractions. It writes products by juxtaposition ((a + b)c = ac + bc, PDF 33; 2λu), and once with a full stop on the line between surds (√2.√3 = √6, PDF 32): write that as \cdot. Section numbers are printed "§. 1.": keep the § and the number, and drop the full stop after § in headings only if the house style asks for it. Write: `\cdot`. (see PDF 32, 33)
- **a / α**: Italic a (a rational number in §§ 1-6; in § 7, PDF 35-36, the value of the variable x at a given moment) is narrow and slanted, with a closed bowl and a short tail. α (a real number) is wider and rounder, and its open right side turns into two small horns. They appear together on PDF 32 (a_1 + b_1 ≦ α + β) and PDF 35 (a, x and δ). Write: `a, \alpha`. (see PDF 32, 35)
- **R / ℜ, A / 𝔄**: Italic Latin R is the system of rational numbers (§§ 1-4, 6). Fraktur ℜ, with a broad black-letter shape, is the system of real numbers (§§ 5, 7). In the same way, italic A_1, A_2 are classes of rationals and Fraktur 𝔄_1, 𝔄_2 are classes of reals. Both pairs are unmistakable at this resolution. Do not merge them: the distinction carries the argument of § 5, where a cut (𝔄_1, 𝔄_2) of ℜ gives a cut (A_1, A_2) of R. Write: `R, \mathfrak{R}, A_1, \mathfrak{A}_1`. (see PDF 18, 25, 30)
- **δ, ε**: δ (PDF 35) is upright with a looped top stroke. ε (PDF 36) is the small rounded form, written \varepsilon. There is no ∈ in the book, and no e is used near ε as a symbol. Write: `\delta, \varepsilon`. (see PDF 35, 36)
- **≦ ≧**: The book's less-or-equal and greater-or-equal signs have two horizontal bars under the angle. Write \leqq and \geqq, not \le / \ge. Write: `\leqq, \geqq`. (see PDF 32, 36)
- **old surd**: The root sign is printed with no bar over the radicand (√2). Write \sqrt{2}. Write: `\sqrt{2}`. (see PDF 32)
- **λ**: λ, the integer with λ² < D < (λ+1)², in § 4 (PDF 25-26). The OCR reads it as "4". Write \lambda. Write: `\lambda`. (see PDF 25, 26)
- **solidus fraction**: Half is printed as a small solidus fraction ¹/₂ before the letter. Write it "\tfrac{1}{2}p". Write: `\tfrac{1}{2}p`. (see PDF 32)
- **minus sign**: The minus sign is printed as a long dash between the terms (a — b). Write `-`, as in `a - b`. (see PDF 18, 19)
- **> <**: Greater-than and less-than in mathematics are written `\gt` and `\lt`, never as bare `>` / `<`. (see PDF 19)

## Structure

- **numbered laws**: The laws printed as paragraphs opening "I.", "II.", "III." (§§ 1, 2, 5) are `fact` blocks whose `title` is the bare numeral (`<title>II</title>`), with ids `chN-law-K` (`ch1-law-2`), and a comment giving the printed opening. When the printed paragraph goes on after the law with other matter (a definition, PDF 19), only the law goes in the `fact`; the rest follows at once as a plain `p` with a comment saying it continues the printed paragraph. Words that belong to the law's own sentence stay in it (§ 2, I., PDF 20). (see PDF 19, 20)
- **citing a law**: A citation such as "§. 1. II." keeps the printed words. Within the same entry it is `<xref ref="ch1-law-2" text="custom">§. 1. II.</xref>`; in another entry it is the printed words followed by `<!-- XREF: ch1, §. 1. II. -->` (target entry id, then the printed label), which a script later turns into the link. (see PDF 19)
