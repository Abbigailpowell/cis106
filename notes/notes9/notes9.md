# Notes 9 - Text Files 2

## 1. GREP

### Definition
`grep` is used to search text in a given file(s). Grep works line by line.

### Usage / Formula

`grep` + `option` + `search criteria` + `file(s)`

### Examples
* Search any line that contains the word "World" in a given file.

    * `grep` + `'World'` + `~/Documents/hello.txt`

* Display how many lines contain the matched string.
    * `grep` + `-c` + `'World'` + `~/Documents/Books/hello.txt`

## 2. AWK

### Definition
`awk` is a scripting language used for processing and displaying text.

### Usage / Formula
`awk` + `option` + `{awk command}` + `file` + `file to save (optional)`

### Examples
* Print the first column of every line of a file.

    * `awk` + `'{print $1}'` + `~/Documents/World/hello.csv`

* Print the last field of the /etc/passwd file.

    * `awk` + `-F:` + `'{print $NF}'` + `/etc/passwd`

## 3. SED

### Definition
`sed` is a stream editor that performs operations on files and standard output.

### Usage / Formula
`sed` + `options` + `sed script` + `file`

### Examples
* Replacing only the fourth occurrence per line in a file.

    * `sed` + `'s/false/true/4'` + `joke.json`

* Replacing string on a specific line number.

    * `sed` + `'3 s/false/true/'` + `joke.json`


## 4. Pipe ( | )

### Definition
The pipe (`|`) is used to send the output of one command directly into another command. This allows commands to work together without creating a separate file. `command1` `|` `command2`

### Examples

* Use grep to look for a string in a particular man page.

    * `man` + `ls` + `|` `grep` + `"Human-readable"`

* Display only the options of the of any command from its man page.

    * `man` + `ls` + `|` + `grep` + `"^[[:space:]]*[[:punct:]]"`

* Display only the 2nd line in a file

    * `head` + `-2` + `file.lst` + `|` + `tail` + `-1`

## 5. Output Redirection ( > )

### Definition
The greater-than symbol (`>`) redirects the output of a command into a file. ` command > filename`

### Examples

* Save the current date to the file.

    * `date` + `>` + `date.txt`

* Save command output including errors.

    * `ls` + `/nonexistent` + `>` + `output.txt` + `2>&1` 

* Save a directory listing.

    * `ls` + `-l` + `>` + `files.txt`

## 6. Append Output ( >> )

### Definition
The double greater-than symbol (`>>`) is used to append output to an existing file. It adds new information to the bottom of the file without deleting the previous contents. `command >> filename`

### Examples

* Add a message to the bottom of the text file.

    * `echo "Second line" >> report.txt`

* Adds the directory listing to the end of files

    * `ls -la >> report.txt`

* Adds the Honda search results to the bottom of a file.

    * `grep "Honda" cars.csv >> report.txt`
