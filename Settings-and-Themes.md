# Settings and Themes

## Settings

Press `s` in the library. Your settings are your defaults: Sift uses them to fill in every
dialog, so the choices you usually make are already made, and
[unattended cleaning](Cleaning-Books-Unattended) uses them in place of the dialogs.

They cover:

- the output format (EPUB, KEPUB, or asking each time)
- page-structure repair
- copying to the Kobo, sending as KEPUB, ejecting, and the folder on the Kobo for new books
- the rename pattern, and whether to rename after cleaning
- spelling on or off, the language, and the jargon threshold (unknown words seen this often in a
  book count as its own vocabulary, not as typos)
- saving scans
- the colour theme

Settings are saved in `~/.config/sift/settings.json`. Options you give on the command line take
priority over your settings for that run.

## Themes

The default theme is **galaxy**. Sift comes with five dark themes from
[Posting](https://posting.sh), listed first: **galaxy** (purple and pink on deep blue),
**lantern** (warm amber), **aurora** (mint and violet), **midnight-ember** (orange on near
black) and **neon-reef** (teal and coral). Textual's 21 built-in themes (nord, gruvbox, dracula,
catppuccin, solarized, the light ones...) are there too.

Pick a theme in Settings. The screen changes as you move through the list, so you can see each
theme, and Cancel brings back the one you had. A theme you pick with Ctrl+P > "Change theme" is
saved too. `sift --theme nord` uses a theme for one run without saving it.

### Making your own

Write it in `~/.config/sift/themes.toml`. Settings > **Create example** writes a starter file with
two themes:

```toml
[sepia]
dark = false
primary = "#704214"          # the only required colour; others are worked out from it
background = "#f4ecd8"
surface = "#eadfc8"

[sepia.variables]            # optional: sift's own colours
sift-removed = "#a52a2a" # text a fix deletes (default: the theme's error colour)
sift-added = "#2e6b30"   # text a fix inserts (default: success)
sift-flagged = "#8b6508" # report-only findings (default: warning)
sift-count = "#704214"   # counts in the issue tree (default: accent)
```

The colours you can set are `primary`, `secondary`, `accent`, `foreground`, `background`,
`surface`, `panel`, `boost`, `success`, `warning` and `error`. Colours are written as `#rrggbb`,
`rgb(1,2,3)` or names like `darkorange`.

After editing the file, press **Reload** in Settings. `sift --themes` lists every theme and points
out mistakes in the file.
