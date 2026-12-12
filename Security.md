# Security

Books come from the internet, and a book file is a ZIP full of XML that someone else wrote. Sift
treats every book as untrusted input that may have been built to cause harm, and this page
explains what it guards against and how.

## Booby-trapped books

- **XML tricks.** XML has features, such as entities and DTDs, that let a file pull in other
  files or expand itself. Every XML parse in Sift goes through `book.xml_parser()`, which turns
  off entity expansion, DTD loading and network access. (CVE-2026-41066 showed that lxml's
  defaults could read local files.) Unknown entities are read as plain text, so a "billion
  laughs" file, whose entities expand into each other until memory runs out, has nothing to
  expand. Loose-HTML chapters are read with lxml's HTML parser with network access off, and
  rebuilt element by element.
- **ZIP tricks.** Sift reads the files inside a book straight into memory and writes nothing to
  disk, so a path like `../../.bashrc` inside a book has nowhere to go. Books that would expand
  to more than 1.5 GB are refused, and so are DRM-encrypted books. Font files over 30 MB are
  skipped.
- **Deep nesting.** Pages nested deeper than a fixed limit are refused, so a book can't crash the
  parts of Sift that walk the page tree.
- **Font names.** The file names of installed fonts keep only letters, digits, `-` and `_`.
- **Slow rules.** Rules that can take a very long time to match, like `(a+)+`, get a warning.

`tests/security/test_untrusted_books.py` checks these parser settings against booby-trapped books.

## Your files

Output is written to a temp file first and then moved into place, so a crash never leaves a
half-written book. Originals are never overwritten: one-file mode writes a new file, and library
mode moves the original to `old/`.

## Dependencies

Each minimum version in `pyproject.toml` is a security floor: the oldest release with no known
vulnerability, with the CVE in a comment. Check before lowering one. A few packages Sift doesn't
import itself get floors too (pygments, markdown-it-py, and the grammar extra's network stack).
pip keeps an old copy that is already installed unless something asks for a newer one, and the
floor is that request.

Development and CI use `uv.lock`, which pins exact versions with hashes. CI runs pip-audit on
every push and every Monday. Dependabot opens pull requests that update `uv.lock` (it leaves the
floors alone), and a weekly job moves `flake.lock` to the newest nixpkgs. GitHub Actions are
pinned to commit hashes, so a moved tag can't change what runs.

```bash
uv export --locked --all-extras --no-emit-project --format requirements-txt > locked.txt
uvx pip-audit -r locked.txt --require-hashes --disable-pip   # audit the locked versions
uv lock --upgrade && uv run pytest                           # move everything to the newest
```

When a new CVE comes out:

1. Raise the minimum in `pyproject.toml`, with the CVE in a comment, and run `uv lock`.
2. If `flake.nix` doesn't list the package yet, add it to the matching list there.
3. Run the tests and `nix flake check`. That check fails when nixpkgs has a version older than a
   floor. Until nixpkgs catches up, add a `securityUpdates` entry in `flake.nix` (the urllib3 and
   lxml entries show how). Each entry switches itself off once nixpkgs has the fix.

kepubify, EPUBCheck and Java are separate programs, so keep them updated with your package
manager.

## Privacy

Sift works offline. The one exception is grammar checking with `--lt-public`, which sends your
book's text to languagetool.org. For private books, use `--lt-remote` with your own server, or
`--grammar` alone, which runs LanguageTool on your computer.
