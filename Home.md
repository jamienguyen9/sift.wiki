# Sift

Sift finds and fixes text problems in EPUB ebooks. It shows everything it found in a terminal
app, you choose which fixes to apply, and it saves a clean copy as an EPUB or as a Kobo KEPUB.
It was built for real-world books, especially web novels saved from websites, which tend to
collect site watermarks, stray spaces and broken chapter titles.

This wiki explains how to use Sift, one topic per page. The
[README](https://github.com/jamienguyen9/sift#readme) gives the short version; come here when you
want to know what a feature does, why it works the way it does, or which option to reach for.

![The review screen: problems found in a scraped web novel, grouped by section, with a preview of the highlighted fix](https://raw.githubusercontent.com/jamienguyen9/sift/main/assets/screenshots/review.svg)

## Where to start

New to Sift? Read these in order:

1. [Installing Sift](Installing-Sift): the command, the optional extras, and Nix.
2. [What Sift Fixes](What-Sift-Fixes): the kinds of problems it looks for, and the ones it
   leaves alone on purpose.
3. [The Library](The-Library) or [Cleaning One Book](Cleaning-One-Book): the two ways to run it.
4. [The Review Screen](The-Review-Screen): where you choose the fixes.

The [Map of the App](Map-of-the-App) shows every screen and key on one page.

## Everything else

- **Cleaning:** [Your Rules](Your-Rules), [Cleaning Books Unattended](Cleaning-Books-Unattended),
  [Updating From a Newer Download](Updating-From-a-Newer-Download)
- **Tidying a library:** [Editing Metadata](Editing-Metadata), [Renaming Files](Renaming-Files),
  [Splitting Into Volumes](Splitting-Into-Volumes)
- **Your Kobo:** [Sending to a Kobo](Sending-to-a-Kobo), [Fonts for Your Kobo](Fonts-for-Your-Kobo)
- **Setting it up your way:** [Settings and Themes](Settings-and-Themes)
- **How it handles books:** [HTML Chapters and Saved Scans](HTML-Chapters-and-Saved-Scans)
- **Reference:** [Command-Line Reference](Command-Line-Reference)
- **For contributors:** [How Sift Works](How-Sift-Works), [Security](Security)

## Three promises

- **Your original is never changed.** One-file mode saves the cleaned copy next to the book under
  a new name. Library mode puts the cleaned copy in the book's place and moves the original into
  an `old/` folder, so you can always go back.
- **Only the text changes.** Fixes change the words and spaces of a book. The HTML tags that lay
  out each page stay as they were. If a book's tags are themselves broken, you can choose a
  separate page-structure repair as the last step.
- **You decide.** Anything that might be deliberate (names, dialect, verse, scene breaks) is
  either skipped or listed unticked for you to look at.
