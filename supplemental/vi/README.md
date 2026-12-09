## ***VI NOTES***


`vi` is a modal text editor available on virtually every Unix-like system. Most modern systems ship `vim` (Vi IMproved) under the name `vi`; the commands below work in both.

---

## Modes

vi behaves differently depending on its **mode**. Most beginner confusion comes from being in the wrong one.

| mode | Purpose | Enter with | Leave with |
|------|---------|-----------|------------|
| **Normal** (command) | Navigate, delete, copy, paste, run commands | `Esc` (default on start) | n/a |
| **Insert** | Type text | `i`, `a`, `o`, etc. | `Esc` |
| **Visual** | Select text | `v`, `V`, `Ctrl-v` | `Esc` |
| **Command-line** (ex) | Save, quit, search/replace | `:` | `Enter` or `Esc` |

> ** when in doubt, press `Esc` to return to Normal mode.

---

## Opening, Saving and Quitting

```bash
vi file.txt        # open (or create) a file
vi +25 file.txt    # open at line 25
vi -R file.txt     # open read-only
```

| Command | Action |
|---------|--------|
| `:w` | Save (write) |
| `:q` | Quit (fails if unsaved changes) |
| `:wq` or `:x` or `ZZ` | Save and quit |
| `:q!` or `ZQ` | Quit, discard changes |
| `:w newname` | Save as `newname` |
| `:e!` | Reload file, discard changes |

---

## Entering Insert Mode

| Key | Inserts... |
|-----|-----------|
| `i` / `I` | before cursor / at start of line |
| `a` / `A` | after cursor / at end of line |
| `o` / `O` | new line below / above |
| `s` / `S` | replace character / replace whole line |
| `cw` | change from cursor to end of word |

---

## Navigation (Normal Mode)

### Basic movement

| Key | Moves |
|-----|-------|
| `h` `j` `k` `l` | left, down, up, right |
| `w` / `b` | next word / previous word |
| `e` | end of word |
| `0` / `^` / `$` | line start / first non-blank / line end |
| `gg` / `G` | first line / last line |
| `:n` or `nG` | go to line *n* |
| `%` | jump to matching bracket `() {} []` |

### Screen scrolling

| Key | Action |
|-----|--------|
| `Ctrl-f` / `Ctrl-b` | page forward / back |
| `Ctrl-d` / `Ctrl-u` | half page down / up |
| `H` / `M` / `L` | top / middle / bottom of screen |

---

## 5. Editing: Delete, Copy, Paste, Undo

vi uses **verb + object** grammar. Learn a few verbs and a few objects, and you can combine them freely.

### Verbs (operators)

| Key | Meaning |
|-----|---------|
| `d` | delete (cut) |
| `y` | yank (copy) |
| `c` | change (delete, then enter Insert mode) |
| `>` / `<` | indent / unindent |

### Objects (motions)

`w` word · `b` back a word · `$` to end of line · `0` to start of line · `G` to end of file · `gg` to start of file

### Examples

| Command | Result |
|---------|--------|
| `dw` | delete a word |
| `d$` or `D` | delete to end of line |
| `dd` | delete whole line |
| `3dd` | delete 3 lines |
| `yy` / `yw` | copy line / word |
| `cc` / `cw` | change line / word |
| `>>` | indent line |

### Other editing keys

| Key | Action |
|-----|--------|
| `x` / `X` | delete character under / before cursor |
| `r` | replace a single character |
| `J` | join next line to current |
| `~` | toggle case of character |
| `p` / `P` | paste after / before cursor |
| `u` | undo |
| `Ctrl-r` | redo |
| `.` | **repeat last change** (very powerful) |

> **Counts:** put a number before almost any command to repeat it. `5j` moves down 5 lines; `2dw` deletes 2 words; `10x` deletes 10 characters.

---

## Searching and Replacing

### Search

| Command | Action |
|---------|--------|
| `/text` | search forward |
| `?text` | search backward |
| `n` / `N` | next / previous match |
| `*` / `#` | search for word under cursor forward / backward |
| `:noh` | clear search highlighting |

### Find a character on the current line

| Key | Action |
|-----|--------|
| `f<char>` / `F<char>` | jump to next / previous occurrence |
| `t<char>` | jump to just before the character |
| `;` / `,` | repeat / reverse the last `f` or `t` |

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
|-----|---------|
| `v` | characters |
| `V` | whole lines |
| `Ctrl-v` | rectangular block |

After selecting, apply a verb: `d` delete, `y` copy, `>` indent, `c` change, `~` toggle case, `u` / `U` lowercase / uppercase.

---

## Working with Multiple Files and Windows

| Command | Action |
|---------|--------|
| `:e file` | open another file |
| `:r file` | insert contents of a file below the cursor |
| `:split` / `:vsplit` | split window horizontally / vertically |
| `Ctrl-w` + `h/j/k/l` | move between windows |
| `:bn` / `:bp` | next / previous buffer |
| `:ls` | list open buffers |

---



| Command | Action |
|---------|--------|
| `:set number` / `:set nonumber` | show / hide line numbers |
| `:set ignorecase` | case-insensitive search |
| `:set hlsearch` | highlight search matches |
| `:!command`(or just the command on its own like :ls) | run a shell command (e.g. `:!ls`) |
| `:%!sort` | filter the whole file through a shell command |
| `qa` ... `q` then `@a` | record a macro into register `a`, then replay it |
| `ma` then `` `a `` | set a mark `a`, then jump back to it |
| `Ctrl-g` | show filename and position |

To make settings permanent, add them (without the leading `:`) to `~/.vimrc`.

---

## Quick Survival Kit

If you remember nothing else:

1. `i`: start typing
2. `Esc`: stop typing
3. `:wq`: save and quit
4. `:q!`: quit without saving
5. `dd`, `yy`, `p`: delete/cut line, copy line, paste
6. `u`: undo
7. `/word`: search

---

## Tip: 

Run `vimtutor` in your terminal for  interactive  lessons, or type `:help` inside vim.

**A BUFFER**-temporary holding area for data while its being moved from one place to another.

**SWAP FILE**- file on a storage drive that the operating system uses as an extension of physical memory (RAM). It is part of a broader mechanism called virtual memory, which lets the OS present programs with more usable memory than the hardware physically has.