# Changelog

Notable implemented changes to the application are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.7] - 2026-12-31

### Added

- LaTeX highlighting for `.tex`, `.latex`, `.ltx`, `.sty` and `.cls` files,
  Markdown code fences and Quarto chunks, including raw `{=latex}` blocks.

### Documentation

- Documented LaTeX file detection, `--syntax latex` and code block labels.

## [0.6.6] - 2026-11-30

### Added

- Quarto documents (`.qmd`) open as Markdown, and their chunks (`{python}`,
  `{python echo=false}`) are highlighted as their language.

### Fixed

- `Ctrl+Delete` deletes as in VS Code: two or more spaces after the caret
  delete only the spaces (the next word or symbol, such as `=`, went with
  them), and at a line end it deletes the line break with the next line's
  indentation (it deleted only the line break).
- `Ctrl+Backspace` deletes as in VS Code: two or more spaces before the caret
  delete only the spaces (the word before them went with them).

### Documentation

- A click on a diagram of the book shows it enlarged to the window; a click
  or Esc closes it.
- The Command Line page says that Quarto documents are Markdown.

## [0.6.5] - 2026-11-15

### Fixed

- Moving the pointer onto the scroll sliders no longer shows the resize
  arrow: the right and the bottom edges no longer resize the window. Every
  corner resizes it both ways; the left and the top edges as before.

## [0.6.4] - 2026-11-11

### Fixed

- The caret is no longer hidden under the horizontal slider after moving or
  paging down.
- Dragging the horizontal slider after scrolling past the widest line keeps
  the slider under the pointer.

## [0.6.3] - 2026-11-10

The release polishes the scroll bar experience.

### Added

- A horizontal slider over the bottom of the text once the file is loaded
  and a row wider than the view is drawn: drag it, or press its track to
  jump there (the caret stays). It spans the widest row drawn since the file
  was opened, as in VS Code; rows going past the view are bounded without
  laying them out, so dragging always reaches their end.
- The executable carries version information from `Meta/AppMeta.json`, shown
  in its Properties (Details): File Version, Product Version, Product Name,
  File Description and Original Filename.

### Changed

- Read-only mode (`--read-only` or `File: Toggle Read-Only`) shows the path in
  the title strip and `RO: read-only` on the status line in orange (`Read-only`
  in the empty state). Files read-only for other reasons (malformed UTF-16, a
  read error) are shown as before.

### Fixed

- The scroll slider can be dragged when the window is not maximized: the
  resize border at the right edge took the mouse. Beside the slider, the
  right edge resizes over the title strip and the status line; the corners
  resize as before.

### Documentation

- The Performance page of the book shows the results of 0.6.0 (was 0.2.0).
- The book's sidebar heading is the book title (from `Meta/AppMeta.json`).
- The book's search box: on wide windows it stays in the header and widens
  while searching; Esc, a click elsewhere or Tab closes it (without
  reopening on reload); Up and Down select results and the selection is
  visible; opening it keeps the reading position; the clear button clears
  the results; on narrow windows the open box no longer shows the title
  through it.
- The book's header shows its logo (it was missing).
- The Configuration page says that invalid YAML ignores the whole file; an
  invalid setting keeps only its own default.

## [0.6.2] - 2026-11-02

This version brings awareness of 3rd party changes to the file loaded in the editor.  
In case of a change, the editor asks the user whether to _Reload_ the new file and
discard the current state, or to _Save Current_ and overwrite the file with the current
state.

### Added

- Changes by other programs are noticed at once, also while editing (one
  thread waits for change notifications of the file's folder; no polling).
  The status line asks `<name> changed on disk.   R: Reload   S: Save Current`:
  `R` shows the disk version with a fresh undo history, keeping the caret
  and the scroll position; `S` saves your text over it. A deleted file gives
  a notice, and the next save recreates it.

### Changed

- Renamed the file-copy commands to `File: Copy File Name` and
  `File: Copy File Path`; command IDs and shortcuts are unchanged.
- A save that finds the file changed on disk asks `R: Reload   S: Save Current`
  (was `O: Overwrite   Esc: Cancel`).

## [0.6.1] - 2026-11-01

### Added

- `File: Copy Path of Active File` (`Ctrl+K P`, as in VS Code) copies the
  full path of the file; `File: Copy Name of Active File` copies its name.

## [0.6.0] - 2026-10-30

This release brings a _Spell Checker_ with a keyboard focused flow for correcting
misspelled words.  
This version also optimizes text operations to make work smoother and faster, even
with thousands of cursors.

### Added

- Spelling for plain text and Markdown prose (US English), off by default:
  `spelling.enabled`, `View: Toggle Spelling` or `--spelling
  off|builtin|hunspell|windows`. Misspelled words of the visible rows get a
  blue wavy underline and a status line hint; `Ctrl+.` shows suggestions
  first (`Ctrl+.`, `Enter` fixes a word in one undo step), Add to Dictionary
  and Ignore; `F8` / `Shift+F8` select the next / previous misspelling.
  Markdown code, links, HTML and front matter are skipped, from verified
  syntax trees. Spelling runs on its own thread, started after the first
  frame; with spelling off nothing runs.
- Spelling engines (`spelling.engine`): a built-in word list, Hunspell
  (`spellbook`, MPL-2.0) with the SCOWL-based `en_US` dictionary shipped in
  `Dictionaries/` (license kept; `spelling.hunspell` names another pair) and
  the Windows spell checker (COM loaded at run time; no new imports). An
  engine that cannot start falls back to the built-in one with a notice.
  Added words are kept in `UserSettings/Spelling/en_US.txt`.

### Changed

- Choice lists of the Command Palette (Change Language Mode, Go to Symbol,
  Go to Line) no longer show a favorites star: only commands can be
  favorites. The Spelling palette separates suggestions from commands with a
  line.
- A file with the Windows Read-only attribute is not saved and nothing is
  written: the unsaved dot turns orange and the status line asks to clear
  the attribute and save again. The editor never changes attributes; the
  attribute is checked only when saving.
- A file whose lines end with a lone CR shows a status line notice that it
  is displayed as one line.
- Whole Word keeps combining marks (accents) with their word, as VS Code.
- Many carets or selections on one line: drawing, `Up` / `Down`,
  `Ctrl+Alt+Up` / `Ctrl+Alt+Down`, `Tab`, `Ctrl+Shift+K` and `Enter` read
  each line once instead of once per caret (10,000 carets on one row: about
  0.02 ms instead of 130-210 ms to draw, 15 ms instead of 240 ms to move).
- Copying or cutting one large selection makes one full copy fewer.
- Clipboard retries wait at most 20 ms (was 50 ms) on the UI thread.
- The undo history counts the selections of each step in its memory limit.

### Fixed

- After a failed save whose file stayed unchanged (access denied, file in
  use), the temporary copy is deleted and the cause is named.
- `Enter` after an opening bracket past 64 KiB on a line indents by the text
  before the caret, not by the text at the 64 KiB scan limit.
- A scrolled panel (Keyboard Shortcuts, About) fills the window after it
  grows.
- The status line says `1 line` (and `1 line skipped`) instead of `1 lines`.

### Documentation

- New Spelling and Configuration pages: what spelling checks, its keys,
  engines and user dictionary; every setting of `RoyiTextEditor.yaml` with
  its default, values and remarks, and a complete commented file.
- Saving a read-only file, CR-only files, Whole Word with accents, and
  regular expressions with look-around: line breaks written as `\n`, and
  heavy backtracking on very long lines.
- New Files and Saving page: saving and conflicts, read-only files (with a
  screenshot), encodings and line breaks, large files and long lines.

### Performance

| Operation                                    | Before     | 0.6.0     |
| -------------------------------------------- | ---------- | --------- |
| Draw 10,000 carets on one row                | 134-190 ms | 0.02 ms   |
| Draw 10,000 selections on one row            | 214 ms     | 0.02 ms   |
| `Up` / `Down` with 10,000 carets on one row  | 242 ms     | 15 ms     |
| `Tab` with 10,000 carets on one row          | 112 ms     | 1.7 ms    |
| `Enter` with 10,000 carets on a code line    | 17.6 ms    | 4.2 ms    |
| `Ctrl+Shift+K` on 2,000 separate lines       | 102 ms     | 67 ms     |
| Copy 64 MiB (C03)                            | 112.7 ms   | 101.2 ms  |
| Copy 64 MiB (C03), peak memory               | 522.9 MiB  | 491.0 MiB |
| UI wait for a clipboard held by another app  | 50 ms      | 20 ms     |

Carets, selections and `Ctrl+Shift+K`: release probes of the operation
alone, without paint. C03: same-session A/B with 0.5.2. Clipboard: the
retry limit.

| Question                                  | Scenario                                  | Measure             | Result    |
| ----------------------------------------- | ----------------------------------------- | ------------------- | --------- |
| How fast does it start?                   | Open an empty file                        | Time to first frame | 25.0 ms   |
| How light is it?                          | Open an empty file                        | Peak memory         | 5.2 MiB   |
| How fast does a normal code file open?    | Open an 8 MiB Python file                 | Time to first frame | 24.5 ms   |
| Does a huge file still open instantly?    | Open a 256 MiB log file                   | Time to first frame | 27.5 ms   |
| How long until all of it is loaded?       | Open a 256 MiB log file                   | Time to load fully  | 93.1 ms   |
| What memory does a huge file cost?        | Open a 256 MiB log file                   | Peak memory         | 267.2 MiB |
| Does a pathological file break it?        | Open a 64 MiB file with one line          | Time to first frame | 25.6 ms   |
| Are commands instant?                     | Show the Command Palette                  | Key to frame        | 0.44 ms   |
| Is typing instant in a big file?          | Type in an 8 MiB Python file              | Key to frame        | 0.43 ms   |
| Is pasting a lot of text fast?            | Paste 1 MiB into an 8 MiB Python file     | Key to frame        | 2.47 ms   |
| Is scrolling smooth?                      | Scroll and jump in an 8 MiB Markdown file | Missed refreshes    | 0.0 %     |
| Is multi-cursor editing instant at scale? | Type at 10,000 carets                     | Key to frame        | 4.37 ms   |

Medians of the Performance Benchmark v1 on an AMD Ryzen 9 9950X (Windows 11);
full results in `Performance.md`.

- With spelling on, the first marks of a 1 MiB text file follow the first
  frame by 12.4 ms; scrolling shows complete marks within 5.3-5.9 ms (p95)
  and `F8` selects a misspelling 4 MiB ahead in 38.7 ms. With spelling off
  nothing runs.
- Startup, scrolling, typing, pasting and multi-cursor editing are as fast
  as in 0.5.2 (same-session A/B).

## [0.5.2] - 2026-10-30

### Fixed

- The scroll slider no longer disappears when a file that fits the window
  is scrolled back to the top; it shows whenever the view can scroll (every
  file of more than one line).

## [0.5.1] - 2026-10-28

This version aligns the Search Box with VS Code's behavior.
The version adds tooltips and shortcuts which match VS Code.

### Added

- INI syntax highlighting (`tree-sitter-ini`, Apache License 2.0) for `.ini`,
  `.cfg` and `.inf` files and `.editorconfig`, `.gitconfig` and `.gitmodules`:
  sections, keys, `=` and `;` / `#` comments. Sections are the symbols of Go to
  Symbol; Toggle Line Comment uses `;`. `--syntax ini` (alias `dosini`) and
  Change Language Mode select it.
- Tooltips on the search box, with VS Code's texts: resting the pointer on a
  field, button or option for half a second shows its name and key (for
  example `Match Case (Alt+C)`, `Next Match (Enter)`). Pointer moves cost
  nothing while the box is closed.

### Changed

- The arrow that shows or hides the replace field of the search box is about
  twice as large.

### Documentation

- The supported languages in the syntax highlighting page list Batch and INI.

## [0.5.0] - 2026-10-28

This release focuses on feature parity with VS Code on text operations 
and related shortcuts. 
The release brings a scroll slider as a hint for the relative location 
withing the document.

### Added

- VS Code's Basic Editing commands with their keys: Move Line Up / Down
  (`Alt+Up` / `Alt+Down`), Copy Line Up / Down (`Shift+Alt+Up` /
  `Shift+Alt+Down`), Delete Line (`Ctrl+Shift+K`), Insert Line Below / Above
  (`Ctrl+Enter` / `Ctrl+Shift+Enter`), Indent Line (`Ctrl+]`), Outdent Line
  also on `Ctrl+[`, Add / Remove Line Comment (`Ctrl+K Ctrl+C` /
  `Ctrl+K Ctrl+U`) and Scroll Page Up / Down (`Alt+PgUp` / `Alt+PgDn`).
  Moving, copying and deleting lines copy no text: they take the same time
  for any line or file size.
- Go to Line/Column (`Ctrl+G`): `N`, `N:C` or `N,C`, `-N` from the end; the
  view previews the line, `Esc` restores it.
- Full screen (`F11`); the status line stays.
- A scroll slider in a 6 px strip at the right edge: drag it, or press the
  strip to jump there; the caret stays.
- `Application: Keyboard Shortcuts` on `Ctrl+K Ctrl+S`.
- Performance Benchmark v1: E04, Move Line Down, and E05, Copy Line Down.

### Fixed

- Lines longer than 64 KiB are drawn to their end (the view showed nothing
  past 64 KiB); search and syntax colors cover that part, and the status line
  shows `Col ~N` there. A character crossing 64 KiB draws as itself.

## [0.4.2] - 2026-10-25

This version shapes the application around its main use: one file per
window, opened from a file manager.  
Started without a file, the window opens in an empty state.  
A file can be dragged onto the window (_Drag and Drop_). It opens when 
the current file has no unsaved changes or int an empty state.

### Added

- Empty state: started without a file, the window shows `Drop a file here to
  open it`; nothing can be edited and closing never asks. The Command
  Palette, About, Keyboard Shortcuts, zoom and Quit work.
- Drag and drop: a file dropped on the window opens in the empty state or
  in place of a file without unsaved changes. With unsaved changes or a save
  running nothing opens and the status line says why; of several files only
  the first opens; folders are refused. Startup is unchanged (`shell32`
  loads on the first drop).
- `Application: Quit` also on `Ctrl+Shift+W`.
- Performance Benchmark v1: L26, Start empty session.

### Changed

- `File: Close` (`Ctrl+W`, `Ctrl+F4`) closes the file and keeps the window
  in the empty state; `Alt+F4` and `Ctrl+Shift+W` quit. Both ask first about
  unsaved changes.
- `--read-only` applies to every file opened in the session; `--syntax`
  applies to the file named on the command line.
- A folder named on the command line starts the empty state with a notice.
- Closing or replacing a file while it loads stops its loader.
- The unsaved-changes prompt labels `D` as `Discard`; the application name in
  the title strip uses bold type.

### Removed

- The untitled scratch document, its amber marker and the "Discard the
  untitled document?" prompt.

### Documentation

- README and the online guide describe the single-session design, the empty
  state, drag and drop and the close and quit keys; the Developer Guide
  shows the file lifecycle.

## [0.4.1] - 2026-10-24

### Added

- Windows Batch syntax highlighting for `.bat` and `.cmd` files, with Batch
  in Change Language Mode, `--syntax batch` (aliases `bat`, `cmd`, `dosbatch`),
  and Markdown code fences using the same names.

### Changed

- Release ZIPs use the `file name` from application metadata for their
  top-level folder (for example `RoyiTextEditor/`), while retaining the
  version and platform in the ZIP filename.

## [0.4.0] - 2026-10-24

This release focuses on adding _Syntax Highlighting_.  
We have optimized the code path to be parallel with optimized memory allocator.
The rendering performance are instantaneous for files with up to 50,000 _lines of code_.
The design choice was to prefer speed and responsiveness even with larger memory 
footprint.

### Added

- Syntax highlighting with built-in tree-sitter grammars for Bash, C, C#,
  C++, CSS, Go, HTML, Java, JavaScript, JSON, Julia, Lua, Markdown, MATLAB,
  Octave, PowerShell, Python, Rust, SQL, TOML, TypeScript (and TSX), XML and
  YAML, in a dark theme. The language follows the file name or a `#!` line
  (`.m`: MATLAB, or Octave by its content; `.ipynb` stays plain text) and is
  shown on the status line.
- Highlighting never delays the first frame: a code file opens as plain text
  and is highlighted within milliseconds. Parsing runs on a syntax thread,
  incrementally after each edit; the drawn part of the visible rows is
  highlighted on the UI thread within 1 ms per frame, the rest by the syntax
  thread. Files above 128 KiB are highlighted around the view first (within
  about a frame), then completely in the background. `syntax.maxFileMiB`
  also applies after edits: growing past it turns highlighting off,
  shrinking below turns it back on.
- Embedded languages: Markdown inline elements, fenced code blocks by their
  info string, YAML and TOML front matter and HTML blocks; HTML `<script>`
  (JavaScript, JSON, TypeScript) and `<style>` (CSS).
- Change Language Mode (`Ctrl+K M`, including Plain Text); `--syntax <id>`
  accepts the language ids and aliases (an unknown id shows a notice).
- Code-aware editing: Toggle Line Comment (`Ctrl+/`) and Toggle Block Comment
  (`Shift+Alt+A`); auto-closing brackets and quotes that wrap a selection,
  are stepped over and are deleted in pairs; `Enter` after an opening bracket
  (or a Python and YAML `:`) indents; the bracket pair at the caret is marked
  and Go to Bracket (`Ctrl+Shift+\`) jumps between them; Expand and Shrink
  Selection (`Shift+Alt+Right` / `Left`) by syntax nodes; Go to Symbol in
  Editor (`Ctrl+Shift+O`, collected on the syntax thread). Comments, pairs,
  indentation and brackets follow the embedded language at each selection
  (for example JavaScript inside `<script>`).
- Configuration keys `syntax.maxFileMiB` (default 32) and `syntax.injections`
  (default true).
- Benchmark options `--exit-after-highlight` and `--bench-full` (start a
  script once the whole file is highlighted), trace stages `highlighted` and
  `fully_highlighted`; interaction benchmarks report the time from each step
  to its first highlighted frame (`bench.hl<step>_ms`).

### Changed

- `View: Toggle Syntax Highlighting` and `--syntax none` now switch real
  highlighting; plain text and files without a language run no syntax work.
- The executable grows from about 4 MiB to 31 MiB (grammar tables, linked
  statically and paged in only when used).
- Tree-sitter parses with the mimalloc allocator (MIT); the rest of the
  application keeps the system heap.

### Performance

| Question                                  | Scenario                                  | Measure             | Result    |
| ----------------------------------------- | ----------------------------------------- | ------------------- | --------- |
| How fast does it start?                   | Open an empty file                        | Time to first frame | 22.1 ms   |
| How light is it?                          | Open an empty file                        | Peak memory         | 5.1 MiB   |
| How fast does a normal code file open?    | Open an 8 MiB Python file                 | Time to first frame | 22.7 ms   |
| Does a huge file still open instantly?    | Open a 256 MiB log file                   | Time to first frame | 23.6 ms   |
| How long until all of it is loaded?       | Open a 256 MiB log file                   | Time to load fully  | 76.9 ms   |
| What memory does a huge file cost?        | Open a 256 MiB log file                   | Peak memory         | 267.6 MiB |
| Does a pathological file break it?        | Open a 64 MiB file with one line          | Time to first frame | 23.4 ms   |
| Are commands instant?                     | Show the Command Palette                  | Key to frame        | 0.42 ms   |
| Is typing instant in a big file?          | Type in an 8 MiB Python file              | Key to frame        | 0.47 ms   |
| Is pasting a lot of text fast?            | Paste 1 MiB into an 8 MiB Python file     | Key to frame        | 2.88 ms   |
| Is scrolling smooth?                      | Scroll and jump in an 8 MiB Markdown file | Missed refreshes    | 0.0 %     |
| Is multi-cursor editing instant at scale? | Type at 10,000 carets                     | Key to frame        | 4.28 ms   |

Medians of the Performance Benchmark v1 on an AMD Ryzen 9 9950X (Windows 11);
full results in `Performance.md`.

- Files of 10,000 lines of TypeScript, Python and C are fully highlighted
  35.8, 40.7 and 68.5 ms after process start; 50,000 lines of Python and C
  in 171 and 312 ms. An 8 MiB Python file shows its first highlighted frame
  at 30.8 ms and is fully highlighted at 798 ms.
- Typing in a 10,000-line file is highlighted within 5.0-8.2 ms (p95); Go
  to Symbol opens in 14 ms at 10,000 lines and 65 ms at 50,000.
- Code files hold their syntax trees: a 64 KiB Python file peaks at
  11.6 MiB (5.2 MiB in 0.3.0), a 10,000-line Python file at 26.7 MiB.
  Edits in highlighted files take 0.1-0.9 ms longer than in 0.3.0. First
  paint stays at 21.4-24.4 ms.

### Documentation

- The Developer Guide shows the parallel syntax threads in a diagram and
  explains the memory allocation, including the choice of a larger memory
  footprint for faster highlighting.

## [0.3.0] - 2026-10-24

This release focuses on _Selections_ and _Search and Replace_.  
It matches the features of VS Code in those areas with the additional Glob search option.  
The focus, as always, was performance and correctness.  
Next milestone is adding _Syntax Highlighting_.

### Added

- Search box (`Ctrl+F`) at the top right, seeded with the selection or the
  word at the caret. Modes Text (default), Glob (`Alt+G`; `?` one character,
  `*` the shortest text within a line, a trailing `*` the rest of the line)
  and RegEx (`Alt+R`), with Match Case (`Alt+C`), Whole Word (`Alt+W`) and
  Find in Selection (`Alt+L`). Next and previous with `Enter` / `Shift+Enter`
  and `F3` / `Shift+F3`; `Alt+Enter` selects all matches.
- Large files are searched on a background thread: the match count streams in
  (`2 of 1,204+`), visible matches are highlighted, and typing cancels stale
  work. Invalid patterns and lines skipped by the bounded look-around and
  backreference engine are reported below the field.
- Replace (`Ctrl+H`): `Enter` or `Ctrl+Shift+1` replaces one match,
  `Ctrl+Alt+Enter` replaces all in one undo step, `Alt+P` toggles Preserve
  Case. RegEx replacements use the VS Code syntax (`$1`, `$<name>`, `$0`,
  `$$`, `\n`, `\t`, `\u`, `\l`, `\U`, `\L`).
- Multiple cursors with VS Code keys: `Ctrl+D`, `Ctrl+K Ctrl+D`,
  `Ctrl+Shift+L`, `Ctrl+F2`, `Ctrl+Alt+Up` / `Down`, `Shift+Alt+I`, `Ctrl+L`,
  `Ctrl+U` (cursor undo) and `Alt`+click. Pasting text with one line per
  cursor puts one line at each.
- Column selection with `Shift+Alt`+drag, middle-drag and
  `Ctrl+Shift+Alt` + arrows / `PgUp` / `PgDn`.
- `Search:` command family in the Command Palette; two-key chords such as
  `Ctrl+K Ctrl+D`.
- Configuration keys `editor.multiCursorLimit` (default 10,000) and
  `search.replaceAllMaxMiB` (default 512).
- Benchmark option `--bench-setup <keys>` runs untimed keys before the
  measured ones; scripts accept quoted text (`'abc'`), typed one character
  per step, and repeated keys (`Down*40`). `--bench-select <start>..<end>`,
  `--bench-handled` (copies) and `--bench-paced` (one key per display
  refresh) cover the clipboard, typing and scrolling tests; the results
  report peak memory.

### Performance

| Question                                  | Scenario                                  | Measure             | Result                      |
| ----------------------------------------- | ----------------------------------------- | ------------------- | --------------------------- |
| How fast does it start?                   | Open an empty file                        | Time to first frame | 21.3 ms                     |
| How light is it?                          | Open an empty file                        | Peak memory         | 5.0 MiB                     |
| How fast does a normal code file open?    | Open an 8 MiB Python file                 | Time to first frame | 21.4 ms                     |
| Does a huge file still open instantly?    | Open a 256 MiB log file                   | Time to first frame | 23.3 ms                     |
| How long until all of it is loaded?       | Open a 256 MiB log file                   | Time to load fully  | 77.7 ms                     |
| What memory does a huge file cost?        | Open a 256 MiB log file                   | Peak memory         | 267.4 MiB                   |
| Does a pathological file break it?        | Open a 64 MiB file with one line          | Time to first frame | 23.0 ms                     |
| Are commands instant?                     | Show the Command Palette                  | Key to frame        | 0.38 ms                     |
| Is typing instant in a big file?          | Type in an 8 MiB Python file              | Key to frame        | 0.35 ms                     |
| Is pasting a lot of text fast?            | Paste 1 MiB into an 8 MiB Python file     | Key to frame        | 2.02 ms                     |
| Is scrolling smooth?                      | Scroll and jump in an 8 MiB Markdown file | Missed refreshes    | 0.0 %                       |
| Is multi-cursor editing instant at scale? | Type at 10,000 carets                     | Key to frame        | 3.64 ms                     |

Medians of the Performance Benchmark v1 on an AMD Ryzen 9 9950X (Windows 11);
full results in `Performance.md`.

- The search box and the search thread are created on first use; nothing of
  search or multi-cursor runs at startup. Startup is unchanged against 0.2.0 (empty
  file, 30 interleaved launches: first paint 21.0 ms vs 21.3 ms, peak memory
  5.0 MiB for both). The executable grows from 2.0 MiB to 4.0 MiB (regular
  expression engines).

## [0.2.0] - 2026-10-24

This release added the _Command Palette_ / _Command Center_.
It misses the Search (M5) and Syntax Highlighting (M6) features.  

### Added

- Command Palette (`Ctrl+Shift+P`, `F1`): every command in VS Code style
  families (`Application:`, `File:`, `Edit:`, `Selection:`, `Go:`, `View:`) with fuzzy
  search, matched characters highlighted and key hints. Keys and the palette
  run the same commands; commands that edit are dimmed while the document is
  read-only. The search field has the usual editing keys, `Ctrl+A` and
  `Ctrl+V`. Popups keep their size when the editor is zoomed and fit small
  windows.
- Favorites: a star beside each palette command (click or `Ctrl+Space`).
  `Ctrl+P` lists the recent palette commands, then the favorites. Both are
  stored in `UserSettings/Palette.json` beside the executable, written in the
  background; a file that cannot be read or is not accepted is left unchanged.
- Configuration file `RoyiTextEditor.yaml` beside the executable (read only):
  `palette.recentCount` (default 3). Problems are reported on the status line.
- `Application: About` (icon, version, repository and documentation links, and
  "The Zen of Royi Text Editor" from `Meta/Manifest.md`),
  `Application: Keyboard Shortcuts` (table of all keys),
  `Application: Documentation` and `Application: Quit` (`Alt+F4`).
- `File: Toggle Read-Only` (palette only).
- `--syntax none` / `--syntax off` (any case) and
  `View: Toggle Syntax Highlighting` turn syntax highlighting off; the status
  line shows `Syntax off`. Takes effect once highlighting ships.
- Benchmark input mode: `--bench-keys <keys> --bench-runs <n>` sends the keys
  after loading and prints key-to-frame times; `cargo xtask bench-perf` uses it
  for the Command Palette tests (U01-U02).

### Changed

- The window title, title strip, About panel and release title show the display
  name "Royi Text Editor"; the executable, configuration file and release
  archive keep the file name `RoyiTextEditor`.
- Shortcuts match their modifiers exactly; for example `Ctrl+Shift+S` no
  longer saves and `Ctrl+Shift+C` no longer copies.

### Performance

| Question                                  | Scenario                                  | Measure             | Result                      |
| ----------------------------------------- | ----------------------------------------- | ------------------- | --------------------------- |
| How fast does it start?                   | Open an empty file                        | Time to first frame | 20.2 ms                     |
| How light is it?                          | Open an empty file                        | Peak memory         | 5.0 MiB                     |
| How fast does a normal code file open?    | Open an 8 MiB Python file                 | Time to first frame | 20.4 ms                     |
| Does a huge file still open instantly?    | Open a 256 MiB log file                   | Time to first frame | 21.5 ms                     |
| How long until all of it is loaded?       | Open a 256 MiB log file                   | Time to load fully  | 71.9 ms                     |
| What memory does a huge file cost?        | Open a 256 MiB log file                   | Peak memory         | 267.3 MiB                   |
| Does a pathological file break it?        | Open a 64 MiB file with one line          | Time to first frame | 21.9 ms                     |
| Are commands instant?                     | Show the Command Palette                  | Key to frame        | 0.38 ms                     |
| Is typing instant in a big file?          | Type in an 8 MiB Python file              | Key to frame        | Not measured yet            |
| Is pasting a lot of text fast?            | Paste 1 MiB into an 8 MiB Python file     | Key to frame        | Not measured yet            |
| Is scrolling smooth?                      | Scroll and jump in an 8 MiB Markdown file | Missed refreshes    | Not measured yet            |
| Is multi-cursor editing instant at scale? | Type at 10,000 carets                     | Key to frame        | Feature not implemented yet |

Medians of the Performance Benchmark v1 on an AMD Ryzen 9 9950X (Windows 11);
full results in `Performance.md`. The machine ran at a slower level in this
session: 0.1.0, re-measured alongside, gave the same results (21.2 ms, 5.0 MiB
for an empty file), so the Command Palette added no startup cost. Showing the
Command Palette is timed from the key to the presented frame.

### Documentation

- README and online documentation describe the palette, favorites and the
  configuration file.
- Documentation is grouped into Users and Developers, with separate keyboard
  shortcuts and command-line reference pages.
- The documentation theme more closely matches Material for MkDocs, including
  sidebar navigation, header search and bottom Previous/Next links.

## [0.1.0] - 2026-10-23

This is the first release (M3) with functioning View and Edit features.  
It misses the _Command Center_ (M4), Search (M5) and Syntax Highlighting (M6).  

### Added

- Rust workspace on the `x86_64-pc-windows-gnu` toolchain, linking against the
  MinGW runtime bundled with Rust. The release workflow runs format, Clippy and
  tests on Windows.
- `rte_text` text engine: persistent piece tree with cheap snapshots, line
  queries, multi-edit transactions with position mapping, progressive block
  loading, and streaming UTF-16 conversion with malformed-input detection.
- `RoyiTextEditor.exe`: frameless window with line numbers, title strip (file
  path on the left; `│` divider and application name on the right) and
  status line (caret position, encoding, line endings, `RO`). Scrolling with
  wheel and keys, horizontal scrolling, zoom (`Ctrl+=`, `Ctrl+-`, `Ctrl+0`,
  `Ctrl`+wheel), close with `Ctrl+W`.
- Editing: caret and selections by keyboard and mouse (click, double-click
  word, triple-click line, drag, `Shift`+click), typing and overtype, word
  movement and deletion, smart `Home`, `Enter` keeping indentation, `Tab` /
  `Shift+Tab` indent and outdent, undo and redo, clipboard with whole-line
  copy, cut and paste.
- Saving with `Ctrl+S`: atomic replacement with a verified backup, a prompt
  when the file changed on disk (Overwrite / Cancel), a prompt for unsaved
  changes on close, and an unsaved marker in the title. New files are created
  only from the command line; untitled documents are never saved.
- Read-only states (`--read-only`, loading, malformed UTF-16, read errors)
  refuse edits with a status-line notice.
- Application manifest (per-monitor DPI awareness, long paths, UTF-8 code
  page), embedded at build time with MinGW `windres`.
- Application icon, rendered at build time from `Meta/Icon.svg` (64 px and up) and
  `Meta/IconSmall.svg` (48 px and below) into a 10-size `.ico` embedded in the
  executable. The window uses it too (taskbar, Alt+Tab).
- Large files load in the background; the first part shows immediately.
- Command line: `RoyiTextEditor.exe [--read-only] [--syntax <id>] [--trace-startup] [file]`.
  `--syntax` is accepted now and applies once syntax highlighting ships.
- Bundled fonts (SIL Open Font License): JetBrains Mono, Cascadia Mono, Fira
  Mono, Iosevka Fixed and Lilex. They are not stored in Git; the build
  downloads missing fonts from pinned releases with SHA-256 verification
  (`tools/Get-Fonts.ps1`).
- Release packaging (`cargo xtask package`) and a Rust release workflow. The
  application name and version come from `Meta/AppMeta.json`; the build fails when
  it disagrees with `Cargo.toml`. The release workflow verifies both and the
  tag before building, and publishes the notes from this file.

### Changed

- Builds target AVX2-class CPUs (`x86-64-v3`); older CPUs are not supported.

### Fixed

### Performance

| Question                                  | Scenario                                  | Measure             | Result                      |
| ----------------------------------------- | ----------------------------------------- | ------------------- | --------------------------- |
| How fast does it start?                   | Open an empty file                        | Time to first frame | 13.2 ms                     |
| How light is it?                          | Open an empty file                        | Peak memory         | 4.6 MiB                     |
| How fast does a normal code file open?    | Open an 8 MiB Python file                 | Time to first frame | 14.2 ms                     |
| Does a huge file still open instantly?    | Open a 256 MiB log file                   | Time to first frame | 13.6 ms                     |
| How long until all of it is loaded?       | Open a 256 MiB log file                   | Time to load fully  | 70.1 ms                     |
| What memory does a huge file cost?        | Open a 256 MiB log file                   | Peak memory         | 267.0 MiB                   |
| Does a pathological file break it?        | Open a 64 MiB file with one line          | Time to first frame | 13.9 ms                     |
| Are commands instant?                     | Show the Command Palette                  | Key to frame        | Feature not implemented yet |
| Is typing instant in a big file?          | Type in an 8 MiB Python file              | Key to frame        | Not measured yet            |
| Is pasting a lot of text fast?            | Paste 1 MiB into an 8 MiB Python file     | Key to frame        | Not measured yet            |
| Is scrolling smooth?                      | Scroll and jump in an 8 MiB Markdown file | Missed refreshes    | Not measured yet            |
| Is multi-cursor editing instant at scale? | Type at 10,000 carets                     | Key to frame        | Feature not implemented yet |

Medians of the Performance Benchmark v1 on an AMD Ryzen 9 9950X (Windows 11);
full results in `Performance.md`.

### Documentation

- Added online documentation.
