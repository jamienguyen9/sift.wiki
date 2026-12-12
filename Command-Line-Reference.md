# Command-Line Reference

Every option of the `sift` command, grouped by what it is for. `sift --help` prints the same list
in your terminal.

```bash
sift                    # library mode (see The Library)
sift book.epub          # one book (see Cleaning One Book)
sift book.epub OPTIONS
```

Each run does one job. The options that choose a job (`--auto`, `--report-only`,
`--meta`/`--set`, `--chapters`, `--split`, `--test-rules`, `--fonts`, `--kobo-fonts`, `--dir`...)
can't be combined; Sift says which ones clash and stops before reading or writing anything.

## Library

| Option | What it does |
| --- | --- |
| `--dir PATH` | Open the library on another folder (remembered) |
| `--forget-dir` | Forget the saved library folder |

## Cleaning

| Option | What it does |
| --- | --- |
| `--auto` | Skip the review screen and apply the fixes that start ticked (works with several files) |
| `--format epub\|kepub` | Output format for `--auto` (default: your setting, or else the book's own format) |
| `--skip CHECK[:GROUP]` | With `--auto`: leave out these fixes, e.g. `--skip 'repeat:was was'` (repeatable) |
| `--to-kobo` | With `--auto`: copy the cleaned books to the connected Kobo, then eject it if your settings say so. The Kobo gets KEPUB when your settings ask for it, or whatever `--format` says; your own files keep their format |
| `--update CLEANED` | The book is a newer download of `CLEANED`: repeat its fixes and metadata, and review only the new text |
| `-o PATH` | Output file, or a folder (ending in `/`, made if needed) to put `book.fixed.epub` in |

## Reports

| Option | What it does |
| --- | --- |
| `--report-only` | Print the report and exit, changing nothing |
| `--context` | With `--report-only`: show each check's name (for `--skip`) and examples from the book |
| `--examples N` | With `--context`: examples per group (default 3) |

## Scan settings

These also work in library mode.

| Option | What it does |
| --- | --- |
| `--lang en-GB` | Language (default: the book's own setting) |
| `--no-spelling` | Skip the spelling check |
| `--grammar` | Run LanguageTool on this computer (`--lt-remote URL` and `--lt-public` use a server) |
| `--lt-spelling` | With `--grammar`: also keep LanguageTool's spelling matches (off by default, since Sift's own spelling check covers spelling) |
| `--ignore-words FILE` | A file of extra words to accept as correct |
| `--spell-freq-ignore N` | Treat unknown words that appear N or more times as jargon (default 5, 0 = off) |
| `--rules FILE` / `--no-rules` | Use another rules file / skip your rules for this run |
| `--no-cache` / `--clear-cache` | Scan again / delete all saved scans |

`--lt-public` sends your book's text to languagetool.org. For private books, use `--lt-remote`
with your own LanguageTool server.

## Other jobs

| Option | What it does |
| --- | --- |
| `--test-rules` | Show what your rules would change in a book, without changing it ([Your Rules](Your-Rules)) |
| `--meta` | Open the metadata form for one book ([Editing Metadata](Editing-Metadata)) |
| `--set FIELD=VALUE` | Change one metadata field without the form (repeatable) |
| `--chapters` | List the chapters and their numbers (for choosing split ranges) |
| `--split RANGES` | Split into volumes, e.g. `"1-500, 501-"` or `"every 500"` ([Splitting Into Volumes](Splitting-Into-Volumes)) |
| `--split-title PATTERN` | Volume title pattern (default `{title} Vol. {n}`) |
| `--fonts PATH...` | Check fonts; add `--to-kobo` to install them or `--out DIR` to write them ([Fonts for Your Kobo](Fonts-for-Your-Kobo)) |
| `--no-kobo-fix` | With `--fonts`: copy fonts without the Kobo fix |
| `--kobo-fonts` | List the fonts on the connected Kobo |
| `--theme NAME` / `--themes` | Colour theme for this run / list the themes and check themes.toml |

## Output streams

The report goes to standard output. Progress bars, notes and warnings go to standard error. So
`sift book.epub --report-only > report.txt` saves just the report.

## Environment variables

| Variable | What it does |
| --- | --- |
| `SIFT_KOBO` | Treat this folder as the connected Kobo (an unusual mount point, or testing with a folder that contains `.kobo/`) |
| `XDG_CONFIG_HOME` / `XDG_CACHE_HOME` | Where settings and saved scans live (default `~/.config` and `~/.cache`) |
