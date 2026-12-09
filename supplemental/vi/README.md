# VI NOTES

`vi` is a modal text editor available on virtually every Unix-like system. Most modern systems ship `vim` (Vi IMproved) under the name `vi`; the commands below work in both.

---

## 1. Modes

`vi` behaves differently depending on its **mode**. Most beginner confusion comes from being in the wrong one.

| Mode | Purpose | Enter with | Leave with |
| :--- | :--- | :--- | :--- |
| **Normal** (command) | Navigate, delete, copy, paste, run commands | `Esc` (default on start) | n/a |
| **Insert** | Type text | `i`, `a`, `o`, etc. | `Esc` |
| **Visual** | Select text | `v`, `V`, `Ctrl-v` | `Esc` |
| **Command-line** (ex) | Save, quit, search/replace | `:` | `Enter` or `Esc` |

> **Tip:** When in doubt, press `Esc` to return to Normal mode.

---

## 2. Opening, Saving, and Quitting

```bash
vi file.txt        # open (or create) a file
vi +25 file.txt    # open at line 25
vi -R file.txt     # open read-only
```

| Command | Action |
| :--- | :--- |
| `:w` | Save (write) |
| `:q` | Quit (fails if unsaved changes) |
| `:wq` or `:x` or `ZZ` | Save and quit |
| `:q!` or `ZQ` | Quit, discard changes |
| `:w newname` | Save as `newname` |
| `:e!` | Reload file, discard changes |

---

## 3. Entering Insert Mode

| Key | Inserts... |
| :--- | :--- |
| `i` / `I` | Before cursor / at start of line |
| `a` / `A` | After cursor / at end of line |
| `o` / `O` | New line below / above |
| `s` / `S` | Replace character / replace whole line |
| `cw` | Change from cursor to end of word |

---

## 4. Navigation (Normal Mode)

### Basic Movement

| Key | Moves |
| :--- | :--- |
| `h` `j` `k` `l` | Left, down, up, right |
| `w` / `b` | Next word / previous word |
| `e` | End of word |
| `0` / `^` / `$` | Line start / first non-blank / line end |
| `gg` / `G` | First line / last line |
| `:n` or `nG` | Go to line *n* |
| `%` | Jump to matching bracket `() {} []` |

### Screen Scrolling

| Key | Action |
| :--- | :--- |
| `Ctrl-f` / `Ctrl-b` | Page forward / back |
| `Ctrl-d` / `Ctrl-u` | Half page down / up |
| `H` / `M` / `L` | Top / middle / bottom of screen |

---

## 5. Editing: Delete, Copy, Paste, Undo

`vi` uses **verb + object** grammar. Learn a few verbs and a few objects, and you can combine them freely.

### Verbs (Operators)

| Key | Meaning |
| :--- | :--- |
| `d` | Delete (cut) |
| `y` | Yank (copy) |
| `c` | Change (delete, then enter Insert mode) |
| `>` / `<` | Indent / unindent |

### Objects (Motions)

`w` word · `b` back a word · `$` to end of line · `0` to start of line · `G` to end of file · `gg` to start of file

### Examples

| Command | Result |
| :--- | :--- |
| `dw` | Delete a word |
| `d$` or `D` | Delete to end of line |
| `dd` | Delete whole line |
| `3dd` | Delete 3 lines |
| `yy` / `yw` | Copy line / word |
| `cc` / `cw` | Change line / word |
| `>>` | Indent line |

### Other Editing Keys

| Key | Action |
| :--- | :--- |
| `x` / `X` | Delete character under / before cursor |
| `r` | Replace a single character |
| `J` | Join next line to current |
| `~` | Toggle case of character |
| `p` / `P` | Paste after / before cursor |
| `u` | Undo |
| `Ctrl-r` | Redo |
| `.` | **Repeat last change** (very powerful) |

> **Counts:** Put a number before almost any command to repeat it. `5j` moves down 5 lines; `2dw` deletes 2 words; `10x` deletes 10 characters.

---

## 6. Searching and Replacing

### Search

| Command | Action |
| :--- | :--- |
| `/text` | Search forward |
| `?text` | Search backward |
| `n` / `N` | Next / previous match |
| `*` / `#` | Search for word under cursor forward / backward |
| `:noh` | Clear search highlighting *(Vim only)* |

### Find a Character on the Current Line

| Key | Action |
| :--- | :--- |
| `f<char>` / `F<char>` | Jump to next / previous occurrence |
| `t<char>` | Jump to just before the character |
| `;` / `,` | Repeat / reverse the last `f` or `t` |

### Substitute

```vim
:s/old/new/          " first match on current line
:s/old/new/g         " all matches on current line
:%s/old/new/g        " all matches in whole file
:%s/old/new/gc       " ...asking for confirmation each time
:5,12s/old/new/g     " only lines 5 to 12
```

---

## 7. Visual Mode (Selecting Text)

| Key | Selects |
| :--- | :--- |
| `v` | Characters |
| `V` | Whole lines |
| `Ctrl-v` | Rectangular block |

After selecting, apply a verb: `d` delete, `y` copy, `>` indent, `c` change, `~` toggle case, `u` / `U` lowercase / uppercase.

---

## 8. Working with Multiple Files and Windows

| Command | Action |
| :--- | :--- |
| `:e file` | Open another file |
| `:r file` | Insert contents of a file below the cursor |
| `:split` / `:vsplit` | Split window horizontally / vertically |
| `Ctrl-w` + `h/j/k/l` | Move between windows |
| `:bn` / `:bp` | Next / previous buffer |
| `:ls` | List open buffers |

---

## 9. Settings, Shell Commands, and Macros

| Command | Action |
| :--- | :--- |
| `:set number` / `:set nonumber` | Show / hide line numbers |
| `:set ignorecase` | Case-insensitive search |
| `:set hlsearch` | Highlight search matches |
| `:!command` | Run a shell command (e.g., `:!ls`) |
| `:%!sort` | Filter the whole file through a shell command |
| `qa` ... `q` then `@a` | Record a macro into register `a`, then replay it |
| `ma` then `` `a `` | Set a mark `a`, then jump back to it |
| `Ctrl-g` | Show filename and position |

To make settings permanent, add them (without the leading `:`) to `~/.vimrc`.

---

## 10. Quick Survival Kit

If you remember nothing else:

1. `i`: Start typing
2. `Esc`: Stop typing
3. `:wq`: Save and quit
4. `:q!`: Quit without saving
5. `dd`, `yy`, `p`: Delete/cut line, copy line, paste
6. `u`: Undo
7. `/word`: Search

---

## Key Terms & Tips

* **Practice:** Run `vimtutor` in your terminal for interactive lessons, or type `:help` inside Vim.
* **BUFFER:** A temporary holding area in memory where Vim stores the text of a file while you are viewing or editing it.
* **SWAP FILE:** A hidden recovery file (e.g., `.file.txt.swp`) that Vim creates while you edit a file to store unsaved changes and warn if another session opens the same file.