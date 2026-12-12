# Editing Metadata

A book's *metadata* is the information about it rather than its text: title, authors, series,
language, cover and so on. It lives in a file inside the EPUB (the `.opf` file), and it is what
your e-reader shows in its library and uses to sort books into series. Scraped books often get
it wrong, with the website's name in the title or `<unknown>` as the author.

Sift lets you change the title, authors, series and its number in the series, language,
publisher, publication date, tags, description and cover.

![The metadata editor open over the library, with the book's title, authors, series, language, publisher, date and tags](https://raw.githubusercontent.com/jamienguyen9/sift/main/assets/screenshots/metadata.svg)

## Three ways to open the editor

- **Library:** highlight a book and press `m`. Ctrl+S, or Enter in any field, saves, and Esc
  cancels. Saving writes a new copy of the book with the new metadata. The copy takes the book's
  place and the original moves to `old/`, the same as when you clean a book.
- **While reviewing fixes:** press `m` on [the review screen](The-Review-Screen). The new
  metadata is saved along with your fixes when you apply them.
- **One file, from the shell:**

```bash
sift book.epub --meta                                   # open the form
sift book.epub --set title="The Long Road" --set "authors=Ann Lee & Bo Chen"
sift book.epub --set series="Long Road" --set series_index=2 --set cover=~/cover.jpg
```

The fields `--set` accepts are `title`, `authors` (separate several with ` & `), `series`,
`series_index`, `language`, `publisher`, `date` (`2024`, `2024-05` or `2024-05-31`), `tags`
(separate with commas), `description` and `cover` (a JPEG, PNG or GIF). One-file mode writes
`book.fixed.epub` as usual.

## What Sift takes care of

- **EPUB 2 and EPUB 3.** The two versions store metadata differently, and Sift handles both.
- **Series that every reader understands.** Sift writes the series two ways: the calibre way,
  which Kobo reads, and the EPUB 3 way.
- **Other contributors stay.** When you change the authors, people such as illustrators and
  translators stay listed. Identifiers and other details Sift doesn't edit are left as they were.
- **Covers of another kind.** If the new cover is a different kind of image (a PNG replacing a
  JPEG, say), Sift gives it the right file extension and updates the cover page to show it.
- **A record of the change.** Every change is recorded in the `.changes.json` log. In library
  mode the log is in `old/`, and in one-file mode it is in `changes/` next to the new file.

If you save without changing anything, nothing is written.
