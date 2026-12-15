# bible

A tiny command-line tool for fetching ESV or NET Bible passages.

```
bible luke 2:1-5
bible psalm 29:1-10
bible psalm 150
bible 'John 3:16; Romans 8:28'
bible -t net John 3:16
bible --books nt        # list the books, to jog your memory
bible John 3:16 -b      # show it and bookmark it
bible --bookmarks       # list your bookmarks
bible --open 1          # show bookmark 1 again
bible --cached          # list the passages you've already looked up
```

## Installation

Requires Python 3 (standard library only — no `pip install`, no virtualenv).

```sh
git clone https://github.com/DerailleurAgile/bible-cli.git
cd bible-cli
```

Then put the `bible` script on your `PATH`. A symlink keeps it in sync with
the repo, so `git pull` is all it takes to update:

```sh
mkdir -p ~/.local/bin
ln -s "$PWD/bible" ~/.local/bin/bible
```

Make sure `~/.local/bin` is on your `PATH` (add to `~/.bashrc` if needed):

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Check it works:

```sh
bible --help
```

## Setup

The NET Bible (`-t net`) needs no setup. For the ESV (the default):

1. Get a free API key from <https://api.esv.org/> (create an account, then
   **Account → Create API Application**).
2. Put it in your environment:

   ```sh
   export ESV_API_KEY=your-key-here
   ```

   Add that line to `~/.bashrc` to make it permanent.

## Bookmarks

Add `-b` (or `--bookmark`) to any lookup to save it, with an optional note:

```sh
bible romans 8:28-39 -b --note "for the hospital visit"
bible -t net psalm 23 -b
```

`bible --bookmarks` lists them, numbered:

```
1  Romans 8:28–39  ESV  2026-12-14
   for the hospital visit
2  Psalms 23:1–6   NET  2026-12-14
```

`bible --open N` shows bookmark N again in the translation it was saved in
(pass `-t` to read it in the other one), and `bible --delete N` removes it.
Bookmarking a passage that's already saved updates its note instead of
adding a duplicate.

Bookmarks live in `~/.local/share/bible/bookmarks.json` (or
`$XDG_DATA_HOME/bible/`). It's plain JSON, so it's easy to back up or edit
by hand.

## Options

| Flag                 | Effect                                                |
| -------------------- | ---------------------------------------------------- |
| `-t`, `--translation` | `esv` (default) or `net`                             |
| `--books [ot\|nt]`  | list the Old or New Testament books (both if omitted), with chapter counts |
| `--cached [ot\|nt]` | list the passages you've looked up, grouped by book in canonical order |
| `-b`, `--bookmark`   | bookmark the passage being shown                      |
| `--note TEXT`        | a note to keep with `--bookmark`                      |
| `--bookmarks`        | list your bookmarks                                   |
| `--open N`           | show bookmark N again                                 |
| `--delete N`         | remove bookmark N                                     |
| `--no-verse-numbers` | hide verse numbers                                    |
| `--no-headings`      | hide section headings (ESV only)                      |
| `--footnotes`        | include footnotes (ESV only)                          |
| `--no-copyright`     | hide the trailing `(ESV)` / `(NET)` tag               |
| `--width N`          | wrap at N columns (default: terminal width, max 80)   |
| `--no-cache`         | fetch fresh text instead of the saved copy            |
| `--raw`              | print the raw JSON response                           |

## Notes

- Every passage you look up is saved under `~/.local/share/bible/passages/`
  (or `$XDG_DATA_HOME/bible/passages/`) and never expires (the text doesn't
  change), so repeated lookups are instant and work offline. `bible --cached`
  lists them by book, with the translations each is saved in. They're kept
  out of `~/.cache` on purpose: cleanup tools treat that as disposable, and
  this is your reading history. An old `~/.cache/bible/` is moved over
  automatically.
- After each passage, a line such as `[from saved copy]` or
  `[fetched from api.esv.org]` says where it came from. It goes to stderr,
  so `bible john 3:16 > verse.txt` saves just the passage.
- Scripture quotations are from the ESV® Bible, copyright © Crossway.
  Usage is subject to the ESV API terms at <https://api.esv.org/>.
- NET passages come from the NET Bible API at <https://labs.bible.org/>.
  It has no section headings, and it doesn't serve the NET's translators'
  notes, so `--footnotes` and `--no-headings` don't apply. Scripture quoted
  by permission. Quotations designated (NET) are from the NET Bible®
  copyright ©1996, 2019 by Biblical Studies Press, L.L.C. All rights
  reserved.
