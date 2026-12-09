# Practice Exercises

## 1. Basic Matching

```text
report.csv
report_final.docx
notes.txt
backup2024.csv
Error: disk full
error: timeout
ERROR 404
total 42
cat
concatenate
cats
colour
color
```

**Tasks**

1. Match every line that contains a digit.
   *Expected: `backup2024.csv`, `ERROR 404`, and `total 42`.*
2. Match only filenames ending in `.csv`.
3. Match `error` in any case at the start of a line.
4. Match the line `cat` but **not** `cats` or `concatenate`.
5. Match both `color` and `colour` with a single pattern.
6. Match lines that do **not** contain a digit.
   *Hint: `^[^0-9]*$`*

<details open>
<summary><strong>Answers</strong></summary>

1. `\d` or `[0-9]`
2. `\.csv$` or `^.*\.csv$`
3. `^(?i)error` or `^[Ee][Rr][Rr][Oo][Rr]`
4. `^cat$`
5. `colou?r` or `(colour|color)`
6. `^[^0-9]*$` or `^\D*$`

</details>

---

## 2. Student Data: Find and Filter

The sample has the columns `id;name;phone;county;school;email`. In VS Code, paste it into a new file and use `Ctrl+F` with RegEx mode on. Linux users can instead use the generated `.test.student.csv` (see [Section 5](#5-linux-track-command-line-exercises)).

```text
1001;Amber C Atieno;0783-099-155;43;122;acatieno@yahoo.com
1002;Amber C Chacha;0759-365-812;40;192;acchacha@hotmail.com
1003;Amber C Idris;0714-315-306;4;156;acidris@hotmail.com
1004;Amber C Kamau;0758-998-558;25;37;ackamau@hotmail.com
1005;Amber C Kimani;0761-216-729;41;171;ackimani@email.com
1006;Nate K Atieno;0733-120-448;13;88;nkatieno@gmail.com
1007;Nate K Wanyonyi;0735-475-145;13;91;nkwanyonyi@email.com
1008;Nate L Ouma;0750-970-228;32;64;nlouma@gmail.com
1009;Nate L Yegon;0732-462-241;13;12;nlyegon@yahoo.com
1010;Nate L Mwangi;0770-625-003;32;75;nlmwangi@email.com
```

**Find all students with:**

1. Last name `Atieno`.
2. A phone number that starts with `073`.
3. From Tharaka Nithi, i.e., county number `13`.
4. An email address that is either `@gmail.com` or `@email.com`.
5. A middle initial `K` **and** county `13`.

<details open>
<summary><strong>Answers</strong></summary>

1. `\bAtieno\b` or `Atieno;`
2. `;073\d-\d{3}-\d{3};`, `073[\d-]+;`, or `^[^;]+;[^;]+;073`
3. `^(?:[^;]*;){3}13;` or `\b13\b`
4. `@(gmail|email)\.com$`
5. `^\d+;[^;]+ K [^;]+;[^;]+;13;`

</details>

---

## 3. Student Data: Reformat with Search and Replace

You are given the following data set of `id;name;phone` (Kenyan numbers):

```text
2956;Yannis C Atieno;(0775)-705-148
2957;Yannis C Chacha;0731-485430
2958;Yannis C Idris;786-408-485
2959;Yannis C Kamau;0700-823-247
2960;Yannis C Kimani;0795-837-023
2961;Yannis C Kiptoo;0708-015-006
2962;Yannis C Maribe;0761-521-443
2963;Yannis C Maxx;768-888-849
2964;Yannis C Mulanga;0748-612-465
2965;Yannis C Mwangi;0770-625-003
2966;Yannis C Nuru;0790-688-390
2967;Yannis C Otieno;0753-265-203
2968;Yannis C Ouma;0750-970-228
2969;Yannis C Ratemo;759-288-679
2970;Yannis C Wambugu;0783-951-257
2971;Yannis C Wanyonyi;0735-475-145
2972;Yannis C Yegon;0762 468-241
2973;Yannis K Atieno;0736-294-453
2974;Yannis K Chacha;0739-784-769
2975;Yannis K Idris;0740-852-289
2976;Yannis K Kamau;0794-503-171
2977;Yannis K Kimani;0748 940 839
2978;Yannis K Kiptoo;0789-284-150
2979;Yannis K Maribe;254794-170-368
2980;Yannis K Maxx;0745-217-691
2981;Yannis K Mulanga;0786-575-910
2982;Yannis K Mwangi;0788-089-266
2983;Yannis K Nuru;0739766070
2984;Yannis K Otieno;0761-774407
2985;Yannis K Ouma;0726-099222
2986;Yannis K Ratemo;0709-392-062
2987;Yannis K Wambugu;0712-933-774
2988;Yannis K Wanyonyi;0765-117-481
2989;Yannis K Yegon;0757 902 454
2990;Yannis L Atieno;0701-614-267
2991;Yannis L Chacha;0743-716-344
```

Use VS Code (or Notepad++): copy the data into a new file and use **Find and Replace** (`Ctrl+H`) with RegEx mode on. Remember that groups in the replacement are written `$1`, `$2`, and so on in VS Code.

The phone numbers are not uniformly formatted. Reformat the data so that it follows this pattern:

```text
2956;Yannis C Atieno;+254775705148
2957;Yannis C Chacha;+254731485430
...
```

That is, add the prefix `+254` and remove characters such as `(`, `)`, `-`, or spaces.

Then give each student a **username** derived from their name. For example, `Yannis C Atieno` becomes `ycatieno`. The final data should look like this:

```text
2956;Yannis C Atieno;+254775705148;ycatieno
2957;Yannis C Chacha;+254731485430;ycchacha
...
2991;Yannis L Chacha;+254743716344;ylchacha
```

<details open>
<summary><strong>Answers</strong></summary>

1. **Stripping `(`, `)`, `-`, and spaces in the phone field**
   * **Find:** `[()\- ](?=[^;]*$)`
   * **Replace:** *(leave empty)*

2. **Adding the `+254` prefix**
   * **Find:** `;(?:0|254)?(\d{9})$`
   * **Replace:** `;+254$1`

3. **Username derived from student name**
   * **Find:** `^(\d+;(\w)\w* (\w)\w* (\w+);\+254\d{9})$`
   * **Replace:** `$1;\L$2$3$4`

</details>

---

## 4. Log Files: Our Own Data

Real log files are where RegEx earns its keep. Paste each sample into regex101 or a VS Code file with RegEx mode on.

### 4.1 Web Server Access Log

```text
203.0.113.5 - - [13/Oct/2026:09:01:12 +0000] "GET /.env HTTP/1.1" 404 153 "-" "curl/8.5"
203.0.113.5 - - [13/Oct/2026:09:01:13 +0000] "GET /xmlrpc.php HTTP/1.1" 404 153 "-" "curl/8.5"
198.51.100.9 - - [13/Oct/2026:09:03:00 +0000] "GET /index.html HTTP/1.1" 200 1204 "-" "Mozilla/5.0"
198.51.100.9 - - [13/Oct/2026:09:03:05 +0000] "GET /digital/news.html HTTP/1.1" 200 3380 "-" "Mozilla/5.0"
192.0.2.44 - - [13/Oct/2026:09:05:00 +0000] "POST /wp-login.php HTTP/1.1" 403 153 "-" "Mozilla/5.0"
198.51.100.20 - - [13/Oct/2026:09:06:30 +0000] "GET /about HTTP/1.1" 301 169 "-" "Mozilla/5.0"
198.51.100.20 - - [13/Oct/2026:09:06:31 +0000] "GET /about/ HTTP/1.1" 200 2210 "-" "Mozilla/5.0"
```

**Tasks**

1. Match only the IP address at the start of every line.
2. Match the lines whose status code is `403` or `404`.
3. Match the requests for a path that starts with `/.` (hidden files such as `/.env`).
4. Replace the last number of each IP address with `xxx` to anonymise the log (so `203.0.113.5` becomes `203.0.113.xxx`).
5. Match only the requested path (`/index.html`, `/about`, ...), without the method or `HTTP/1.1`.

<details open>
<summary><strong>Answers</strong></summary>

1. `^\d{1,3}(\.\d{1,3}){3}`, `^\S+`, `^[\d.]+`, or `^(\d+\.){3}\d+`
2. `\b40[34]\b` or `\b(403|404)\b`
3. `"[A-Z]+ /\.\S+` or `(?<="(?:GET|POST) )/\.\S+`
4. **Find:** `^(\d+\.\d+\.\d+\.)\d+`
   **Replace:** `$1xxx`
5. `(?<="(?:GET|POST) )\S+`

</details>

### 4.2 SSH Log

```text
Oct 13 09:10:01 app sshd[1201]: Invalid user admin from 203.0.113.5 port 51234
Oct 13 09:10:03 app sshd[1201]: Connection closed by invalid user admin 203.0.113.5 port 51234 [preauth]
Oct 13 09:11:40 app sshd[1210]: Accepted publickey for jdoe from 198.51.100.20 port 40022 ssh2: ED25519 SHA256:abc
Oct 13 09:12:02 app sshd[1215]: Invalid user oracle from 192.0.2.44 port 38812
Oct 13 09:12:44 app sudo:     jdoe : TTY=pts/0 ; PWD=/home/jdoe ; USER=root ; COMMAND=/usr/bin/apt update
```

**Tasks**

6. Match the usernames that were rejected (`admin`, `oracle`) and nothing else.
7. Replace each `Accepted publickey` line with just `USER IP`, for example `jdoe 198.51.100.20`.
8. Match the command that was run with `sudo`.

<details open>
<summary><strong>Answers</strong></summary>

6. `(?<=Invalid user )\w+`
7. **Find:** `.*Accepted publickey for (\w+) from ([0-9.]+).*`
   **Replace:** `$1 $2`
8. `(?<=COMMAND=).*`

</details>

---

## 5. Linux Track: Command-Line Exercises

### Exercises

1. Display only the ID, name, and phone number in international format, replacing the leading `0` with `+254` and removing the hyphens, e.g., `1021;Amber K Idris;+254777644293`.
2. Display only the email domain of every student (e.g., `email.com`), one per line, without the rest of the line.
3. Display the ID and the email address, in the order `EMAIL;ID`, of every student from county `22`.
4. Swap the order of the first and last name in the name field, so `Amber K Idris` becomes `Idris, Amber K`.
   *Hint: the name is the second field.*

<details open>
<summary><strong>Answers</strong></summary>

1. Display only the ID, name, and phone number in international format:

```bash
sed -E 's/^([^;]*;[^;]*;)0([^;]*).*/\1+254\2/; s/-//g' students.csv
```

- `^([^;]*;[^;]*;)` captures the ID and name (with their `;`) as group 1.
- `0([^;]*)` matches the leading zero and captures the rest of the phone as group 2.
- The trailing `.*` drops the remaining columns.
- `\1+254\2` rebuilds the line with the international prefix.
- `s/-//g` removes all hyphens.

Output: `1021;Amber K Idris;+254777644293`

2. Display only the email domain of every student, one per line:

```bash
sed -E 's/.*@([^;]*).*/\1/' students.csv
```

- `.*@` matches everything up to the `@`.
- `([^;]*)` captures the domain, stopping at the next `;` or the end of the line.
- The trailing `.*` swallows the rest of the line.
- `\1` replaces the whole line with the captured domain.

Output: `email.com`

3. Display the ID and the email address, in the order `EMAIL;ID`, of every student from county `22`:

```bash
sed -nE 's/^([^;]*);[^;]*;[^;]*;22;[^;]*;([^;]*)$/\2;\1/p' students.csv
```

- `-n` suppresses automatic printing; the `p` flag prints only lines where the substitution matched.
- `^([^;]*);` captures the ID (group 1); `[^;]*;[^;]*;` skips name and phone.
- `22;` matches county `22` in the 4th field (`[^;]*;` skips school in the 5th field).
- `([^;]*)$` captures the email in the 6th field (group 2).
- `\2;\1` outputs `EMAIL;ID`.

4. Swap the order of the first and last name in the name field, so `Amber K Idris` becomes `Idris, Amber K`:

```bash
sed -E 's/^([^;]*;)([^;]*) ([^ ;]+);/\1\3, \2;/' students.csv
```

- `^([^;]*;)` captures the ID and its `;` as group 1, leaving field 1 untouched.
- `([^;]*) ` captures everything in the name before the last space (`Amber K`) as group 2.
- `([^ ;]+);` captures the last word (`Idris`) as group 3, followed by the `;` that ends the name field.
- `\1\3, \2;` rebuilds the line as ID, then `Idris, Amber K`, then `;`. The rest of the line is unchanged.

Output: `1021;Idris, Amber K;...`

</details>