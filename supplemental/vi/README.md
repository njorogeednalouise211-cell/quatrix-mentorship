# VI NOTES

`vi` is a modal text editor available on virtually every Unix-like system. Most modern systems ship `vim` (Vi IMproved) under the name `vi`; the commands below work in both unless marked *(Vim only)*.

## Contents

1. [Modes](#1-modes)
2. [Opening, Saving, and Quitting](#2-opening-saving-and-quitting)
3. [Entering Insert Mode](#3-entering-insert-mode)
4. [Navigation](#4-navigation-normal-mode)
5. [Editing: Delete, Copy, Paste, Undo](#5-editing-delete-copy-paste-undo)
6. [Text Objects](#6-text-objects-vim-only)
7. [Registers](#7-registers-clipboards)
8. [Searching and Replacing](#8-searching-and-replacing)
9. [The `:g` (Global) Command](#9-the-g-global-command)
10. [Visual Mode](#10-visual-mode-selecting-text)
11. [Multiple Files, Windows, and Tabs](#11-working-with-multiple-files-windows-and-tabs)
12. [Marks and Jumps](#12-marks-and-jumps)
13. [Macros](#13-macros)
14. [Settings and `.vimrc`](#14-settings-and-vimrc)
15. [Shell Integration](#15-shell-integration)
16. [Indentation, Folding, Spell Check, Diff](#16-indentation-folding-spell-check-and-diff)
17. [Command-Line Mode Tips](#17-command-line-mode-tips)
18. [Getting Help](#18-getting-help)
19. [Troubleshooting](#19-troubleshooting-common-problems)
20. [Common Recipes](#20-common-recipes)
21. [vi vs Vim vs Neovim](#21-vi-vs-vim-vs-neovim)
22. [Quick Survival Kit](#22-quick-survival-kit)
23. [Key Terms & Tips](#key-terms--tips)

---

## 1. Modes

`vi` behaves differently depending on its **mode**. Most beginner confusion comes from being in the wrong one.

| Mode | Purpose | Enter with | Leave with |
| :--- | :--- | :--- | :--- |
| **Normal** (command) | Navigate, delete, copy, paste, run commands | `Esc` (default on start) | n/a |
| **Insert** | Type text | `i`, `a`, `o`, etc. | `Esc` |
| **Replace** | Overwrite text as you type | `R` | `Esc` |
| **Visual** | Select text | `v`, `V`, `Ctrl-v` | `Esc` |
| **Command-line** (ex) | Save, quit, search/replace | `:` | `Enter` or `Esc` |

> **Tip:** When in doubt, press `Esc` to return to Normal mode. Pressing it twice is harmless.

> **Tip:** Run `:set showmode` to display `-- INSERT --`, `-- VISUAL --`, etc. at the bottom of the screen. Vim shows this by default.

> **Tip:** `Ctrl-[` is equivalent to `Esc` and is easier to reach on some keyboards. `Ctrl-c` also leaves Insert mode, but it skips abbreviations and some autocommands.

---

## 2. Opening, Saving, and Quitting

```bash
vi file.txt          # open (or create) a file
vi +25 file.txt      # open at line 25
vi + file.txt        # open at the last line
vi +/pattern file    # open at the first match of "pattern"
vi -R file.txt       # open read-only (also: view file.txt)
vi file1 file2       # open several files (see :next / :prev)
vi -o f1 f2          # open in horizontal splits  (Vim only)
vi -O f1 f2          # open in vertical splits    (Vim only)
vi -p f1 f2          # open each file in a tab    (Vim only)
vi -d f1 f2          # diff mode, same as vimdiff (Vim only)
vi -r file.txt       # recover from a swap file after a crash
vi -u NONE file.txt  # start without loading your .vimrc (good for debugging)
```

| Command | Action |
| :--- | :--- |
| `:w` | Save (write) |
| `:q` | Quit (fails if unsaved changes) |
| `:wq` or `:x` or `ZZ` | Save and quit |
| `:q!` or `ZQ` | Quit, discard changes |
| `:w newname` | Write a copy to `newname` (you keep editing the original) |
| `:saveas newname` | Save as `newname` and switch to editing it |
| `:e!` | Reload file, discard changes |
| `:wa` | Write all open buffers |
| `:qa` / `:qa!` | Quit all windows / quit all and discard changes |
| `:wqa` or `:xa` | Write all and quit |
| `:w >> file` | Append the current buffer to the end of `file` |
| `:5,10w part.txt` | Write only lines 5 to 10 to a new file |
| `:f` or `Ctrl-g` | Show the current filename and position |

> **`:x` vs `:wq`:** `:x` only writes if the file was modified, so it leaves the file's modification time alone when nothing changed. `:wq` always writes.

> **Saving a root-owned file you forgot to open with sudo:**
> ```vim
> :w !sudo tee % > /dev/null
> ```
> Then `:q!` (Vim will offer to reload the file).

---

## 3. Entering Insert Mode

| Key | Inserts... |
| :--- | :--- |
| `i` / `I` | Before cursor / at start of line (first non-blank) |
| `a` / `A` | After cursor / at end of line |
| `o` / `O` | New line below / above |
| `s` / `S` | Replace character / replace whole line |
| `cw` | Change from cursor to end of word |
| `C` | Change from cursor to end of line |
| `cc` | Change the whole line (keeps indentation if `autoindent` is on) |
| `R` | Replace mode: overwrite characters until `Esc` |
| `gi` | Insert where you last left Insert mode *(Vim only)* |
| `gI` | Insert at column 1, ignoring indentation *(Vim only)* |

> **Counts work with insert commands.** `3ihello<Esc>` types `hello` three times. `5o--<Esc>` adds five lines containing `--`. `20i-<Esc>` draws a line of 20 dashes.

### Useful keys while in Insert mode

| Key | Action |
| :--- | :--- |
| `Ctrl-h` | Backspace |
| `Ctrl-w` | Delete the word before the cursor |
| `Ctrl-u` | Delete everything typed before the cursor on this line |
| `Ctrl-t` / `Ctrl-d` | Indent / unindent the current line |
| `Ctrl-o` | Run **one** Normal-mode command, then return to Insert *(Vim only)* |
| `Ctrl-r {reg}` | Paste a register's contents (e.g. `Ctrl-r 0` pastes the last yank) |
| `Ctrl-n` / `Ctrl-p` | Autocomplete a word (next / previous match) *(Vim only)* |
| `Ctrl-v {char}` | Insert the next key literally (e.g. `Ctrl-v Tab` inserts a real tab even with `expandtab`) |
| `Ctrl-v u20ac` | Insert a Unicode character by hex code (`€`) *(Vim only)* |
| `Ctrl-k {c1}{c2}` | Insert a digraph (e.g. `Ctrl-k e:` gives `ë`) *(Vim only)* |

---

## 4. Navigation (Normal Mode)

### Basic Movement

| Key | Moves |
| :--- | :--- |
| `h` `j` `k` `l` | Left, down, up, right |
| `w` / `b` | Next word / previous word |
| `e` | End of word |
| `ge` | End of previous word *(Vim only)* |
| `W` / `B` / `E` | Same as `w` / `b` / `e`, but a "WORD" is anything separated by whitespace (punctuation included) |
| `0` / `^` / `$` | Line start / first non-blank / line end |
| `+` / `-` | First non-blank of next / previous line |
| `gg` / `G` | First line / last line |
| `:n` or `nG` | Go to line *n* |
| `50%` | Go to the line 50% of the way through the file |
| `%` | Jump to matching bracket `() {} []` |
| `gj` / `gk` | Move by *screen* line on wrapped lines *(Vim only)* |

### Larger Units

| Key | Moves |
| :--- | :--- |
| `)` / `(` | Next / previous sentence |
| `}` / `{` | Next / previous paragraph (blank-line separated) |
| `]]` / `[[` | Next / previous section (in code, often a `{` in column 1) |
| `[{` / `]}` | Jump to the enclosing unmatched `{` / `}` *(Vim only)* |

### Screen Scrolling

| Key | Action |
| :--- | :--- |
| `Ctrl-f` / `Ctrl-b` | Page forward / back |
| `Ctrl-d` / `Ctrl-u` | Half page down / up |
| `Ctrl-e` / `Ctrl-y` | Scroll the screen one line down / up (cursor stays put) |
| `H` / `M` / `L` | Top / middle / bottom of screen |
| `zt` / `zz` / `zb` | Scroll so the cursor line is at the top / center / bottom |

### Finding Characters on a Line

| Key | Action |
| :--- | :--- |
| `f<char>` / `F<char>` | Jump to next / previous occurrence |
| `t<char>` / `T<char>` | Jump to just before / just after the character (forward / backward) |
| `;` / `,` | Repeat / reverse the last `f`, `F`, `t`, or `T` |

> **Motions combine with verbs.** `dt,` deletes up to (not including) the next comma. `cf)` changes through the next `)`. `d2f"` deletes through the second `"`.

### Jumping Around

| Key | Action |
| :--- | :--- |
| `Ctrl-o` / `Ctrl-i` | Go back / forward through your jump history *(Vim only)* |
| ``` `` ``` | Jump back to where you were before the last jump |
| `gf` | Open the file whose name is under the cursor *(Vim only)* |
| `gd` | Go to the local definition of the word under the cursor *(Vim only)* |
| `g;` / `g,` | Go to the position of the last / next change *(Vim only)* |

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
| `=` | Auto-indent |
| `!` | Filter through an external command (e.g. `!ipsort`) |
| `gu` / `gU` / `g~` | Lowercase / uppercase / toggle case *(Vim only)* |
| `gq` | Reformat / wrap text to `textwidth` *(Vim only)* |

### Objects (Motions)

`w` word · `b` back a word · `e` end of word · `$` to end of line · `0` to start of line · `G` to end of file · `gg` to start of file · `}` to end of paragraph · `%` to matching bracket · `f,` through next comma · `t;` up to next semicolon

### Examples

| Command | Result |
| :--- | :--- |
| `dw` | Delete a word |
| `d$` or `D` | Delete to end of line |
| `d0` | Delete to start of line |
| `dd` | Delete whole line |
| `3dd` | Delete 3 lines |
| `dG` / `dgg` | Delete from here to end / start of file |
| `d}` | Delete to the end of the paragraph |
| `yy` / `yw` | Copy line / word |
| `Y` | Copy line (same as `yy` in vi and Vim; some setups, like Neovim, remap it to `y$`) |
| `cc` / `cw` | Change line / word |
| `>>` / `<<` | Indent / unindent line |
| `gUU` | Uppercase the whole line *(Vim only)* |
| `guiw` | Lowercase the word under the cursor *(Vim only)* |
| `g~~` | Toggle case of the whole line *(Vim only)* |

### Other Editing Keys

| Key | Action |
| :--- | :--- |
| `x` / `X` | Delete character under / before cursor |
| `r` | Replace a single character |
| `J` | Join next line to current (adds a space) |
| `gJ` | Join without adding a space *(Vim only)* |
| `~` | Toggle case of character |
| `p` / `P` | Paste after / before cursor (or below / above for whole lines) |
| `]p` | Paste and match the indentation of the current line *(Vim only)* |
| `u` | Undo |
| `Ctrl-r` | Redo *(Vim only)* |
| `U` | Undo all changes on the current line |
| `.` | **Repeat last change** (very powerful) |
| `Ctrl-a` / `Ctrl-x` | Increment / decrement the number under or after the cursor *(Vim only)* |

> **Counts:** Put a number before almost any command to repeat it. `5j` moves down 5 lines; `2dw` deletes 2 words; `10x` deletes 10 characters. `5Ctrl-a` adds 5 to a number.

### Handy Combos

| Keys | Effect |
| :--- | :--- |
| `xp` | Swap two characters |
| `ddp` | Swap the current line with the one below |
| `ddkP` | Swap the current line with the one above |
| `yyp` | Duplicate the current line |
| `cwnew<Esc>` then `w.` | Change a word, move on, repeat the change |
| `A;<Esc>` | Append a semicolon to the end of the line |
| `I# <Esc>` | Comment out a line with `#` |
| `ea` | Jump to the end of the word and start appending |
| `ciw` | Replace the whole word under the cursor, wherever you are in it *(Vim only)* |

### Moving and Copying Lines with Ex Commands

```vim
:m0              " move current line to the top of the file
:m$              " move current line to the bottom
:m+1             " move current line down one (swap with next)
:m-2             " move current line up one
:t.              " copy (transfer) current line below itself
:t0              " copy current line to the top of the file
:5,8t$           " copy lines 5-8 to the end of the file
:5,8m12          " move lines 5-8 to below line 12
```

### Undo in Depth

| Command | Action |
| :--- | :--- |
| `u` | Undo (original vi has one level; Vim has many) |
| `Ctrl-r` | Redo *(Vim only)* |
| `:earlier 10m` / `:later 10m` | Go back / forward 10 minutes in the undo history *(Vim only)* |
| `:earlier 1f` | Revert to the state at the last file save *(Vim only)* |
| `g-` / `g+` | Move backward / forward through undo *branches* *(Vim only)* |
| `:set undofile` | Keep undo history across sessions *(Vim only)* |

---

## 6. Text Objects *(Vim only)*

Text objects let you operate on a *thing* no matter where the cursor is inside it. Use `i` for "**inner**" (without surrounding delimiters/space) and `a` for "**around**" (including them).

| Object | Meaning |
| :--- | :--- |
| `iw` / `aw` | Word / word plus trailing space |
| `iW` / `aW` | WORD (whitespace-separated) |
| `is` / `as` | Sentence |
| `ip` / `ap` | Paragraph |
| `i"` / `a"` | Inside / around double quotes (also `i'` and `` i` ``) |
| `i(` or `ib` / `a(` | Inside / around parentheses |
| `i{` or `iB` / `a{` | Inside / around curly braces |
| `i[` / `a[` | Inside / around square brackets |
| `i<` / `a<` | Inside / around angle brackets |
| `it` / `at` | Inside / around an HTML/XML tag pair |

### Examples

| Command | Result |
| :--- | :--- |
| `ciw` | Change the word under the cursor |
| `ci"` | Change everything inside the quotes (works from anywhere on the line before or inside them) |
| `di(` | Delete everything inside the parentheses |
| `da{` | Delete a whole `{ ... }` block including braces |
| `yap` | Yank the paragraph |
| `dit` | Delete the contents of the current HTML tag |
| `vip` | Select the current paragraph |
| `gUiw` | Uppercase the word |
| `>i{` | Indent everything inside the braces |

---

## 7. Registers (Clipboards)

Every delete and yank goes into a **register**. Prefix a command with `"x` to use register `x`.

| Register | Contents |
| :--- | :--- |
| `""` | The unnamed register (default for `p`, `P`) |
| `"0` | The last **yank** (not overwritten by deletes) |
| `"1`-`"9` | Recent deletes of a line or more (`"1` newest) |
| `"a`-`"z` | Named registers for your own use. Use uppercase (`"A`) to *append* |
| `"_` | Black hole: discards text without touching other registers |
| `"+` | System clipboard *(needs a Vim built with clipboard support)* |
| `"*` | Primary selection (X11 middle-click) |
| `".` | Last inserted text |
| `":` | Last command-line command |
| `"/` | Last search pattern |
| `"%` | Current filename |

```vim
"ayy          " yank line into register a
"Ayy          " append another line to register a
"ap           " paste register a
"_dd          " delete a line without overwriting your yank
"+y$          " yank to end of line into the system clipboard
"0p           " paste the last yank, even if you've deleted since
:reg          " list all registers (:reg a b shows only a and b)
```

> **The classic gotcha:** you yank a word, delete another word to replace it, then `p` pastes the *deleted* word. Use `"0p` to paste what you yanked, or delete with `"_d` so the yank survives.

> **Check clipboard support:** `vim --version | grep clipboard`. You want `+clipboard`. Terminal Vim without it can't use `"+`; you can often paste with your terminal's own shortcut in Insert mode instead (use `:set paste` first, see Troubleshooting).

---

## 8. Searching and Replacing

### Search

| Command | Action |
| :--- | :--- |
| `/text` | Search forward |
| `?text` | Search backward |
| `n` / `N` | Next / previous match |
| `*` / `#` | Search for whole word under cursor forward / backward |
| `g*` / `g#` | Same, but also match inside longer words *(Vim only)* |
| `//` + `Enter` | Reuse the last search pattern |
| `/text/e` | Put the cursor at the **end** of the match |
| `/text/+1` | Put the cursor one line below the match |
| `:noh` | Clear search highlighting *(Vim only)* |
| `q/` | Open the search history in an editable window *(Vim only)* |

### Search Options

```vim
:set ignorecase    " case-insensitive search
:set smartcase     " ...unless the pattern contains a capital letter
:set incsearch     " show matches as you type
:set hlsearch      " highlight all matches
:set wrapscan      " wrap around the end of the file (on by default)
```

Per-search case control: `/foo\c` forces case-insensitive, `/foo\C` forces case-sensitive.

###  Vim's default "magic" mode

| Pattern | Matches |
| :--- | :--- |
| `.` | Any single character |
| `*` | Zero or more of the previous item |
| `\+` | One or more *(Vim only)* |
| `\?` or `\=` | Zero or one *(Vim only)* |
| `\{n,m}` | Between *n* and *m* repeats *(Vim only)* |
| `\(...\)` | Capture group (back-reference as `\1`, `\2`, ...) |
| backslash + pipe | Alternation: `foo`, then backslash-pipe, then `bar` matches either (see the `\v` note below) |
| `^` / `$` | Start / end of line |
| `\<` / `\>` | Start / end of word |
| `[abc]` / `[^abc]` | Any of / none of those characters |
| `[a-z]` | Character range |
| `\d` `\w` `\s` | Digit, word character, whitespace *(Vim only)* |
| `\D` `\W` `\S` | Opposites of the above *(Vim only)* |
| `\n` | End-of-line (newline) in a pattern |
| `~` | The previous replacement string |

> **Note the backslashes:** in default magic mode, `+ ? | ( ) { }` are *literal* until escaped. This matches `grep`'s Basic Regular Expressions. Start a pattern with `\v` ("very magic") to use them unescaped, like `grep -E`:
> ```vim
> /\v(foo|bar)+\d{2,4}
> ```

### Substitute

```vim
:s/old/new/          " first match on current line
:s/old/new/g         " all matches on current line
:%s/old/new/g        " all matches in whole file
:%s/old/new/gc       " ...asking for confirmation each time
:5,12s/old/new/g     " only lines 5 to 12
:.,$s/old/new/g      " from current line to end of file
:'<,'>s/old/new/g    " only the visual selection (auto-filled when you press : in Visual mode)
:%s/old/new/gi       " ignore case for this substitution
:%s/old/new/gn       " don't replace, just COUNT the matches
:%s//new/g           " reuse the last search pattern as "old"
:s#/usr/bin#/opt/bin#g   " use any delimiter to avoid escaping slashes
```

**Flags:** `g` all matches on the line · `c` confirm · `i` ignore case · `I` match case · `n` count only · `e` suppress "pattern not found" errors · `&` keep flags from the previous `:s`

**Confirm prompt keys (`c` flag):** `y` replace · `n` skip · `a` replace all remaining · `q` or `Esc` quit · `l` replace this one and quit

### Special Characters in the Replacement

| Sequence | Meaning |
| :--- | :--- |
| `&` | The whole matched text |
| `\1` ... `\9` | Captured group |
| `\r` | Insert a line break |
| `\t` | Insert a tab |
| `\u` / `\l` | Uppercase / lowercase the next character *(Vim only)* |
| `\U` ... `\E` | Uppercase everything until `\E` *(Vim only)* |
| `\L` ... `\E` | Lowercase everything until `\E` *(Vim only)* |
| `\=` | Evaluate an expression *(Vim only)* |

### Substitution Examples

```vim
:%s/\s\+$//e                   " strip trailing whitespace
:%s/\r$//                      " remove Windows carriage returns (^M)
:%s/\<cat\>/dog/g              " whole-word replace only
:%s/\(\w\+\) \(\w\+\)/\2 \1/   " swap two words (back-references)
:%s/\v(\w+) (\w+)/\2 \1/       " same, with \v so no backslashes needed
:%s/\w\+/\u&/g                 " Capitalize Every Word
:%s/,/\r/g                     " turn every comma into a newline
:%s/^/> /                      " prefix every line with "> "
:%s/\n\n\+/\r\r/               " collapse runs of blank lines
:%s/\d\+/\=submatch(0)*2/g     " double every number in the file
```

### Repeating a Substitution

| Command | Action |
| :--- | :--- |
| `&` | Repeat the last `:s` on the current line |
| `g&` | Repeat the last `:s` with the same flags on the whole file |
| `:&&` | Repeat the last `:s` with the same flags on the current line |

### Search-and-Change Trick *(Vim only)*

Search for a word, then type `cgn` + the replacement + `Esc`. Press `.` to apply the same change to the next match, or `n` to skip one. It's an interactive alternative to `:%s///gc`.

### Ranges Used with Ex Commands

| Range | Meaning |
| :--- | :--- |
| `5` | Line 5 |
| `.` / `$` | Current line / last line |
| `%` | Whole file (same as `1,$`) |
| `.,+3` | Current line and the next 3 |
| `'a,'b` | From mark `a` to mark `b` |
| `/start/,/end/` | From the next line matching `start` to the next matching `end` |
| `'<,'>` | The last visual selection |

---

## 9. The `:g` (Global) Command

`:g/pattern/command` runs an ex command on **every line** that matches the pattern. `:v/pattern/command` (or `:g!`) runs it on lines that do **not** match.

```vim
:g/TODO/d                    " delete every line containing TODO
:v/\S/d                      " delete all blank (or whitespace-only) lines
:g/^$/d                      " delete empty lines
:g/pattern/p                 " print matching lines (like grep)
:g/pattern/t$                " copy every matching line to the end of the file
:g/pattern/m0                " move every matching line to the top
:g/^/m0                      " reverse the order of all lines
:g/error/s/old/new/g         " substitute only on lines containing "error"
:g/pattern/normal Atext      " run Normal-mode keys (here: append "text") on each match
:g/^#/d                      " delete comment lines
:g/pattern/-1j               " join each matching line with the line above it
:5,20g/foo/d                 " restrict to a line range
```

> **Tip:** `:g` plus `:normal` is one of the most powerful combinations in Vim, because you can run any Normal-mode command on a set of lines.

---

## 10. Visual Mode (Selecting Text)

| Key | Selects |
| :--- | :--- |
| `v` | Characters |
| `V` | Whole lines |
| `Ctrl-v` | Rectangular block |
| `gv` | Re-select the previous selection |

After selecting, apply a verb: `d` delete, `y` copy, `>` indent, `c` change, `~` toggle case, `u` / `U` lowercase / uppercase, `J` join lines, `=` auto-indent, `r{char}` replace every selected character, `:` run an ex command on the selection, `p` replace the selection with the register contents.

| Key | Action |
| :--- | :--- |
| `o` | Jump to the other end of the selection (to adjust it) |
| `O` | In block mode, jump to the other *corner* horizontally |
| `iw` `ap` `i"` etc. | Extend the selection by a text object *(Vim only)* |
| `$` | In block mode, extend every line to its own end |

### Block Mode Recipes

```text
Ctrl-v  jjj  I# <Esc>       Insert "# " at the start of 4 lines (comment them out)
Ctrl-v  jjj  $  A;  <Esc>   Append ";" to the end of 4 lines of different lengths
Ctrl-v  jjj  l  d           Delete a 2-column-wide block
Ctrl-v  jjj  c new <Esc>    Replace a column on every selected line
```

> In block mode, the text you type after `I` or `A` appears only on the first line while you type, then is applied to all selected lines after you press `Esc`.

---

## 11. Working with Multiple Files, Windows, and Tabs

### Files and Buffers

| Command | Action |
| :--- | :--- |
| `:e file` | Open another file |
| `:e!` | Reload the current file, discarding changes |
| `:e .` | Open the file explorer for the current directory (`netrw`) |
| `:r file` | Insert contents of a file below the cursor |
| `:r !cmd` | Insert the output of a shell command below the cursor |
| `:bn` / `:bp` | Next / previous buffer |
| `:b3` or `:b name` | Switch to buffer number 3 / the buffer matching `name` |
| `:ls` | List open buffers |
| `:bd` | Delete (close) the current buffer |
| `Ctrl-^` | Toggle between the current and previous (alternate) file |
| `:next` / `:prev` | Move through files given on the command line |
| `:pwd` / `:cd dir` | Show / change the working directory |

> **`:set hidden`** lets you switch buffers without saving first. Without it, Vim refuses to leave a modified buffer.

### Windows (Splits)

| Command | Action |
| :--- | :--- |
| `:split` / `:vsplit` | Split window horizontally / vertically |
| `:sp file` / `:vs file` | Split and open `file` |
| `Ctrl-w` + `h/j/k/l` | Move between windows |
| `Ctrl-w w` | Cycle to the next window |
| `Ctrl-w c` | Close the current window |
| `Ctrl-w o` | Close all **other** windows |
| `Ctrl-w =` | Make all windows equal size |
| `Ctrl-w +` / `Ctrl-w -` | Taller / shorter |
| `Ctrl-w >` / `Ctrl-w <` | Wider / narrower |
| `Ctrl-w H/J/K/L` | Move the current window to the far left / bottom / top / right |
| `:q` | Closes only the current window (the last one exits Vim) |

### Tabs *(Vim only)*

| Command | Action |
| :--- | :--- |
| `:tabnew file` | Open a file in a new tab |
| `gt` / `gT` | Next / previous tab |
| `3gt` | Go to tab 3 |
| `:tabs` | List tabs |
| `:tabc` | Close the current tab |
| `:tabo` | Close all other tabs |

> A Vim **tab** is a collection of windows (a layout), not a file. Buffers are the files.

---

## 12. Marks and Jumps

| Command | Action |
| :--- | :--- |
| `ma` | Set mark `a` at the cursor (lowercase = this file only) |
| `` `a `` | Jump to the exact position of mark `a` |
| `'a` | Jump to the start of the line of mark `a` |
| `mA` | Set a **global** mark (uppercase works across files) |
| `d'a` | Delete from the current line to the line of mark `a` |
| `:marks` | List all marks |
| `:delmarks a` | Delete mark `a` |

### Automatic Marks

| Mark | Position |
| :--- | :--- |
| ``` `` ``` or `''` | Position before the last jump |
| `` `. `` | Where the last change was made |
| `` `^ `` | Where Insert mode was last exited |
| `` `[ `` / `` `] `` | Start / end of the last changed or yanked text |
| `` `< `` / `` `> `` | Start / end of the last Visual selection |

---

## 13. Macros

A macro records a sequence of keystrokes into a register so you can replay it.

| Command | Action |
| :--- | :--- |
| `qa` ... `q` | Record into register `a`; press `q` again to stop |
| `@a` | Replay macro `a` |
| `@@` | Replay the last macro again |
| `10@a` | Replay macro `a` 10 times |
| `:%normal @a` | Run macro `a` on every line |
| `:5,10normal @a` | Run macro `a` on lines 5-10 |
| `qA` ... `q` | Append more keystrokes to the existing macro `a` |
| `"ap` | Paste the macro's text so you can edit it |
| `"ayy` | Yank the edited line back into register `a` |

### Writing Reliable Macros

1. **Start from a known position.** Begin with `0` or `^` so the macro works wherever the cursor was.
2. **Use motions that fail safely.** `f,` or `/pattern` stop the macro (and any repeat count) when nothing matches.
3. **End by moving to the next target**, e.g. `j0`, so `@@` or `100@a` can run it on the next line.
4. **Prefer text objects and searches over fixed counts**, so differences in line length don't break it.

> If you see `recording @a` at the bottom of the screen and didn't mean to, you pressed `q` by accident. Press `q` again to stop.

---

## 14. Settings and `.vimrc`

| Command | Action |
| :--- | :--- |
| `:set number` / `:set nonumber` | Show / hide line numbers |
| `:set relativenumber` | Show line numbers relative to the cursor *(Vim only)* |
| `:set ignorecase` | Case-insensitive search |
| `:set hlsearch` | Highlight search matches |
| `:set number!` | Toggle an option on/off |
| `:set number?` | Query the current value of an option |
| `:set number&` | Reset an option to its default |
| `:set all` | Show all options |
| `:set list` | Show tabs and line ends as visible characters |
| `:set wrap` / `:set nowrap` | Soft-wrap long lines or not |
| `Ctrl-g` | Show filename and position |

To make settings permanent, add them (without the leading `:`) to `~/.vimrc`. In `.vimrc`, comments start with `"`. Run `:echo $MYVIMRC` to see which file Vim loaded, and `:source ~/.vimrc` (or `:so %` while editing it) to reload it without restarting.

### Sample `~/.vimrc`

```vim
" --- Basics ---
set nocompatible          " use Vim features, not strict vi behavior
syntax on                 " syntax highlighting
filetype plugin indent on " filetype-aware indent and plugins
set encoding=utf-8
set hidden                " allow switching buffers with unsaved changes
set mouse=a               " mouse support (optional)
set backspace=indent,eol,start

" --- Display ---
set number                " line numbers
set ruler                 " show cursor position
set showcmd               " show partial commands as you type
set cursorline            " highlight the current line
set scrolloff=5           " keep 5 lines visible around the cursor
set wildmenu              " better command-line completion

" --- Search ---
set incsearch             " search as you type
set hlsearch              " highlight matches
set ignorecase smartcase  " case-insensitive unless you type a capital

" --- Indentation ---
set tabstop=4             " a tab displays as 4 columns
set shiftwidth=4          " indent size for >> and auto-indent
set softtabstop=4         " Tab/Backspace act like 4 spaces
set expandtab             " insert spaces instead of tab characters
set autoindent            " copy indentation from the previous line

" --- Safety / convenience ---
set undofile              " persistent undo
set clipboard=unnamedplus " yank/paste uses the system clipboard (if supported)
```

> **Tabs vs spaces:** `tabstop` controls how wide an existing tab *looks*; `shiftwidth` controls how far `>>` indents; `expandtab` converts new tabs to spaces. Use `:retab` to convert existing tabs to spaces after setting `expandtab`. Makefiles require real tabs, so use `:set noexpandtab` there.

---

## 15. Shell Integration

| Command | Action |
| :--- | :--- |
| `:!command` | Run a shell command (e.g., `:!ls`) |
| `:!python3 %` | Run the current file (`%` expands to the filename) |
| `:!chmod +x %` | Make the current file executable |
| `:r !date` | Insert the output of `date` below the cursor |
| `:%!sort` | Filter the whole file through a shell command |
| `:%!sort -u` | Sort and remove duplicate lines |
| `:5,10!sort` | Filter only lines 5-10 |
| `:'<,'>!column -t` | Filter the visual selection |
| `!!command` | Replace the current line with the output of the command run on it (e.g. `!!date`) |
| `!ipsort` | Sort the current paragraph (`!` + text object `ip` + command) |
| `:w !command` | Send the buffer as input to a command (without changing the file) |
| `:sh` | Open a shell; type `exit` to return |
| `Ctrl-z` | Suspend Vim and return to the shell; type `fg` to come back |
| `:terminal` | Open a terminal in a window *(Vim 8.1+)* |

---

## 16. Indentation, Folding, Spell Check, and Diff

### Indentation

| Command | Action |
| :--- | :--- |
| `>>` / `<<` | Indent / unindent a line |
| `3>>` | Indent three lines |
| `==` | Auto-indent the current line |
| `gg=G` | Auto-indent the entire file |
| `=i{` | Auto-indent the code inside braces *(Vim only)* |
| `:retab` | Re-apply tab settings to existing indentation |

### Folding *(Vim only)*

| Command | Action |
| :--- | :--- |
| `zf{motion}` | Create a fold (e.g. `zfap` folds a paragraph) |
| `za` | Toggle the fold under the cursor |
| `zo` / `zc` | Open / close the fold |
| `zR` / `zM` | Open / close **all** folds |
| `zd` / `zE` | Delete this fold / all folds |

Set `:set foldmethod=indent` (or `syntax`, `marker`) for automatic folds.

### Spell Check *(Vim only)*

| Command | Action |
| :--- | :--- |
| `:set spell` / `:set nospell` | Turn spell check on / off |
| `]s` / `[s` | Next / previous misspelled word |
| `z=` | Suggest corrections |
| `zg` | Add the word to your dictionary |
| `zw` | Mark a word as wrong |

### Diff Mode *(Vim only)*

```bash
vimdiff file1 file2        # or: vi -d file1 file2
```

| Command | Action |
| :--- | :--- |
| `]c` / `[c` | Next / previous difference |
| `do` | Obtain the other file's version of the change |
| `dp` | Put this file's version into the other file |
| `:diffupdate` | Rescan for differences |

---

## 17. Command-Line Mode Tips

| Key | Action |
| :--- | :--- |
| `Tab` | Complete commands, filenames, options |
| `Ctrl-d` | List possible completions |
| `Up` / `Down` | Scroll through history (filtered by what you've typed) |
| `q:` | Open the command history in an editable window *(Vim only)* |
| `@:` | Repeat the last ex command |
| `Ctrl-r Ctrl-w` | Insert the word under the cursor into the command line |
| `Ctrl-r {reg}` | Insert a register (e.g. `Ctrl-r "` for the last yank) |
| `Ctrl-b` / `Ctrl-e` | Jump to the start / end of the command line |
| `Ctrl-w` | Delete the previous word |
| `Ctrl-c` or `Esc` | Cancel |
| `:history` | Show command history |

> **Example:** put the cursor on a word and type `:%s/` `Ctrl-r Ctrl-w` `/new/g` to substitute every occurrence of that word.

---

## 18. Getting Help

| Command | Action |
| :--- | :--- |
| `:help` | Open the main help file |
| `:help {topic}` | Help for a topic, e.g. `:help :substitute` |
| `:help user-manual` | The full, readable user manual |
| `:help quickref` | One-page quick reference |
| `:help index` | List of every key mapping by mode |
| `:helpgrep text` | Search all help files for `text` |
| `Ctrl-]` | Follow a help link under the cursor |
| `Ctrl-t` or `Ctrl-o` | Go back after following a link |
| `:q` | Close the help window |

**Help prefixes** tell Vim which mode you mean: `:help i_CTRL-W` (Insert mode), `:help v_o` (Visual mode), `:help c_CTRL-R` (command line), `:help 'tabstop'` (option, in quotes), `:help :g` (ex command, with colon).

---

## 19. Troubleshooting: Common Problems

| Symptom | Cause and fix |
| :--- | :--- |
| **"Swap file ... already exists!"** | Another session has the file open, or a previous one crashed. Options: `(O)pen Read-Only`, `(E)dit anyway`, `(R)ecover`, `(D)elete it`, `(Q)uit`, `(A)bort`. After recovering, check the text, save, then delete the old `.swp` file. |
| **E37: No write since last change** | You have unsaved changes. Use `:w` first, or `:q!` to discard. |
| **E45: 'readonly' option is set** | Use `:w!` to force the write, or fix the permissions. |
| **E212: Can't open file for writing** | You lack permission. Use `:w !sudo tee % > /dev/null`, or save elsewhere with `:w ~/copy.txt`. |
| **Terminal seems frozen** | You probably pressed `Ctrl-s` (pause output). Press `Ctrl-q` to resume. |
| **Typing triggers commands instead of text** | You're in Normal mode. Press `i`. |
| **Everything is uppercase / commands are wrong** | Caps Lock is on. |
| **Stuck in "Ex mode" after pressing `Q`** | Type `visual` and press Enter to return to Normal mode. |
| **Arrow keys insert `A B C D`, backspace misbehaves** | Vim is running in vi-compatible mode. Use `:set nocompatible` (create a `~/.vimrc` to fix it permanently). |
| **Pasted code is staircased or double-indented** | Auto-indent is reacting to pasted text. Run `:set paste` before pasting and `:set nopaste` after, or paste with `"+p`. |
| **Lines end with `^M`** | The file has Windows line endings. Use `:set ff=unix` then `:w`, or `:%s/\r//g`. |
| **`recording @a` appears at the bottom** | You pressed `q` by accident. Press `q` to stop recording. |
| **Vim suspended after `Ctrl-z`** | Type `fg` in the shell to resume it. |
| **Can't see tabs / trailing spaces** | Use `:set list` to display hidden characters. |
| **Search highlights won't go away** | Use `:noh`. Consider mapping it to a key. |
| **Search finds nothing, but you know it's there** | Check `ignorecase`/`smartcase`, and remember special characters (`. * [ ] ~ /`) need a backslash to be literal. |
| **Accidentally changed a lot of text** | Use `u` repeatedly, or `:earlier 5m`. To discard everything, `:e!`. |

---

## 20. Common Recipes

| Task | How |
| :--- | :--- |
| Delete all lines containing a word | `:g/word/d` |
| Delete all lines *not* containing a word | `:v/word/d` |
| Delete all blank lines | `:g/^$/d` |
| Remove trailing whitespace | `:%s/\s\+$//e` |
| Replace a word everywhere | `:%s/\<old\>/new/g` |
| Replace, confirming each one | `:%s/old/new/gc` |
| Count occurrences of a word | `:%s/word//gn` |
| Sort the whole file | `:%!sort` or `:sort` |
| Sort and remove duplicates | `:sort u` |
| Reverse the order of lines | `:g/^/m0` |
| Duplicate a line | `yyp` |
| Swap two lines | `ddp` |
| Comment 5 lines with `#` | `Ctrl-v` `4j` `I# ` `Esc` |
| Uncomment those lines | `Ctrl-v` `4j` `l` `d` |
| Wrap a word in quotes | `ciw"` `Ctrl-r"` `"` `Esc` |
| Change text inside quotes | `ci"` |
| Delete a function body (inside braces) | `di{` |
| Re-indent the whole file | `gg=G` |
| Number a list of lines | `:%s/^/\=line('.') . '. '/` |
| Join all lines of a paragraph | `vipJ` |
| Reformat a paragraph to 72 columns | `:set textwidth=72` then `gqap` |
| Insert today's date | `:r !date` |
| Insert a divider of 40 `=` signs | `40i=` `Esc` |
| Go to the file's first and last line | `gg` and `G` |
| Select the entire file | `ggVG` |
| Copy the entire file | `ggyG` |
| Copy the file to the system clipboard | `gg"+yG` |
| Open the file under the cursor | `gf` |
| Show every line matching a word in a list | `:g/word/#` |
| Make a file lowercase | `ggguG` |
| Edit the same text on many lines | `Ctrl-v`, select column, `c`, type, `Esc` |

---

## 21. vi vs Vim vs Neovim

| Editor | Notes |
| :--- | :--- |
| **vi** | The original (written in the 1970s). Standardized by POSIX. Often a minimal implementation (e.g., on BusyBox or in rescue environments). |
| **Vim** | "Vi IMproved." Backward-compatible with vi but adds multi-level undo, visual mode, text objects, split windows, tabs, syntax highlighting, completion, folding, plugins, scripting, and much more. |
| **Neovim** | A modern fork of Vim with a Lua scripting API, built-in LSP support, and a cleaner codebase. Config lives in `~/.config/nvim/init.vim` or `init.lua`. |

**Features found only in Vim (not in strict vi):** Visual mode, text objects, `Ctrl-r` redo, multiple undo levels, split windows and tabs, `:noh`, `gi`, `gn`, registers beyond the basics, `\v` very-magic search, and the `\d \w \s` regex classes.

> **How to tell which you have:** run `vi --version` or `:version` inside the editor. If `vi` says "VIM - Vi IMproved", you're running Vim in vi-compatible mode, which may disable some features. `:set nocompatible` turns them on.

---

## 22. Quick Survival Kit

If you remember nothing else:

1. `i`: Start typing
2. `Esc`: Stop typing
3. `:wq`: Save and quit
4. `:q!`: Quit without saving
5. `dd`, `yy`, `p`: Delete/cut line, copy line, paste
6. `u`: Undo
7. `/word`: Search
8. `:%s/old/new/g`: Replace everywhere
9. `.`: Repeat the last change
10. `:help`: Look something up

### A Good Learning Order

1. **Survive:** modes, `i`, `Esc`, `:wq`, `:q!`
2. **Move:** `h j k l`, `w b e`, `0 $`, `gg G`, `/search`
3. **Edit:** `x`, `dd`, `yy`, `p`, `u`, `cw`, `.`
4. **Combine:** counts and verb + object (`d3w`, `c$`, `y}`)
5. **Level up:** text objects (`ciw`, `ci"`), visual mode, `:%s`, registers
6. **Automate:** macros, `:g`, `.vimrc`

---
