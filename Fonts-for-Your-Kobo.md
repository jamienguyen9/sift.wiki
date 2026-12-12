# Fonts for Your Kobo

A Kobo can use fonts you add yourself, but it is fussy about them. It needs exactly four styles
per family, can't use the single-file "variable" fonts that Google Fonts often gives you, and its
KEPUB renderer ignores the way modern fonts store kerning. Sift prepares a font family so that it
works properly on the Kobo, and installs it.

## Installing a family

Press `f` in the library, choose the folder where you keep fonts (Sift remembers it), and pick a
font family. Sift reads `.ttf`, `.otf`, `.woff` and `.woff2` files, also inside `.zip` downloads
from Google Fonts or a type foundry, and groups them into families. The right side of the screen
lists the fonts already on the Kobo.

| Key | Action |
| --- | --- |
| `i` | Install the highlighted family on the Kobo |
| `d` | Remove the highlighted family from the Kobo (asks first) |
| `c` / `r` | Change the fonts folder / read everything again |

## What Sift does to a family

- **It picks the four styles a Kobo uses:** Regular, Italic, Bold and Bold Italic. In a family
  with many weights it takes weight 400 for Regular and 700 for Bold. The Bold slots only get
  fonts that really are bold.
- **It turns variable fonts into static ones.** A variable font is a single file that holds every
  weight. The Kobo needs a separate file for each style, so Sift makes the four files from the
  variable one.
- **It applies the Kobo fix** (on by default; there is a checkbox for it, and a setting):
  - It adds an old-style `kern` table. Kerning is the small spacing adjustment between letter
    pairs such as "AV" or "To". Modern fonts keep it in a table called GPOS, which the Kobo's
    KEPUB renderer ignores, so those letters sit too far apart in KEPUB books. Sift copies up to
    10,000 pairs into a `kern` table, plain letters and punctuation first.
  - It renames the family to "KF ..." (a convention from the ebook-fonts project). The fixed
    fonts can then sit next to the originals and the Kobo's own fonts without a name clash.
  - It spells out numbers in the name ("Source Serif 4" becomes "KF Source Serif Four"),
    because the Kobo hides fonts with digits in their name.
- **It installs them.** The fonts go to the `fonts` folder on the Kobo, which Sift creates if
  needed. An older version of the same family is replaced. Restart the Kobo after replacing a font
  so it picks up the new files.

## From the shell

```bash
sift --fonts ~/Downloads/Literata.zip             # check a font: styles, kerning, notes
sift --fonts ~/Fonts --to-kobo                    # install every family in a folder
sift --fonts Lora.zip --out ~/kobo-fonts          # just write the Kobo-ready files
sift --fonts Lora.zip --to-kobo --no-kobo-fix     # copy without the fix
sift --kobo-fonts                                 # what's on the Kobo
```
