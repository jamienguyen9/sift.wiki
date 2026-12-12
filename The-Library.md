# The Library

Library mode is Sift's main way of working. You point it at the folder where you keep your
books once, and from then on `sift` opens a list of them. You clean, rename, split and send books
from that list, and the cleaned books replace the originals in the folder (the originals are kept
in `old/`).

![The library: twelve books with their title, author, series, format, size, date and whether they were cleaned](https://raw.githubusercontent.com/jamienguyen9/sift/main/assets/screenshots/library.svg)

## Opening it

Run `sift` with no arguments. The first time, Sift asks which folder holds your EPUB files and
remembers the answer in `~/.config/sift/settings.json`.

```bash
sift                          # open the library (asks for the folder the first time)
sift --dir ~/Books            # switch to another folder and open it
sift --forget-dir             # forget the saved folder
```

The list shows each book's title, author, series and format (EPUB or KEPUB). The top of the list
shows how many books there are and how they are sorted, and the bottom shows the file name of
the highlighted book. The footer shows the most common keys. Press `?` to see all of them, or
Ctrl+P to search for any action by name.

## Keys

| Key | Action |
| --- | --- |
| Enter | Clean the highlighted book (opens [the review screen](The-Review-Screen)) |
| Space | Mark or unmark a book; `a` marks every book shown, and pressing it again unmarks them |
| `b` | Clean the marked books without reviewing them ([Cleaning Books Unattended](Cleaning-Books-Unattended)) |
| `m` | Edit the highlighted book's metadata ([Editing Metadata](Editing-Metadata)) |
| `v` | Split the highlighted book into volumes ([Splitting Into Volumes](Splitting-Into-Volumes)) |
| `d` | Update the highlighted book from a newer download ([Updating From a Newer Download](Updating-From-a-Newer-Download)) |
| `k` | Copy the marked books (or the highlighted one) to your Kobo, then eject it ([Sending to a Kobo](Sending-to-a-Kobo)) |
| `f` | Fonts: install font families on your Kobo, remove old ones ([Fonts for Your Kobo](Fonts-for-Your-Kobo)) |
| `n` | Rename the marked books (or the highlighted one) from their metadata ([Renaming Files](Renaming-Files)) |
| `u` | Your rules: edit and try your own find-and-replace fixes ([Your Rules](Your-Rules)) |
| `/` | Search by title, author, series or file name; accents and capital letters don't matter (Esc clears) |
| `o` | Sort by title, author, series, newest or file name (remembered) |
| `s` | Settings: your defaults ([Settings and Themes](Settings-and-Themes)) |
| `c` / `r` | Change the folder / refresh the list |
| `?` | Help: what the screen is for and all its keys (every screen has one) |
| `l` | Messages: every message shown since Sift started, in case one disappeared before you read it |
| Ctrl+P | Command palette: every action and theme, searchable by name |
| `q` | Quit |

Some keys (`v`, `d`, `/`, `o`, `c`, `r`) are left out of the footer to keep it short, but they
are always listed under `?`.

Sorting by title skips a leading "The", "A" or "An", and puts "Book 2" before "Book 10", the way
a person would sort them rather than the way a computer compares text.

## Cleaning a book

Pressing Enter on a book does the whole job inside the app. Sift scans the book while a progress
bar runs, opens the review screen so you can choose fixes, and then saves the cleaned book. You
land back on the list, where the book now shows as "cleaned".

This is what happens to the files:

1. The original moves to an `old/` folder inside your library. If `old/` already has a file with
   that name, the original is saved as `Book (2).epub` instead, so both are kept.
2. The cleaned book is saved where the original was, as `Book.epub` (or `Book.kepub.epub` for
   KEPUB).
3. A change log that lists every edit is saved next to the original in `old/`.

A book with an original in `old/` shows as "cleaned" in the list.

## Stopping and quitting

Esc stops a scan, and the book stays as it was. In a batch, Esc stops between one book and the
next. A save can't be stopped halfway. If you quit while a book is being saved, Sift waits until
the save has finished, so the file on disk is always complete. If a scan seems stuck, press
Ctrl+Q twice to quit at once. That is safe, because a scan only reads the book.

## Safety checks

**Another program changed the book.** Before saving, Sift checks that the book on disk is still
the one it scanned. If another program changed the book while you were reviewing it or editing
its metadata, Sift skips the save, which keeps the other program's changes. Open the book again
to clean the new version.

**Two Sift windows on one folder.** The second window tells you that another one is open. Saves
take turns, so when both windows save at the same moment, one waits for the other. Before saving,
each window also checks that the other one hasn't just saved the same book or taken the same file
name. This works for windows on one computer. If your library is on a network share, use it from
one computer at a time.

**Long file names.** File names can be at most 255 bytes long, and Sift shortens the names it
makes to fit. This mostly matters for long titles in scripts like Chinese, where each character
takes 3 bytes.

## Why `.kepub.epub`?

A Kobo has two engines for showing books. Its KEPUB engine gives faster page turns and reading
stats, and the Kobo only uses it for files whose name ends in exactly `.kepub.epub`. A file
ending in `.epub` opens in the ordinary EPUB engine, and a file ending in just `.kepub` doesn't
show up on the Kobo at all. That is why KEPUB files keep the long ending on disk. Inside Sift
they are listed by title, with KEPUB in the Format column.
