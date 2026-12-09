# Section 0: Paths (absolute, relative)

**Setup**

```bash
mkdir -p ~/Documents/bash-sandbox/paths/{reports/2024,reports/2025,archive,inbox}
touch ~/Documents/bash-sandbox/paths/inbox/{a.txt,b.txt,c.log} \
      ~/Documents/bash-sandbox/paths/reports/2024/{jan,feb}.txt
tree ~/Documents/bash-sandbox/paths
```

Key idea: a path starting with `/` or `~` is **absolute**. Anything else is **relative to your current directory**. `.` is here, `..` is the parent.

## A. Start with `cd ~/Documents/bash-sandbox/paths/inbox`

| # | Task | Answer |
|---|---|---|
| 1 | Print current directory | `pwd` |
| 2 | List `reports/2024` (relative) | `ls ../reports/2024` |
| 3 | Same folder (absolute) | `ls ~/Documents/bash-sandbox/paths/reports/2024` |
| 4 | Copy `a.txt` into archive | `cp a.txt ../archive/` |
| 5 | Move `jan.txt` into `reports/2025` | `mv ../reports/2024/jan.txt ../reports/2025/` |
| 6 | Create `reports/2026` | `mkdir ../reports/2026` |
| 7 | Show structure of whole `paths` | `tree ..` |
| 8 | Copy `feb.txt` here as `february.txt` | `cp ../reports/2024/feb.txt ./february.txt` |

Run `pwd` before and after each; it should always print `.../paths/inbox`.

## B. After a plain `cd` (home), no more `cd`

```bash
# 9
ls Documents/bash-sandbox/paths/inbox

# 10 (one command, wildcard)
cp Documents/bash-sandbox/paths/inbox/*.txt Documents/bash-sandbox/paths/archive/

# 11 folders in ~/Documents with "sandbox" in the name
ls -d ~/Documents/*sandbox*/
```

The trailing `/` in #11 makes the wildcard match only directories. `-d` stops `ls` from listing the folder's contents.

## C. After `cd /tmp`

12. `ls Documents` fails because `Documents` is relative, so the shell looks for `/tmp/Documents`, which doesn't exist. Correct: `ls ~/Documents` (or `ls /home/<you>/Documents`).
13. `cp ~/Documents/bash-sandbox/paths/inbox/c.log .` (the `.` means "the folder I'm in").
14. `rm c.log`

## D. Home directory tidiness

```bash
# 15 (cwd is home)
touch ~/Documents/bash-sandbox/todo.txt

# 16 loose files in home
find ~ -maxdepth 1 -type f               # includes hidden dotfiles (many are normal)
find ~ -maxdepth 1 -type f ! -name '.*'  # visible files only
ls -lA ~ | grep '^-'                     # alternative: lines starting with '-' are files

# 17
cd /etc;                         pwd   # /etc
cd ~/Documents/bash-sandbox;     pwd   # .../bash-sandbox
cd -;                            pwd   # back to /etc (cd - also prints the path)
cd -;                            pwd   # back to bash-sandbox
cd;                              pwd   # home
```

`cd -` jumps to the **previous** directory. Plain `cd` goes home.

## E. What is wrong? (cwd = `/home/jdoe/Documents/bash-sandbox`)

| # | Problem | Fix |
|---|---|---|
| 18 | `ls /Documents/quatrix`: the leading `/` means from the filesystem root, and `/Documents` doesn't exist | `ls ~/Documents/quatrix` or `ls ../quatrix` |
| 19 | `career` doesn't exist, so `cp` creates a **file** named `career` containing the README (no error!) | `mkdir -p ~/Documents/career` first, then `cp ~/Documents/git/mentor/README.md ~/Documents/career/`. The trailing `/` makes `cp` fail loudly if it isn't a directory |
| 20 | Quotes stop `~` expanding, so it looks for a folder literally named `~` | `cat ~/Documents/bash-sandbox/todo.txt` or `cat "$HOME/Documents/bash-sandbox/todo.txt"` |
| 21 | `career/` is relative, so it means `.../bash-sandbox/career/`, which doesn't exist | `mv ~/Downloads/cv.pdf ~/Documents/career/` (or `../career/`) |

---

# Section 1: `ls` with wildcards only

Run from inside `.sampledata` (`cd .sampledata`), or prefix paths with `.sampledata/`.

**Building blocks:** `*` any run of characters, `?` exactly one, `[abc]`/`[a-f]` one from a set/range, `[!abc]` one **not** in the set, `{a,b}` list of alternatives (expanded by the shell *before* `ls` runs).

| # | Task | Command |
|---|---|---|
| 1 | All `.txt` files | `ls *.txt` |
| 2 | ID `10` + any two digits... | `ls 10??_*.txt` |
| 3 | ID starts `10`, ends in 2 or 7 | `ls 10?[27]_*.txt` |
| 4 | ID 2000–2499 | `ls 2[0-4]??_*.txt` |
| 5 | ID 1050–1059 and first name starts with A | `ls 105?_A*.txt` |
| 6 | ID ends in 0 or 5 | `ls ???[05]_*.txt` |
| 7 | First name starts with A or B | `ls ????_[AB]*.txt` |
| 8 | First name starts N to Z | `ls ????_[N-Z]*.txt` |
| 9 | First name NOT starting A, B, C | `ls ????_[!ABC]*.txt` |
| 10 | Middle initial P or W | `ls ????_*_[PW]_*.txt` |
| 11 | 3rd ID digit is 2 and middle initial L | `ls ??2?_*_L_*.txt` |
| 12 | First name starts `J`, ends `n` | `ls ????_J*n_*.txt` |
| 13 | Last name ends with `u` | `ls *u.txt` |
| 14 | Last name starts `Ou` or `Ot` | `ls ????_*_O[ut]*.txt` |
| 15 | Nate or Zora, one command with braces | `ls ????_{Nate,Zora}_*.txt` |
| 16 | Nate with ID starting 31 | `ls 31??_Nate_*.txt` |

Notes:

- **#12**: Joanne ends in `e`, so it is excluded. Because `*` can cross underscores, this is an approximation; eyeball the output.
- **#14**: The `_` before `O` forces the match to be on a name that is *not* the first field, so a **first** name like "Otieno" is not matched by accident.
- Brace expansion (`{Nate,Zora}`) happens even when nothing matches, so `ls` prints matching files while reporting one "No such file" error per missing alternative.
- `[A-F]` ranges can behave oddly in some locales (lowercase letters included). Names here start with capitals, so it is fine, but `LC_ALL=C` removes the doubt.

### 17. Which needed `?`, `[ ]`, `{ }`?

- **Needed `?`** (exactly one character per ID digit): #2, #3, #4, #5, #6, #11, #16. `*` would match any length and could run across the underscores.
- **Needed `[ ]`**: Ranges and negation: #4 (`[0-4]`), #8 (`[N-Z]`), #9 (`[!ABC]`), plus sets in #3, #6, #7, #10, #14.
- **Could be written with `{ }` instead**: #3 (`10?{2,7}_*`), #6 (`???{0,5}_*`), #7 (`????_{A,B}*`), #10 (`????_*_{P,W}_*`), #14 (`{Ou,Ot}`). Not practical for ranges (#4, #8) or negation (#9).

### 18. Matches or misses students with no middle initial

- **#7 (`????_[AB]*.txt`)** matches students **with and without** a middle initial, because it only looks at the first name.
- **#10 (`????_*_[PW]_*.txt`)** correctly **misses** every student with no initial: their name has only two fields, so there is no `_P_` to find. Same for #11.
- **#15 / #16** (`Nate_*`) match both kinds.
- **#13 (`*u.txt`)** matches both, because it only looks at the end of the name.

---

# Section 2: `grep` and `find`

Paths below assume the files are in `.sampledata/` (run from the repo root).

1. Contains "Mathematics" (case-sensitive)

```bash
grep -l "Mathematics" .sampledata/*.txt
```

2. Email ends with `@hotmail.com`

```bash
grep -l '@hotmail\.com$' .sampledata/*.txt
```

3. Line is exactly `"CountyNum: 1"` (`-x` = whole line must match; `-l` = list files)

```bash
grep -lx 'CountyNum: 1' .sampledata/*.txt | wc -l
```

4. Any subject scored 99 (`99.xxxx`); full paths via `$PWD`

```bash
grep -l ';99\.' "$PWD"/.sampledata/*.txt
```

5. Name Alice, any case

```bash
grep -il 'alice' .sampledata/*.txt
```

6. Modified in the last 24 hours

```bash
find .sampledata -name '*.txt' -mtime -1
```

7. Larger than 200 bytes

```bash
find .sampledata -name '*.txt' -size +200c
```

8. `.csv` files in current directory containing Nairobi (the test files are hidden)

```bash
grep -l 'Nairobi' .test.*.csv
```

9. IDs of students with Physics (filename starts with the ID)

```bash
cd .sampledata && grep -l 'Physics' *.txt | cut -d_ -f1
```

10. Contains `"Email:"` AND the line `"CountyNum: 5"` (exactly 5, not 50)

```bash
grep -l 'Email:' .sampledata/*.txt | xargs grep -lx 'CountyNum: 5'
```

11. No phone number (empty `Phone:` line)

```bash
grep -lE '^Phone:[[:space:]]*$' .sampledata/*.txt
```

12. No scores at all: files WITHOUT any `";"` (`-L` = files without a match)

```bash
grep -L ';' .sampledata/*.txt
```

13. No middle initial: name is exactly two words

```bash
grep -lE '^Name: [^ ]+ [^ ]+$' .sampledata/*.txt
# Alternative: files that do NOT have "Name: First X. Last"
grep -LE '^Name: [^ ]+ [A-Z]\. ' .sampledata/*.txt
```

14. Scored below 50 in any subject: one digit, or `0`–`4` then a digit

```bash
grep -lE ';([0-9]|[0-4][0-9])\.' .sampledata/*.txt
```

Notes:

- **#4**: If you need *exactly* 99 rather than `99.xxxx`, use `';99\.0+$'`.
- **#14**: `;[0-4][0-9]\.` can't match `100.0000` (the dot must follow exactly two digits). `50.0000` isn't below 50 and isn't matched.
- **#11**: If your empty lines are `Phone:` with a trailing space, `[[:space:]]*` covers it.

### 15. `Murang'a` and the shell's quote character

```bash
grep "Murang'a" .test.county.csv        # works: double quotes protect the '
grep Murang\'a  .test.county.csv        # works: backslash escapes the '
grep 'Murang'\''a' .test.county.csv     # works: close ', escaped \', reopen '
grep Murang.a   .test.county.csv        # works: . matches any char (avoids the issue)
grep Murang'a .test.county.csv          # BROKEN: the ' opens a quote, shell waits (">" prompt)
grep 'Murang'a' .test.county.csv        # BROKEN: quote balance is wrong
```

Schools (the county name appears in the school's text):

```bash
grep "Murang'a" .test.school.csv
```

---

# Section 3: `sed` basics (on `.test.student.csv`)

Fields: `ID;Name;Phone;CountyID;SchoolID;Email`. `[^;]*;` means "skip one field".

1. IDs starting with 33

```bash
sed -n '/^33/p' .test.student.csv
```

2. County 22 (4th field), hyphens removed from the output

```bash
sed -n '/^[^;]*;[^;]*;[^;]*;22;/{s/-//g;p;}' .test.student.csv
```

3. No phone number (empty 3rd field)

```bash
sed -n '/^[^;]*;[^;]*;;/p' .test.student.csv
```

4. No middle initial (name = exactly two words)

```bash
sed -n '/^[^;]*;[^ ;]* [^ ;]*;/p' .test.student.csv
```

5. County 21 with the apostrophe removed

```bash
sed -n "/^21;/s/'//p" .test.county.csv
```

6. Drop students without phone, count what remains

```bash
sed '/^[^;]*;[^;]*;;/d' .test.student.csv | wc -l
```

Why these work:

- **#2** anchors on the **4th** field: `^[^;]*;[^;]*;[^;]*;22;` skips three fields, then needs `22;` (the trailing `;` stops `220` and keeps school 22 out because the school is field 5). `{s/-//g;p;}` runs the substitution then prints.
- **#2**: `s/-//g` removes **every** hyphen on the line, including any in names or emails. Fine for this data; to restrict it to the phone field you'd use capture groups from the RegEx module.
- **#4**: `[^ ;]*` is "non-space, non-semicolon", so the name has exactly one space.
- **#5**: `s/'//p` prints only lines where the substitution happened.
- No `-i` is used anywhere, so the file is never changed.

---

# Section 4: File organization and navigation

1. Create alphabetical subdirectories

```bash
mkdir .sampledata/{A-F,G-L,M-R,S-Z}
```

2. Move by first-name letter (the first name follows `ID_`)

```bash
mv .sampledata/????_[A-F]*.txt .sampledata/A-F/
mv .sampledata/????_[G-L]*.txt .sampledata/G-L/
mv .sampledata/????_[M-R]*.txt .sampledata/M-R/
mv .sampledata/????_[S-Z]*.txt .sampledata/S-Z/

ls .sampledata/*.txt                              # should say: No such file
find .sampledata -type f -name '*.txt' | wc -l    # should print 2916
```

3. Move into `A-F`

```bash
cd .sampledata/A-F
```

4. List `S-Z` (from inside `A-F`)

```bash
ls ../S-Z
```

5. Restore everything, then delete the four empty folders

```bash
mv ../*/*.txt ..
cd ..
rmdir A-F G-L M-R S-Z
```

6. Last name Atieno AND a score in the seventies (`7X.XXXX`)

```bash
grep -lE ';7[0-9]\.[0-9]+' .sampledata/*_Atieno.txt
```

7. Gmail addresses

```bash
grep -l '@gmail\.com' .sampledata/*.txt
```

8. Rename `Nate` to `Nathan` in file names

Match `_Nate_` (with underscores) so other names containing "Nate" are not touched.

```bash
# i) rename (Debian/Ubuntu perl version)
rename 's/_Nate_/_Nathan_/' .sampledata/*_Nate_*.txt

# ii) mv + loop
for f in .sampledata/*_Nate_*.txt; do
    mv -- "$f" "${f/_Nate_/_Nathan_}"
done
```

9. Rename `Nate` inside the files

```bash
# preview first
grep -w 'Nate' .sampledata/*.txt .test.student.csv | head

# then change in place (-w / \b means whole word only)
sed -i 's/\bNate\b/Nathan/g' .sampledata/*.txt .test.student.csv
```

10. Remove Joan but **not** Joanne

```bash
ls .sampledata/*_Joan_*.txt                   # preview: the trailing "_" excludes Joanne
sed -n '/^[^;]*;Joan /p' .test.student.csv    # preview: "Joan " with a space excludes Joanne
sed -i '/^[^;]*;Joan /d' .test.student.csv
```

11. Go to `.sampledata` in one command

```bash
cd ~/Documents/git/mentor/.sampledata   # works from anywhere
```

12. Go to the repo root in one command

```bash
cd ~/Documents/git/mentor
```

13. Go home, several ways

```bash
cd
cd ~
cd "$HOME"
cd /home/<your-username>
```

14. Preview files in `.sampledata`

```bash
ls ~/Documents/git/mentor/.sampledata | head   # 2916 names: pipe to head or wc -l
```

15. Hierarchy in one command

```bash
tree -a -I .git -L 2 ~/Documents/git/mentor
```

`tree` hides dotfolders by default, and `.sampledata` is one, so **`-a` is needed**. `-I .git` skips the git internals and `-L 2` limits depth (otherwise 2916 files scroll past).

---

# Section 5: Searching `.test.student.csv`

`awk -F';'` splits on semicolons, so `$1`=ID, `$2`=Name, `$3`=Phone, `$4`=CountyID, `$5`=SchoolID, `$6`=Email.

1. Phone starts with `072`

```bash
awk -F';' '$3 ~ /^072/' .test.student.csv
```

2. Count `@gmail.com` addresses

```bash
grep -c '@gmail\.com$' .test.student.csv
```

3. Names of students in county 15

```bash
awk -F';' '$4 == 15 {print $2}' .test.student.csv
```

4. ID, name, and email for anyone named Olivia (case-insensitive, name field `$2` only)

```bash
awk -F';' 'BEGIN{IGNORECASE=1} $2 ~ /olivia/ {print $1 ";" $2 ";" $6}' .test.student.csv
```

5. Phone numbers of students at school 50

```bash
awk -F';' '$5 == 50 {print $3}' .test.student.csv
```

6. Total students (no header line)

```bash
wc -l < .test.student.csv
```

7. Unique email domains

```bash
cut -d';' -f6 .test.student.csv | cut -d@ -f2 | sort -u
```

8. Students per domain, most popular first

```bash
cut -d';' -f6 .test.student.csv | cut -d@ -f2 | sort | uniq -c | sort -nr
```

9. 5 most common last names (last word of the name field)

```bash
cut -d';' -f2 .test.student.csv | awk '{print $NF}' | sort | uniq -c | sort -nr | head -5
```

- `cut -d';' -f2` extracts the name field.
- `awk '{print $NF}'` prints the last word of the name.
- `sort | uniq -c` counts each last name.
- `sort -nr | head -5` shows the five most common.

10. Students with no phone, and how many

```bash
awk -F';' '$3 == ""' .test.student.csv
awk -F';' '$3 == ""' .test.student.csv | wc -l
```

Notes: `uniq` only collapses **adjacent** duplicates, which is why `sort` always comes before `uniq -c`. In #4, filtering on `$2` (not the whole line) avoids matching an email that happens to contain "olivia".

11. County 21 and its schools

```bash
grep '^21;' .test.county.csv
awk -F';' '$2 == 21' .test.school.csv
```

12. County with the most students

```bash
cut -d';' -f4 .test.student.csv | sort | uniq -c | sort -nr | head -1 | awk '{print "^"$2";"}' | grep -f /dev/stdin .test.county.csv
```

* `cut -d';' -f4` keeps the county ID (`$4`) of each student.
* `sort | uniq -c | sort -nr | head -1` counts students per county and keeps the top line, e.g. `42 21`.
* `awk '{print "^"$2";"}'` turns the ID into a pattern, e.g. `^21;`.
* `grep -f /dev/stdin .test.county.csv` reads that pattern from the pipe and prints the matching county line, which gives you the county name.

13. Any student whose school belongs to a different county? (expect none)

```bash
awk -F';' 'NR==FNR {s[$1]=$2; next} $4 != s[$5] {print; c++} END {print c+0 " mismatches"}' .test.school.csv .test.student.csv
```

Last line should read `0 mismatches`.

---

# Section 6: Archives, Downloads, and Utilities

### 1. Create `archive_test` folder

```bash
mkdir -p archive_test
cp .sampledata/100{1..5}_*.txt archive_test/
```

### 2. gzip archive and list without extracting

```bash
tar -czvf students.tar.gz archive_test
tar -tzvf students.tar.gz          # t = list (the z is optional on modern tar)
```

### 3. Extract into another folder

```bash
mkdir restore_test
tar -xzvf students.tar.gz -C restore_test
tree -L 2 restore_test             # shows restore_test/archive_test/...
```

`-C` changes into that folder **before** extracting; the folder must already exist.

### 4. bzip2 and xz

```bash
# bzip2 (-j)
tar -cjvf students.tar.bz2 archive_test
tar -tjvf students.tar.bz2
mkdir restore_bz2 && tar -xjvf students.tar.bz2 -C restore_bz2

# xz (-J, capital)
tar -cJvf students.tar.xz archive_test
tar -tJvf students.tar.xz
mkdir restore_xz && tar -xJvf students.tar.xz -C restore_xz

ls -lh students.tar.*
```

On large text data the usual order is `xz` (smallest), then `bz2`, then `gz`. With only five tiny files, the sizes are all close, and `xz` can even come out slightly **larger** because of fixed header overhead. Check your own `ls -lh` output rather than assuming.

### 5. `wget` twice

```bash
wget https://example.com/index.html                 # keeps the remote name
wget -O renamed_page.html https://example.com/index.html
```

(Plain `wget` run a second time on the same URL would save `index.html.1`, which is why `-O` is the clean way to choose a name.) If `wget` isn't installed: `sudo apt install wget`.

### 6. Fake log

```bash
for i in 1 2 3 4 5 6; do echo "line $i error: disk $i" >> app.log; done

grep -C 1 "line 3" app.log        # line 3 plus 1 line before and after
grep 4 app.log | wc -l            # 1  (only "line 4 error: disk 4")
tail -n 2 app.log                 # last two lines
```

### 7. Sort and compare

```bash
ls ~/Documents | sort    > sorted.txt
ls ~/Documents | sort -r > reverse.txt
diff sorted.txt reverse.txt
diff -y sorted.txt reverse.txt    # side by side, easier to read
```

`ls` already sorts its output, so `sort` mostly changes nothing. The interesting differences come from `sort -r`. `LC_ALL=C sort` sorts uppercase before lowercase if you want to see locale effects.

### 8. Alias

```bash
alias ll='ls -l'
ll
unalias ll

# permanent
echo "alias ll='ls -l'" >> ~/.zshrc      # or ~/.bashrc if you use bash
source ~/.zshrc                           # or just open a new terminal
alias ll                                  # confirms the definition
```

### 9. History

```bash
history | tail -n 5          # last 5 commands
history | grep tar           # bash: all earlier tar commands
history 1 | grep tar         # zsh: "1" means "from the first entry", otherwise only ~16 lines are shown
```

---

## Key Takeaways

1. **Relative vs. absolute paths:** Run `pwd` when something says `"No such file or directory"`.
2. **Hidden files:** `*` does not match names starting with `.`; `.sampledata` and `.test.*.csv` need the dot spelled out. `tree` needs `-a`.
3. **Quoting:** `'` inside single quotes, and `~` inside double quotes, both behave unexpectedly.
4. **Copying/moving to a destination that doesn't exist:** `cp file newname` creates a *file*. End directory destinations with `/`.
5. **Substring matches:** `Joan` also matches `Joanne`, `CountyNum: 1` also matches `10`. Anchor with `-x`, `^`, `$`, trailing `_` or `;`.
6. **Field numbers:** In `awk -F';'` and `cut -d';'` the first field is `$1`/`-f1`; a wrong number silently gives wrong results.
7. **Destructive commands:** Preview with `ls`/`grep`/`sed -n` first, keep a `.bak`, and prefer `rmdir` over `rm -r` when you expect an empty folder.