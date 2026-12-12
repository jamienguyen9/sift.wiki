# How Sift Works

This page is for people who want to change Sift or add a check. It explains the path a book takes
through the program, and the one idea that makes safe text fixes possible: the text map.

## Setting up

```bash
git clone https://github.com/jamienguyen9/sift.git && cd sift
uv sync --all-extras          # exact versions from uv.lock (or: pip install -e ".[dev,hunspell]")
uv run pytest                 # about 500 tests, under a minute (tests/README.md is the test plan)
uv run pytest -n auto         # the same in parallel
uv run ruff check . && uv run ruff format .
uv run mypy                   # type check
uv run python assets/screenshots/make_screenshots.py   # redo the README screenshots (a made-up library)
```

With Nix, `nix develop` (or `direnv allow`) gives you a shell with Python and every dependency,
pytest, ruff, epubcheck, kepubify, and a `sift` command that runs the code in `src/`.
`nix flake check` builds the package, runs the tests and lints the code.
[CLAUDE.md](https://github.com/jamienguyen9/sift/blob/main/CLAUDE.md) describes the module layout,
the rules for changes, and the details that tend to surprise people.

## The pipeline

```
EpubBook.load()   book.py     read the ZIP, parse chapters, build Paragraphs
scan()            scan.py     each checker: prepare(book) once, then check(paragraph) -> Findings
group_issues()    scan.py     Issues grouped by (checker, key), sorted into sections
ReviewScreen      tui/        you tick issues, then pick EPUB/KEPUB (+ page-structure repair)
apply_fixes()     apply.py    text edits, then zero-width stripping, then block edits
write_epub()      writer.py   or make_kepub() in kepub.py; writes a temp file, validates, renames
```

`session.py` holds every step except the review itself (cleaning, metadata, splitting, sending to
the Kobo, batches) as plain functions. The command line, the library app and the tests all call
these same functions. Each one returns a `Report`, which is a message with its level, and the
caller decides how to show it. That is why the command line and the app always behave the same.

## The text map

In HTML, the text of one paragraph is often spread over several nodes. For example,
`<p>He said <em>no</em> twice.</p>` keeps "He said " in `p.text`, "no" in `em.text` and
" twice." in `em.tail`.

A check that had to search across those pieces would be hard to write and easy to get wrong. So
`book.py` joins the pieces into one string per paragraph and records which node each piece came
from. Checkers search that plain string and report each problem as character offsets ("replace
characters 8 to 10 with ..."). `apply.py` then writes every changed character back into the node
it came from, so the tags around the text stay exactly as they were.

This is why checkers never edit the book themselves: they only report findings, and one place
(`apply.py`) makes every change.

## When fixes collide

When two findings overlap, the checker with the higher `priority` wins. For example, a
"misspelling" inside a watermark that is about to be deleted is dropped. Fixes that might be
deliberate start unticked, and `--auto` applies exactly the fixes the review screen would have
ticked.

## Adding a checker

Pick the module in `src/sift/checkers/` that fits (a new module must be imported in
`checkers/__init__.py`) and register a class:

```python
@register
class SpaceBeforePercent(RegexChecker):
    """'50 %' -> '50%'."""

    id, section, title = "space_percent", TYPO, "Space before percent sign"
    rx = re.compile(r"(?<=\d) +(?=%)")

    def fix(self, m, para):
        return "", "space before %"  # (replacement, group key[, default])
```

`RegexChecker` runs `rx` over `para.visible`, which is the paragraph's text with stray zero-width
characters taken out. For anything more complex, subclass `Checker` and yield `Finding`s from
`check(para)`, and use `prepare(book, cfg)` for statistics about the whole book. Set
`default_selected = False` if the fix could be deliberate, so it starts unticked, and
`languages = {"en"}` if it only makes sense in some languages.

Every new check needs two tests: one that it finds the problem, and a "red herring", similar text
that it must leave as it is. The red herring is what keeps a check from becoming overeager.

## Testing against real books

Real books always turn up cases the tests missed. So compare Sift's report on a few real books
before and after a change, and check the output with EPUBCheck:

```bash
git stash && sift book.epub --report-only > before.txt && git stash pop
sift book.epub --report-only > after.txt
diff before.txt after.txt                 # every difference should be intended
java -jar epubcheck.jar book.fixed.epub   # must not add errors
```

When a real book shows a false positive (something flagged that isn't a mistake), copy the
smallest piece of text that triggers it into a sample in `tests/support/samples.py`, and add a
test that checks it stays unflagged.
