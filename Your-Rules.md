# Your Rules

Each website has its own quirks. One adds a credit line to every chapter, another puts
`[TL Note: ...]` asides in the text, and a translator may spell a name the same wrong way every
time. Sift's built-in checks can't know about all of them. A rule is a find-and-replace you write
once, and Sift then applies it to every book.

Rules are kept in `~/.config/sift/rules.toml`. Press `u` in the library to edit them; the editor
checks each rule as you type.

## An example

```toml
[[rule]]
name = "Translator notes in brackets"
find = '\s*\[(?:TL|T/N|TN)(?:\s*note)?\s*:[^\]]*\]'
regex = true
ignore_case = true

[[rule]]
name = "Credit lines"
find = '(?:translator|editor)\s*:\s*\S.*'
regex = true
ignore_case = true
remove_paragraph = true

[[rule]]
name = "Gu Master"
find = "Gu master"
replace = "Gu Master"
whole_word = true
books = ["Reverend*"]
```

The first rule deletes bracketed translator notes wherever they appear. The second deletes whole
paragraphs that are only a credit line. The third fixes a capital letter, but only in books whose
title starts with "Reverend".

## Settings

| Setting | Meaning |
| --- | --- |
| `name` | Label shown in the review (default: the `find` text) |
| `find` | Text to look for (required) |
| `replace` | Text to put in place of the match. Leave it empty or out to delete the match, along with one space next to it |
| `regex` | `find` is a regular expression; `replace` can use `\1` or `\g<name>` |
| `ignore_case` | Capital letters don't matter: "TL Note" also matches "tl note" |
| `whole_word` | Match whole words only: "Gu" matches the word "Gu" and skips the start of "Guard" |
| `selected` | `false` lists the rule's fixes in the review unticked (default `true`: ticked) |
| `remove_paragraph` | Delete paragraphs that consist of one match and nothing else, like credit lines |
| `titles` | Also fix chapter titles and contents labels (default: body text only) |
| `books` | Only use the rule in books whose title or file name matches one of these, like `["Reverend*"]` |

A *regular expression* is a small pattern language for matching text: `\s*` means "any amount of
whitespace", `[^\]]*` means "anything up to a closing bracket". If you only need to match fixed
text, leave `regex` off and write the text as it is.

## How rules behave

- Each rule gets its own group in the first section of the review, **Your rules**. Its fixes
  start ticked or unticked, as the rule's `selected` setting says.
  [Unattended cleaning](Cleaning-Books-Unattended) applies the ticked ones.
- `remove_paragraph` removes a paragraph only when the pattern, matched from the paragraph's
  start, covers the whole paragraph. So "Please support the translator. Then the rain began." is
  kept, because the story goes on after the credit. If such a pattern ends in `.*`, it runs to the
  end of the paragraph and takes the story with it. End it at the sentence instead, with
  `[^.!?]*[.!?]`.
- A heading that a link points to is reported as a note and kept, because removing it would
  break the link. Sift does the same with every junk heading that is a link target.
- Some scrapers hide zero-width characters between words. Rules match across them.
- When a rule and a built-in fix change the same text, the rule's change is used.
- A rule with a mistake in it, such as a bad pattern or an unknown setting, is skipped with a
  warning, and the other rules still run. After you change a rule, the next scan starts fresh,
  because saved scans were made with the old rules.

## Patterns that never finish

A pattern with a repeat inside another repeat, like `(\w+\s?)+`, gets a warning. On a long
paragraph it can take minutes or hours to match, because the regular expression engine tries
every way of sharing the text between the two repeats. Rewrite it with a single repeat if you
can: `[\w\s]+` matches nearly the same text in one pass.

## The editor

The editor lists each rule, or what is wrong with it. It shows a sample text you type, before and
after your rules run. Ctrl+T counts each rule's matches in the highlighted book and shows
examples, and Ctrl+S saves. The first time you open the editor, the file starts with example
rules that are commented out.

## From the shell

```bash
sift book.epub --test-rules                   # counts and examples for each rule
sift book.epub --auto --rules site-rules.toml # another rules file for this run
sift book.epub --no-rules                     # without your rules
```
