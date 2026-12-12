# Cleaning Books Unattended

Reviewing every fix is worth it for a book you care about, but not for twenty books at once.
Unattended cleaning applies the fixes that start ticked on the review screen, without showing it.
Because only the safe fixes start ticked (see [What Sift Fixes](What-Sift-Fixes)), this gives
you most of the benefit with none of the effort.

## In the library

Mark books with Space (or press `a` to mark all of them), press `b`, and choose EPUB or KEPUB.
Sift cleans each book with the fixes that start ticked on the review screen. For a book you have
reviewed before, it uses the choices you made then.

The dialog has three more options:

- **Repair page structure**, as in the final dialog of the review.
- **Rename the files** with your rename pattern (see [Renaming Files](Renaming-Files)).
- **Copy everything to your Kobo**, which is ejected once, at the end (see
  [Sending to a Kobo](Sending-to-a-Kobo)).

When the batch finishes, a report says what happened to each book. If one book fails, that book
stays as it was and Sift goes on with the rest. Esc stops the batch between one book and the
next.

## From the shell

```bash
sift --auto *.epub                       # each file saved as name.fixed.epub
sift --auto *.epub --format kepub        # as KEPUB
sift --auto *.epub --to-kobo             # then copy them to the Kobo and eject it
sift book.epub --auto --skip 'repeat:was was'   # leave some fixes out
```

`--skip` takes a check's name, and optionally one group in it, as `CHECK:GROUP`. To find the
names, run `sift book.epub --report-only --context`, which prints each check's name next to its
findings. You can give `--skip` several times. If a pattern matches nothing in a book, Sift says
so, which catches typos in the name.
