# Map of the App

This tree lists every screen and what you can do there. Each line is an action, with its key in
brackets. Lines indented under an action belong to the screen or dialog that action opens. For
example, Enter in the library opens the review screen, and Ctrl+A on the review screen opens the
dialog where you save the book.

Esc closes any dialog and stops a scan. `sift book.epub` starts on the review screen for that
book and skips the library.

```text
sift (library: the books in your folder)
├── Clean the highlighted book (Enter)
│   └── Review screen
│       ├── Move, open a group (arrows, Enter)
│       ├── Tick or untick a fix or group (x / Space)
│       ├── Tick all / none in this section (a / n)
│       ├── Type your own fix (e)
│       ├── Ignore a spelling (i)
│       ├── Edit metadata (m)
│       ├── Help (?)
│       ├── Leave without changing the book (q)
│       └── Apply (Ctrl+A)
│           ├── Also repair page structure (tick box)
│           ├── Copy to your Kobo (tick box, when one is connected)
│           └── Save as EPUB or KEPUB (buttons)
├── Mark or unmark a book (Space)
├── Mark all books shown (a)
├── Clean the marked books, no review (b)
│   └── Clean as EPUB or KEPUB, repair page structure (buttons, tick box)
├── Update from a newer download (d)
│   └── Pick the file, then review only the new text
├── Edit metadata (m)
│   └── Save (Ctrl+S)
├── Split into volumes (v)
│   ├── Add the highlighted chapter to the ranges (Enter)
│   └── Split (Ctrl+S)
├── Send to Kobo (k)
│   └── Send as KEPUB or EPUB, eject when done (buttons, tick box)
├── Rename files from metadata (n)
├── Fonts for your Kobo (f)
│   ├── Install on the Kobo (i)
│   ├── Remove from the Kobo (d)
│   ├── Choose the fonts folder (c)
│   └── Reload (r)
├── Your rules (u)
│   ├── Count matches in the book (Ctrl+T)
│   └── Save (Ctrl+S)
├── Search (/)
├── Sort (o)
├── Refresh the list (r)
├── Choose another books folder (c)
├── Settings (s)
│   ├── Theme, output format, Kobo folder, rename pattern, language
│   ├── Clear saved scans (button)
│   └── Save (Ctrl+S)
├── Messages shown so far (l)
├── Help (?)
├── Command palette: every action by name (Ctrl+P)
└── Quit (q)
```

You don't need to memorise this. Every screen has `?` for help, which lists that screen's keys,
and Ctrl+P opens a command palette where you can search for any action by name.
