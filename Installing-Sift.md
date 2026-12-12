# Installing Sift

Sift is a Python program that you run from a terminal. Installing it gives you a `sift` command
that works from any folder, the same way `git` does. You need Python 3.11 or newer.

## With uv or pipx

[uv](https://docs.astral.sh/uv/) and [pipx](https://pipx.pypa.io) both install a Python program
into its own private environment, so its libraries never clash with anything else on your
computer. Pick whichever you already have:

```bash
git clone https://github.com/jamienguyen9/sift.git

# with uv
uv tool install "./sift[hunspell]"
uv tool update-shell              # once, then open a new terminal

# or with pipx
pipx install "./sift[hunspell]" && pipx ensurepath
```

The `update-shell` and `ensurepath` steps add the folder where these tools put commands to your
PATH, which is the list of folders your terminal searches when you type a command name.

## Extras

The part in square brackets, `[hunspell]`, is an *extra*: an optional piece you choose to
install. Sift has two, plus one separate program it can use:

- **`hunspell`** adds a second spelling dictionary, so fewer correct words get flagged as
  misspellings. It is worth having, which is why the commands above include it.
- **`grammar`** adds grammar checks with LanguageTool. It needs Java 17 or newer:
  `uv tool install "./sift[hunspell,grammar]"`.
- **[kepubify](https://pgaskin.net/kepubify/)** is a separate program that converts books to
  Kobo's KEPUB format. If it is on your PATH, Sift uses it for the best KEPUB output. Without it,
  Sift uses its own built-in converter.

## With Nix

The repository is a Nix flake, for Linux and Apple Silicon Macs:

```bash
nix run github:jamienguyen9/sift                # try it without installing
nix profile install github:jamienguyen9/sift    # install it
nix run github:jamienguyen9/sift#sift-full -- --grammar book.epub   # with grammar checks (adds Java)
nix develop                                     # in a checkout: a shell for working on Sift
```

The Nix package already includes the Hunspell dictionary and kepubify. It also adds Sift and its
icon to your desktop's app launcher. Opened from the launcher, Sift starts in a terminal, either
in library mode or on the EPUB file you opened with it. Building the package runs the test suite,
so a package that builds is one whose tests passed.

For NixOS or home-manager, add `sift.overlays.default` to `nixpkgs.overlays` and install
`pkgs.sift-epub` (or `pkgs.sift-epub-full`). The overlay calls the package `sift-epub` because
nixpkgs already has a `pkgs.sift`, which is an unrelated tool.

## If `sift` runs the wrong program

There is an older, unrelated grep-like tool also called [sift](https://github.com/svent/sift). If
you have both, typing `sift` runs whichever one comes first on your PATH. `python -m sift` always
runs this one.

Next: [What Sift Fixes](What-Sift-Fixes).
