# Cleaning One Book

Give Sift a file name and it works on just that book, without the library. This is handy for a
book you just downloaded, for trying Sift out, or for scripts. Unlike library mode, one-file mode
never moves or replaces anything: the cleaned copy is saved next to the book under a new name.

```bash
sift book.epub                 # review, then write book.fixed.epub next to the original
sift book.epub --report-only   # print what it found, change nothing
sift book.epub --auto          # apply the fixes that start ticked, no review
```

## What gets written

The cleaned book is `book.fixed.epub` (or `book.fixed.kepub.epub`), next to the original. Use
`-o PATH` to choose another name, or `-o folder/` to put it in a folder.

Each fixed copy comes with a change log that lists every edit. It is saved as
`changes/book.fixed.epub.changes.json`, in a `changes/` folder next to the book, which Sift makes
the first time it needs it. With the logs in their own folder, the book folder holds only books.
The log is also what makes [Updating From a Newer Download](Updating-From-a-Newer-Download)
possible later.

## One job per run

Each run of `sift` does one job. The options that choose the job (`--auto`, `--report-only`,
`--meta`/`--set`, `--chapters`, `--split`, `--test-rules`, `--fonts`, `--dir`...) can't be
combined. If you give two of them, Sift says which ones clash and stops before reading or writing
anything.

## Reports and scripts

The report goes to standard output. Progress bars, notes and warnings go to standard error. That
way `sift book.epub --report-only > report.txt` saves just the report, and two reports can be
compared with `diff`:

```bash
sift book.epub --report-only --context    # with examples and each check's name
sift book.epub --report-only > before.txt
```

`--context` shows the name of each check, which is what `--skip` takes when you want
[unattended cleaning](Cleaning-Books-Unattended) to leave some fixes out.

Every option is listed in the [Command-Line Reference](Command-Line-Reference).
