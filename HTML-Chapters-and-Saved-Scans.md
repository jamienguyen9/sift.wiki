# HTML Chapters and Saved Scans

Two things Sift does quietly in the background, which are useful to understand when something
surprises you.

## HTML chapters

EPUB chapters are supposed to be XHTML, a strict form of HTML in which every tag must be closed.
Some books, often scraped ones, contain loose HTML instead, with things like `<br>`, a `<p>`
without its `</p>`, or `&nbsp;`. A strict reader would refuse them; Sift reads these chapters
anyway and checks them like any other.

A chapter you don't change is copied exactly as it was. A chapter you do change is written in the
format the book declares for it, adjusted for your output format:

| The book declares the chapter as | EPUB output | KEPUB output |
| --- | --- | --- |
| XHTML (`application/xhtml+xml`, the usual case) | XHTML (a broken chapter comes out valid) | XHTML |
| HTML (`text/html`) | HTML, like the original | XHTML, declared as XHTML (Kobo needs it) |

File names stay the same (a `.html` chapter keeps its `.html` name), so links between chapters
keep working. Ticking "Also repair page structure" rewrites every HTML chapter as XHTML, whether
you changed it or not.

## Saved scans

The first scan of a big book takes a while, about a minute for 5 million words. Sift saves the
result, so opening the same book again takes seconds, and your ticks and typed fixes are still
there.

Sift scans from scratch when:

- the book has changed,
- you use other scan settings (another language, spelling off, changed rules), or
- you update Sift, since a new version may find different things.

Saved scans are kept in `~/.cache/sift/scans`, up to the 30 most recent. `--no-cache` scans
again, `--clear-cache` deletes them all, and you can turn saving off in
[Settings](Settings-and-Themes). Words you ignore with `i` apply to saved scans straight away,
without a new scan.
