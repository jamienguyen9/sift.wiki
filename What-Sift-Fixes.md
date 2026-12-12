# What Sift Fixes

Books saved from websites, converted from PDFs or scanned with OCR pick up the same kinds of
damage again and again. Sift has a check for each kind. Every check reports what it found, and
you choose which fixes to apply on [the review screen](The-Review-Screen).

## The checks

- **Scraper junk:** text that websites add to their pages. This includes site watermarks (also
  ones disguised with lookalike letters, such as `ɳovel` for `novel`), footers repeated on every
  chapter, "COMMENT" buttons, translator credit lines, and invisible zero-width characters that
  some sites use to fingerprint copies. Translator's notes ("(T/N: …)") are moved into footnotes
  at the end of their chapter, or removed if you prefer.
- **Whitespace:** spaces at the start or end of a paragraph, double spaces, unusual
  non-breaking spaces, and empty paragraphs.
- **Typography:** a space before punctuation or a missing space after it, repeated words
  ("the the"), three dots where an ellipsis belongs, hyphens used as dashes, and straight quotes,
  which can all be changed to curly ones.
- **Conversion leftovers:** problems left behind when a book was converted from another format.
  These are words broken by line-end hyphens, ligatures, characters garbled by the wrong text
  encoding (mojibake), OCR letter mix-ups (`lsland` for `Island`), and paragraphs split in the
  middle of a sentence. Sift also points out places where a website dropped words. For example,
  "the , , , and that I mentioned" is what is left when a site deletes every term written like
  `<this>`.
- **Titles and chapters:** website names in the book title ("Shadow Slave Novel Chapters | Light
  Novel World" becomes "Shadow Slave"), authors listed as `<unknown>`, chapter titles shown twice,
  table-of-contents labels that don't match their chapter ("1: Dawn" next to "Chapter 1: Dawn"),
  notes such as "[Correct title]", doubled separators, duplicate chapters, and gaps in chapter
  numbers. Books saved with WebToEpub often have a bare "Chapter 12" heading with the real title
  on the line below it. Sift joins the two into "Chapter 12: Dawn", in the heading and in the
  contents.
- **Spelling:** checked offline. Before checking, Sift reads the whole book to learn the names,
  sounds and invented words it uses. When a name appears in two spellings ("Ludger" twice,
  "Rudger" 18,000 times), both are listed with their counts, so you can see which one is the typo.
- **Grammar (optional):** checked with LanguageTool (see [Installing Sift](Installing-Sift) for
  the extra). Only a few fixes that are almost always right start ticked ("casted", "didn't
  had"). Rules about comma style are left out, because they are a matter of taste.
- **Page structure (optional, last step):** invalid tags (`<strike>`, `<center>`, `<font>`, or a
  site's own `<subtxt>`), invalid attributes and dead links, contents entries that point to files
  the book doesn't have, invalid toc.ncx ids, and chapters written as loose HTML where an EPUB
  expects XHTML (see [HTML Chapters and Saved Scans](HTML-Chapters-and-Saved-Scans)).
- **Your own rules:** find-and-replace patterns for the quirks of the sites you read from
  (see [Your Rules](Your-Rules)).

## What Sift leaves alone

Some things that look like mistakes are often deliberate: character names, dialect, indented
verse and scene breaks. Sift skips these, or lists them unticked as suggestions for you to look
at. The ticked fixes are the ones Sift applies, and you decide what is ticked.

A useful way to think about it: a fix starts ticked only when it is almost never wrong. Anything
that depends on the author's intent starts unticked. That is also what makes
[unattended cleaning](Cleaning-Books-Unattended) safe, because it applies only the ticked fixes.

## Text, not layout

Fixes change the words and spaces of a book. The HTML tags that lay out each page stay exactly as
they were, so a fix can't break a chapter's formatting. If the tags themselves are broken, the
page-structure repair is offered separately, as the last step before saving.

To see what Sift would find in a book without changing anything, run
`sift book.epub --report-only`. Add `--context` to see examples and each check's name.
