# BASH ANSWERS

## 1. What is Bash?
- **Bash** (**B**ourne **A**gain **SH**ell) is a command-line interpreter and scripting language used primarily in Linux and Unix-like operating systems. It acts as a bridge between the user and the operating system kernel, translating typed text commands into actions.
- It was created in 1989 by Brian Fox as a free software replacement for the original Bourne Shell (`sh`).

### Other Alternatives to Bash
1. **Zsh** (Z Shell) — Default on macOS; heavily customizable with frameworks like *Oh My Zsh*.
2. **Fish** (Friendly Interactive Shell) — Known for out-of-the-box autosuggestions, syntax highlighting, and web-based configuration, though it is not strictly POSIX-compliant.
3. **Ksh** (Korn Shell) — Combines features of the Bourne shell and C shell; historically popular in commercial Unix environments.
4. **Windows PowerShell** — Object-oriented shell and scripting language built on .NET, designed for Windows system administration (though now cross-platform).
5. **Dash** (Debian Almquist Shell) — A lightweight, fast POSIX-compliant shell often linked to `/bin/sh` on Debian/Ubuntu systems to speed up boot scripts.

---

## 2. What is Zsh?
- **Zsh** (Z Shell) is an extended Bourne shell with a massive number of improvements, including some features of Bash, ksh, and tcsh. Since macOS Catalina (2019), Zsh has been the default login shell on Mac computers.

### Differences Between Zsh and Bash

| Feature | Bash | Zsh |
| :--- | :--- | :--- |
| **Tab Completion** | Basic completion (cycles through or lists options). | Interactive menu-driven completion (navigate matches with arrow keys). |
| **Customization** | Less customizable out of the box. | Highly customizable with themes, prompts, and plugin managers (*Oh My Zsh*, *Prezto*). |
| **Command Suggestions** | Requires extra configuration (`readline` tweaks). | Supports inline autosuggestions and syntax highlighting via plugins. |
| **Spelling Correction** | Only corrects minor directory typos if `shopt -s cdspell` is enabled. | Built-in spelling correction for commands and arguments (`setopt CORRECT`). |
| **Globbing (Wildcards)** | Standard wildcards (`*`, `?`, `[]`). | Extended globbing (e.g., `**/*.txt` recursive search without extra flags). |
| **Default OS** | Default on most Linux distributions. | Default on macOS and Kali Linux. |

---

## 3. Importance of Learning Bash/Zsh Commands
- A Graphical User Interface (GUI) makes using a computer intuitive, but learning the command line gives users precision, repeatability, and deep system control.

### Why Use the Terminal Instead of a Mouse
* **Instant Speed & Bulk Operations:** A user can rename, filter, or move 5,000 files in a second with one short line of text instead of hours of clicking and dragging.
* **Auto-Pilot (Automation):** Save commands in a script file or schedule them with `cron` so your computer performs backups, updates, or data processing automatically.
* **Managing Servers & Cloud Infrastructure:** Remote Linux servers, Docker containers, and cloud instances do not have graphical desktops (to save RAM and CPU)—typing text commands over SSH is the only way to control them.
* **Low Resource Usage:** Command-line tools consume minimal memory and bandwidth, allowing you to work smoothly even over slow internet connections.
* **Composability (Piping):** Small, single-purpose CLI tools can be chained together (`|`) to build powerful custom data pipelines on the fly.

---

## 4. Habits to Avoid Accidental Deletions with `rm`

Because Linux does not move `rm` targets to a Trash/Recycle Bin, deleted files are unlinked immediately from the filesystem.

* **The "Look Before You Leap" Habit:** Always run `ls` with your exact wildcard pattern (e.g., `ls *.txt`) to verify which files match *before* changing `ls` to `rm`.
* **The "Safety Prompt" Habit:** Use the `-i` (interactive) flag (e.g., `rm -i filename.txt`) to force the terminal to ask `"remove regular file 'filename.txt'?"` before deleting each file. *(Tip: For bulk deletions, `-I` prompts once if deleting more than 3 files or removing recursively).*
* **The "End of Options" Habit:** Place a double dash `--` right before filenames (e.g., `rm -- "$filename"`). This tells `rm` to stop parsing flags, preventing a file named `-rf` or `-file.txt` from being treated as a command option.
* **The "Quote Your Variables" Habit:** Always wrap variables in double quotes (`rm "$file"`). If `$file` contains spaces (e.g., `my notes.txt`), unquoted `rm $file` tries to delete two separate files: `my` and `notes.txt`.
* **The "Put Flags at the End" Habit:** When typing `rm -rf /some/path`, type `rm /some/path -rf` instead. If you accidentally hit `Enter` midway through typing, the command fails safely instead of wiping a parent directory.

---

## 5. Single Quotes vs. Double Quotes in the Shell

* **Double Quotes (`" "`) — Weak Quoting:** Preserves the literal value of most characters, **except** `$` (variables/command substitution), `` ` `` (backticks), and `\` (escapes). Allows variable expansion and command execution inside the string.
* **Single Quotes (`' '`) — Strong Quoting:** Turns off **all** shell interpretation. Every character inside is treated strictly as literal text. You cannot even escape a single quote inside single quotes.

### Example

```bash
NAME="Edna"

# Double quotes swap $NAME for Edna and evaluate $(date +%Y)
echo "Hello $NAME, welcome to $(date +%Y)"  # Outputs: Hello Edna, welcome to 2026

# Single quotes print the literal characters $NAME and $(date +%Y)
echo 'Hello $NAME, welcome to $(date +%Y)'  # Outputs: Hello $NAME, welcome to $(date +%Y)
```

---

## 6. What is an Exit Status?

* Every command returns an integer **exit status** (or return code) between `0` and `255` when it finishes executing.
* **`0`** always indicates **success**.
* **`1–255`** indicates an **error or failure**.

### Common Exit Status Codes

| Code | Meaning | Common Cause |
| :--- | :--- | :--- |
| `0` | Success | Command completed without errors. |
| `1` | General error | Catch-all for miscellaneous errors (e.g., divide by zero, permission denied). |
| `2` | Misuse of shell builtins | Missing keyword, syntax error, or invalid command option. |
| `126` | Command cannot execute | File exists, but lacks execute (`+x`) permissions. |
| `127` | Command not found | Typo in command name or program is not in `$PATH`. |
| `130` | Script terminated by `Ctrl+C` | User interrupted the process (`SIGINT`). |

### How to See the Last Exit Status

Run **`echo $?`** immediately after a command. Note that `$?` gets overwritten by *every* new command—even by `echo $?` itself!

```bash
# A successful command
ls ~
echo $?  # Outputs: 0

# A failing command
ls /folder-that-does-not-exist
echo $?  # Outputs: 2 (on GNU/Linux) or 1 (on macOS/BSD)
echo $?  # Outputs: 0 (because the previous 'echo' command succeeded!)
```

---
---

# BASH NOTES

## 1. Navigating and Listing Essentials

### The `ls` Command (List Contents)
Lists files and folders in a specified path (defaults to your current directory if no path is provided).

* **`ls -l`** (Long Listing): Displays permissions, link count, owner, group, size in bytes, modification date, and name.
* **`ls -a`** (All Files): Includes hidden items starting with `.` (including `.` and `..`).
* **`ls -A`** (Almost All): Includes hidden items *except* `.` and `..`.
* **`ls -la` / `ls -al`**: Displays all hidden items in long detailed format.
* **`ls -t`**: Sorts entries by modification time (newest first).
* **`ls -S`**: Sorts entries by file size (largest first).
* **`ls -r`**: Reverses the current sorting order.
* **`ls -h`**: Formats file sizes into human-readable units (`K`, `M`, `G`)—usually paired with `-l` (`ls -lh`).
* **`ls -R`**: Lists recursively, showing every file inside every subfolder down the tree.
* **`ls -latr`**: Lists all items in long format, sorted oldest at the top and newest at the bottom (great for seeing the most recent file right above your prompt).

### `ls` with `?` Wildcard

`?` matches **exactly one character**.

```bash
ls ?.txt         # a.txt  b.txt                      (one character before .txt)
ls ??.txt        # ab.txt                            (two characters)
ls file?.txt     # file1.txt  file2.txt  fileA.txt   (NOT file10.txt)
ls file??.txt    # file10.txt
ls ???*          # names with at least 3 characters
```

| Command | Matches | Why |
| :--- | :--- | :--- |
| `ls ?.txt` | `a.txt`, `b.txt` | One character before `.txt` |
| `ls ??.txt` | `ab.txt` | Exactly two characters before `.txt` |
| `ls file?.txt` | `file1.txt`, `file2.txt`, `fileA.txt` | One character after `file`, so `file10.txt` is excluded |
| `ls file??.txt` | `file10.txt` | Exactly two characters after `file` |
| `ls ???*` | Any name with 3 or more characters | `???` needs three characters, `*` allows zero or more after |

**Notes:**
- `?` never matches zero characters (unlike `*`).
- `?` does not match a leading dot, so hidden files need an explicit `.` (for example, `ls .???*`).
- Wildcards only expand outside quotes: `ls "?.txt"` looks for a file literally named `?.txt`.
- You can also use **character classes** like `[0-9]` or `[a-c]`: `ls file[1-3].txt` matches `file1.txt`, `file2.txt`, and `file3.txt`.

### The `cd` & `pwd` Commands (Navigation)
* **`pwd`** (Print Working Directory): Shows the precise, absolute folder path you are currently in. Use `pwd -P` to resolve symbolic links to the real physical path.
* **`cd`** (Change Directory): Moves your terminal session to a different folder.
  * `cd` or `cd ~` (No arguments): Jumps straight to your home directory.
  * `cd ..` (Parent Directory): Moves one folder level up.
  * `cd -` (Toggle Jump): Switches back to your previous working directory and prints its path.

### The `tree` Command (Visual Directory Hierarchies)
Generates an ASCII tree diagram showing folder structures and contents. *(Note: May need to be installed via `sudo apt install tree` or `brew install tree`).*

* **`tree -L 2`**: Limits display depth to 2 subfolder levels.
* **`tree -d`**: Lists directories only, hiding files.
* **`tree -a`**: Includes hidden files and directories.
* **`tree -I "node_modules|.git"`**: Ignores specific noisy folders matching a pattern.

---

## 2. Viewing and Processing File Contents

### `cat` (Concatenate)
Reads files sequentially and prints their entire content to standard output. Best for small files or combining multiple files (`cat part1.txt part2.txt > full.txt`).

```bash
cat filename.txt
cat -n filename.txt   # Prints file contents with line numbers
```

### `less` (Interactive Pager)
Opens an interactive viewer to read large files without flooding your terminal scrollback.

* **Navigation:** `Space` or `PgDn` moves forward one page; `b` or `PgUp` moves backward; `g` jumps to the top; `G` jumps to the bottom.
* **Search:** Type `/pattern` + `Enter` to search forward, or `?pattern` + `Enter` to search backward. Press `n` for next match, `N` for previous.
* **Follow Mode:** Press `Shift+F` inside `less` to watch live file updates (like `tail -f`); press `Ctrl+C` to return to normal scrolling.
* **Quit:** Press `q`.

### `head` & `tail` (Boundary Reading)
* **`head -n [X]`:** Displays the first `X` lines of a file (defaults to 10 if `-n` is omitted).
* **`tail -n [X]`:** Displays the last `X` lines of a file (defaults to 10 if `-n` is omitted).
* **`tail -n +2 file.txt`:** Prints everything starting *from line 2 onward* (very useful for skipping CSV headers!).
* **`tail -f app.log`:** **Follows** a file in real time, printing new lines as they are written (essential for monitoring server logs).

### `wc` (Word Count)
Counts lines, words, and byte metrics.

* **`wc file.txt`:** Prints `[lines] [words] [bytes] [filename]`.
* **`wc -l`:** Counts lines only.
* **`wc -w`:** Counts words only.
* **`wc -c` / `-m`:** Counts bytes (`-c`) or characters (`-m`).

---

## 3. Searching, Sorting, and Comparing

### `grep` (Pattern Matching)
`grep` (**g**lobal **r**egular **e**xpression **p**rint) searches text for lines that match a pattern and prints those lines.

#### Syntax

```bash
grep [options] PATTERN [file ...]
command | grep [options] PATTERN
```

- With no file given, `grep` reads from standard input (so it works at the end of a pipe).
- With several files, each output line is prefixed with the file name.
- Exit status: `0` = match found, `1` = no match, `2` = error. Useful in scripts and `if` statements.

```bash
grep "error" app.log              # lines containing "error"
grep "error" file1.txt file2.txt  # search several files
grep "error" *.log                # search with a wildcard
grep "hello world" notes.txt      # quote patterns with spaces
cat app.log | grep "error"        # same thing via a pipe
```

Quote the pattern (single quotes are safest) so the shell doesn't interpret special characters.

#### Options

| Option | Meaning | Example |
| :--- | :--- | :--- |
| `-i` | Ignore case | `grep -i "error" log` |
| `-v` | Invert: lines that do NOT match | `grep -v "^#" config` |
| `-n` | Show line numbers | `grep -n "TODO" app.py` |
| `-c` | Count matching lines (not matches) | `grep -c "error" log` |
| `-l` | List only names of files with a match | `grep -l "main" *.py` |
| `-L` | List files with NO match | `grep -L "main" *.py` |
| `-w` | Match whole words only | `grep -w "cat" file` |
| `-x` | Match the whole line exactly | `grep -x "done" file` |
| `-o` | Print only the matching part | `grep -o "[0-9]\+" file` |
| `-r` / `-R` | Search directories recursively | `grep -r "TODO" .` |
| `-A N` / `-B N` / `-C N` | Show `N` lines **A**fter, **B**efore, or **C**ontext around a match | `grep -C 2 "ERROR" app.log` |
| `-h` | Hide file names in output | `grep -h "x" *.txt` |
| `-H` | Always show file names | `grep -H "x" file` |
| `-s` | Suppress "no such file" errors | `grep -s "x" missing` |
| `-q` | Quiet: no output, just exit status | `grep -q "x" file && echo found` |
| `-m N` | Stop after N matching lines | `grep -m 3 "x" file` |
| `-e` | Specify a pattern (use several times) | `grep -e "a" -e "b" file` |
| `-f file` | Read patterns from a file | `grep -f words.txt data` |
| `-E` | Extended regex (ERE) | `grep -E "a|b" file` |
| `-F` | Fixed strings (no regex, fastest) | `grep -F "1.5" file` |
| `-P` | Perl regex (GNU grep only) | `grep -P "\d+" file` |

Options can be combined: `grep -rin "error" .` is `-r -i -n`.

#### Regex vs. Wildcards

| Feature | Shell Wildcard | Regex |
| :--- | :--- | :--- |
| Any characters | `*` | `.*` |
| One character | `?` | `.` |
| Start / End anchor | *(none)* | `^` (start), `$` (end) |
| Used by | `ls`, `cp`, `rm`, `find -name` | `grep`, `sed`, `awk` |

`grep "*.txt"` does not mean "all .txt files". It's a regex where `*` repeats the previous item.

#### Searching CSV and Text Data

```bash
grep "Alice" .test.student.csv            # rows containing Alice
grep -i "alice" .test.student.csv         # case-insensitive
grep -n "Alice" .test.student.csv         # with line numbers
grep -c "Alice" .test.student.csv         # how many rows
grep -v "^id" .test.student.csv           # skip a header starting with id
grep -E "^[0-9]+," .test.student.csv      # rows starting with a number then comma
grep -E ",(A|B)$" .test.student.csv       # rows ending in ,A or ,B
grep -oE "[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}" file  # extract email addresses
```

#### Common Mistakes Made

- **Forgetting quotes:** `grep hello world file` searches for `hello` in files `world` and `file`. Use `grep "hello world" file`.
- **Using wildcard syntax as a regex:** Use `.*`, not `*`, for "anything".
- **Unescaped special characters:** To find a literal `.`, `$`, `[`, or `*`, escape them (`\.`) or use `grep -F`.
- **Using `|`, `+`, `?` without `-E`:** In basic regex they are literal (or need a backslash). Use `grep -E`.
- **`-i` forgotten:** `grep` is case-sensitive by default.
- **Missing `-r`:** `grep "x" folder/` fails with "Is a directory". Use `grep -r "x" folder/`.
- **`grep -v` and a pipe:** `grep -v "a" | grep "b"` excludes first, then filters. Order matters.
- **macOS/BSD `grep` differences:** `-P` is not available, and `\+` / `\|` in basic mode may not work. Use `-E` for portability.
- **Binary file matches:** `grep` may print `Binary file x matches`. Use `-a` to treat it as text or `-I` to skip it.

---

### `find` (Directory Hierarchy Search)
Locates specific entries inside directory structures based on names, types, timestamps, or sizes. Unlike `locate`, `find` searches the live filesystem in real time.

* **`-type f`**: Restricts the search specifically to regular files.

```bash
find . -type f -name "*.txt"
```

* **`-type d`**: Restricts the search specifically to directories.

```bash
find ~/Documents/git/ -type d -name "*-*"
```

#### Searching by Type

| `-type` | Meaning |
| :--- | :--- |
| `f` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `b` / `c` | Block / character device |
| `p` | Named pipe |
| `s` | Socket |

```bash
find . -type f                  # files only
find . -type d                  # directories only
find . -type d -name "test*"    # directories named test*
find . -type l                  # symlinks
find . -type f -name "*.sh"     # shell scripts
```

#### Searching by Size & Time

```bash
find . -size +1M                # larger than 1 MB
find . -size -100k              # smaller than 100 KB
find . -size 0                  # empty files
find . -type f -empty           # empty files (or empty directories with -type d)
find . -size +10M -size -50M    # between 10 and 50 MB
find . -mtime -7                # modified within the last 7 days
find . -mmin -60                # modified within the last 60 minutes
```

* **`-name` / `-iname`**: Pattern matching filter (`-iname` ignores case). Always quote wildcards so Bash doesn't expand them before `find` sees them!
* **`-maxdepth N`**: Limits how many subfolder levels deep `find` will descend.

```bash
find ~/Documents/ -iname "*zippy*"
```

---

### `sort` (Ordering Text Rows)
Rearranges lines of text alphabetically, numerically, or by specific columns.

* `sort names.txt` — Alphabetical sort (A to Z).
* `sort -r names.txt` — Reverse alphabetical sort (Z to A).
* `sort -n numbers.txt` — Sorts numbers by mathematical value instead of ASCII string order (prevents `10` from coming before `2`).
* `sort -h sizes.txt` — Sorts human-readable sizes (`2K`, `1M`, `3G`).
* `sort -u names.txt` — Sorts the file and removes duplicate lines in a single step.
* `sort -t',' -k2,2 data.csv` — Splits data by a comma delimiter (`-t','`) and sorts strictly on the 2nd column (`-k2,2`).

### `cut` (Column Extraction)
Slices and extracts sections from structured text rows.

* **`-d`**: Defines a single-character delimiter (defaults to `TAB`).
* **`-f`**: Declares specific target column numbers (`-f2`, `-f1,3`, or ranges like `-f1-3`).
* **`-c`**: Slices by character position (`cut -c1-5 file.txt` extracts the first 5 characters of every line).

```bash
cut -d';' -f1,3 data.txt
cut -d',' -f2 students.csv
```

### `uniq` (Deduplication)
Collapses **adjacent** duplicate text rows.

```bash
uniq [options] [input [output]]
command | uniq [options]
```

* **Requirement:** Inputs **must be sorted first** (`sort file | uniq`), because `uniq` only compares each line to the one immediately above it.
* **`-c`**: Prepends a frequency count to each unique row.
* **`-d`**: Prints *only* lines that were duplicated.
* **`-u`**: Prints *only* lines that appeared once (never duplicated).

```bash
# Find the top 5 most frequent IP addresses in a log
sort access.log | uniq -c | sort -nr | head -n 5
```

### `tr` (Character Translation)
Translates, replaces, or deletes single characters from standard input.

```bash
tr [options] SET1 [SET2]
```

| Option | Meaning |
| :--- | :--- |
| *(none)* | Translate `SET1` characters to `SET2` (1-to-1 position mapping) |
| `-d` | Delete characters in `SET1` |
| `-s` | Squeeze repeated adjacent characters into one |

* **Note:** `tr` does not accept filename arguments directly—pass data via pipes (`|`) or input redirection (`< file.txt`).

```bash
echo "2026-11-02" | tr -d '-'           # Outputs: 20261102
echo "hello" | tr 'a-z' 'A-Z'           # Outputs: HELLO
echo "too    many   spaces" | tr -s ' ' # Outputs: too many spaces
```

### `join` (Relational Mapping)
Merges lines of two files based on a shared key column (similar to an SQL `INNER JOIN`).

* **Requirement:** Both input files **must be sorted** on the join field beforehand.

```bash
join -t';' -1 1 -2 1 students.txt counties.txt
```

### `xargs` (Argument Conversion)
Converts standard input streams into command-line arguments for tools that don't accept piped input directly (like `rm`, `cp`, or `mkdir`).

* Always pair `find ... -print0` with `xargs -0` to separate filenames with null bytes (`\0`), preventing crashes when filenames contain spaces or newlines.

```bash
# Count lines across all shell scripts safely
find . -name "*.sh" -print0 | xargs -0 wc -l
```

### `diff` (File Comparison)
Compares two files line-by-line to show what changed.

```bash
diff file1.txt file2.txt
```

* **`-u`**: Outputs changes in **unified format** (used by `git diff`, showing `-` for removed lines and `+` for added lines with surrounding context).
* **`-y`**: Displays files side-by-side in two columns.
* **`-i`**: Ignores case differences.
* **`-r`**: Runs recursively across all files inside two directories.

```bash
diff -u file1.txt file2.txt
diff -r backup_folder/ current_folder/
```

---

## 4. Creating, Copying, Moving, and Deleting

### `mkdir` (Make Directory)
Creates one or multiple folders.

* `mkdir project_data` — Creates a single directory.
* `mkdir -p a/b/c` — Creates nested parent and child directories simultaneously without throwing errors if they already exist.
* `mkdir -m 755 data_folder` — Creates a folder with specific permissions (`755` sets `rwxr-xr-x`).

### `mv` (Move / Rename)
Moves files/folders or renames them in place. No `-r` flag is required to move directories.

* `mv old.txt new.txt` — Renames a file in place.
* `mv file.pdf archive/` — Moves a file into a specified folder.
* `mv -i source.txt dest.txt` — Prompts for confirmation before overwriting an existing file.
* `mv -n source.txt dest.txt` — **No-clobber**: never overwrites an existing destination file.

### `cp` (Copy)
Duplicates files and folders from a source to a destination.

* `cp report.xlsx copy.xlsx` — Clones a file under a new name in the same directory.
* `cp -r folder/ backup/` — Recursively copies an entire directory, including all subdirectories and files.
* `cp -a folder/ backup/` — **Archive mode**: copies recursively while preserving permissions, ownership, symlinks, and timestamps.
* `cp -i file.txt target/` — Prompts for confirmation before overwriting an existing file.
* **Wildcards:** Supports pattern matching (e.g., `cp 31??_* target/` copies files matching that exact character format).

### `rm` & `rmdir` (Delete)
Permanently unlinks items from the filesystem. **There is no Recycle Bin**.

* `rm file.txt` — Permanently deletes a single file.
* `rm -i file.txt` — Prompts for confirmation before deleting.
* `rm -f file.txt` — Forces deletion, ignoring nonexistent files and suppressing prompts.
* `rm -r folder/` — Recursively deletes a directory and all its contents.
* `rm -rf folder/` — Forces recursive deletion without prompting (use with extreme caution!).
* `rmdir folder/` — Deletes a directory **only** if it is completely empty; fails safely if contents exist.

### `touch` (Create / Update)
* `touch notes.txt` — Creates an empty `0`-byte file if it doesn't exist, or updates its access and modification timestamps to the current time if it already exists.
* `touch file{1..5}.txt` — Uses brace expansion to create `file1.txt` through `file5.txt` at once.

---

## 5. Writing Text and Editing

### `echo` (Print Text)
Prints arguments separated by spaces followed by a newline.

* `echo "text" > file.txt` — Overwrites a file with the string.
* `echo "text" >> file.txt` — Appends the string to the bottom of a file.
* `echo -e "Line 1\nLine 2"` — Enables interpretation of backslash escapes (`\n` newline, `\t` tab).

### `printf` (Formatted Print)
Prints formatted text strings reliably across all POSIX shells. Unlike `echo`, it **never** adds an automatic newline unless you include `\n`.

* `printf "%s has %d files\n" "$USER" 12`
  * `%s` — String placeholder.
  * `%d` — Signed integer placeholder.
  * `%.2f` — Floating-point number rounded to 2 decimal places.
  * `\n` — Explicit newline character.

### Text Editors
* **`nano`** — Beginner-friendly terminal editor with keyboard shortcuts displayed along the bottom (`Ctrl+O` to save, `Ctrl+X` to exit).
* **`vi` / `vim`** — Modal command-line text editors pre-installed on virtually every Linux server.
  * Press `i` to enter **Insert mode** (type text).
  * Press `Esc` to return to **Normal mode**.
  * Type `:w` + `Enter` to save, `:q` + `Enter` to quit, `:wq` to save and quit, or `:q!` to quit without saving.

---

## 6. History and Aliases

### History
* **`history`**: Displays your logged command history with line numbers.
* **`history | tail -n 5`**: Shows the last 5 commands you ran.
* **`history | grep find`**: Searches past commands containing `find`.
* **`Ctrl+R` (Reverse Search):** Press `Ctrl+R` in the terminal and start typing to interactively search backward through your command history. Press `Enter` to run the match or `Right Arrow` to edit it.
* **`!!`**: Re-runs the exact previous command (e.g., `sudo !!` re-runs the last command with `sudo`).
* **Shell Behavior Differences:**
  * **Bash:** `history 5` prints the last 5 commands; `history -c` clears your session history.
  * **Zsh:** `history 5` lists everything starting *from* line 5 onward (use `history -5` to see the last 5 instead).

### Aliases (Custom Shortcuts)
* **`alias ll='ls -lh'`**: Maps a long command to a short keyword for the current terminal session. *(Do not put spaces around `=`)*.
* **`unalias ll`**: Removes a temporary alias from the active session.
* **`\ls` or `command ls`**: Bypasses an alias temporarily to run the original unaliased command.
* **Permanent Implementation:** Add your alias definitions to your shell's startup file:
  * **Zsh:** `~/.zshrc`
  * **Bash:** `~/.bashrc`
  * **Activation:** Apply changes immediately without restarting your terminal by running `source ~/.zshrc` (or `source ~/.bashrc`).

---

## 7. Archives, Downloads, and Remote Management

### `tar` (Tape Archive Utilities)
Bundles multiple files or directories into a single `.tar` archive ("tarball") and optionally compresses it.

#### Operation & Compression Flags

| Flag | Long Form | Meaning |
| :--- | :--- | :--- |
| `-c` | `--create` | **Create** a new archive |
| `-x` | `--extract`, `--get` | **Extract** files from an archive |
| `-t` | `--list` | **List** the contents (table of contents) |
| `-r` | `--append` | **Append** files to the end of an uncompressed archive |
| `-u` | `--update` | Append only files **newer** than those in an uncompressed archive |
| `-A` | `--catenate` | Concatenate other `.tar` archives onto this one |
| `-d` | `--diff`, `--compare` | **Compare** the archive with the filesystem |
| | `--delete` | **Delete** members from an uncompressed archive |
| `-v` | `--verbose` | List each file as it is processed |
| `-f` | `--file` | Specify archive filename (must come immediately before the filename) |
| `-z` | `--gzip` | Filter through **gzip** (`.tar.gz`, `.tgz`) — fast, standard |
| `-j` | `--bzip2` | Filter through **bzip2** (`.tar.bz2`, `.tbz2`) — tighter compression, slower |
| `-J` | `--xz` | Filter through **xz** (`.tar.xz`, `.txz`) — highest compression ratio |

```bash
# Create a gzip-compressed bundle out of the data/ folder
tar -czvf backup.tar.gz data/

# Peek inside a compressed bundle without extracting
tar -tzvf backup.tar.gz

# Extract contents into the current directory
tar -xzvf backup.tar.gz

# Extract contents directly into a target directory using -C
tar -xzvf backup.tar.gz -C /tmp/
```

### `zip` & `unzip`
* **`zip -r backup.zip my_folder/`**: Compresses an entire folder recursively (`-r`).
* **`unzip backup.zip`**: Extracts a ZIP archive into the current directory.
* **`unzip backup.zip -d target_dir/`**: Extracts a ZIP archive into a specific target folder.
* **`unzip -l backup.zip`**: Previews the contents of a ZIP file without extracting.

### Web Fetching Tools (`wget` vs. `curl`)
* **`wget [URL]`**: Non-interactive downloader designed to save files straight to disk.
  * `wget -O filename.pdf [URL]` — Saves under a custom filename.
  * `wget -P ~/Downloads/ [URL]` — Saves into a specific destination directory.
  * `wget -c [URL]` — Resumes an interrupted partial download.
* **`curl [URL]`**: Versatile data-transfer tool that prints response bodies to standard output by default (ideal for testing REST APIs).
  * `curl -O https://example.com/archive.zip` — Saves using the remote filename.
  * `curl -o project_backup.zip https://example.com/archive.zip` — Saves using a custom filename.
  * `curl -L [URL]` — Follows HTTP redirects (`301`/`302`).
  * `curl -I [URL]` — Fetches HTTP response headers only.

### Remote Network Transfers (`scp`, `rsync`, `ssh`)
* **`ssh user@remote_host`**: Opens an encrypted remote shell session on another machine.
* **`scp file.txt user@server:/home/path/`**: Securely copies files over SSH (use `-r` for folders).
* **`rsync -avz source/ user@server:/destination/`**: Smart synchronization tool that transfers only changed blocks of modified files (`-a` archive, `-v` verbose, `-z` compress during transfer).
  * **Trailing Slash Rule:** `rsync -av source/ dest/` copies the *contents* inside `source/`; `rsync -av source dest/` copies the `source` folder *itself* inside `dest/`.

---

## 8. Paths

### Absolute Paths
An absolute path specifies the exact location of a file or folder starting from the root directory (`/`).

* Always begins with `/` (or `~`, which the shell expands to `/home/username`).
* Works identically regardless of your current working directory.

```bash
ls /home/jdoe/Documents/quatrix/quatrix-mentorship
ls ~/Documents/quatrix/quatrix-mentorship
```

### Relative Paths
A relative path specifies a location relative to your current working directory (`pwd`).

* Never starts with `/` or `~`.
* Shorter to type when navigating nearby directories, but depends on where you currently are.

```bash
ls quatrix/quatrix-mentorship   # Works if you are currently inside ~/Documents
```

### Special Path Symbols

| Symbol | Meaning |
| :--- | :--- |
| `/` | Root directory (top of the entire Linux filesystem) |
| `.` | Current working directory |
| `..` | Parent directory (one level up) |
| `../..` | Grandparent directory (two levels up) |
| `~` | Current user's home directory |
| `-` | Previous working directory (used with `cd -`) |

### Difference Between Absolute and Relative Paths

| Absolute Path | Relative Path |
| :--- | :--- |
| Gives the full location from root. | Gives the location relative to `pwd`. |
| Starts with `/` or `~`. | Does not start with `/` or `~`. |
| Works from any directory (best for scripts and cron jobs). | Depends on your current directory (best for quick interactive typing). |

---

## 9. Working With Other Folders Without Changing Directories

You do not need to `cd` into a folder to inspect or manipulate its files—pass the target path directly to the command:

```bash
# List the contents of another folder
ls ~/Documents/quatrix/quatrix-mentorship

# Read a file in another folder
cat ~/Documents/quatrix/quatrix-mentorship/week1.txt

# Copy a file into the current directory (.)
cp ~/Documents/quatrix/quatrix-mentorship/week1.txt .

# Move a file to another folder
mv ~/Documents/quatrix/quatrix-mentorship/week1.txt ~/Documents/career/

# Create a folder in another location
mkdir -p ~/Documents/career/cvs

# View a folder structure
tree -L 2 ~/Documents/quatrix
```

---

## 10. Pipes and Wildcards

### Pipes (`|`)
A pipe connects standard output (`stdout`) of the left command directly into standard input (`stdin`) of the right command.

```bash
history | grep find | less
```

1. `history` outputs your command list.
2. `|` streams that text into `grep find`.
3. `grep find` filters for matching lines and pipes them into `less` for scrolling.

*(Tip: Use `tee` if you want to both view output on screen AND save it to a file: `ls -l | tee files.txt`).*

### Wildcards (Globbing)
Wildcards are expanded by the shell into matching filenames *before* the command executes.

#### Asterisk (`*`)
Matches **zero or more** characters.

```bash
ls *        # Matches all non-hidden names in the current directory
ls s*       # Matches names starting with 's'
ls *l       # Matches names ending with 'l'
ls *pp*     # Matches names containing 'pp'
ls *.txt    # Matches files ending in '.txt'
```

#### Question Mark (`?`)
Matches **exactly one** character.

```bash
ls ????     # Matches names containing exactly four characters
ls ????*    # Matches names containing at least four characters
```

#### Square Brackets (`[ ]`)
Matches **any single character** listed inside the brackets.

```bash
ls file[1-3].txt    # Matches file1.txt, file2.txt, or file3.txt
ls [A-Z]*.log       # Matches .log files starting with an uppercase letter
ls [!0-9]*.txt      # Matches .txt files NOT starting with a digit
```

#### Combining Wildcards

```bash
ls 31??_*   # Starts with '31', followed by any two characters, an underscore, and anything else
```

---

## 11. Redirection

Every Linux process uses three standard data streams:

* **`0` (`stdin`):** Standard Input (keyboard)
* **`1` (`stdout`):** Standard Output (normal terminal output)
* **`2` (`stderr`):** Standard Error (error messages)

| Symbol | Meaning |
| :--- | :--- |
| `>` | Redirects `stdout` into a file, **overwriting** existing content |
| `>>` | Redirects `stdout` into a file, **appending** to the end |
| `<` | Feeds file contents into a command's `stdin` |
| `2>` | Redirects `stderr` (error messages) into a file |
| `2>>` | Appends `stderr` to the end of a file |
| `&>` or `> file 2>&1` | Redirects **both** `stdout` and `stderr` to the same file |
| `> /dev/null 2>&1` | Discards all output and error messages completely (silences a command) |

```bash
# Create or overwrite a file (Warning: erases existing contents)
echo "Hello World" > output.txt

# Append information without deleting existing content
echo "Second line" >> output.txt

# Redirect error messages only
ls /nonexistent 2> errors.txt

# Save both normal output and errors to a single log
./backup.sh > run.log 2>&1

# Create or truncate an empty file
touch my_notes.txt
: > my_notes.txt
```

---

## 12. Variables and Environment Variables

A variable stores data in memory for your shell or scripts. **Never put spaces around the `=` sign** when assigning a variable (`name="Edna"`, not `name = "Edna"`).

```bash
name="Edna"
echo "$name"      # Outputs: Edna
echo "${name}_01" # Use curly braces {} to separate variable names from adjacent text -> Edna_01
```

### Local vs. Environment Variables
* **Shell (Local) Variable:** Available only in the current shell session (`my_var="123"`). Child scripts cannot see it.
* **Environment Variable:** Exported so all child processes and scripts inherit it (`export MY_VAR="123"`).

### Common Environment Variables

| Variable | Meaning |
| :--- | :--- |
| `$HOME` | Current user's home directory (`/home/username`) |
| `$USER` | Current logged-in username |
| `$SHELL` | Path to your default login shell (`/bin/bash` or `/bin/zsh`) |
| `$PWD` | Current working directory |
| `$OLDPWD` | Previous working directory (used by `cd -`) |
| `$PATH` | Colon-separated list of directories the shell searches for executable programs |
| `$?` | Exit status of the most recently executed command |

```bash
echo "$HOME"
echo "$PATH"

# Display all environment variables
printenv
```

---

## 13. Command Substitution

Command substitution executes a command in a subshell and replaces `$(command)` with its standard output. *(Avoid older backticks `` `command` `` because they are harder to read and nest).*

```bash
# Display the current date inside a message
echo "Current time: $(date)"

# Create a file stamped with today's date (e.g., log_20261211.txt)
touch "log_$(date +%Y%m%d).txt"

# Store command output inside a variable
file_count=$(ls -1 | wc -l)
echo "There are $file_count items here."
```

---

## 14. `sed` – Stream Editor Basics

`sed` (**S**tream **Ed**itor) transforms text line-by-line. By default, `sed` prints the modified result to the terminal without touching the original file—use `-i` to edit the file in place (on macOS, use `sed -i ''` with an empty extension).

```bash
# 1. Replace the FIRST occurrence of 'Nate' with 'Nathan' on each line
sed 's/Nate/Nathan/' file.txt

# 2. Replace EVERY occurrence of 'Nate' with 'Nathan' on each line (g = global)
sed 's/Nate/Nathan/g' file.txt

# 3. Case-insensitive replacement (I flag in GNU sed)
sed 's/nate/Nathan/gI' file.txt

# 4. Use an alternate delimiter (like | or #) when replacing file paths containing /
sed 's|/var/www|/srv/http|g' config.txt

# 5. Delete the third line
sed '3d' file.txt

# 6. Delete lines 5 through 10
sed '5,10d' file.txt

# 7. Display only lines 2 through 4 (-n suppresses default output, p prints matches)
sed -n '2,4p' file.txt

# 8. Remove empty lines and comment lines starting with #
sed -e '/^$/d' -e '/^#/d' file.txt
```

---

## 15. `awk` – Column Extraction & Text Processing

`awk` scans files line-by-line, automatically splitting each line into fields separated by whitespace (or a custom delimiter via `-F`).

* **`$0`**: Represents the entire line.
* **`$1`, `$2`, `$3`...**: Represent the 1st, 2nd, 3rd columns.
* **`$NF`**: Represents the **last** column on the line.
* **`NR`**: Current line number (Record Number).

```bash
# Extract file names (9th column of ls -l)
ls -l | awk '{print $9}'

# Extract file size ($5) and name ($9)
ls -l | awk '{print $5, $9}'

# Extract the 2nd column from a semicolon-separated CSV
awk -F';' '{print $2}' file.csv

# Filter rows where column 3 is greater than 50, then print column 1 and column 3
awk -F',' '$3 > 50 {print $1, $3}' scores.csv

# Sum all numbers in the 2nd column
awk -F',' '{sum += $2} END {print "Total:", sum}' sales.csv
```

---

## 16. Bash Scripting Basics

A Bash script is an executable text file containing a sequence of shell commands.

### Creating and Running a Script

```bash
#!/bin/bash

echo "Hello, $USER. Today is $(date +%A)."
```

- `#!/bin/bash` is the **shebang**, instructing the OS kernel which interpreter to use when the file is executed directly. *(Tip: `#!/usr/bin/env bash` is even more portable across systems where Bash lives in different folders).*

```bash
chmod +x hello.sh   # Grant execute permission
./hello.sh          # Run directly from the current directory
bash hello.sh       # Or pass directly to the bash interpreter
```

### Script Arguments

Positional parameters capture arguments passed when invoking the script (e.g., `./hello.sh Edna Nairobi`):

| Symbol | Meaning |
| :--- | :--- |
| `$0` | Name/path of the script itself |
| `$1`, `$2`... | 1st argument, 2nd argument (`${10}` for 10th+) |
| `$#` | Total count of arguments passed |
| `"$@"` | All arguments as separate quoted strings (safest way to forward arguments) |
| `$*` | All arguments merged into a single string |

### Control Operators

```bash
command1 && command2   # AND: Runs command2 ONLY if command1 succeeds (exit 0)
command1 || command2   # OR:  Runs command2 ONLY if command1 fails (non-zero exit)
command1 ; command2    # SEQ: Runs command2 unconditionally after command1 finishes
exit 0                 # Exits the script cleanly with success
exit 1                 # Exits the script immediately with an error status
```

### Decisions Using `if` Statements

```bash
if [ -f "$1" ]; then
    echo "$1 is a regular file"
elif [ -d "$1" ]; then
    echo "$1 is a directory"
else
    echo "$1 does not exist"
fi
```

#### Useful Test Operators

| Test | Meaning |
| :--- | :--- |
| `[ -e "$x" ]` | True if path exists (file, folder, link, etc.) |
| `[ -f "$x" ]` | True if path exists and is a regular file |
| `[ -d "$x" ]` | True if path exists and is a directory |
| `[ -r "$x" ]` / `-w` / `-x` | True if path is readable / writable / executable |
| `[ -z "$s" ]` | True if string is empty (zero length) |
| `[ -n "$s" ]` | True if string is not empty |
| `[ "$a" = "$b" ]` | True if two strings are equal |
| `[ "$a" != "$b" ]` | True if two strings are not equal |
| `[ "$n1" -eq "$n2" ]` | True if integers are equal (`-ne` for not equal) |
| `[ "$n1" -lt "$n2" ]` | True if `n1` is less than `n2` (`-le` for less or equal) |
| `[ "$n1" -gt "$n2" ]` | True if `n1` is greater than `n2` (`-ge` for greater or equal) |

**Important:** Spaces inside `[ ]` are mandatory because `[` is actually a command: `[ -f "$1" ]` (correct) vs. `[-f "$1"]` (syntax error). Always quote variables inside `[ ]` so empty variables don't cause syntax errors.

### Repeating Commands Using Loops

```bash
# For loop over files
for f in *.txt; do
    echo "Found $f"
done

# For loop over a numeric range
for i in {1..5}; do
    echo "Iteration $i"
done

# While loop reading a file line-by-line safely (-r prevents backslash mangling)
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt
```

### Asking the User for Information

```bash
read -rp "What is your name? " name
echo "Hello, $name"

read -rsp "Enter password: " pass   # -s hides typed characters (silent mode)
```

### Debugging and Checking Scripts

```bash
bash -n hello.sh       # Syntax check only (dry run without executing commands)
bash -x hello.sh       # Trace mode: prints each command with expanded variables before running
shellcheck hello.sh    # Static analysis linter that catches quoting bugs and common pitfalls
```

*(Pro-tip: Add `set -euo pipefail` near the top of production scripts so they exit immediately on errors, unset variables, or failed pipes).*

---

## 17. Files, Folders, and Permissions

Linux enforces access control by assigning every file and folder an **Owner**, a **Group**, and **Others** (all remaining users).

```bash
ls                           # Lists files and folders in current directory
ls -d */                     # Lists only directories
ls -p | grep -v /            # Lists files while excluding directories
find . -maxdepth 1 -type f   # Finds files in current directory
find . -maxdepth 1 -type d   # Finds directories in current directory
```

### Users and Groups

Every file has an **Owner**, a **Group**, and **Others** (everyone else).

| Command | Purpose |
| :--- | :--- |
| `whoami` | Displays your current effective username |
| `groups` | Displays all groups your account belongs to |
| `id` | Displays your UID (User ID), GID (Primary Group ID), and all group memberships |

### File vs. Folder Permissions

The `r`, `w`, and `x` bits behave slightly differently depending on whether the target is a **file** or a **directory**:

| Permission | Numeric | On a Regular File | On a Directory |
| :--- | :--- | :--- | :--- |
| **`r`** (Read) | `4` | Open and read file contents | List filenames inside the directory (`ls`) |
| **`w`** (Write) | `2` | Modify or truncate file contents | Create, rename, or delete files inside the directory |
| **`x`** (Execute) | `1` | Run the file as a program or script | Enter/traverse the directory (`cd`) and access its file metadata |

#### Anatomy of `ls -l` (`-rwxr-xr--`)

| Segment | Meaning |
| :--- | :--- |
| `-` | File type (`-` = regular file, `d` = directory, `l` = symbolic link) |
| `rwx` | **Owner** permissions (`4+2+1 = 7`) |
| `r-x` | **Group** permissions (`4+0+1 = 5`) |
| `r--` | **Others** permissions (`4+0+0 = 4`) |

#### Changing Permissions Using `chmod`

| Octal Digit | Binary | Symbolic | Meaning |
| :--- | :--- | :--- | :--- |
| `7` | `111` | `rwx` | Read, write, and execute |
| `6` | `110` | `rw-` | Read and write |
| `5` | `101` | `r-x` | Read and execute |
| `4` | `100` | `r--` | Read only |
| `0` | `000` | `---` | No permissions |

```bash
# Numeric (Octal) mode
chmod 755 script.sh    # Owner: rwx | Group: r-x | Others: r-x (standard for scripts/folders)
chmod 644 file.txt     # Owner: rw- | Group: r-- | Others: r-- (standard for regular files)
chmod 600 id_ed25519   # Owner: rw- | Group: --- | Others: --- (required for private SSH keys)

# Symbolic mode (u=user/owner, g=group, o=others, a=all)
chmod +x script.sh     # Adds execute permission for everyone
chmod u+x script.sh    # Adds execute permission for owner only
chmod go-w file.txt    # Removes write permission from group and others
chmod a+r file.txt     # Adds read permission for everyone
```

### Changing Ownership

| Command | Purpose |
| :--- | :--- |
| `chown` | Changes the file/folder owner (and optionally group) |
| `chgrp` | Changes the group ownership only |
| `chmod` | Changes access permissions |

```bash
sudo chown user1 file.txt          # Changes owner to user1
sudo chown user1:group1 file.txt   # Changes both owner and group
sudo chgrp group1 file.txt         # Changes group only
```

*(Use `-R` to apply ownership or permission changes recursively to a directory and everything inside it, e.g., `sudo chown -R user1:group1 project/`).*

### Hidden Files & Home Directory

Hidden files and folders (commonly called *dotfiles*) begin with a dot (`.`), such as `.bashrc`, `.ssh`, or `.git`. They store user configurations and metadata.

```bash
ls -a        # Display hidden files
echo "$HOME" # Print home directory path
cd ~         # Move to home directory
pwd          # Check current directory path
```

---

## 18. Quick Reference: Important Linux Commands

| Command | Purpose |
| :--- | :--- |
| `pwd` | Shows the current working directory |
| `ls` | Lists files and folders (`-la` for all details) |
| `cd` | Changes directory (`cd -` toggles previous folder) |
| `mkdir` | Creates a directory (`-p` creates nested parent directories) |
| `touch` | Creates an empty file or updates timestamps |
| `cp` | Copies files or folders (`-r` for directories) |
| `mv` | Moves or renames files or folders |
| `rm` | Permanently deletes files (`-r` for directories, `-i` to prompt) |
| `cat` | Prints entire file contents to terminal |
| `less` | Opens an interactive file pager for large files |
| `head` | Displays the first lines of a file (`-n X`) |
| `tail` | Displays the last lines of a file (`-f` to watch live) |
| `grep` | Searches for regex text patterns inside files or streams |
| `find` | Searches directory trees for files/folders by name, size, or time |
| `sort` | Sorts lines of text alphabetically or numerically (`-n`, `-u`) |
| `uniq` | Removes or counts (`-c`) adjacent duplicate lines |
| `chmod` | Changes file/folder permissions |
| `chown` | Changes file/folder owner and group |
| `chgrp` | Changes group ownership |
| `history` | Displays previously used commands |
| `clear` | Clears the terminal screen (shortcut: `Ctrl+L`) |
| `man` | Displays a command's built-in manual page (e.g., `man grep`) |
| `sed` | Performs stream text replacements and line deletions |
| `awk` | Extracts, filters, and calculates structured text columns |