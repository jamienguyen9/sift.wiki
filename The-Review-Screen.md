# The Review Screen

The review screen is where you decide what changes. Sift has already scanned the book; here you
look through what it found, tick the fixes you want, and untick the ones you don't. Nothing is
written to the book until you press Apply.

![The review screen: problems found in a scraped web novel, grouped by section, with a preview of the highlighted fix](https://raw.githubusercontent.com/jamienguyen9/sift/main/assets/screenshots/review.svg)

## Reading the screen

The left box lists everything Sift found, grouped first by section and then by check. Each line
starts with a count, as in "15,155× Ellipsis normalization". Groups with ticked fixes come first,
then the suggestions. Open a group to see every place it occurs, named by chapter and paragraph
("Ch. 12 ¶4").

The right box previews the highlighted change inside its paragraph, with the text it removes and
the text it adds in their own colours. Reading the change in context is the quickest way to tell
a real mistake from a deliberate choice.

The line above the footer counts the fixes that will be applied.

Two kinds of finding are gathered into one line each to keep the list short. A book that uses
straight quotes gets a single line that changes them all to curly quotes. A chapter that
misspells words on purpose (a narrator like Charlie in *Flowers for Algernon*) gets one group for
all of its words, so you can deal with them in one step.

## Keys

| Key | Action |
| --- | --- |
| arrows, Enter | Move, open a group |
| `x` / space | Tick or untick the highlighted item (a whole group or check at once) |
| `a` / `n` | Tick all / none in this section |
| `e` | Type your own replacement |
| `i` | Ignore a spelling word (saved for future books) |
| `m` | Edit the book's metadata (saved with the fixes; see [Editing Metadata](Editing-Metadata)) |
| Ctrl+A or Apply | Choose EPUB or KEPUB; optionally repair page structure and copy to your Kobo |
| `?` | Help: how the review works and every key |
| `q` or Quit | Leave the book as it was (asks first if you changed any ticks) |

## A good way to review

1. Start at the top. The ticked groups are the fixes Sift is confident about. Open one or two and
   check the preview; if they look right, leave the whole group ticked.
2. Look through the unticked suggestions. Tick the ones that are real mistakes in this book.
3. For a spelling that is right (a name, an invented word), press `i`. Sift remembers it, so it
   won't come up in your other books either.
4. If a fix is nearly right, press `e` and type what it should be.

Your ticks are saved with the scan, so if you leave and come back, they are still there (see
[HTML Chapters and Saved Scans](HTML-Chapters-and-Saved-Scans)).

## Applying

Ctrl+A opens the final dialog.

![The Apply dialog: save the cleaned book as EPUB or as KEPUB for a Kobo](https://raw.githubusercontent.com/jamienguyen9/sift/main/assets/screenshots/apply.svg)

- **EPUB or KEPUB:** KEPUB is Kobo's own format, with faster page turns and reading stats. Pick
  EPUB for any other reader. The button for your usual format (from
  [Settings](Settings-and-Themes)) is the highlighted one.
- **Also repair page structure:** offered when the book's HTML has problems of its own, with a
  count of what it would fix.
- **Copy to your Kobo:** appears while a Kobo is connected (see
  [Sending to a Kobo](Sending-to-a-Kobo)).
