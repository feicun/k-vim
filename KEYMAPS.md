# k-vim key reference

Every key and common command available in this k-vim setup. It was generated from the live mappings (`:verbose map`) with Vim 9.2. Plugins aren't pinned: `:PlugUpdate` moves each one to its latest master.

- **Leader is `,`.** `,w` means comma then `w`. `,,` is the EasyMotion prefix.
- **Modes:** *n* normal, *v* visual, *i* insert, *o* operator-pending (after `d`, `c`, `y`…), *c* command line.
- To see where a key comes from, run `:verbose nmap <key>` (or `vmap`/`imap`).
- Mappings marked ⚠️ need a tool or plugin that isn't installed. See [Known gaps](#known-gaps).

### How to read the keys

| Notation | Press |
|---|---|
| `<C-x>` | Ctrl + x (hold Ctrl, press `x`) |
| `<S-x>` | Shift + x, e.g. `<S-Tab>` |
| `<M-x>` / `<A-x>` | Alt/Option + x |
| `<CR>` / `<Enter>` | Enter |
| `<Esc>` `<Space>` `<Tab>` `<BS>` | Esc, Space, Tab, Backspace |
| `,` (leader) | The comma key, typed *before* the next key, not held down |
| `{motion}` | Any Vim motion or text object: `w`, `$`, `iw` (this word), `ip` (this paragraph), `t,` (up to the next comma)… |
| `{char}` / `{c}` | A single character you type next |

A terminal sends the same signal for some key pairs, so Vim can't tell them apart: **`<C-m>` = Enter**, **`<C-i>` = Tab**, **`<C-[>` = Esc**. Mapping one of them also maps the other.

---

## 1. Everyday basics

| Key | Mode | Action |
|---|---|---|
| `kj` | i | Leave insert mode (instead of `<Esc>`) |
| `;` | n | Enter command line (same as `:`) |
| `,w` | n | Save file |
| `,q` | n | Quit window |
| `U` | n | Redo (same as `<C-r>`) |
| `Y` | n/v | Yank to end of line (`y$`) |
| `,sa` | n/v | Select whole file |
| `,v` | n | Select from current line to the end of the paragraph |
| `gv` | n | Select the text that was last inserted or changed. This replaces Vim's built-in "reselect last selection". |
| `<` / `>` | v | Indent and keep the selection, so you can press it again |
| `,y` | v | Copy selection to the system clipboard (`"+y`) |
| `<F1>` | all | Does nothing (blocks the accidental help popup) |
| `w!!` | c | Save a read-only file with `sudo` |

**Arrow keys:** `<Up>`/`<Down>` are disabled in normal and visual mode (use `j`/`k`), and `<Left>`/`<Right>` switch to the previous/next buffer. In insert mode they work normally and move through the completion menu.

**Mouse:** off (`set mouse-=a`).

**Pasting:** Vim 9 recognises terminal pastes automatically (bracketed paste), so pasting doesn't mangle indentation. `<F5>` toggles `paste` manually.

---

## 2. Moving around

| Key | Mode | Action |
|---|---|---|
| `j` / `k` | n | Move by screen line, so wrapped lines behave (`gj`/`gk` move by real line) |
| `H` / `L` | n/v/o | Jump to first non-blank character / end of line |
| `<C-e>` / `<C-y>` | n | Scroll the view 2 lines down/up |
| `` ` `` / `'` | n | **Swapped:** `'a` jumps to the exact line *and column* of mark `a`; `` `a `` jumps to its line |
| `%` | n/v/o | Jump between matching pairs: brackets, `if`/`else`/`endif`, HTML tags (matchit) |
| `f` `F` `t` `T` | n/v/o | Usual in-line jumps. quick-scope highlights the best target characters while you press them. |

### EasyMotion (`,,` prefix)
Press the keys, then type the highlighted letter at the spot you want.

| Key | Jumps to |
|---|---|
| `,,w` / `,,W` | Start of a word / WORD forward |
| `,,b` / `,,B` | Start of a word / WORD backward |
| `,,e` / `,,E` | End of a word / WORD forward |
| `,,ge` / `,,gE` | End of a word / WORD backward |
| `,,f{c}` / `,,F{c}` | Character `{c}` forward / backward |
| `,,t{c}` / `,,T{c}` | Just before / after character `{c}` |
| `,,s{c}` | Character `{c}` in both directions |
| `,,j` / `,,k` | A line below / above |
| `,,h` / `,,l` | A position earlier / later on the current line |
| `,,n` / `,,N` | Next / previous match of the last search |
| `,,.` | Repeat the last EasyMotion |

### Marks (vim-signature; marks are shown in the left column)

| Key | Action |
|---|---|
| `m{a-z,A-Z}` | Set mark (Vim default) |
| `m,` | Place the next unused mark on this line |
| `m.` | Toggle a mark on this line |
| `dm{x}` | Delete mark `x` |
| `m-` | Delete all marks on this line |
| `m<Space>` | Delete all marks in the buffer |
| `m/` / `m?` | List marks / markers |
| `` ]` `` / `` [` `` | Next / previous mark (exact position) |
| `]'` / `['` | Next / previous line that has a mark |
| `` `] `` / `` `[ `` and `']` / `'[` | Next / previous mark in alphabetical order |
| `]-` / `[-` and `]=` / `[=` | Next / previous marker of the same kind / any kind |
| `m<BS>` | Remove all markers |

---

## 3. Search

| Key | Mode | Action |
|---|---|---|
| `<Space>` or `/` | n/v | Search forward. `/` starts in "very magic" mode (`\v`), so regex symbols such as `( ) + ? { } \|` need no backslashes. |
| `n` / `N` | n | Next / previous match, centred on screen |
| `#` | n | **Swapped:** search the word under the cursor *forward* |
| `*` | n | **Swapped:** search the word under the cursor *backward* |
| `g*` | n | Search forward for the word under the cursor, including partial matches, centred |
| `,/` | n/v | Clear search highlighting |
| `\` | n | **CtrlSF:** search the project for the word under the cursor. Results open in a side window ([§7](#ctrlsf-results-window)). |
| `:CtrlSF {pattern} [path]` | c | Project search for any pattern. Needs a search tool such as ripgrep (`rg`) on your `PATH`. |

---

## 4. Windows, tabs and buffers

### Windows

| Key | Mode | Action |
|---|---|---|
| `<C-h>` `<C-j>` `<C-k>` `<C-l>` | n | Move to the window left/down/up/right. This also crosses into **tmux** panes (vim-tmux-navigator). |
| `<C-\>` | n | Go back to the previously active window or tmux pane |
| `,z` | n | Zoom the current window to full screen / restore it |

### Tabs

| Key | Mode | Action |
|---|---|---|
| `<C-t>` | n/i | New tab |
| `,te` | n | `:tabedit` |
| `,td` | n | Close tab |
| `,tn` / `,tj` | n | Next tab |
| `,tp` / `,tk` | n | Previous tab |
| `,th` / `,tl` | n | First / last tab |
| `,1` … `,9` | n | Go to tab 1–9 |
| `,0` | n | Go to last tab |
| `,tt` | n | Toggle between the two most recent tabs |
| `,tm` | n | Move tab (`:tabm`) |

### Buffers

| Key | Mode | Action |
|---|---|---|
| `[b` / `]b` | n | Previous / next buffer |
| `<Left>` / `<Right>` | n | Previous / next buffer |
| `,b` or `<C-Space>` | n | **CtrlSpace** buffer/tab/workspace manager. Press `?` inside it for help. |

---

## 5. Editing

### Surround (vim-surround)

`ys{motion}{char}` ("you surround") wraps text. Type `ys`, then a **motion** that picks the text, then the **character** to wrap it in: `"`, `'`, `)`, `]`, `}`, or `<tag>`.

With the cursor on `hello` in `say hello world`:

| You type | Result |
|---|---|
| `ysiw"` | `say "hello" world` |
| `ysiw)` | `say (hello) world` |
| `ysiw(` | `say ( hello ) world` (an opening bracket adds spaces inside) |
| `ys$]` | `say [hello world]` (from the cursor to end of line) |
| `ysiw<em>` | `say <em>hello</em> world` |
| `yss"` | `"say hello world"` (whole line) |

| Key | Mode | Example |
|---|---|---|
| `ys{motion}{char}` | n | `ysiw"` wraps the word in quotes |
| `yss{char}` | n | `yss)` wraps the whole line in `( )` |
| `cs{old}{new}` | n | `cs"'` changes `"…"` to `'…'` |
| `ds{char}` | n | `ds(` deletes the surrounding `( )` |
| `S{char}` | v | Wrap the selection |
| `<C-s>` or `<C-g>s` | i | Insert a pair around the cursor |

`.` repeats the last surround command (vim-repeat).

### Comments (NERDCommenter)

| Key | Mode | Action |
|---|---|---|
| `,c<Space>` | n/v | Toggle comment |
| `,cc` / `,cu` | n/v | Comment / uncomment |
| `,cm` | n/v | Comment with a single block comment |
| `,cs` | n/v | Block-style comment |
| `,ci` | n/v | Invert the comment state of each line |
| `,cy` | n/v | Yank, then comment |
| `,c$` | n | Comment from the cursor to end of line |
| `,cA` | n | Add a comment at end of line and start typing |
| `,ca` | n | Switch to the language's alternative comment style |
| `,cl` / `,cb` | n/v | Comment with delimiters aligned left / both sides |
| `,cn` | n/v | Comment, even if already commented |

### Multiple cursors (vim-visual-multi)
⚠️ In a terminal, Ctrl-M is the same key as **Enter**. Pressing Enter in normal mode therefore starts multi-cursor on the word under the cursor.

| Key | Where | Action |
|---|---|---|
| `<C-m>` | n | Select the word under the cursor. Press again to add the next match. |
| `<C-m>` | v | Start from the selected text, even inside a word |
| `<C-x>` | multi-cursor | Skip the current match and go to the next |
| `<C-p>` | multi-cursor | Remove the current cursor |
| `n` / `N` | multi-cursor | Find next / previous match |
| `]` / `[` | multi-cursor | Move between cursors |
| `<Tab>` | multi-cursor | Switch between *cursor* mode and *extend* (selection) mode |
| `i` `a` `I` `A` `c` … | multi-cursor | Ordinary editing commands act on every cursor |
| `<Esc>` | multi-cursor | Exit |

### Alignment (vim-easy-align)

| Key | Mode | Example |
|---|---|---|
| `,a{textobj}{delim}` | n | `,aip=` aligns the paragraph on `=` |
| `,a{delim}` | v | `,a:` aligns the selection on `:` |
| `,a*{delim}` | n/v | Align on every occurrence, e.g. `,a*,` |
| `#` delimiter | | Aligns on `#`, ignoring `#` inside strings |

### Selection

| Key | Mode | Action |
|---|---|---|
| `v` (repeat) | v | Grow the selection: word → quotes → brackets → paragraph… |
| `V` | v | Shrink the selection back |

### Text objects
Use them after an operator (`d`, `c`, `y`, `v`…). For example, `dil` deletes a line's content but keeps the line.

| Object | Selects |
|---|---|
| `il` / `al` | Current line without / with leading and trailing whitespace |
| `ie` / `ae` | Entire file without / with leading and trailing blank lines |
| `ii` / `ai` | Lines indented the same as or deeper than this one, without / with blank lines |
| `iI` / `aI` | Only lines at exactly this indentation, without / with blank lines |
| `if` / `af` | Go only: function body / whole function |
| `ic` / `ac` | Go only: comment block |

### Auto-pairs and tags

| Key | Mode | Action |
|---|---|---|
| `(` `[` `{` `"` `'` `` ` `` | i | Insert the closing pair automatically (delimitMate) |
| `<BS>` | i | Inside an empty pair, deletes both characters |
| `<S-Tab>` | i | Jump past the closing character |
| `<C-g>g` | i | Jump past all the closing characters |
| `>` | i | HTML/XML only: after `<div` it inserts `</div>`; press `>` again to split it over lines (vim-closetag). XML self-closes empty tags, e.g. `<br/>`. |
| `#` | i | Python only: types `#` without the indent jumping to column 0 |

### Whitespace and folds

| Key | Mode | Action |
|---|---|---|
| `,<Space>` | n/v | Remove trailing whitespace in the file (highlighted in red) |
| `,zz` | n/v | Close all folds / open all folds (toggle) |
| `za` `zo` `zc` … | n | Standard Vim fold keys. Folding is by indent, and all folds start open. |

**On save:** trailing whitespace is removed automatically in c, cpp, java, go, php, javascript, puppet, python, rust, twig, xml, yml and perl files.

**New `.sh` and `.py` files** get a starting header line: `#!/bin/bash` / `# -*- coding: utf-8 -*-`.

---

## 6. Completion (YouCompleteMe) — insert mode

| Key | Action |
|---|---|
| (type) | The completion menu pops up automatically |
| `<Down>` / `<Up>` or `<C-j>` / `<C-k>` | Move through the menu |
| `<CR>` | Accept the selected item, without adding a newline |
| `<C-Space>` | Ask for full language-server completion now |
| `<PageDown>` / `<PageUp>` | Page through the menu |

Go completion is served by the same `gopls` process vim-go uses (shared `-remote=auto` server).

---

## 7. Files and project navigation

| Key | Mode | Action |
|---|---|---|
| `,n` | n | Toggle the **NERDTree** file tree. New tabs show the same tree. |
| `,p` | n | **CtrlP** fuzzy file finder, starting from Vim's current directory. Uses ripgrep to list files when `rg` is installed (faster, and skips `.gitignore`d files). |
| `,f` | n/v | CtrlP: most recently used files |
| `,fu` | n | CtrlP: jump to a function in this file |
| `,fU` | n | CtrlP: functions matching the word under the cursor |
| `<F9>` | n | **Tagbar** outline of the file |
| `,h` | n/v | **Undotree**. Undo history is kept between sessions in `~/.undodir`. |
| `:NERDTreeFind` | c | Show the current file in the tree |

### NERDTree window

| Key | Action |
|---|---|
| `o` / `<CR>` | Open file / expand or collapse folder |
| `go` | Preview (cursor stays in the tree) |
| `s` / `v` | Open in a horizontal / vertical split |
| `gs` / `gv` | Preview in a split / vertical split |
| `t` / `T` | Open in a new tab / new tab in the background |
| `O` / `x` / `X` | Expand all / collapse the parent / collapse all children |
| `p` / `P` | Jump to parent / root |
| `u` / `U` / `C` | Root up one level / same but keep the tree open / make this folder the root |
| `CD` | Make Vim's current directory the root |
| `r` / `R` | Refresh folder / whole tree |
| `m` | File menu: add, move, delete, copy |
| `I` | Show / hide hidden files |
| `A` | Zoom the tree window |
| `q` | Close the tree |
| `?` | Help |

The tab (or Vim) closes automatically when NERDTree is the last window left in it.

### CtrlP prompt

| Key | Action |
|---|---|
| `<C-j>` / `<C-k>` | Move down / up |
| `<CR>` | Open |
| `<C-t>` / `<C-v>` / `<C-x>` | Open in tab / vertical split / horizontal split |
| `<C-f>` / `<C-b>` | Switch mode: files → buffers → MRU → functions |
| `<C-d>` | Match file names only |
| `<C-r>` | Regex mode |
| `<C-z>` then `<C-o>` | Mark several files, then open them all |
| `<C-n>` / `<C-p>` | Next / previous entry in the prompt history |
| `<F5>` | Refresh the file list |
| `<Esc>` | Close |

### CtrlSF results window

| Key | Action |
|---|---|
| `<CR>` | Open the match |
| `O` | Open, keeping the results window |
| `t` / `T` | Open in a new tab / new tab but stay in the results |
| `p` / `P` | Preview / preview and move the cursor into it |
| `<C-j>` / `<C-k>` | Next / previous match |
| `<C-n>` / `<C-p>` | Next / previous file |
| `<C-o>` | Open in a split |
| `M` | Switch between full and compact view |
| `<C-c>` | Stop a running search |
| `q` | Close |

The results can be edited in place: `:w` writes the changes back to the real files. ⚠️ Saving doesn't ask for confirmation (`g:ctrlsf_confirm_save = 0`).

### Tagbar and Undotree windows
- **Tagbar:**
  - `<CR>` jumps to the tag, `p` previews it, and `o`/`za` toggle a fold.
  - `s` changes the sort order, `q` closes, `?` shows help.
  - Go files use `gotags`.
- **Undotree:** `j`/`k` move through the history, `<CR>` restores that version, `?` shows help, `q` closes.

---

## 8. Linting, diagnostics and running code

| Key | Mode | Action |
|---|---|---|
| `,en` / `,ep` | n | Next / previous ALE error (wraps around). Signs: `>>` error, `>` warning. |
| `,s` | n | Open / close the error list for this file |
| `,ec` | n | Turn ALE on / off |
| `,d` | n | Show YouCompleteMe's full diagnostic for the current line |
| `,jd` | n | YCM: go to definition, else declaration (opens in a horizontal split) |
| `,gd` | n | YCM: go to declaration |
| `,r` or `<F10>` | n | Run the current file (QuickRun). Output appears as messages. |

**ALE linters:**
- **Go:** gofmt, go build, go vet.
- **Python:** flake8 ⚠️
- **JavaScript:** eslint.

---

## 9. Language-specific keys

### Go (vim-go)

| Key | Mode | Action |
|---|---|---|
| `gd` / `<C-]>` / `<C-LeftMouse>` | n | Go to definition |
| `gD` | n | Go to type definition |
| `<C-w>]` / `<C-w><C-]>` | n | Go to definition in a split |
| `K` | n | Show documentation (`:GoDoc`) |
| `]]` / `[[` | n/v/o | Next / previous function |
| `if` `af` `ic` `ac` | v/o | Function / comment text objects (see [§5](#text-objects)) |

⚠️ `<C-t>` opens a new tab instead of "jump back". After `gd`, use `<C-o>` (jump list) or `:pop` to go back.

**On save:** the file is formatted and its imports fixed by gopls (vim-go defaults).

| Command | Action |
|---|---|
| `:GoBuild` / `:GoRun` | Build / run |
| `:GoTest` / `:GoTestFunc` / `:GoTestFile` | Test the package / the function under the cursor / this file |
| `:GoCoverageToggle` | Show / hide test coverage in the file |
| `:GoAlternate` | Switch between `foo.go` and `foo_test.go` |
| `:GoReferrers` / `:GoImplements` / `:GoCallers` | Find usages / implementations / callers |
| `:GoRename {name}` | Rename the identifier everywhere (gopls) |
| `:GoFillStruct` | Fill a struct literal with all its fields |
| `:GoIfErr` | Insert an `if err != nil { return … }` block |
| `:GoAddTags` / `:GoRemoveTags` | Add / remove struct field tags (e.g. `json`) |
| `:GoImpl {iface}` | Generate stub methods for an interface |
| `:GoExtract` | Move the selected code into a new function |
| `:GoImports` / `:GoFmt` | Fix imports / format now |
| `:GoMetaLinter` | Run golangci-lint with vet, revive, errcheck, staticcheck and unused |
| `:GoVet` / `:GoLint` | Run `go vet` / revive |
| `:GoDecls` / `:GoDeclsDir` | Fuzzy-find declarations in the file / folder (CtrlP) |
| `:GoInfo` | Show the type of the identifier under the cursor |
| `:GoDebugStart` | Start the delve debugger |
| `:GoUpdateBinaries` | Install or update vim-go's helper tools |

### Python

| Key | Mode | Action |
|---|---|---|
| `,y` | n | ⚠️ Reformat the whole file with yapf |
| `,y` | v | ⚠️ Reformat the selection with yapf. This replaces the clipboard `,y` in Python files. |
| `<Tab>` / `<C-i>` | v | ⚠️ Sort the selected imports with isort |
| `]]` / `[[` | n/v/o | Next / previous top-level `class`/`def` |
| `]m` / `[m` | n/v/o | Next / previous method |
| `]M` / `[M` | n/v/o | Next / previous end of a method |
| `][` / `[]` | n/v/o | Next / previous end of a top-level `class`/`def` |

### Markdown (vim-markdown)

| Key | Mode | Action |
|---|---|---|
| `]]` / `[[` | n/v | Next / previous heading |
| `][` / `[]` | n/v | Next / previous heading at the same level |
| `]u` | n/v | Parent heading |
| `]h` | n/v | Heading of the current section |
| `gx` | n/v | Open the URL under the cursor |
| `ge` | n/v | Open the linked file in Vim |
| `:Toc` | c | Table of contents in a side window |
| `:TableFormat` | c | Line up the table under the cursor |
| `:HeaderIncrease` / `:HeaderDecrease` | c | Make every heading one level smaller / bigger |

### HTML / XML
- `>` auto-closes tags (see [§5](#auto-pairs-and-tags)).
- `:CloseTagToggleBuffer` turns that on or off for the current file.
- `%` jumps between an opening tag and its closing tag.

---

## 10. Toggles

| Key | Mode | Toggles |
|---|---|---|
| `<F2>` | n | Line numbers on/off, for copying with the mouse |
| `<F3>` | n | Show invisible characters (`list`) |
| `<F4>` | n | Line wrap |
| `<F5>` | i | Paste mode |
| `<F6>` | n | Syntax highlighting (speeds up huge files) |
| `<C-n>` | n | Relative vs absolute line numbers. Insert mode always uses absolute numbers. |
| `,ig` | n | Indent guides |
| `,gs` | n | Git change markers (vim-gitgutter). Off by default; changed lines are highlighted. |
| `,ec` | n | ALE linting |
| `:RainbowToggle` | c | Rainbow-coloured brackets (on by default) |

Moving between git changes uses commands rather than keys: `:GitGutterNextHunk`, `:GitGutterPrevHunk`, `:GitGutterPreviewHunk`, `:GitGutterUndoHunk`.

---

## 11. Command-line mode

| Key | Action |
|---|---|
| `<C-a>` / `<C-e>` | Go to the start / end of the line |
| `<C-j>` / `<C-k>` | Next / previous command in history |
| `w!!` | Save with sudo |

---

## 12. Editing the config

| Key | Action |
|---|---|
| `,ev` | Edit `~/.vimrc` (vertical split). Saving it reloads it automatically. |
| `,ez` | Edit `~/.zshrc` (vertical split) |
| `,sv` | Reload `~/.vimrc` |

Plugins are listed and configured in `~/.vimrc.bundles`, which points to `vimrc.bundles` in this repo.

| Command | Action |
|---|---|
| `:PlugInstall` | Install plugins newly added to `vimrc.bundles` |
| `:PlugUpdate` | Update all plugins |
| `:PlugClean` | Remove plugins that aren't listed any more |
| `:PlugStatus` / `:PlugDiff` | Check plugins / see what the last update changed |
| `:PlugUpgrade` | Update vim-plug itself |
| `:YcmRestartServer` | Restart YouCompleteMe |
| `:YcmDiags` | List all YCM diagnostics |
| `:ALEInfo` | Show ALE's linters and status for this file |

---

## Known gaps

These keys are mapped but won't work until something is installed:

| Key | Problem | Fix |
|---|---|---|
| `,ge` (`:Gdiff`) | vim-fugitive isn't installed (commented out in `vimrc.bundles`) | Enable `Plug 'tpope/vim-fugitive'`, then `:PlugInstall` |
| `,us` (`:UltiSnipsEdit`) | UltiSnips isn't installed (commented out) | Enable `Plug 'SirVer/ultisnips'`, or remove the mapping |
| Python `,y` | `yapf` not installed | `pip install yapf` |
| Python visual `<Tab>` | `isort` not installed | `pip install isort` |
| ALE for Python | `flake8` not installed | `pip install flake8` |
| `<F9>` outside Go | macOS's built-in `ctags` doesn't work with Tagbar | `brew install universal-ctags` |
| `\` / `:CtrlSF`, and fast `,p` | Need ripgrep. The only `rg` found on this Mac is VS Code's bundled copy, which a normal terminal may not see. | `brew install ripgrep` |
| Visual `<Tab>` in the first file opened | vim-isort attaches its mapping to whatever buffer is open at startup, even a Go file | Open the file with `:e`, or lazy-load vim-isort (`'for': 'python'`) |
| `:PlugStatus` reports python-syntax | The installed copy still points at the old repo | Run `:PlugClean`, then `:PlugInstall` |

**Accidental triggers:**
- **Enter in normal mode** starts multi-cursor, because Ctrl-M and Enter are the same key in a terminal.
- **`<C-t>`** opens a new tab instead of returning from a tag jump.
