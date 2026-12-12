# Renaming Files

Downloaded books arrive with names like `shadow-slave-1-2500.epub` or `book(3).epub`. Sift can
rename them from their metadata, so every file in your library follows one pattern.

Press `n` in the library and type a pattern. A live preview shows the new name of each book
before anything is renamed.

```
{author} - {series} {index} - {title}    ->  Gu Zhen Ren - Reverend Insanity 01 - Vol. 1.epub
{title}[ by {author}]                    ->  Shadow Slave.epub (no author, so "[ by {author}]" is dropped)
```

## Fields

| Field | Meaning |
| --- | --- |
| `{title}` | The book's title |
| `{author}` | The first author |
| `{authors}` | All authors |
| `{series}` | The series name |
| `{index}` | The number in the series, with a leading zero (`01`) so files sort in order |
| `{year}` | The publication year |

## Missing information

Not every book has a series or a year. Parts that would be empty are dropped: a part between
" - " with no value, and a `[text]` part whose field is empty. So one pattern works for books in a
series and books that stand alone.

## Clean names

Sift also removes website names from titles, and replaces characters that file names can't
contain. If the new name already belongs to another file, Sift adds a number, as in
`Book (2).epub`. The original in `old/` is renamed to match.

## Renaming as you clean

Tick "rename after cleaning" in [Settings](Settings-and-Themes) to rename each book with your
pattern when you clean it. The same pattern names new books sent to your Kobo.
