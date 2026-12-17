# CIS-106 Final Exam Study Guide

> **Topics:** Linux commands, filesystem navigation, text processing, wildcards, redirection, Git/GitHub, Markdown, and shell scripting.
>
> Use this as a quick-reference study sheet. **Follow the exam's command restrictions for each question.** Some practice-test questions prohibit commands that are otherwise covered in this guide.

---

## 1. Basic Linux Commands

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Display the current directory | `pwd` |
| `ls` | List files and directories | `ls` |
| `ls -l` | List files with details | `ls -l` |
| `ls -a` | Show hidden files | `ls -a` |
| `cd folder` | Enter a directory | `cd Documents` |
| `cd ..` | Go up one directory | `cd ..` |
| `cd ~` | Go to the home directory | `cd ~` |
| `cd /` | Go to the root directory | `cd /` |
| `mkdir folder` | Create a directory | `mkdir homework` |
| `touch file.txt` | Create an empty file | `touch notes.md` |
| `cat file.txt` | Display file contents | `cat notes.md` |
| `cp file1 file2` | Copy a file | `cp notes.md copy.md` |
| `mv file1 file2` | Move or rename a file | `mv old.txt new.txt` |
| `tree` | Display a directory tree | `tree` |
| `realpath file` | Display an absolute path | `realpath notes.md` |
| `man command` | Open a command's manual | `man ls` |

### Examples

```bash
pwd
ls
ls -la
cd Documents
cd ..
mkdir homework
touch notes.md
cat notes.md
cp notes.md notes-copy.md
mv notes-copy.md backup.md
tree
realpath notes.md
```

---

## 2. Linux Filesystem

| Directory | Purpose |
|---|---|
| `/` | Root directory |
| `/home` | Users' home directories |
| `/root` | Root user's home directory |
| `/etc` | System configuration files |
| `/var` | Variable data, including logs |
| `/tmp` | Temporary files |
| `/usr` | User programs and resources |
| `/bin` | Essential commands |
| `/dev` | Device files |
| `/var/www` | Common web-server content directory |

### Absolute and Relative Paths

**Absolute path:** Starts at the root directory `/` and gives the full location.

```bash
cd /home/student/Documents
```

**Relative path:** Starts from the current directory.

```bash
cd Documents
cd ..
cd ../Downloads
```

### Path Symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `~` | Home directory |
| `.` | Current directory |
| `..` | Parent directory |
| `-` | Previous directory when used with `cd -` |

**When to use each:**
- Use an **absolute path** when you need to specify the full location.
- Use a **relative path** when navigating from your current location.

### Navigation Example

```bash
pwd
ls
cd Documents
pwd
cd ..
tree
```

---

## 3. File Management

### Copy Files: `cp`

```bash
cp file.txt copy.txt
cp file.txt Documents/
cp *.txt Documents/
```

### Move or Rename Files: `mv`

```bash
mv file.txt Documents/
mv old.txt new.txt
mv *.jpg Images/
```

### Create Directories: `mkdir`

```bash
mkdir homework
mkdir -p school/classes
mkdir {images,documents,scripts}
mkdir -p website/{css,js,images}
```

- `-p` creates parent directories when needed.
- Brace expansion `{}` creates multiple directory names in one command.

### Wildcards

| Wildcard | Meaning | Example |
|---|---|---|
| `*` | Matches zero or more characters | `*.txt` |
| `?` | Matches exactly one character | `file?.txt` |
| `[abc]` | Matches one character from the set | `file[123].txt` |

**Examples:**

```bash
ls *.jpg
ls file?.txt
cp *.png Images/
mv *.html website/
```

### Brace Expansion

Create several directories with one command:

```bash
mkdir {images,css,js}
```

Create subdirectories inside a parent directory:

```bash
mkdir -p website/{images,css,js}
```

Create nested directories:

```bash
mkdir -p website/{assets/{images,icons},css,js}
```

**Example directory structure:**

```text
website/
├── assets/
│   ├── images/
│   └── icons/
├── css/
└── js/
```

---

## 4. Text Processing Commands

| Command | Purpose |
|---|---|
| `cat` | Display file contents |
| `tac` | Display lines in reverse order |
| `head` | Display the beginning of a file |
| `tail` | Display the end of a file |
| `cut` | Extract fields or characters |
| `sort` | Sort lines |
| `wc` | Count lines, words, or bytes |
| `grep` | Search for matching text |
| `awk` | Process text by fields and patterns |
| `paste` | Combine corresponding lines from files |
| `tr` | Translate or delete characters |

### `cat` — Display File Contents

```bash
cat file.txt
cat file1.txt file2.txt
```

Displays file contents.

### `tac` — Reverse Line Order

```bash
tac file.txt
```

Displays the lines in reverse order.

### `head` — Display the Beginning of a File

```bash
head file.txt
head -n 5 file.txt
```

- Displays the first **10 lines** by default.
- `-n 5` displays the first **5 lines**.

### `tail` — Display the End of a File

```bash
tail file.txt
tail -n 5 file.txt
```

- Displays the last **10 lines** by default.
- `-n 5` displays the last **5 lines**.

### `cut` — Extract Fields or Characters

```bash
cut -d ' ' -f 3 file.txt
cut -d ',' -f 1 file.csv
cut -c 1-5 file.txt
```

- `-d` specifies the delimiter.
- `-f` selects a field.
- `-c` selects character positions.

**Example file line:**

```text
Edward /admin SUCCESS
```

**Command:**

```bash
cut -d ' ' -f 1 file.txt
```

**Output:**

```text
Edward
```

> **Note:** `cut -d ' '` treats each individual space as a delimiter. Files with repeated spaces may need a different approach, depending on the commands allowed in the question.

### `sort` — Sort Lines

```bash
sort file.txt
sort -r file.txt
sort -n numbers.txt
sort -k 3 file.txt
```

- `-r` sorts in reverse order.
- `-n` sorts numerically.
- `-k` selects a sort key or field.

Save sorted output:

```bash
sort file.txt > sorted.txt
```

### `wc` — Count Lines, Words, or Bytes

```bash
wc file.txt
wc -l file.txt
wc -w file.txt
wc -c file.txt
```

- `-l` counts lines.
- `-w` counts words.
- `-c` counts bytes.

### `grep` — Search for Matching Text

```bash
grep "hello" file.txt
grep -i "hello" file.txt
grep -n "hello" file.txt
grep -r "hello" .
```

- `-i` ignores uppercase/lowercase differences.
- `-n` displays line numbers.
- `-r` searches recursively.

### `awk` — Process Text by Fields

```bash
awk '{print $1}' file.txt
awk '{print $2}' file.txt
awk '{print $1, $3}' file.txt
awk -F ',' '{print $1}' file.csv
```

- `$1` is the first field.
- `$2` is the second field.
- `$3` is the third field.
- `-F` specifies the field separator.

### `paste` — Combine Corresponding Lines

```bash
paste file1.txt file2.txt
paste -d ',' file1.txt file2.txt
```

Combines corresponding lines from files. `-d` sets the delimiter.

### `tr` — Translate or Delete Characters

```bash
cat file.txt | tr 'a-z' 'A-Z'
cat file.txt | tr ' ' ','
cat file.txt | tr -d '0-9'
```

- Translates characters.
- `-d` deletes selected characters.

---

## 5. Redirection and Pipes

| Symbol | Purpose |
|---|---|
| `>` | Redirect output to a file; overwrites existing contents |
| `>>` | Append output to the end of a file |
| `\|` | Send one command's output to another command |

### Overwrite a File: `>`

```bash
ls > files.txt
```

Saves the output in `files.txt`. **Existing contents are overwritten.**

### Append to a File: `>>`

```bash
ls >> files.txt
```

Adds output to the end of the file without removing existing contents.

### Pipes: `|`

```bash
ls | sort
cat file.txt | grep "hello"
cat file.txt | wc -l
```

A pipe sends the output of the command on the left to the command on the right.

### `echo`

```bash
echo "Hello World"
echo "Hello" > file.txt
echo "Another line" >> file.txt
```

- `>` creates or overwrites the file.
- `>>` appends to the file.

---

## 6. Manual Pages: `man`

Opens the manual for a command.

```bash
man ls
man grep
man mkdir
```

### Keys Used in a Manual Page

| Key | Action |
|---|---|
| `Space` | Next page |
| `b` | Previous page |
| `/word` | Search for a word |
| `n` | Next match |
| `N` | Previous match |
| `q` | Quit |

**Example:**

```bash
man ls
```

Then type `/directory` and press Enter to search for that word.

---

## 7. Compressing and Extracting ZIP Files

### Create a ZIP Archive of a Directory

```bash
zip -r archive.zip folder/
```

- `zip` creates the ZIP file.
- `-r` includes files and subdirectories recursively.

### Extract an Archive

```bash
unzip archive.zip
```

### List the Contents of an Archive

```bash
unzip -l archive.zip
```

---

## 8. Git and GitHub

### Clone a Repository

```bash
git clone https://github.com/username/repository.git
```

Downloads a repository to your computer.

### Enter the Repository

```bash
cd repository
```

### Check Status

```bash
git status
```

Shows changed and untracked files.

### Add Files

```bash
git add file.md
git add .
```

Stages files for a commit.

### Commit Changes

```bash
git commit -m "Added notes"
```

Records staged changes.

### Push Changes

```bash
git push
```

Uploads committed changes to GitHub.

### Pull Changes

```bash
git pull
```

Downloads and integrates changes from the remote repository.

### Remember the Usual Sequence

```bash
git add .
git commit -m "message"
git push
```

> **Exam reminder:** The practice-test instructions say **not to push the practice test to GitHub**. They specify that the only Git command needed for that practice is `git clone`.

---

## 9. Markdown Formatting

### Headings

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
```

### Bold and Italic

```markdown
**Bold text**
*Italic text*
***Bold and italic***
```

### Bullet List

```markdown
- First item
- Second item
- Third item
```

### Numbered List

```markdown
1. First
2. Second
3. Third
```

### Links

```markdown
[Google](https://www.google.com)
```

### Images

```markdown
![Description](images/photo.jpg)
```

### Tables

```markdown
| Name | Age |
|---|---|
| John | 20 |
| Mary | 22 |
```

### Inline Code

Use `pwd` to show your current location.

### Code Block

````markdown
```bash
pwd
ls
cd ..
```
````

### Horizontal Line

```markdown
---
```

### Convert Markdown to PDF

If Pandoc is installed:

```bash
pandoc notes.md -o notes.pdf
```

Check that the PDF was created:

```bash
ls
```

---

## 10. Shell Scripting

### Create a Script

```bash
touch script.sh
```

Write the script in your editor:

```bash
#!/bin/bash

echo "Hello World"
```

### Make the Script Executable

```bash
chmod +x script.sh
```

### Run the Script

```bash
./script.sh
```

### Variables

```bash
name="John"
age=20

echo $name
echo $age
```

> **Important:** Do not put spaces around `=` when assigning a variable.

### Environment Variables

| Variable | Meaning |
|---|---|
| `$HOME` | Home directory |
| `$USER` | Current username |
| `$PWD` | Current working directory |
| `$OLDPWD` | Previous working directory |

**Example:**

```bash
echo "Home: $HOME"
echo "User: $USER"
echo "Current: $PWD"
echo "Previous: $OLDPWD"
```

### Echo with New Lines and Tabs

```bash
echo -e "Hello\nWorld"
echo -e "Name:\tJohn"
```

- `\n` creates a new line.
- `\t` creates a tab.
- `-e` enables interpretation of escape characters in many Bash environments.

### Shell Script Example 1: Environment Variables

```bash
#!/bin/bash

echo -e "USER INFORMATION\n"

echo -e "Username:\t$USER"
echo -e "Home:\t\t$HOME"
echo -e "Current:\t$PWD"

cd /

echo -e "Previous:\t$OLDPWD"
echo -e "New location:\t$PWD"
```

### Shell Script Example 2: Drawing a Box

```bash
#!/bin/bash

echo "┌──────────────┐"
echo "│  HELLO       │"
echo "│  CIS-106     │"
echo "└──────────────┘"
```

---

## 11. Important Exam Tasks

### Task A: Create an Exam Directory and Markdown File

```bash
cd ~
mkdir practice-final
cd practice-final
touch first-name_last-name-practice-test.md
```

Take a screenshot of the terminal commands if the exam instructions require it.

### Task B: Clone a Repository

```bash
git clone https://codeberg.org/doable99/practice_test_files.git
```

Enter the cloned directory:

```bash
cd practice_test_files
```

### Task C: Inspect and Organize a Website

Inspect the files:

```bash
cat index.html
cat styles.css
cat script.js
```

Look for file paths in the HTML, such as:

```html
<link href="css/styles.css">
<script src="js/script.js"></script>
<img src="images/photo.jpg">
```

Create directories when the task requires them:

```bash
mkdir -p website/{css,js,images}
```

Move files using wildcards when required:

```bash
mv *.css css/
mv *.js js/
mv *.jpg images/
```

Check the directory structure:

```bash
tree
```

> **Important:** Run the move commands from the directory containing the files, and make sure the destination directories match the paths referenced in `index.html`. Do not assume the example directory names are correct for every exam task.

### Task D: Analyze a Log File

**Example `access.log`:**

```text
2025-01-27 14:32:11 Edward /admin SUCCESS
2025-01-27 14:33:11 Kei /dashboard SUCCESS
```

| Task | Command |
|---|---|
| Count lines | `wc -l access.log` |
| First event | `head -n 1 access.log` |
| Last event | `tail -n 1 access.log` |
| First 15 events | `head -n 15 access.log` |
| Last 15 events | `tail -n 15 access.log` |
| Reverse line order | `tac access.log` |
| Extract usernames (if fields are separated by single spaces) | `cut -d ' ' -f 3 access.log` |
| Sort lines alphabetically | `sort access.log` |
| Sort by username field | `sort -k 3 access.log` |

> **Practice-test restriction:** For the Lab 8 log challenge, use only `cat`, `tac`, `head`, `tail`, `cut`, `sort`, and `wc`. **Do not use `>`, `|`, `grep`, or `awk`** for that question.

The practice test also asks you to save sorted output in two files and format username/endpoint output. Follow the exact field layout in the supplied log file and the instructor's command restrictions.

### Task E: System Information

| Information | Command |
|---|---|
| Memory | `free -h` |
| Kernel name | `uname -s` |
| Kernel release | `uname -r` |
| Kernel version | `uname -v` |
| All kernel/system information | `uname -a` |
| Operating system details | `cat /etc/os-release` |
| Uptime | `uptime` |
| Logged-in users | `who` |
| Current username | `whoami` |
| Hostname | `hostname` |
| IP address | `hostname -I` |

### Task F: Multiple Terminals

- Open another terminal without closing the first.
- Each terminal can have a different current directory.
- Use `pwd` to check the location in each terminal.
- Changing directories in one terminal does not automatically change the directory in another terminal.

---

## 12. Quick Command Reference

| If the question asks you to... | Command to consider |
|---|---|
| Show current location | `pwd` |
| List files | `ls` |
| Create a folder | `mkdir` |
| Create an empty file | `touch` |
| Read a file | `cat` |
| Copy a file | `cp` |
| Move or rename a file | `mv` |
| Show a directory map | `tree` |
| Find an absolute location | `realpath` |
| Show first lines | `head` |
| Show last lines | `tail` |
| Reverse line order | `tac` |
| Extract columns | `cut` |
| Sort lines | `sort` |
| Count lines | `wc -l` |
| Search text | `grep` |
| Process fields | `awk` |
| Combine files line by line | `paste` |
| Translate/delete characters | `tr` |
| Save command output | `>` |
| Append command output | `>>` |
| Pass output to another command | `\|` |
| Read a command manual | `man` |
| Clone a repository | `git clone` |
| Compress a directory | `zip -r` |

---

## 13. Important Reminders

- `>` overwrites a file.
- `>>` appends to a file.
- `|` sends output to another command.
- `*` matches zero or more characters.
- `?` matches one character.
- `{}` creates multiple names through brace expansion.
- `..` means parent directory.
- `.` means current directory.
- `/` means root directory.
- `$HOME` means home directory.
- `$PWD` means current directory.
- `$OLDPWD` means previous directory.
- `-r` commonly means recursive.
- `-n` commonly specifies a number of lines.
- `-i` in `grep` ignores case.