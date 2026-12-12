# Splitting Into Volumes

Very long web novels are slow to open and page through on an e-reader. A book with 3,000 chapters
can take seconds to turn a page, and its table of contents is too long to scroll through.
Splitting it into volumes of a few hundred chapters each makes every volume quick to use, and the
volumes still sit together as one series on your reader.

## Choosing the ranges

Press `v` in the library. The dialog lists every chapter with its number. Type one volume per
line:

```
1-500: Demon Never Changes      a range, with an optional volume name
501-1000
1001-                           from chapter 1001 to the end
```

You can also type `every 500` to get volumes of 500 chapters each. Pressing Enter on a chapter
in the list types its number for you. A live preview shows each volume, or explains what is wrong
with the ranges. Gaps between ranges are allowed (with a warning), so you can also pull out just
the chapters you want.

## What Sift does

- **Chapter numbers.** Sift takes chapter numbers from the chapter titles ("Chapter 12",
  "12: Title") when the book numbers its chapters consistently. Otherwise it numbers them 1, 2, 3
  in reading order. `--chapters` shows which numbering it used.
- **Front matter in every volume.** The cover and any other pages before chapter 1 go into every
  volume. Unnumbered pages after that, such as side stories, stay with the chapter just before
  them.
- **Each volume is its own book.** Each volume gets its own title, from the pattern
  `{title} Vol. {n}` (you can also use `{first}`, `{last}` and `{name}`). The book's title
  becomes the series name, and each volume gets its number in the series and its own identifier,
  so e-readers treat the volumes as separate books in one series.
- **Nothing left dangling.** Sift updates each volume's table of contents and the links between
  chapters, and drops images a volume doesn't use.
- **Whole files only.** A volume never cuts a chapter file in half.

In the library, the volumes (`Book Vol. 1.epub` and so on) take the book's place, and the book
moves to `old/`.

## From the shell

From the shell, the volumes are written next to the book, and the book stays as it is:

```bash
sift book.epub --chapters                       # list chapters and their numbers
sift book.epub --split "1-500, 501-1000, 1001-"
sift book.epub --split "every 400" --split-title "{title} Part {n}"
```
