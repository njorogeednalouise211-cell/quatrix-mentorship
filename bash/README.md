# BASH ANSWERS

## 1. What is Bash?
- **Bash** (Bourne Again Shell) is a command-line program used in Linux to communicate with a computer by typing commands.

### Other Alternatives to Bash
1. **Zsh** (Z Shell)
2. **Fish** (Friendly Interactive Shell)
3. **Ksh** (Korn Shell)
4. **Windows PowerShell**

---

## 2. What is Zsh?
- **Zsh** (Z Shell) is a command-line shell used in Linux and macOS that allows users to communicate with the operating system by typing commands.

### Differences Between Zsh and Bash

| Bash | Zsh |
| :--- | :--- |
| Has basic tab completion. | Has advanced tab completion. |
| Less customizable by default. | More customizable with themes and plugins. |
| Has basic command suggestions. | Supports advanced command suggestions. |
| Commonly used in Linux systems. | Commonly used in macOS systems. |

---

## 3. Importance of Learning Bash/Zsh Commands
- A Graphical User Interface (GUI) makes using a computer easier, but learning the command line gives users more flexibility and control.

### Why Use the Terminal Instead of a Mouse
* **Instant Speed:** A user can rename or move 5,000 files in a second with one short line of text instead of hours of clicking.
* **Auto-Pilot:** Save your commands in a text file so your computer runs them automatically.
* **Fixing Websites:** Internet servers do not have visual screens or desktops at all—typing text commands is the only way to control them.

---

## 4. Habits to Avoid Accidental Deletions with `rm`

* **The "Look Before You Leap" Habit:** Always run the `ls` command with your exact wildcard pattern (e.g., `ls *.txt`) to verify exactly what files appear on screen *before* you change `ls` to `rm`.
* **The "Safety Prompt" Habit:** Include the `-i` flag (e.g., `rm -i filename.txt`) to force the computer to stop and ask you `"Are you sure? (y/n)"` before it deletes each file.
* **The "End of Options" Habit:** Put a double dash `--` right before your file names (e.g., `rm -- "$filename"`). This stops a file that accidentally starts with a dash (like `-file.txt`) from being mistaken for a command option.

---

## 5. Single Quotes vs. Double Quotes in the Shell

* **Double Quotes (`" "`) are Flexible:** They allow **variable expansion** (swapping a variable name for its value) and **command substitution** (running a command inside the text).
* **Single Quotes (`' '`) are Strict:** They turn off all evaluation, freezing everything inside so the shell treats it as a **literal text string** exactly as typed.

### Example

```bash
NAME="Edna"

# Double quotes swap $NAME for Edna
echo "Hello $NAME"  # Outputs: Hello Edna

# Single quotes print the literal characters $NAME
echo 'Hello $NAME'  # Outputs: Hello $NAME
```

---

## 6. What is an Exit Status?

* An exit status is a number that a command drops automatically when it finishes running to tell the system if it succeeded or failed.
* A code of `0` means perfect success.
* Any non-zero number (such as `1` or `2`) means an error occurred (the specific number tells the system what went wrong).

### How to See the Last Exit Status

Run the command **`echo $?`** immediately after a command to print its success or error number on your screen.

```bash
# A successful command
ls ~
echo $?  # Outputs: 0

# A failing command
ls /folder-that-does-not-exist
echo $?  # Outputs: 2 (or another non-zero error code)
```

---
---

# BASH NOTES

## 1. Navigating and Listing Essentials

### The `ls` Command (List Contents)
Lists files and folders in a specified path (defaults to your current directory if no path is provided).

* **`ls -l`** (Long Listing): Displays detailed data column by column.
* **`ls -a`** (All Files): Includes hidden items.
* **`ls -la` / `ls -al`**: Displays all hidden items in long detailed format.
* **`ls -t`**: Sorts entries by modification time (newest first).
* **`ls -r`**: Reverses the sorting order.
* **`ls -h`**: Formats file sizes into human-readable notation.
* **`ls -R`**: Lists recursively, showing every file inside every subfolder down the chain.
* **`ls -lat`**: Lists all items with newest at the top, oldest at the bottom.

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
| `ls ???*` | Any name with 3 or more characters | `???` needs three characters, `*` allows any number more |

**Notes:**
- `?` never matches zero characters (unlike `*`).
- `?` does not match a leading dot, so hidden files need an explicit `.` (for example, `ls .???*`).
- Wildcards only work outside quotes: `ls "?.txt"` looks for a file literally named `?.txt`.

### The `cd` & `pwd` Commands (Navigation)
* **`pwd`** (Print Working Directory): Shows the precise, absolute folder path you are currently standing in.
* **`cd`**: Moves your terminal session to a different directory location.
  * `cd` (No arguments): Goes back to the home directory (`~`).
  * `cd ..` (Parent Directory): Shifts you one folder step backward in your active path.
  * `cd -` (Toggle Jump): Jumps back to the exact previous folder you were working in before your last move.

### The `tree` Command (Visual Directory Hierarchies)
Generates a graphical branch schematic detailing folder structures and contents.
* **`tree -L 2`**: Visualizes data down to a maximum layout depth of 2 subfolder levels.
* **`tree -d`**: Filters results to print folder paths exclusively, completely hiding files.
* **`tree -a`**: Instructs the visual engine to include hidden structures.

---

## 2. Viewing and Processing File Contents

### `cat` (Concatenate)
Displays file content onto the terminal screen.

```bash
cat filename.txt
```

### `less` (Interactive Pager)
Opens an interactive window to read files step-by-step without cluttering terminal history.
* **Navigation:** `Space` or `PgDn` moves forward; `b` or `PgUp` moves backward.
* **Search:** Type `/` followed by search keywords, then hit `Enter`. Press `n` for next match, `N` for previous.
* **Quit:** Press `q`.

### `head` & `tail` (Boundary Reading)
* **`head -n [X]`:** Displays the first `X` lines of a file (defaults to 10 if `-n` is omitted).
* **`tail -n [X]`:** Displays the last `X` lines of a file (defaults to 10 if `-n` is omitted).

### `wc` (Word Count)
Counts lines, words, and byte metrics.
* **`wc -l`:** Extracts the exact count of lines inside a file.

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
| Used by | `ls`, `cp`, `rm` | `grep`, `sed`, `awk` |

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
grep -o "[A-Za-z]*@[a-z.]*" file          # extract email-like strings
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
Locates specific entries inside directory structures based on names, types, or sizes.

* **`-type f`**: Restricts the search specifically to files.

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

#### Searching by Size

```bash
find . -size +1M                # larger than 1 MB
find . -size -100k              # smaller than 100 KB
find . -size 0                  # empty files
find . -type f -empty           # empty files (or empty directories with -type d)
find . -size +10M -size -50M    # between 10 and 50 MB
```

* **`-name` / `-iname`**: Pattern matching filter (`-iname` ignores case).

```bash
find ~/Documents/ -iname "*zippy*"
```

---

### `sort` (Ordering Text Rows)
Rearranges lines of text alphabetically or numerically.
* `sort names.txt` - Alphabetical sort (A to Z).
* `sort -r names.txt` - Reverse alphabetical sort (Z to A).
* `sort -n numbers.txt` - Sorts numbers by mathematical value instead of string sorting (prevents `10` from coming before `2`).
* `sort -u names.txt` - Sorts the file and completely removes duplicate lines in a single step.
* `sort -t',' -k2 data.csv` - Splits data by a comma delimiter (`-t','`) and sorts the rows based on the 2nd column (`-k2`).

### `cut` (Column Extraction)
Slices and extracts sections from text rows.
* **`-d`**: Defines the custom delimiter string (e.g., `-d';'`).

```bash
cut -d';' -f1,3 data.txt
```

* **`-f`**: Declares specific target column numbers (e.g., `-f2` or composite lists like `-f1,3`).

```bash
cut -d',' -f2 students.csv
```

### `uniq` (Deduplication)
Collapses adjacent duplicate text rows.

```bash
uniq [options] [input [output]]
command | uniq [options]
```

* **Requirement:** Inputs **must be sorted first** (`sort file | uniq`).
* **`-c`**: Prepends a numerical frequency count to each unique row.

### `tr` (Character Translation)
Translates, replaces, or deletes specific isolated characters.

```bash
tr [options] SET1 [SET2]
```

| Option | Meaning |
| :--- | :--- |
| *(none)* | Translate `SET1` characters to `SET2` (same position) |
| `-d` | Delete characters in `SET1` |
| `-s` | Squeeze repeated characters into one |

* **Note:** Reads input through pipes (`|`) or redirection (`<`), not directly from written filenames.

```bash
echo "2026-11-02" | tr -d '-'
```

### `join` (Relational Mapping)
Joins two files on a common field.
* **Requirement:** Both input datasets must be sorted on the key field beforehand.

```bash
join -t';' -1 1 -2 1 students.txt counties.txt
```

### `xargs` (Argument Conversion)
Turns lines of input into arguments of a command.
* Combine `find ... -print0` alongside `xargs -0` to handle file paths that contain spaces safely without breaking scripts.

**Example:** Command to count lines across all scripts:

```bash
find . -name "*.sh" -print0 | xargs -0 wc -l
```

### `diff` (File Comparison)
Compares two files line-by-line to isolate modifications.

```bash
diff file1.txt file2.txt
```

* **`-u`**: Outputs changes in unified delta format.

```bash
diff -u file1.txt file2.txt
```

* **`-r`**: Runs recursively across all files inside two directories.

```bash
diff -r backup_folder/ current_folder/
```

---

## 4. Creating, Copying, Moving, and Deleting

### `mkdir` (Make Directory)
Creates one or multiple folders.
* `mkdir project_data` - Creates a single directory.
* `mkdir -p a/b/c` - Creates nested parent and child directories simultaneously without throwing errors if they already exist.
* `mkdir -m 755 data_folder` - Creates a folder with specific permissions (`755` sets `rwxr-xr-x`).

### `mv` (Move / Rename)
Shifts file paths or renames items. No `-r` flag is required to move folders.
* `mv old.txt new.txt` - Renames a file in place.
* `mv file.pdf archive/` - Moves a file into a specified folder.
* `mv -i source.txt dest.txt` - Prompts for confirmation before overwriting an existing file.

### `cp` (Copy)
Duplicates files and folders from a source to a target destination.
* `cp report.xlsx copy.xlsx` - Clones a file under a new name in the same directory.
* `cp -r folder/ backup/` - Recursively copies an entire directory, including all its subdirectories and files.
* `cp -i file.txt target/` - Prompts for confirmation before overwriting an existing file.
* **Wildcards:** Supports pattern matching (e.g., `cp 31??_* target/` copies files matching that exact character format).

### `rm` & `rmdir` (Delete)
Permanently deletes items from the system. **There is no Recycle Bin.**
* `rm file.txt` - Permanently deletes a single file.
* `rm -i file.txt` - Prompts for confirmation before deleting.
* `rm -f file.txt` - Forces deletion, suppressing all prompts and error messages.
* `rm -r folder/` - Recursively deletes a directory and its entire internal contents.
* `rm -rf folder/` - Forces recursive deletion without prompting.
* `rmdir folder/` - Deletes a directory **only** if it is completely empty; fails if contents exist.

### `touch` (Create / Update)
* `touch notes.txt` - Creates a blank file instantly, or updates the access/modification timestamp if the file already exists.

---

## 5. Writing Text and Editing

### `echo` (Print Text)
Prints a line of text directly to the terminal. Frequently paired with redirection operators to write data.
* `echo "text" > file.txt` - Overwrites a file with the string.
* `echo "text" >> file.txt` - Appends the string to the bottom of a file.

### `printf` (Formatted Print)
Prints formatted text strings. Unlike `echo`, it does not append an automatic newline character unless specified.
* `printf "%s has %d files\n" "$USER" 12`
  * `%s` - Placeholder for a string variable.
  * `%d` - Placeholder for a whole number integer.
  * `\n` - Inserts an explicit newline break.

### Text Editors
* `vi` / `vim` - Command-line text editors used to write and modify files directly inside the terminal session.

---

## 6. History and Aliases

### History
* **`history`**: Displays your complete log of previously run terminal inputs.
* **`history | tail -n 5`**: Pulls the last 5 commands you ran.
* **`history | grep find`**: Searches your command logs to see how you used `find` in the past.
* **Shell Behavior Gaps:**
  * **Bash:** `history 5` prints the last 5 commands; `history -c` clears your entire history cache.
  * **Zsh:** `history 5` lists everything starting *from* entry line 5 onward (use `history -5` to see the last 5 instead).

### Aliases (Custom Shortcuts)
* **`alias ll='ls -l'`**: Maps a long command string to a quick keyword. This remains active for your current shell window only.
* **`unalias ll`**: Permanently deletes a temporary shortcut link from the active session.
* **Permanent Implementation:** Append your custom line (e.g., `alias ll='ls -lh'`) to your default shell boot file:
  * **Zsh:** Edit `~/.zshrc`
  * **Bash:** Edit `~/.bashrc`
  * **Activation:** Refresh your terminal environment settings without closing it by running `source ~/.zshrc` (or `source ~/.bashrc`).

---

## 7. Archives, Downloads, and Remote Management

### `tar` (Tape Archive Utilities)
Bundles multiple files or directories into a single file entity and manages file compressions.

#### Operation & Compression Flags

| Flag | Long Form | Meaning |
| :--- | :--- | :--- |
| `-c` | `--create` | **Create** a new archive |
| `-x` | `--extract`, `--get` | **Extract** files from an archive |
| `-t` | `--list` | **List** the contents (a table of contents) |
| `-r` | `--append` | **Append** files to the end of an archive (uncompressed archives only) |
| `-u` | `--update` | Append only files **newer** than those in the archive (uncompressed only) |
| `-A` | `--catenate`, `--concatenate` | Add the contents of other `.tar` archives to this one |
| `-d` | `--diff`, `--compare` | **Compare** the archive with the file system |
| | `--delete` | **Delete** members from an archive (uncompressed only, not on tapes) |
| `-v` | `--verbose` | List each file as it is processed (`-vv` also shows details) |
| `-z` | `--gzip`, `--gunzip` | Filter through **gzip** (`.tar.gz`, `.tgz`) |
| `-j` | `--bzip2` | Filter through **bzip2** (`.tar.bz2`, `.tbz2`) |
| `-J` | `--xz` | Filter through **xz** (`.tar.xz`, `.txz`) |

* **Flag Index:** `c` = Create, `x` = Extract, `t` = List layout, `v` = Verbose output, `f` = Archive file name (must sit immediately before the filename target).
* **Compression Elements:** `z` = gzip (`.tar.gz`), `j` = bzip2 (`.tar.bz2`), `J` = xz (`.tar.xz`).

```bash
# Create a gzip compressed bundle out of the data/ folder
tar -czf backup.tar.gz data/

# Peek inside a compressed bundle without extracting
tar -tzf backup.tar.gz

# Extract contents directly into a target directory using -C
tar -xzf backup.tar.gz -C /tmp/
```

### `zip` & `unzip`
* **`zip -r folder.zip target_directory/`**: Compresses an entire folder directory layout recursively (`-r`).

```bash
zip -r backup.zip my_folder/
```

* **`unzip folder.zip`**: Extracts a ZIP archive file into the current directory.

```bash
unzip backup.zip
```

* **`unzip -l folder.zip`**: Previews the list layout of a ZIP file without running extraction protocols.

```bash
unzip -l backup.zip
```

### Web Fetching Tools (`wget` vs. `curl`)
* **`wget [URL]`**: Downloads a file package and saves it directly to your folder.
  * Use `-O filename.pdf` to force download under a different name.
  * Use `-P ~/Downloads/` to declare a target file drop destination path.
* **`curl [URL]`**: Fetches the raw HTML or JSON data from a URL and displays it on the screen.
  * Use `-O` (capital O) to download a file and save it with the exact name from its remote server:

```bash
curl -O https://example.com/archive.zip
```

  * Use `-o custom.zip` to download a file and give it a custom name:

```bash
curl -o project_backup.zip https://example.com/archive.zip
```

### Remote Network Transfers (`scp`, `rsync`, `ssh`)
* **`scp file.txt user@server:/home/path/`**: Standard secure file copy operation to remote network environments over SSH.
* **`rsync -av source/ user@server:/destination/`**: Efficient synchronization engine. Scans files and transfers *only* edited file components. Highly recommended for heavy backup loops. (Trailing `/` on a source transfers internal folder contents exclusively).
* **`ssh user@remote_host`**: Boots an encrypted terminal control tunnel interface to an external system.

---

## 8. Paths

### Absolute Paths
An absolute path gives the complete location of a file or folder, starting from the root directory (`/`).
* Always starts with a root forward slash (`/`) or a user home directory tilde abbreviation (`~`).
* Remains constant and reliable regardless of your current terminal position.

```bash
ls /home/jdoe/Documents/quatrix/quatrix-mentorship
ls ~/Documents/quatrix/quatrix-mentorship
```

### Relative Paths
A relative path gives the location of a file or folder based on the current working directory (`pwd`).
* Never begins with a forward slash (`/`) or tilde (`~`).
* Depends on where you are currently working and is usually shorter than an absolute path.

```bash
ls quatrix/quatrix-mentorship
```

*(This works if your current directory is `~/Documents`.)*

### Special Path Symbols

| Symbol | Meaning |
| :--- | :--- |
| `.` | Current directory |
| `..` | Parent directory (one level up) |
| `../..` | Two levels up |
| `~` | Home directory |

### Difference Between Absolute and Relative Paths

| Absolute Path | Relative Path |
| :--- | :--- |
| Gives the full location. | Gives the location from the current directory. |
| Starts with `/` or `~`. | Does not start with `/` or `~`. |
| Works from any directory. | Depends on the current directory. |

**When to use them:**
- Use **absolute paths** when you need to access a location from anywhere.
- Use **relative paths** when working with files or folders close to your current location.

---

## 9. Working With Other Folders Without Changing Directories

You do not always need to use `cd` to enter a folder before working with its contents. You can provide the folder path directly in your command:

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
A pipe connects two commands by taking the output of the first command and sending it as input to the second command.

```bash
history | grep find
```

1. `history` displays previously used commands.
2. `|` passes the output to the next command.
3. `grep find` searches for lines containing the word `find`.

You can also chain multiple pipes:

```bash
history | grep find | less
```

### Wildcards
Wildcards are special characters used to match file and folder names.

#### Asterisk (`*`)
Represents any number of characters, including zero characters.

```bash
ls *        # Matches all non-hidden names in the current directory
ls s*       # Matches names starting with 's'
ls *l       # Matches names ending with 'l'
ls *pp*     # Matches names containing 'pp'
ls *.txt    # Matches files ending in '.txt'
```

#### Question Mark (`?`)
Represents exactly one character.

```bash
ls ????     # Matches names containing exactly four characters
ls ????*    # Matches names containing at least four characters
```

#### Combining Wildcards

```bash
ls 31??_*   # Starts with '31', followed by two characters, an underscore, and any other characters
```

---

## 11. Redirection

Redirection sends command output into a file instead of displaying it on the terminal.

| Symbol | Meaning |
| :--- | :--- |
| `>` | Sends output into a file, overwriting existing content |
| `>>` | Adds output to the end of a file |
| `2>` | Sends error messages into a file |
| `2>&1` | Sends errors to the same destination as normal output |

```bash
# Create or overwrite a file (Warning: erases existing contents)
echo "Hello World" > output.txt

# Append information without deleting existing content
echo "Second line" >> output.txt

# Redirect error messages
ls /nonexistent 2> errors.txt

# Create an empty file
touch my_notes.txt
echo -n > my_notes.txt
```

---

## 12. Variables and Environment Variables

A variable is a named space used to store information that can be used later. There must be no spaces around the `=` sign when assigning a variable.

```bash
name="Edna"
echo "$name"  # Outputs: Edna
```

### Common Environment Variables

| Variable | Meaning |
| :--- | :--- |
| `$HOME` | Home directory |
| `$USER` | Current username |
| `$SHELL` | Default shell |
| `$PWD` | Current working directory |
| `$PATH` | Directories searched for commands |

```bash
echo $HOME
echo $USER
echo $SHELL
echo $PWD
echo $PATH

# Display all environment variables
printenv
```

---

## 13. Command Substitution

Command substitution runs a command and inserts its output inside another command using `$(command)`.

```bash
# Display the current date inside a message
echo "Current time: $(date)"

# Create a file using today's date (e.g., log_20261103.txt)
touch log_$(date +%Y%m%d).txt
```

---

## 14. `sed` – Stream Editor Basics

`sed` (**Stream Editor**) searches, replaces, deletes, and displays specific parts of text. By default, `sed` prints changes to the terminal without altering the original file (use `-i` to edit in place).

```bash
# 1. Replace every occurrence of 'Nate' with 'Nathan' on each line (s = substitute, g = global)
sed 's/Nate/Nathan/g' file.txt

# 2. Delete the third line
sed '3d' file.txt

# 3. Delete lines 5 through 10
sed '5,10d' file.txt

# 4. Display only lines 2 through 4 (-n prevents automatic printing, p prints selection)
sed -n '2,4p' file.txt

# 5. Remove empty lines
sed '/^$/d' file.txt
```

---

## 15. `awk` – Column Extraction

`awk` processes text and extracts information from specific columns, making it ideal for structured data like CSV files.

```bash
# Extract file names (9th column of ls -l)
ls -l | awk '{print $9}'

# Extract file size ($5) and name ($9)
ls -l | awk '{print $5, $9}'

# Extract the 2nd column from a semicolon-separated CSV ($0 represents the entire line)
awk -F';' '{print $2}' file.csv
```

---

## 16. Bash Scripting Basics

A Bash script is a text file containing commands that Bash executes in order.

### Creating and Running a Script

```bash
#!/bin/bash

echo "Hello, $USER. Today is $(date +%A)."
```

- `#!/bin/bash` is the **shebang**, telling the system to use Bash to run the script.

```bash
chmod +x hello.sh   # Make executable
./hello.sh          # Run directly from current directory
bash hello.sh       # Or run via the bash interpreter
```

### Script Arguments

Arguments are values supplied when running a script (e.g., `./hello.sh Edna`):

| Symbol | Meaning |
| :--- | :--- |
| `$0` | Name of the script |
| `$1` | First argument |
| `$2` | Second argument |
| `$#` | Number of arguments |

### Useful Operators

```bash
command1 && command2   # Runs command2 only if command1 succeeds
command1 || command2   # Runs command2 only if command1 fails
exit 0                 # Ends the script successfully
exit 1                 # Ends the script with an error status
```

### Decisions Using `if` Statements

```bash
if [ -f "$1" ]; then
    echo "$1 is a file"
elif [ -d "$1" ]; then
    echo "$1 is a directory"
else
    echo "$1 does not exist"
fi
```

#### Useful Test Operators

| Test | Meaning |
| :--- | :--- |
| `-e` | Checks whether something exists |
| `-f` | Checks whether it is a regular file |
| `-d` | Checks whether it is a directory |
| `-z` | Checks whether a string is empty |
| `-n` | Checks whether a string is not empty |
| `-eq` | Checks whether two numbers are equal |
| `-lt` | Checks whether a number is less than another |
| `-gt` | Checks whether a number is greater than another |

**Important:** Spaces inside `[ ]` are required: `[ -f "$1" ]` (correct) vs. `[-f "$1"]` (incorrect).

### Repeating Commands Using Loops

```bash
# For loop
for f in *.txt; do
    echo "Found $f"
done

# While loop
while read -r line; do
    echo "Line: $line"
done < file.txt
```

### Asking the User for Information

```bash
read -p "What is your name? " name
echo "Hello, $name"
```

### Debugging and Checking Scripts

```bash
bash -x hello.sh       # Displays commands as they execute
shellcheck hello.sh    # Checks scripts for common errors and issues
```

---

## 17. Files, Folders, and Permissions

Linux uses permissions to control who can access, read, modify, or execute files and folders.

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
| `whoami` | Displays your username |
| `groups` | Displays the groups you belong to |
| `id` | Displays your user and group IDs |

### File and Folder Permissions

| Permission | Meaning | Numeric Value |
| :--- | :--- | :--- |
| `r` | Read (view file contents / list directory names) | 4 |
| `w` | Write (modify file contents / create or delete directory entries) | 2 |
| `x` | Execute (run file as program / enter directory) | 1 |

#### Understanding `ls -l` (`-rwxr-xr--`)

| Part | Meaning |
| :--- | :--- |
| `-` | File type (`-` = regular file, `d` = directory) |
| `rwx` | Owner permissions |
| `r-x` | Group permissions |
| `r--` | Others' permissions |

#### Changing Permissions Using `chmod`

| Number | Permission |
| :--- | :--- |
| `7` | Read, write, and execute (`rwx`) |
| `6` | Read and write (`rw-`) |
| `5` | Read and execute (`r-x`) |
| `4` | Read only (`r--`) |
| `0` | No permissions (`---`) |

```bash
# Numeric mode
chmod 755 script.sh    # Owner: rwx | Group: r-x | Others: r-x
chmod 644 file.txt     # Owner: rw- | Group: r-- | Others: r--
chmod 600 file.txt     # Owner: rw- | Group: --- | Others: ---

# Symbolic mode
chmod +x script.sh     # Adds execute permission for everyone
chmod u+x script.sh    # Adds execute permission for owner only
chmod go-w file.txt    # Removes write permission from group and others
chmod a+r file.txt     # Adds read permission for everyone
```

### Changing Ownership

| Command | Purpose |
| :--- | :--- |
| `chown` | Changes the owner |
| `chgrp` | Changes the group |
| `chmod` | Changes permissions |

```bash
sudo chown user1 file.txt          # Changes owner to user1
sudo chown user1:group1 file.txt   # Changes both owner and group
sudo chgrp group1 file.txt         # Changes group only
```

*(Use `-R` to apply ownership or permission changes recursively to a directory and its contents.)*

### Hidden Files & Home Directory

Hidden files and folders begin with a dot (`.`), such as `.ssh` or `.git`.

```bash
ls -a        # Display hidden files
echo $HOME   # Print home directory path
cd ~         # Move to home directory
pwd          # Check current directory path
```

---

## 18. Quick Reference: Important Linux Commands

| Command | Purpose |
| :--- | :--- |
| `pwd` | Shows the current directory |
| `ls` | Lists files and folders |
| `cd` | Changes directory |
| `mkdir` | Creates a directory (`-p` creates missing parent directories) |
| `touch` | Creates an empty file or updates timestamps |
| `cp` | Copies files or folders |
| `mv` | Moves or renames files or folders |
| `rm` | Deletes files |
| `cat` | Displays file contents |
| `head` | Displays the beginning of a file |
| `tail` | Displays the end of a file |
| `grep` | Searches for matching text |
| `find` | Searches for files and directories |
| `chmod` | Changes permissions |
| `chown` | Changes ownership |
| `chgrp` | Changes group ownership |
| `history` | Displays previously used commands |
| `clear` | Clears the terminal screen |
| `man` | Displays a command's manual |
| `sed` | Manipulates text |
| `awk` | Extracts and processes columns |