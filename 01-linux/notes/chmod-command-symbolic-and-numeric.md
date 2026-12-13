# Chmod Command: Symbolic and Numeric

## Key Concepts

- File permissions are either symbolic or numeric.
- Point 2

## Commands

- `chmod` - changes the mode of a file (regarding file permissions).

- `+` - Gives a permission.
- `-` - Removes a permission.

- `777` `751` `007` - The octal numerical format and each operator represents the file permissions to give to user, group and other. Octal overwrites all permissions.

- `chmod +` - adds permissions.
- `chmod -` - removes permissions.
- `chmod =` - replaces named permissions.
- `chmod (octal number)` - replaces all permissions for the specified permissions at once.

- `./`- runs a script that's in the directory you're in. `.` means current directory, `/` means inside.

- `#!` - `#!` means binbash, it tells Linux what program should run the file.

## Examples

- `chmod ug=rwx,o=r example.txt` - The `=` is used to group permissions together for user, group and others.

- `stat -c '%a %A' example.txt` - States the file permissions in octal and letters for example.txt. `stat` displays file or system status, `-c` changes to a specified format, `%a` is for octal format, `%A` is for letter format, and example.txt is the target argument.

- `./script.sh`- `./`runs a script that's in the folder you're in. `.` means current directory, `/` means inside.

- `#!/bin/bash` - Put inside on the first line of script files. `#!` means binbash, it tells Linux what program should run the file.

## What I Learned

- Octal is used when you know exactly what the file permissions should look like as a whole.

- `+` and `-` should be used when you want to add or remove permissions without changed other permission, often hen you don't know all the permissions attached.

- `=` is also used for symbolic and when to replace or overwrite all permissions with specified permissions.
