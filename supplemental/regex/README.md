# RegEx

A regular expression (regex) is a pattern describing text you want to find. It is useful for:

- Searching large files for patterns.
- Replacing text that a plain Find & Replace can't handle.
- Validating input (emails, phone numbers) in code.
- Command-line work (`grep`, `sed`, `awk`) and SQL pattern matching.
- Extracting pieces of text (dates, IDs, prices) from logs, CSVs, and web pages.

## Contents

1. [How Regex Works](#1-how-regex-works)
2. [Setting Up in VS Code](#2-setting-up-in-vs-code)
3. [Literals and Metacharacters](#3-literals-and-metacharacters)
4. [Quantifiers: How Many Times?](#4-quantifiers-how-many-times)
5. [Shorthand Classes and Anchors](#5-shorthand-classes-and-anchors)
6. [Groups, Backreferences, Lookarounds, and Flags](#6-groups-backreferences-lookarounds-and-flags)
7. [Flavor Comparison](#7-flavor-comparison-vs-code-vs-grep-vs-sed)
8. [Common Patterns](#8-common-patterns)
9. [Find & Replace Recipes (VS Code)](#9-find--replace-recipes-vs-code)
10. [`grep`](#10-grep)
11. [`sed`](#11-sed)
12. [`awk`](#12-awk)
13. [Other Tools That Speak Regex](#13-other-tools-that-speak-regex)

14. [Escaping in Different Contexts](#15-escaping-in-different-contexts)
15. [Best Practices, Debugging, and Performance](#16-best-practices-debugging-and-performance)
16. [Troubleshooting](#17-troubleshooting)
17. [Quick Reference Cheat Sheet](#18-quick-reference-cheat-sheet)
18. [Key Reminders](#19-key-reminders)

---

## 1. How Regex Works

### The Matching Process

A regex engine reads your text from **left to right** and tries to match the pattern starting at each position. The first position where the whole pattern succeeds wins (the "leftmost" match), and for greedy quantifiers the engine prefers the **longest** match at that position.

Most engines (VS Code/JavaScript, PCRE, Python, Java, `grep -P`) use **backtracking**: when a part of the pattern fails, the engine steps back and tries other options. This explains greedy vs. lazy behavior and also why some patterns become very slow (see [Performance](#16-best-practices-debugging-and-performance)).

### Terminology

| Term | Meaning |
| :--- | :--- |
| **Pattern** | The regex itself |
| **Match** | A piece of text the pattern found |
| **Literal** | A character that matches itself (`a`, `7`) |
| **Metacharacter** | A character with special meaning (`.`, `*`, `^`, ...) |
| **Token** | One unit of a pattern (a literal, a class, a quantifier, a group) |
| **Anchor / assertion** | Matches a *position*, not a character (`^`, `$`, `\b`, lookarounds) |
| **Capture group** | Part of a pattern in `( )` whose matched text is remembered |
| **Flavor** | A particular regex dialect (POSIX, PCRE, JavaScript, ...) |

### Regex Flavors at a Glance

Regex is not one standard; each tool speaks its own dialect.

| Flavor | Used by | Notes |
| :--- | :--- | :--- |
| **BRE** (POSIX Basic) | `grep`, `sed` (default) | `+ ? \| ( ) { }` need a backslash to act as operators (GNU) |
| **ERE** (POSIX Extended) | `grep -E`, `sed -E`, `awk` | Operators work without backslashes; no `\d`, no lazy quantifiers, no lookarounds |
| **PCRE** (Perl-compatible) | `grep -P`, PHP, Notepad++, many editors | The most feature-rich: lazy, lookarounds, atomic groups, `\K`, ... |
| **JavaScript** | VS Code editor Find, browsers, Node.js | PCRE-like, but no `\A`/`\z`, no inline `(?i)` flag, no POSIX classes |
| **Python `re`** | Python | PCRE-like, uses `(?P<name>...)` for named groups |
| **Others** | Java, .NET, Go, Rust, Ruby | Broadly similar; check the docs for edge features |

> **Rule of thumb:** if a pattern works in one tool but not another, a flavor difference is the first thing to suspect.

---

## 2. Setting Up in VS Code

| Action | Shortcut |
| :--- | :--- |
| Find | `Ctrl+F` |
| Find & Replace | `Ctrl+H` (Mac: `Cmd+Option+F`) |
| Find in all files | `Ctrl+Shift+F` |
| Replace in all files | `Ctrl+Shift+H` |
| Toggle RegEx mode | Click the `.*` button or `Alt+R` |
| Toggle case sensitivity | `Alt+C` (the `Aa` button) |
| Toggle whole word | `Alt+W` |
| Toggle "Preserve Case" (in the replace box) | `Alt+P` |
| Search only within the current selection | `Alt+L` |
| Select **all** matches (multi-cursor) | `Alt+Enter` |
| Replace all | `Ctrl+Alt+Enter` |
| Next / previous match | `Enter` / `Shift+Enter` (or `F3` / `Shift+F3`) |

> On macOS, most of the `Alt` shortcuts use `Cmd+Option` instead. Hover over a button in the Find widget to see the exact shortcut on your system.

### VS Code Specifics

- `^` and `$` always match at the **start and end of each line** in the editor.
- `.` does **not** match a newline. To match across lines, use `\n` explicitly, or `[\s\S]` for "any character including newline" (e.g. `start[\s\S]*?end`).
- Matching newlines (`\n`) is supported in the Find box, so you can search for multi-line patterns and join or split lines.
- In the **Replace** box:
  - `$1`, `$2`, ... insert capture groups, and `$&` (or `$0`) inserts the whole match.
  - `\n` inserts a newline and `\t` inserts a tab.
  - To insert a literal dollar sign before a digit, escape it: `\$1`.
  - Case modifiers `\u` `\U` `\l` `\L` change the case of the *next* captured group in recent versions, e.g. replace `(\w)(\w*)` with `\u$1$2`.
- **Find in files** (`Ctrl+Shift+F`) uses a different engine (ripgrep). It supports most of the same syntax, plus some extras like POSIX classes, but behavior can differ slightly from the editor's Find box.
- Use the **"Preview"** in Search/Replace in Files before replacing across a project, and remember `Ctrl+Z` undoes a replace in the editor.
- Use the regex-mode **`.*` button** each time you open a new Find box if you've turned it off; it is easy to forget it's off and wonder why `\d+` isn't matching.

---

## 3. Literals and Metacharacters

| Token | Meaning |
| :--- | :--- |
| `buzz123` | Literal text, matched as written |
| `.` | Any single character except newline |
| `^` | Start of line (but **inside** `[...]` as the first char it means "not") |
| `$` | End of line |
| `\` | Escape a special character, or begin a shorthand like `\d` |
| the pipe character | Alternation (OR); see the example below |
| `[...]` | One character from the set |
| `(...)` | Group (and capture) |

```text
apple|banana          matches "apple" or "banana"
gr(a|e)y              matches "gray" or "grey"
```

> In a Markdown table the pipe has to be escaped (`\|`), but in the actual pattern you type a plain `|` (in ERE, PCRE, and JavaScript). Only in basic `grep`/`sed` does the pattern itself need `\|`.

**Characters that need escaping to be literal:** `. * + ? ( ) [ ] { } | ^ $ \`

Also escape `/` when it is the delimiter (e.g. in a `sed` `s/.../.../` command or a JavaScript `/.../` literal).

### Escape Sequences for Special Characters

| Sequence | Matches |
| :--- | :--- |
| `\t` | Tab |
| `\n` | Newline (line feed) |
| `\r` | Carriage return (Windows line endings are `\r\n`) |
| `\.` | A literal dot |
| `\\` | A literal backslash |
| `\xHH` | A character by hex code, e.g. `\x41` = `A` |
| `\uHHHH` | A Unicode character by hex code (JavaScript, Python, Java) |
| `\p{L}` | Any Unicode letter (PCRE, Python `regex`, Java, and JavaScript with the `u` flag) |

### Character Sets

```text
[abc]        a, b or c
[a-z]        any lowercase letter
[0-9a-fA-F]  one hexadecimal digit
[^abc]       anything EXCEPT a, b, c
[^0-9]       any non-digit
[\w.-]       a word character, a dot, or a hyphen
[\s\S]       any character at all, including newlines
```

**Inside `[...]`, almost nothing is special.** `.`, `*`, `+`, `(`, `$` are all literal there. Only `]`, `\`, `^` (first position) and `-` (between characters) have special meaning. That is why `[/.-]` works: it means "slash, dot or hyphen", with `-` last so it isn't read as a range.

To put the special characters in a set literally:

| Want to match | Write |
| :--- | :--- |
| A literal `]` | Put it first: `[]abc]`, or escape it `[\]abc]` |
| A literal `-` | Put it first or last: `[-abc]` / `[abc-]`, or escape it `[a\-c]` |
| A literal `^` | Anywhere but first: `[a^b]`, or escape it |
| A literal `\` | Escape it: `[\\]` |

**Shorthands work inside sets** in most flavors: `[\d.]` means "a digit or a dot". (In POSIX BRE/ERE, `\d` inside a set is *not* a shorthand; use `[0-9.]`.)

### POSIX Classes

- `[[:digit:]]` matches one digit, `0-9`.
- `[[:alpha:]]` matches one letter, `a-z` or `A-Z` (in some locales, accented letters too).
- `[[:alnum:]]` matches one letter or digit.
- `[[:upper:]]` matches uppercase letters `A-Z`.
- `[[:lower:]]` matches lowercase letters `a-z`.
- `[[:space:]]` matches one whitespace character: space, tab, newline.
- `[[:blank:]]` matches a space or a tab only.
- `[[:punct:]]` matches punctuation characters.
- `[[:xdigit:]]` matches one hexadecimal digit: `0-9`, `a-f`, `A-F`.
- `[[:print:]]` / `[[:graph:]]` match printable characters (with / without the space).
- `[[:cntrl:]]` matches control characters.

Note the **double brackets**: `[:digit:]` only works *inside* a set. They work in `grep`/`sed` but **not in the VS Code editor Find box**; use `\d` or `[0-9]` there. You can combine them with other items: `[[:alpha:]_-]` is "a letter, underscore or hyphen".

---

## 4. Quantifiers: How Many Times?

A quantifier applies to **only the single thing just before it** (a character, a class, or a group).

| Quantifier | Meaning | Example |
| :--- | :--- | :--- |
| `*` | 0 or more | `f*` |
| `+` | 1 or more | `\d+` |
| `?` | 0 or 1 (optional) | `colou?r` |
| `{n}` | Exactly `n` | `z{3}` = `zzz` |
| `{n,}` | `n` or more | `z{2,}` |
| `{n,m}` | `n` to `m` inclusive | `z{2,4}` |

### Quantifying Groups and Classes

```text
(ab)+            ab, abab, ababab, ...
\d{3}-\d{4}      555-1234
[A-Z]{2,3}       2 or 3 capital letters
(\d{1,3},)*\d+   1,234,567 style numbers (roughly)
```

### Greedy vs. Lazy

Greedy and lazy describe how much a quantifier tries to match.

- **Greedy (the default)** matches as much as possible, then backs off only if the rest of the pattern fails. Greedy quantifiers are `*`, `+`, `?`, `{n,m}`.
- **Lazy (also called non-greedy or reluctant)** matches as little as possible, expanding only if needed. You make a quantifier lazy by adding `?`: `*?`, `+?`, `??`, `{n,m}?`.

**Example.** Given the text `"a" and "b"`:

| Pattern | Match | Why |
| :--- | :--- | :--- |
| `".*"` | `"a" and "b"` | Greedy: runs to the *last* quote |
| `".*?"` | `"a"` | Lazy: stops at the *first* closing quote |
| `"[^"]*"` | `"a"` | Negated set: can't run past a quote at all (usually fastest and clearest) |

The same idea applies to HTML-like text: `<.+>` grabs from the first `<` to the last `>` on the line, while `<.+?>` or `<[^>]+>` matches one tag at a time.

### `?` Has Two Meanings

1. After a normal character or group: **optional** (`u?`).
2. After another quantifier: **lazy** (`.*?`, `+?`).

### Possessive Quantifiers and Atomic Groups *(PCRE, Java; not JavaScript)*

Once matched, a possessive quantifier (`a*+`, `\d++`) or atomic group (`(?>...)`) will **never give back** characters. This prevents backtracking and can make patterns faster and more predictable.

### Common Quantifier Mistakes

- `a+b*` is not "(a followed by b) repeated". To repeat a sequence, group it: `(ab)+`.
- `.*` is almost always too greedy on a line with multiple matches. Reach for `.*?` or a negated set like `[^"]*`.
- `x*` can match **nothing** (an empty string), which can produce surprising "matches" everywhere. Prefer `+` when you need at least one.
- `\d{3,2}` is invalid; the lower bound can't exceed the upper.
- `^*` or `$+` make no sense: you can't repeat an anchor.
- Forgetting to escape the dot: `1.5` also matches `1x5`. Use `1\.5`.

---

## 5. Shorthand Classes and Anchors

| Pattern | Matches | Opposite |
| :--- | :--- | :--- |
| `\d` | Digit | `\D` |
| `\w` | Letter, digit or underscore | `\W` |
| `\s` | Whitespace (space, tab, newline...) | `\S` |
| `\b` | Word boundary (a **position**) | `\B` |
| `^` / `$` | Start / end of line | |
| `\A` / `\z` | Absolute start / end of whole string *(PCRE/Perl; Python uses `\A` and `\Z`; not in JS/VS Code)* | |

**Anchors match positions, not characters**, so they consume nothing.

Note: `\w` does **not** include hyphens, apostrophes, or spaces, so `\w+` will split `well-known` and `don't` into pieces. In JavaScript and many engines, `\w` is ASCII-only (`é` is not matched); use `\p{L}` (with the `u` flag) or `[[:alpha:]]` in a UTF-8 locale for accented letters.

### Word Boundaries in Detail

`\b` matches the position between a word character and a non-word character (or the start/end of the text).

```text
\bcat\b      matches "cat" in "the cat sat", but not in "concatenate" or "cats"
\bcat        matches "cat" and "catalog", but not "bobcat"
cat\b        matches "cat" and "bobcat", but not "catalog"
```

GNU `grep` and `sed` also accept `\<` (start of word) and `\>` (end of word): `grep '\<cat\>'`.

### Positions

| Pattern | Matches |
| :--- | :--- |
| `^abc` | `abc` at the start of a line |
| `abc$` | `abc` at the end of a line |
| `^abc$` | A line that is exactly `abc` |
| `^$` | An empty line |
| `^\s*$` | A blank line (empty or only whitespace) |

---

## 6. Groups, Backreferences, Lookarounds, and Flags

### Capture Groups `( )`

They do three jobs:

1. **Group** things so a quantifier can apply: `foo(bar)?`
2. **Capture** the matched text so you can extract it.
3. **Re-use** it in the replacement (`$1`, `$2`, ... in VS Code; `\1`, `\2` in `sed`).

```text
(\w{3}).*      on Kenya / Uganda / Tanzania captures Ken / Uga / Tan
(\w+) (\w+)    replace with  $2, $1     "John Smith" -> "Smith, John"
```

Groups are numbered by the position of their **opening bracket**, left to right. For nested groups like `((a)(b))`, group 1 is the outer one, group 2 is `(a)`, and group 3 is `(b)`.

### Referring to Captures in Different Tools

| Where | Whole match | Group 1 |
| :--- | :--- | :--- |
| VS Code replace box | `$&` or `$0` | `$1` |
| JavaScript `replace` | `$&` | `$1` |
| `sed` | `&` | `\1` |
| Python `re.sub` | `\g<0>` | `\1` or `\g<1>` |
| Perl | `$&` | `$1` (in the replacement) |

### Backreferences (Inside the Pattern)

```text
(ab)\1          matches abab
\b(\w+) \1\b    finds repeated words ("the the")
(['"]).*?\1     a quoted string, matching the same kind of quote at both ends
```

### Non-Capturing Group `(?:...)`

Groups without remembering. Keeps your numbering clean:

```text
(?:Mr|Mrs) Kamau     groups the alternation, no $1 created
```

### Named Groups *(JavaScript, PCRE, .NET; Python spells it `(?P<name>...)`)*

```text
(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})
```

Reference them with `\k<name>` inside the pattern. In JavaScript's `replace`, use `$<name>` in the replacement.

### Alternation Precedence

```text
^cat|dog$       means  (^cat)  OR  (dog$)          <- usually not intended
^(cat|dog)$     a line that is exactly cat or dog
```

Alternation has the **lowest precedence**, so wrap it in a group whenever it's only part of a bigger pattern. The engine tries alternatives left to right, so put longer options first when they share a prefix: `(foobar|foo)`, not `(foo|foobar)`.

### Lookarounds

Lookarounds check what is around a position **without consuming it**, so the surrounding text is not part of the match.

| Syntax | Meaning | Example |
| :--- | :--- | :--- |
| `(?=...)` (positive lookahead) | Followed by | `foo(?=bar)` matches the `foo` in `foobar` |
| `(?!...)` (negative lookahead) | NOT followed by | `foo(?!bar)` |
| `(?<=...)` (positive lookbehind) | Preceded by | `(?<=\$)\d+` digits after a `$` |
| `(?<!...)` (negative lookbehind) | NOT preceded by | `(?<!\$)\b\d+` |

Lookarounds work in VS Code, regex101 (JavaScript), Notepad++, and `grep -P`. They do **not** work in `grep -E` or `sed`.

**Useful lookaround recipes:**

```text
^(?!.*error).*$                         lines that do NOT contain "error"
^(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}$   8+ chars with a digit, a lowercase and an uppercase letter
\B(?=(\d{3})+(?!\d))                    position between digits where a thousands separator belongs
                                        (replace with a comma: 1234567 -> 1,234,567)
\w+(?=\s*=)                             variable names before an "="
```

Stacked lookaheads at the start (`^(?=...)(?=...)`) are the standard way to say "must contain A **and** B" in one pattern.

### The `\K` Operator *(PCRE only; works in `grep -P`)*

`\K` resets the start of the reported match, which gives you a variable-length "lookbehind":

```bash
grep -oP 'id=\K\d+' file.txt        # prints only the digits after id=
```

### Flags (Modifiers)

| Flag | Meaning |
| :--- | :--- |
| `i` | Case-insensitive |
| `g` | Global (all matches, not just the first) |
| `m` | Multiline (`^`/`$` match at each line) |
| `s` | "Dot all": `.` also matches newline *(JS, PCRE, Python)* |
| `x` | Extended: ignore whitespace and allow comments in the pattern *(PCRE, Python, Perl)* |
| `u` | Unicode mode *(JavaScript)* |

In PCRE, Python, and Java you can switch flags on **inside** a pattern: `(?i)hello` is case-insensitive from that point on. JavaScript does not traditionally support inline flags.

---

## 7. Flavor Comparison (VS Code vs. `grep` vs. `sed`)

| Feature | VS Code / Notepad++ / regex101 | `grep -E` / `sed -E` | `grep -P` |
| :--- | :--- | :--- | :--- |
| `\d` | Yes | **No**, use `[0-9]` | Yes |
| `\w`, `\s` | Yes | **GNU only** (use `[[:alnum:]_]` / `[[:space:]]` for POSIX portability) | Yes |
| POSIX `[[:digit:]]` | **No** (editor Find) | Yes | Yes |
| Lazy `*?` | Yes | **No** | Yes |
| Lookahead / lookbehind | Yes (Notepad++ uses PCRE) | **No** | Yes |
| Non-capturing `(?:...)` | Yes | **No** | Yes |
| Backreference in pattern `\1` | Yes | Yes (GNU) | Yes |
| `\b` word boundary | Yes | GNU only | Yes |
| `\A`, `\z` | No (in VS Code) | No | Yes |
| Group in replacement | `$1` | `\1` | n/a |

### Basic vs. Extended (`grep` and `sed`)

| To get... | BRE (default `grep`, `sed`) | ERE (`grep -E`, `sed -E`) |
| :--- | :--- | :--- |
| One or more | `\+` (GNU) | `+` |
| Zero or one | `\?` (GNU) | `?` |
| Repeat count | `\{2,4\}` | `{2,4}` |
| Grouping | `\( \)` | `( )` |
| Alternation (the pipe) | `\` followed by the pipe (GNU) | the plain pipe |
| Literal `+ ? ( ) { }` | Just type them | Escape with `\` |

## Sed examples using regex -E 
---

# sed Regex Examples

`-E` enables extended regex, so `+`, `?`, `()`, `{}` and `|` work without backslashes.

## Substitute

```bash
sed 's/cat/dog/' file           # first match on each line
sed 's/cat/dog/g' file          # all matches
sed 's/cat/dog/gI' file         # ignore case (GNU sed)
```

## Anchors and character classes

```bash
sed 's/^/> /' file                      # prefix every line
sed -E 's/[[:space:]]+$//' file         # strip trailing whitespace
sed -E 's/[0-9]+/N/g' file              # replace each number with N
sed -E 's/ {2,}/ /g' file               # collapse repeated spaces
```

## Delete and print lines

```bash
sed '/^$/d' file                # delete empty lines
sed '/^[[:space:]]*#/d' file    # delete comment lines
sed -n '/error/p' file          # print matching lines only
sed -n '/START/,/END/p' file    # print a range, inclusive
```

## Capture groups

```bash
echo "John Smith" | sed -E 's/(\w+) (\w+)/\2, \1/'       # Smith, John
echo "2026-12-17" | sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3.\2.\1/'   # 17.12.2026
echo "port=80" | sed -E 's/[0-9]+/[&]/'                  # port=[80]  (& = whole match)
```

## Editing files

```bash
sed -i.bak 's/localhost/127\.0\.0\.1/g' config    # edit in place, keep a backup
sed 's|/usr/local|/opt|g' file                    # other delimiter for paths
```

## Limitations

- `sed` doesn't support lookarounds or lazy quantifiers like `.*?`. Use a negated class such as `[^"]*`, or switch to `perl -pe`.
- `\w` is a GNU extension, so on macOS use `[[:alnum:]_]`.

Alternation in basic `grep`: the pipe must be escaped (`grep 'apple\|banana'`), while `grep -E 'apple|banana'` needs no escape. The `|` in these patterns is **not** the shell pipe; quoting the pattern keeps the shell from interpreting it.

> **Tip:** just use `-E` (or `-P` when you need lookarounds). It avoids a forest of backslashes.

### macOS (BSD) vs. Linux (GNU) Differences

- macOS `grep` has **no `-P`**. Use `grep -E`, or install GNU grep (`brew install grep`, which provides `ggrep`).
- macOS `sed` has no `\+`, `\?`, `\|` in basic mode; use `sed -E`. It also lacks `\b` (BSD uses `[[:<:]]` and `[[:>:]]`) and does not understand `\n` in the replacement text.
- With `sed -i`, macOS requires a suffix argument: `sed -i '' 's/a/b/' file` (or `sed -i.bak ...`). GNU `sed -i` takes an optional suffix attached to the flag.

---

## 8. Common Patterns

| Goal | Pattern | Notes |
| :--- | :--- | :--- |
| One or more digits | `\d+` or `[0-9]+` | |
| Optional sign and decimal | `-?\d+(\.\d+)?` | `-12`, `3.14`, `0.5` |
| Exactly 3 digits, 100-999 | `[1-9][0-9]{2}` | `\d{3}` also allows `000`-`099` |
| `foo` + digits | `foo\d+` | |
| IPv4 (simplified) | `\d{1,3}(\.\d{1,3}){3}` | Also matches `999.999.999.999`; checks shape, not validity |
| Email (simple) | `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$` | Not RFC compliant |
| `color` / `colour` | `colou?r` | |
| Line has a digit | `\d` | No `.*` needed; searching already finds it anywhere |
| Line has uppercase | `[A-Z]` | `[[:upper:]]` only in `grep`/`sed` |
| Word `Apple`, any case, at start | `^[Aa]pple` | |
| Leading whitespace | `^\s+` | Replace with nothing |
| Trailing whitespace | `[ \t]+$` | Replace with nothing |
| Blank lines | `^\s*$` | |
| Repeated word | `\b(\w+) \1\b` | |
| Text between quotes | `"([^"]*)"` | `$1` is the content |
| Numbers after `$` | `(?<=\$)\d+(\.\d{2})?` | Lookbehind |
| Line NOT containing `error` | `^(?!.*error).*$` | Negative lookahead |
| Date `YYYY-MM-DD` (shape) | `\d{4}-\d{2}-\d{2}` | Accepts `2026-99-99` |
| Hex colour | `#[0-9a-fA-F]{6}\b` | 6-digit form only |
| US ZIP code | `\d{5}(-\d{4})?` | |
| HTML tag | `<[^>]+>` | Only for quick edits; don't parse HTML with regex |
| Username (3-16 chars) | `^[a-z0-9_-]{3,16}$` | |
| UUID | `[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}` | Add `i` flag for uppercase |
| `//` line comment | `//.*$` | |
| Two or more spaces | `\s{2,}` or ` {2,}` | |
| Words of 5+ letters | `\b[a-zA-Z]{5,}\b` | |

### Patterns That Use Alternation

Written as you would type them (patterns containing the pipe are kept out of the table above so Markdown doesn't misread them):

```text
Kenyan mobile (simplified)     ^(\+254|0)[17]\d{8}$
Time HH:MM (24-hour)           ^([01]\d|2[0-3]):[0-5]\d$
Date YYYY-MM-DD (stricter)     \d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])
IPv4 (strict, each part 0-255) \b(?:(?:25[0-5]|2[0-4]\d|1?\d?\d)\.){3}(?:25[0-5]|2[0-4]\d|1?\d?\d)\b
Image file extension           \.(jpe?g|png|gif|webp)$
Lines with error or warning    \b(error|warning)\b
Strong-ish password            ^(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}$
```

> **Validation caveat:** a regex can check that something *looks* like an email, date, or IP. It can't tell you the address exists, the date is real (`2026-02-31`), or the phone number is in service. Validate in code, or send a confirmation message, when it matters.

---

## 9. Find & Replace Recipes (VS Code)

Turn on regex mode (`Alt+R`), then use these in the Find and Replace boxes.

| Goal | Find | Replace with |
| :--- | :--- | :--- |
| Swap first and last name | `(\w+) (\w+)` | `$2, $1` |
| Reformat date `YYYY-MM-DD` to `DD/MM/YYYY` | `(\d{4})-(\d{2})-(\d{2})` | `$3/$2/$1` |
| Delete trailing whitespace | `[ \t]+$` | *(empty)* |
| Delete blank lines | `^\s*\n` | *(empty)* |
| Collapse many blank lines into one | `\n{3,}` | `\n\n` |
| Add a prefix to every line | `^` | `- ` |
| Add a suffix to every line | `$` | `;` |
| Wrap each line in quotes | `^(.*)$` | `"$1"` |
| Wrap each word in quotes | `(\w+)` | `"$1"` |
| Capitalize the first letter of each word | `\b(\w)` | `\u$1` |
| Turn commas into new lines | `,\s*` | `\n` |
| Join a line to the next if it ends with a backslash | `\\\n` | *(empty)* |
| Remove HTML tags (quick and dirty) | `<[^>]+>` | *(empty)* |
| Change `function name(` into `const name = (` | `function (\w+)\(` | `const $1 = (` |
| Keep only the number in `Item: 42 units` | `.*?(\d+).*` | `$1` |
| Remove numbering like `1. ` at line starts | `^\d+\.\s+` | *(empty)* |
| Convert `snake_case` to `camelCase` (one step) | `_(\w)` | `\u$1` |
| Remove `//` comments to end of line | `\s*//.*$` | *(empty)* |

> **Safety habit:** step through a few matches with the **Replace** button (`Enter`) before using **Replace All**, and check the match count shown next to the Find box. If the count is surprising, your pattern is probably too broad.

---

## 10. `grep`

`grep` searches files (or standard input) and prints the lines that match.

```bash
grep 'pattern' file.txt              # basic regex
grep -E 'cat|dog' file.txt           # extended regex
grep -P '\d+(?=px)' file.txt         # Perl regex (GNU grep only)
grep -F 'a.b*c' file.txt             # fixed string: no regex at all
cat access.log | grep 'ERROR'        # works on piped input
```

### `grep` Options

| Option | Effect |
| :--- | :--- |
| `-i` | Case-insensitive |
| `-v` | Invert: show lines that do **not** match |
| `-E` | Extended regex (ERE): `+`, `?`, `{n,m}`, `\|`, `( )` work without backslashes |
| `-P` | Perl-compatible regex (lazy quantifiers, lookarounds, `\d`) |
| `-F` | Fixed strings: treat the pattern as plain text |
| `-w` | Match whole words only |
| `-x` | Match whole lines only |
| `-n` | Show line numbers (`--line-number`) |
| `-c` | Count the matching lines (`--count`) |
| `-l` | List only the names of files that contain a match: `grep -l "report" *` |
| `-L` | List files that do **not** contain a match |
| `-o` | Print only the matching part of the line: `grep -o '[0-9]\+' file` |
| `-r` / `-R` | Search directories recursively |
| `-h` / `-H` | Hide / always show the filename prefix |
| `-A n` / `-B n` / `-C n` | Show `n` lines of context After / Before / around each match |
| `-m n` | Stop after `n` matching lines |
| `-q` | Quiet: print nothing, just set the exit status (handy in scripts) |
| `-e pat` | Specify a pattern; use several times to OR them |
| `-f file` | Read patterns from a file, one per line |
| `--include='*.py'` / `--exclude-dir=.git` | Limit which files a recursive search looks at |
| `--color=auto` | Highlight matches |

### Examples

```bash
grep -rn 'TODO' src/                          # find TODOs with file and line number
grep -rn --include='*.py' 'import re' .       # only in Python files
grep -E '^[0-9]{3}-[0-9]{4}$' phones.txt      # lines that are exactly a phone number
grep -v '^#' config.conf                      # hide comment lines
grep -v '^\s*$' file.txt                      # hide blank lines
grep -c 'ERROR' app.log                       # how many lines contain ERROR
grep -oE '[[:alnum:]._%+-]+@[[:alnum:].-]+' emails.txt   # extract email-like strings
grep -oP '(?<=price: )\d+' data.txt           # numbers after "price: "
grep -B2 -A2 'Exception' app.log              # 2 lines of context around each match
grep -e 'error' -e 'fatal' app.log            # either pattern
grep -E -w 'cat|dog' notes.txt                # whole words only
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log     # IPv4-like addresses
grep -E '[0-9]{4}-[0-9]{2}-[0-9]{2}' app.log          # dates like 2026-12-17
grep -E '\b(ERROR|WARN)\b' app.log                    # log levels
grep -oE 'https?://[^ "]+' page.html                  # URLs
grep -P '^(?!.*error).*$' data.txt     # lines without "error"
grep -P '^(?=.*\d)(?=.*[A-Z])' data.txt    # has a digit and a capital
grep -oP 'phone: \K[\d-]+' data.txt    # print only what follows "phone: "
grep -oP '<.*?>' page.html             # lazy match: one tag at a time
grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' access.log #IPv4-like addresses
grep -E '[0-9]{4}-[0-9]{2}-[0-9]{2}' app.log          # dates like 2026-12-17
grep -E '\b(ERROR|WARN)\b' app.log                    # log levels
grep -oE 'https?://[^ "]+' page.html                  # URLs
```

### Exit Status

`grep` returns `0` if something matched, `1` if nothing matched, and `2` on error. That makes it usable in conditions:

```bash
if grep -q 'ERROR' app.log; then echo "problems found"; fi
```

---

## 11. `sed`

**sed** (Stream Editor) filters and transforms text, mostly with substitutions.

- `sed 's/old/new/g'` substitutes `old` with `new`. The `g` flag replaces every occurrence on each line; without it, only the first one is replaced.
- Other delimiters can replace `/`, which is handy for paths: `sed 's#/usr/bin#/opt/bin#'` or `s@...@...@`.
- `sed '/ERROR/Id'` deletes lines matching `ERROR`. The `I` flag (GNU `sed`) makes the match case-insensitive.
- `sed '/^$/d'` deletes empty lines (`^$` is the start immediately followed by the end of the line).

> **Careful:** `sed '/^/d'` deletes *every* line, since every line has a start.

### Structure of a `sed` Command

```text
sed [options] 'address command' file
```

| Part | Examples |
| :--- | :--- |
| **Options** | `-n` (don't auto-print), `-E` (extended regex), `-i` (edit in place), `-e` (add a script) |
| **Address** (which lines) | `3` (line 3), `2,5` (lines 2 to 5), `$` (last line), `/regex/` (matching lines), `/start/,/end/` (a block), `1~2` (every other line, GNU) |
| **Command** | `s` substitute, `d` delete, `p` print, `i` insert before, `a` append after, `c` change, `y` transliterate, `q` quit |

### `s` Command Details

```text
s/pattern/replacement/flags
```

| Flag | Effect |
| :--- | :--- |
| `g` | Replace all matches on the line |
| `p` | Print the line if a substitution was made (use with `-n`) |
| `I` or `i` | Case-insensitive (GNU) |
| `2` (a number) | Replace only the 2nd match on the line |
| `w file` | Write changed lines to a file |

In the **replacement**: `&` is the whole match, `\1`..`\9` are captured groups, and in GNU `sed` `\U`, `\L`, `\u`, `\l`, `\E` change case (`s/\w\+/\u&/g` capitalizes each word).

### Useful One-Liners

```bash
sed -n '5,10p' file.txt                       # print only lines 5 to 10
sed '1d' file.txt                             # delete the first line (e.g. a CSV header)
sed '$d' file.txt                             # delete the last line
sed '2,4d' file.txt                           # delete lines 2 to 4
sed '/^#/d' file.txt                          # delete comment lines
sed '/^\s*$/d' file.txt                       # delete blank or whitespace-only lines
sed 's/^[ \t]*//;s/[ \t]*$//' file.txt        # trim leading and trailing whitespace
sed -n '/START/,/END/p' file.txt              # print a block between two markers
sed '3i\Inserted line' file.txt               # insert a line before line 3 (GNU)
sed '/pattern/a\Text after' file.txt          # append after each matching line (GNU)
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3\/\2\/\1/g' dates.txt   # reorder a date
sed 's/,/\n/g' file.txt                       # one item per line (GNU; BSD needs a literal newline)
sed -e 's/foo/bar/' -e 's/baz/qux/' file.txt  # several edits in one run
sed -n '$=' file.txt                          # count lines (like wc -l)
sed 'y/abc/ABC/' file.txt                     # transliterate: a->A, b->B, c->C
```

### Editing Files in Place

```bash
sed -i.bak 's/old/new/g' file.txt    # edit file.txt and keep the original as file.txt.bak
sed -i 's/old/new/g' *.conf          # edit many files at once (no backup!)
```

> **Safety:** run the command **without `-i`** first and check the output. Using `-i.bak` keeps a backup copy you can restore.

### Worked Example (`sed`)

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

A made-up line to show the effect:

```text
input:   22014;Amina Otieno;0712345678;Nairobi;Starehe High;amina@example.com
output:  22014;Amina Otieno;amina@example.com
```

Group by group on that line:

| Group | Pattern | Captured |
| :--- | :--- | :--- |
| `\1` | `(^22[0-9][^;]*;)` | `22014;` |
| `\2` | `([^;]*;)` | `Amina Otieno;` |
| `\3` | `(.*;)` | `0712345678;Nairobi;Starehe High;` |
| `\4` | `([^;]*@[^;]*)$` | `amina@example.com` |

Lines that don't start with `22` or don't end in an email don't match, so with `-n` they are not printed.

---

## 12. `awk`

`awk` processes text line by line, splitting each line into fields (`$1`, `$2`, ...), and runs actions on lines that match a pattern. Its regex flavor is ERE (no `\d`, no lazy quantifiers, no lookarounds).

| Command | What it does |
| :--- | :--- |
| `awk '$1 == "error"'` | Prints lines whose first field is exactly `error` (`errors` doesn't match) |
| `awk '/error/ {print $2}'` | Prints the second field of lines containing `error` |
| `awk '{print $1}'` | Prints the first field of every line |

### Structure

```text
awk 'BEGIN { before } pattern { action } END { after }' file
```

- `BEGIN` runs once before any input is read; `END` runs once after the last line.
- If the pattern is missing, the action runs on every line; if the action is missing, matching lines are printed.

### Built-in Variables

| Variable | Meaning |
| :--- | :--- |
| `$0` | The whole line |
| `$1`, `$2`, ... | Fields 1, 2, ... |
| `$NF` | The last field |
| `NF` | Number of fields on this line |
| `NR` | Current line number (across all files) |
| `FS` / `-F` | Input field separator (default: whitespace) |
| `OFS` | Output field separator (default: a space) |

### Regex in `awk`

| Syntax | Meaning |
| :--- | :--- |
| `/regex/` | Lines matching `regex` |
| `$2 ~ /regex/` | Field 2 matches `regex` |
| `$2 !~ /regex/` | Field 2 does **not** match `regex` |
| `sub(/re/, "x")` | Replace the first match in `$0` |
| `gsub(/re/, "x")` | Replace all matches in `$0` |
| `match($0, /re/)` | Find a match; sets `RSTART` and `RLENGTH` |

### Examples

```bash
awk -F';' '{print $1, $2}' students.csv                 # fields 1 and 2 of a semicolon-separated file
awk -F';' '$1 ~ /^22/ {print $1 ";" $2 ";" $NF}' f.csv  # IDs starting with 22, show ID, name, last field
awk 'NR > 1' data.csv                                   # skip the header line
awk 'length($0) > 80' file.txt                          # lines longer than 80 characters
awk '$3 > 100 {print $1, $3}' sales.txt                 # numeric comparison
awk '{sum += $2} END {print sum}' sales.txt             # total of column 2
awk '{print NF}' file.txt                               # number of fields on each line
awk '!seen[$0]++' file.txt                              # remove duplicate lines, keeping order
awk '{gsub(/[ \t]+$/, ""); print}' file.txt             # strip trailing whitespace
awk '/START/,/END/' file.txt                            # print a block between two markers
```

#### Common Uses

- Extracting data from log files
- Validating formats (emails, dates)
- Search and replace in text files
- Summing, counting, and grouping columns of data

> **`sed` or `awk`?** Use `sed` for line-oriented substitutions and deletions. Use `awk` when you need to think in **columns/fields**, do arithmetic, or keep state across lines.

---

## 13. Other Tools That Speak Regex

| Tool | Example | Notes |
| :--- | :--- | :--- |
| `perl` | `perl -pe 's/(\d+)/<$1>/g' file` | Full PCRE on the command line; `-i` edits in place; `-n`/`-p` loop over lines |
| `rg` (ripgrep) | `rg 'TODO\b' src/` | Fast recursive search; respects `.gitignore`; uses the Rust regex engine (no lookarounds by default, but `-P` enables PCRE2) |
| `find` | `find . -regex '.*\.jpg$'` | `-regex` matches the **whole path**; add `-regextype posix-extended` to use ERE (so alternation and `+` work unescaped) |
| `vim` / `vi` | `:%s/\v(\w+) (\w+)/\2 \1/` | `\v` "very magic" makes Vim's regex act like ERE |
| `less` | `/pattern` | Searches use regex while paging |
| `tr` | `tr -d '\r'` | **Not** regex: translates or deletes single characters |
| `git grep` | `git grep -nE 'TODO[: ]'` | `grep` over tracked files only |
| Text editors | VS Code, Notepad++, Sublime, JetBrains IDEs | All have a regex toggle in Find/Replace |
| Online testers | regex101.com, regexr.com | Explain each token, show matches and groups live, and let you choose the flavor |

---



## 14. Escaping in Different Contexts

The same pattern can need different amounts of backslashes depending on where you type it.

| Context | To match a digit run `\d+` you write... | Why |
| :--- | :--- | :--- |
| VS Code Find box | `\d+` | You type the pattern directly |
| regex101 | `\d+` | Same |
| `grep -P` in a shell | `'\d+'` | Single quotes stop the shell touching the backslash |
| `sed -E` / `grep -E` | `'[0-9]+'` | `\d` isn't supported in POSIX ERE |
| Python | `r"\d+"` | Raw string avoids Python's own escape handling |
| JavaScript literal | `/\d+/` | Regex literal |
| JavaScript string | `"\\d+"` | The string layer eats one backslash |
| JSON string | `"\\d+"` | Same as above |
| Java string | `"\\d+"` | Same as above |

### Shell Quoting Reminder

```bash
grep '\.log$' list.txt          # single quotes: the shell leaves everything alone
grep "\.log$" list.txt          # double quotes: $ and \ may be interpreted by the shell
grep 'it'\''s' file.txt         # to include a single quote inside single quotes
grep "it's" file.txt            # ...or switch to double quotes for that pattern
```

---

## 15. Best Practices, Debugging, and Performance

### Writing Good Patterns

1. **Build incrementally.** Start with the simplest piece that matches, then add one token at a time and check the highlighted matches after each step.
2. **Be as specific as you reasonably can.** `\d{4}-\d{2}-\d{2}` beats `.*-.*-.*`.
3. **Prefer negated sets to `.*?`** when you know the terminator: `"[^"]*"`, `<[^>]+>`, `[^,]*`.
4. **Anchor patterns** (`^...$`) when you mean "the whole line/string", especially for validation. An unanchored `\d+` matches inside `abc123xyz`.
5. **Escape on purpose.** When in doubt, escape the character. An unnecessary backslash before punctuation is harmless.
6. **Use non-capturing groups** `(?:...)` when you don't need the capture, to keep numbering simple.
7. **Test edge cases:** empty input, very long input, text with no match, and text with several matches on one line.
8. **Comment complex patterns.** In flavors with the `x` flag, split a pattern across lines with comments:

```text
(?x)
^(\d{3})   # area code
[-.\s]?    # optional separator
(\d{4})$   # line number
```

### Know When Not to Use Regex

Regex is the wrong tool for deeply **nested or recursive structures**. Use a real parser for:

- **HTML/XML** (use an HTML parser or XPath/CSS selectors)
- **JSON** (use `jq` or a JSON library)
- **CSV with quoted fields containing commas or newlines** (use a CSV library or `csvkit`)
- **Programming-language source code** (use the language's parser)

Regex is still great for quick, one-off edits on those files in an editor.

### Performance and Catastrophic Backtracking

Backtracking engines can take exponential time on patterns with **nested quantifiers** that can match the same text in many ways:

```text
(a+)+$        on the text  aaaaaaaaaaaaaaaaaaaaaaaa!    <- can hang for a very long time
(\w+\s?)*$    similar problem on long lines of words
```

To keep patterns fast:

- Avoid nesting quantifiers over overlapping sets (`(a*)*`, `(a|aa)+`).
- Make alternatives mutually exclusive (`(?:cat|dog)`, not `(?:c.*|ca.*)`).
- Anchor the start of the pattern or give it a literal prefix to search for.
- Use possessive quantifiers or atomic groups where available.
- For untrusted input in production code, use an engine **without backtracking** (RE2, Go's `regexp`, Rust's `regex`) or set a timeout. A slow regex on user input is a security issue known as **ReDoS**.

### Debugging Checklist

1. Is **regex mode on** (the `.*` button in VS Code, `-E`/`-P` in `grep`)?
2. Is the **flavor** right? A pattern copied from a Python or regex101 example may use features your tool lacks.
3. Do you need to **escape** a metacharacter?
4. Is a quantifier **too greedy**?
5. Is the **case sensitivity** setting what you expect?
6. Are `^` / `$` anchoring the **line** or the **whole text** in this tool?
7. Do hidden characters (trailing spaces, tabs, `\r` from Windows line endings) break the match? Try `\s*` or `\r?$`.
8. Paste a sample into **regex101.com**, choose the matching flavor, and read the explanation panel.

---

## 16. Troubleshooting

| Symptom | Likely cause and fix |
| :--- | :--- |
| Pattern matches far too much | Greedy `.*`. Use `.*?` or a negated set like `[^"]*`. |
| `\d` doesn't match in `grep -E` or `sed -E` | POSIX ERE has no `\d`. Use `[0-9]` or `[[:digit:]]`, or switch to `grep -P`. |
| `grep 'a+'` finds a literal `a+` | In basic regex `+` is literal. Use `grep -E 'a+'` or `grep 'a\+'`. |
| Alternation with a plain pipe finds nothing in `grep` | In basic regex the pipe must be written with a backslash in front of it. Easier: use `grep -E`. |
| Works in regex101 but not in `grep`/`sed` | Flavor mismatch (lazy quantifiers, lookarounds, `\d`). Use `grep -P`, or rewrite for ERE. |
| `[[:digit:]]` fails in VS Code Find | POSIX classes aren't supported in the editor Find box. Use `\d` or `[0-9]`. |
| `$1` appears literally in the output | Regex mode is off in VS Code, or you're using `sed` (use `\1`). |
| Replacement result has `$` problems | In VS Code, `\$1` gives a literal `$1`. |
| `.` doesn't match across lines | `.` excludes newlines. Use `[\s\S]` or `\n` explicitly (or the `s` flag where available). |
| `^` / `$` don't behave as expected on multi-line text | Enable the multiline flag (`m`) in tools where it isn't the default. |
| Pattern matches nothing at all in a file with Windows line endings | `$` sits after a hidden `\r`. Use `\r?$` or convert the file (`dos2unix`). |
| Match returns an empty string | A pattern like `x*` can match zero characters. Use `x+`. |
| `sed: -e expression #1, char N: unterminated 's' command` | Delimiter clash. A `/` in your text needs escaping, or use `s#...#...#`. |
| `sed: -e expression #1, char N: unknown option to 's'` | Same cause: an unescaped delimiter inside the pattern or replacement. |
| `grep: Unmatched ( or \(` | You used `(` in basic mode. Use `-E`, or write `\(`. |
| `Invalid regular expression: Unterminated group` (VS Code) | A missing `)`, or a literal `(` that should be `\(`. |
| `sed -i` fails on macOS (`invalid command code`) | BSD `sed` needs a suffix: `sed -i '' 's/a/b/' file`. |
| `grep -P` says "invalid option" on macOS | BSD grep lacks `-P`. Use `-E`, or install GNU grep. |
| Search is extremely slow | Catastrophic backtracking from nested quantifiers. Simplify, anchor, or make alternatives exclusive. |
| Accented letters aren't matched by `\w` | `\w` is ASCII-only in many engines. Use `\p{L}` with the `u` flag, or `[[:alpha:]]` in a UTF-8 locale. |
| The shell mangles my pattern | Put patterns in **single quotes**. |

---

## 17. Quick Reference 

### Characters and Classes

| Pattern | Meaning |
| :--- | :--- |
| `.` | Any character except newline |
| `\d` `\D` | Digit / non-digit |
| `\w` `\W` | Word char / non-word char |
| `\s` `\S` | Whitespace / non-whitespace |
| `[abc]` `[^abc]` | Any of / none of |
| `[a-z]` | Range |
| `\t` `\n` `\r` | Tab / newline / carriage return |

### Quantifiers

| Pattern | Meaning |
| :--- | :--- |
| `*` `+` `?` | 0+, 1+, 0 or 1 |
| `{n}` `{n,}` `{n,m}` | Exactly n, at least n, n to m |
| `*?` `+?` `??` | Lazy versions |
| `*+` `++` `?+` | Possessive versions (PCRE/Java) |

### Anchors and Boundaries

| Pattern | Meaning |
| :--- | :--- |
| `^` `$` | Start / end of line |
| `\b` `\B` | Word boundary / non-boundary |
| `\<` `\>` | Start / end of word (GNU `grep`/`sed`) |
| `\A` `\z` | Start / end of string (PCRE) |

### Groups and Lookarounds

| Pattern | Meaning |
| :--- | :--- |
| `(...)` | Capture group |
| `(?:...)` | Non-capturing group |
| `(?<name>...)` | Named group |
| `\1` `\2` | Backreference (in the pattern) |
| `(?=...)` `(?!...)` | Lookahead: followed by / not followed by |
| `(?<=...)` `(?<!...)` | Lookbehind: preceded by / not preceded by |
| `\K` | Reset match start (PCRE) |

### Replacement Syntax

| Tool | Group reference | Whole match |
| :--- | :--- | :--- |
| VS Code, JavaScript | `$1` | `$&` |
| `sed` | `\1` | `&` |
| Python | `\1` | `\g<0>` |

---

## 18. Key Reminders

- In `sed`, groups in the replacement are `\1`, not `$1`.
- When the pattern contains `/`, either escape it (`\/`) or pick another delimiter: `s#/#-#g`.
- Quote patterns in **single quotes** so the shell doesn't interpret `$`, `*`, or `\`.
- In `grep -E`, replace `\d` with `[0-9]`.
- Test with `sed` **without** `-i` first—`-i` edits the file in place. Use `-i.bak` to keep a backup.
- Anchors and lookarounds match **positions**, not characters, so they never appear in the matched text.
- A quantifier applies only to the thing immediately before it; use `( )` to repeat a sequence.
- `.` is any character; escape it (`\.`) when you mean a literal dot.
- Prefer a negated set (`[^"]*`) over `.*?` when you know where the match should stop.
- Anchor validation patterns with `^` and `$`.
- Regex checks the **shape** of text, not whether it is meaningful or valid; don't use it to parse HTML, JSON, or nested structures.
- Check the **flavor** first when a pattern works in one place and not another.
- Preview matches (and keep an undo or backup) before **Replace All** or `sed -i`.