
# RegEx

A regular expression is a pattern describing text you want to find. It is useful for:

- Searching large files for patterns.
- Replacing text that a plain Find & Replace can't handle.
- Validating input (emails, phone numbers) in code.
- Command-line work (`grep`, `sed`, `awk`) and SQL pattern matching.

---

## Setting up in VS Code

| Action | Shortcut |
| :--- | :--- |
| Find | `Ctrl+F` |
| Find & Replace | `Ctrl+H` (Mac: `Cmd+Option+F`) |
| Toggle RegEx mode | Click the `.*` button or `Alt+R` |
| Toggle case sensitivity | `Alt+C` (the `Aa` button) |
| Toggle whole word | `Alt+W` |

---

## Literals and Metacharacters

| Token | Meaning |
| :--- | :--- |
| `buzz123` | Literal text, matched as written |
| `.` | Any single character except newline |
| `^` | Start of line (but **inside** `[...]` as the first char it means "not") |
| `$` | End of line |
| `\` | Escape a special character, or begin a shorthand like `\d` |
| `\|` | Alternation (OR): `apple\|banana` (written `apple|banana` in a pattern) |
| `[...]` | One character from the set |

**Characters that need escaping to be literal:** `. * + ? ( ) [ ] { } | ^ $ \`

### Character Sets

```text
[abc]        a, b or c
[a-z]        any lowercase letter
[0-9a-fA-F]  one hexadecimal digit
[^abc]       anything EXCEPT a, b, c
[^0-9]       any non-digit
```

**Inside `[...]`, almost nothing is special.** `.`, `*`, `+`, `(`, `$` are all literal there. Only `]`, `\`, `^` (first position) and `-` (between characters) have special meaning. That is why `[/.-]` works: it means "slash, dot or hyphen", with `-` last so it isn't read as a range.

### POSIX Classes

- `[[:digit:]]` matches one digit, `0-9`.
- `[[:alpha:]]` matches one letter, `a-z` or `A-Z` (in some locales, accented letters too).
- `[[:alnum:]]` matches one letter or digit.
- `[[:upper:]]` matches uppercase letters `A-Z`.
- `[[:lower:]]` matches lowercase letters `a-z`.
- `[[:space:]]` matches one whitespace character: space, tab, newline.
- `[[:xdigit:]]` matches one hexadecimal digit: `0-9`, `a-f`, `A-F`.

Note the **double brackets**: `[:digit:]` only works *inside* a set. They work in `grep`/`sed` but **not in VS Code**; use `\d` or `[0-9]` there.

---

## Quantifiers: How Many Times?

A quantifier applies to **only the single thing just before it** (a character, a class, or a group).

| Quantifier | Meaning | Example |
| :--- | :--- | :--- |
| `*` | 0 or more | `f*` |
| `+` | 1 or more | `\d+` |
| `?` | 0 or 1 (optional) | `colou?r` |
| `{n}` | Exactly `n` | `z{3}` = `zzz` |
| `{n,}` | `n` or more | `z{2,}` |
| `{n,m}` | `n` to `m` inclusive | `z{2,4}` |

### Greedy vs. Lazy

Greedy and lazy describe how much a quantifier tries to match.

- **Greedy (the default)** matches as much as possible, then backs off only if the rest of the pattern fails. Greedy quantifiers are `*`, `+`, `?`, `{n,m}`.
- **Lazy (also called non-greedy or reluctant)** matches as little as possible, expanding only if needed. You make a quantifier lazy by adding `?`: `*?`, `+?`, `??`, `{n,m}?`.

### `?` Has Two Meanings

1. After a normal character or group: **optional** (`u?`).
2. After another quantifier: **lazy** (`.*?`, `+?`).

### Common Quantifier Mistakes

- `a+b*` is not "(a followed by b) repeated". To repeat a sequence, group it: `(ab)+`.
- `.*` is almost always too greedy on a line with multiple matches. Reach for `.*?` or a negated set like `[^"]*`.
- `x*` can match **nothing** (an empty string), which can produce surprising "matches" everywhere. Prefer `+` when you need at least one.

---

## Shorthand Classes and Anchors

| Pattern | Matches | Opposite |
| :--- | :--- | :--- |
| `\d` | Digit | `\D` |
| `\w` | Letter, digit or underscore | `\W` |
| `\s` | Whitespace (space, tab, newline...) | `\S` |
| `\b` | Word boundary (a **position**) | `\B` |
| `^` / `$` | Start / end of line | |
| `\A` / `\z` | Absolute start / end of whole string *(PCRE/Python; not in JS/VS Code)* | |

**Anchors match positions, not characters**, so they consume nothing.

Note: `\w` does **not** include hyphens, apostrophes, or spaces, so `\w+` will split `well-known` and `don't` into pieces.

---

## Groups, Backreferences, and Lookarounds

### Capture Groups `( )`

They do three jobs:

1. **Group** things so a quantifier can apply: `foo(bar)?`
2. **Capture** the matched text so you can extract it.
3. **Re-use** it in the replacement (`$1`, `$2`, ... in VS Code; `\1`, `\2` in `sed`).

```text
(\w{3}).*      on Kenya / Uganda / Tanzania captures Ken / Uga / Tan
(\w+) (\w+)    replace with  $2, $1     "John Smith" -> "Smith, John"
```

Groups are numbered by the position of their **opening bracket**, left to right.

### Backreferences (Inside the Pattern)

```text
(ab)\1          matches abab
\b(\w+) \1\b    finds repeated words ("the the")
```

### Non-Capturing Group `(?:...)`

Groups without remembering. Keeps your numbering clean:

```text
(?:Mr|Mrs) Kamau     groups the alternation, no $1 created
```

### Alternation Precedence

```text
^cat|dog$       means  (^cat)  OR  (dog$)          <- usually not intended
^(cat|dog)$     a line that is exactly cat or dog
```

### Lookarounds

| Syntax | Meaning | Example |
| :--- | :--- | :--- |
| `(?=...)` (positive lookahead) | Followed by | `foo(?=bar)` matches the `foo` in `foobar` |
| `(?!...)` (negative lookahead) | NOT followed by | `foo(?!bar)` |
| `(?<=...)` (positive lookbehind) | Preceded by | `(?<=\$)\d+` digits after a `$` |
| `(?<!...)` (negative lookbehind) | NOT preceded by | `(?<!\$)\b\d+` |

Lookarounds work in VS Code, regex101 (JavaScript), Notepad++, and `grep -P`. They do **not** work in `grep -E` or `sed`.

### Flags

| Flag | Meaning |
| :--- | :--- |
| `i` | Case-insensitive |
| `g` | Global (all matches, not just the first) |
| `m` | Multiline (`^`/`$` match at each line) |

---

## Flavor Comparison (VS Code vs. `grep` vs. `sed`)

| Feature | VS Code / Notepad++ / regex101 | `grep -E` / `sed -E` | `grep -P` |
| :--- | :--- | :--- | :--- |
| `\d` | Yes | **No**, use `[0-9]` | Yes |
| `\w`, `\s` | Yes | **GNU only** (use `[[:alnum:]_]` / `[[:space:]]` for POSIX portability) | Yes |
| POSIX `[[:digit:]]` | **No** | Yes | Yes |
| Lazy `*?` | Yes | **No** | Yes |
| Lookahead / lookbehind | Yes (Notepad++ uses PCRE) | **No** | Yes |
| `\A`, `\z` | No (in VS Code) | No | Yes |
| Group in replacement | `$1` | `\1` | n/a |

Alternation in basic `grep`: pipe must be escaped (`grep 'apple\|banana'`), while `grep -E 'apple|banana'` needs no escape. The `|` in these patterns is **not** the shell pipe.

---

## Common Patterns

| Goal | Pattern | Notes |
| :--- | :--- | :--- |
| One or more digits | `\d+` or `[0-9]+` | |
| Exactly 3 digits, 100–999 | `[1-9][0-9]{2}` | `\d{3}` also allows `000`–`099` |
| `foo` + digits | `foo\d+` | |
| IPv4 (simplified) | `\d{1,3}(\.\d{1,3}){3}` | Also matches `999.999.999.999`; checks shape, not validity |
| Email (simple) | `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$` | Not RFC compliant |
| `color` / `colour` | `colou?r` | |
| Line has a digit | `\d` | No `.*` needed; searching already finds it anywhere |
| Line has uppercase | `[A-Z]` | `[[:upper:]]` only in `grep`/`sed` |
| Word `Apple`, any case, at start | `^[Aa]pple` | |
| Trailing whitespace | `[ \t]+$` | Replace with nothing |
| Blank lines | `^\s*$` | |
| Repeated word | `\b(\w+) \1\b` | |
| Text between quotes | `"([^"]*)"` | `$1` is the content |
| Numbers after `$` | `(?<=\$)\d+(\.\d{2})?` | Lookbehind |
| Line NOT containing `"error"` | `^(?!.*error).*$` | Negative lookahead |
| Kenyan mobile (simplified) | `^(\+254\|0)[17]\d{8}$` | Written `(\+254|0)[17]\d{8}` in a pattern (`\|` escaped for table) |

---

## Command-Line Tools: `grep`, `sed`, and `awk`

### `grep` Options

| Option | Effect |
| :--- | :--- |
| `-i` | Case-insensitive |
| `-v` | Invert: show lines that do **not** match |
| `-E` | Extended regex (ERE): `+`, `?`, `{n,m}`, `\|`, `( )` work without backslashes |
| `-P` | Perl-compatible regex (lazy quantifiers, lookarounds, `\d`) |
| `-w` | Match whole words only |
| `-n` | Show line numbers (`--line-number`) |
| `-c` | Count the matching lines (`--count`) |
| `-l` | List only the names of files that contain a match: `grep -l "report" *` |
| `-o` | Print only the matching part of the line: `grep -o '[0-9]\+' file` |

---

### `sed`

**sed** (Stream Editor) filters and transforms text, mostly with substitutions.

- `sed 's/old/new/g'` substitutes `old` with `new`. The `g` flag replaces every occurrence on each line; without it, only the first one is replaced.
- Other delimiters can replace `/`, which is handy for paths: `sed 's#/usr/bin#/opt/bin#'` or `s@...@...@`.
- `sed '/ERROR/Id'` deletes lines matching `ERROR`. The `I` flag (GNU `sed`) makes the match case-insensitive.
- `sed '/^$/d'` deletes empty lines (`^$` is the start immediately followed by the end of the line).

> **Careful:** `sed '/^/d'` deletes *every* line, since every line has a start.

#### Worked Example (`sed`)

For students with an ID starting with `22`, display only their ID, name, and email address:

```bash
sed -n -E 's/(^22[0-9][^;]*;)([^;]*;)(.*;)([^;]*@[^;]*)$/\1\2\4/p' .test.student.csv
```

How it works:

- `-n` prints only lines where a substitution happened, and `-E` enables extended regex.
- `[^;]*;` means "any run of non-semicolon characters, then a semicolon" (one field).
- The four `( )` groups capture the ID (`\1`), the name (`\2`), the middle fields (`\3`), and the email (`\4`).
- `\1\2\4` keeps groups 1, 2, and 4 (separated by the captured semicolons) and drops group 3 (phone, county, and school).
- `p` prints the lines where the substitution succeeded.

---

### `awk`

`awk` processes text line by line, splitting each line into fields (`$1`, `$2`, ...), and runs actions on lines that match a pattern.

| Command | What it does |
| :--- | :--- |
| `awk '$1 == "error"'` | Prints lines whose first field is exactly `error` (`errors` doesn't match) |
| `awk '/error/ {print $2}'` | Prints the second field of lines containing `error` |
| `awk '{print $1}'` | Prints the first field of every line |

#### Common Uses

- Extracting data from log files
- Validating formats (emails, dates)
- Search and replace in text files

---

## Key Reminders

- In `sed`, groups in the replacement are `\1`, not `$1`.
- When the pattern contains `/`, either escape it (`\/`) or pick another delimiter: `s#/#-#g`.
- Quote patterns in **single quotes** so the shell doesn't interpret `$`, `*`, or `\`.
- In `grep -E`, replace `\d` with `[0-9]`.
- Test with `sed` **without** `-i` first—`-i` edits the file in place.