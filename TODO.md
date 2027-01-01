# TODO

## Features

 - [x] Add _Syntax Highlight_ for Batch (Windows Command Shell).
 - [x] Add option to reset geometry of the application (Check if it affects start up time).
 - [x] Add support for _Drag & Drop_ file into session.  
 - [x] Opening with no file should not open `Untitled` but have clear workspace (Waiting for _Drag & Drop_).
 - [x] Add _Tooltips_ to the icons in _Search Text_ (Both outside the box and within the box). 
 - [x] Make the Right / Down Arrow in _Search Text_ (Replace) larger.
 - [x] Add support for `ini` files with _syntax highlighting_.
 - [x] Add support for `qmd` (Quarto MarkDown) files with _syntax highlighting_.
 - [x] Add support for `latex` files with _syntax highlighting_ (Code Blocks in MarkDown / Quarto as well).
 - [x] Add support for Text Spelling with support for text and MarkDown. Should be disabled by default.
 - [ ] Add support for Text Spelling for comments in code.
 - [ ] Add support for Code Spelling like VS Code extensions (Will mark `my_verieble` / `myVarieble` with support for `snake_case` and `camelCase`).
 - [x] Add "Copy File Name" which copies the file name to clipboard.
 - [x] Add "Copy File Path" which copies the file path to clipboard.
 - [x] Add awareness of 3rd party changes to file and offer to reload.
 - [ ] Add option to do a 3 way merge in case of a 3rd party changes to file (With _Auto_ option in settings).
 - [ ] Add _Auto Indent_ for `C`.
 - [ ] Add _Auto Indent_ for `C++`.
 - [ ] Add _Auto Indent_ for `HTML`.
 - [ ] Add _Auto Indent_ for `JavsScript`.
 - [ ] Add _Auto Indent_ for `Julia`.
 - [ ] Add _Auto Indent_ for `JSON`.
 - [ ] Add _Auto Indent_ for `MATLAB`.
 - [ ] Add _Auto Indent_ for `PowerShell`.
 - [ ] Add _Auto Indent_ for `Python`.
 - [ ] Add _Auto Indent_ for `Rust`.
 - [ ] Add _Auto Indent_ for `TypeScript`.
 - [ ] Add _Auto Indent_ for `XML`.
 - [ ] Add _Auto Indent_ for `YAML`.
 - [ ] Add _Minify_ for `CSS`.
 - [ ] Add _Minify_ for `HTML`.
 - [ ] Add _Minify_ for `JavaScript`.
 - [ ] Add _Minify_ for `JSON`.
 - [ ] Add _Minify_ for `XML`.
 - [ ] Format / Pretty Print JSON.
 - [ ] Copy the selection as a fenced Markdown code block with the detected language.
 - [ ] Paste a URL over selected text as a Markdown link: `[selected text](URL)`.
 - [ ] Copy the selection as HTML with syntax highlighting.
 - [ ] Transform the selection to UPPERCASE, lowercase or Title Case.
 - [ ] Transform the selection to `camelCase`, `PascalCase`, `snake_case` or `kebab-case`.
 - [ ] Trim trailing whitespace.
 - [ ] Convert indentation between tabs and spaces.
 - [ ] Convert line endings between LF and CRLF.
 - [ ] Recall search and replacement history with `Up` / `Down` in each field (current session only).

## Changes

 - [x] Hint files which are in read only mode (Maybe write the path in orange).
 - [x] Embed metadata into the `exe`: File Version, Product Version, Product Name, File Description.
 - [x] Add horizontal scroll bar in case of long lines (Defer after loading).

## Bugs

 - [x] `Untitled` file can not be saved. Yet on close it asks for approval to discard.
 - [x] On documents longer than the screen the scroll bar does not appear when the mouse is scrolling all the way up.
 - [x] Mouse dragging for scroll bars is overridden by the resize arrow.
 - [x] `Ctrl` + `Delete` does not behave as in VS Code and delete the first character.
 - [x] `Ctrl` + `Backspace` does not behave as in VS Code and deletes the word before the spaces.

## Performance

 - [x] Check if the Tree Sitter `C` code can be compiled as `x86-64-v3` and improve performance.  
       Checked on 2026_11_30 (MinGW GCC 15.2): it crashes unless built with `-Wa,-muse-unaligned-vector-move` (MinGW GCC places AVX values on the stack at an alignment Windows doesn't guarantee).  
       With the flag, full highlights were 2-8% slower (`L09`, `L20`-`L25`). Kept at `x86-64`. To be checked again in the future.
 - [ ] 


## Documentation

 - [x] Add option to scale up the Mermaid diagram.