# Updating From a Newer Download

Web novels keep growing. Say you cleaned a book with 866 chapters, and a month later the site has
900. Cleaning the new download from scratch would mean reviewing all 900 chapters again, including
the 866 you already went through. Updating avoids that: Sift remembers what you decided last time
and only asks about the new text.

## How to do it

Download the new copy, highlight the cleaned book in the library and press `d`, then pick the
download. From the shell:

```bash
sift new.epub --update old.fixed.epub
```

## What happens

Sift scans the download and compares it with your last clean. For every paragraph it has seen
before, it makes the same choice you made last time: the fixes you ticked, the ones you typed,
and the ones you left unticked. You only review findings in new or changed text.

The result keeps the cleaned book's title, authors, series and cover, and takes its place in the
library. The previous cleaned book moves to `old/`.

## How Sift recognises old paragraphs

For this, Sift reads the change log of your last clean, in `old/` (library) or `changes/` (one
file). Each log stores a short fingerprint of every paragraph: a few characters worked out from
its text, which change completely if even one letter of the paragraph changes. Matching
fingerprints means "the same paragraph as last time", so the old decision applies. A paragraph the
site has edited gets a new fingerprint and is reviewed again.

Older library logs have no fingerprints. For those, Sift reads the original book next to the log
in `old/` instead.
