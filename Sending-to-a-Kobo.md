# Sending to a Kobo

When a Kobo e-reader is plugged into your computer, it shows up as a USB drive. Sift can copy
books onto it for you, in Kobo's own KEPUB format if you like, replace older copies so you keep
your reading position, and eject the Kobo safely when it is done.

## Sending books

Plug in your Kobo and tap **Connect** on its screen. There are two ways to send books:

- Press `k` in the library and choose **Send as KEPUB** (recommended) or **Send as EPUB**.
  "Eject the Kobo when done" is ticked to begin with. `k` sends the marked books, or the
  highlighted one if none are marked.
- Tick **Copy to (your Kobo) and eject it** in the final dialog after reviewing fixes, or in the
  `b` dialog. The box appears while a Kobo is connected. With "Send as KEPUB" on in
  [Settings](Settings-and-Themes) (it is on by default), the box says **as KEPUB**, and the Kobo
  gets a KEPUB copy even if you saved the book as EPUB.

From the shell, `sift --auto *.epub --to-kobo` cleans books and sends them in one go.

Why KEPUB? See [Why `.kepub.epub`?](The-Library#why-kepubepub) on the library page.

## File names on the Kobo

The Kobo's storage uses the FAT file system, which can't store some characters in file names
(`: ? * " < > |`). Sift replaces them in the name it uses on the Kobo, so `Re:Zero.epub` arrives
as `Re-Zero.epub`.

New books go into the **Folder on the Kobo** from Settings (or the top of the drive if that
setting is empty), named with your [rename pattern](Renaming-Files) if you have one.

## Replacing a book that is already there

A Kobo remembers your place in a book by the book's file path. If an updated book arrived as a
second file, you would have two copies and lose your place in the new one. So when the book is
already on the Kobo, Sift replaces that copy in place. It decides like this:

1. **Same file name:** a file with the same name, in any folder on the Kobo, is replaced. If its
   title, authors or place in a series show that it is a different book ("Volume 1.epub" from
   another series), it stays, and the new book gets a name of its own.
2. **Same book, other name:** a file with a different name but the same title, authors and place
   in a series is the same book under another name. Sift replaces it with the new copy, as long as
   you haven't started reading it. If you have, or if Sift can't tell, both stay and Sift tells
   you. This is the one case where Sift deletes a file you already had: an unread second copy of
   the same book, on the Kobo.
3. **Not enough to go on:** books without a real title or author are only matched by file name.
   If the book you are sending is itself stored on the Kobo, Sift leaves that file as it is.

To tell whether you have started a book, Sift reads the Kobo's own library database, looking for
a reading position or notes.

## Copying safely

The copy is written to a temporary file on the Kobo first and then renamed into place. If the
cable comes out halfway, the old book is still there and whole; you never end up with a
half-written book.

## Finding and ejecting the Kobo

Sift finds the Kobo by looking for the hidden `.kobo` folder on a connected drive, on Linux,
macOS and Windows. To eject it, Sift uses `udisksctl`, `gio` or `umount` on Linux, `diskutil` on
macOS and Explorer on Windows. If ejecting fails, Sift says so; eject it from your file manager
instead.

If your Kobo is mounted somewhere unusual, set `SIFT_KOBO=/path/to/kobo`. The same variable lets
you try these features without a Kobo: point it at any folder that contains a `.kobo` folder.
