# File Permission

## Key Concepts

- File permissions allow you to read, write and execute file content.
- Read lets you view file content.
- Write lets you modify the files content.
- Execute allows you to run the file as a program.

- Permissions can be represented as string, but also as binary and octal numbers.

## Commands

First letter - File Type

- `-` - Represents a regular file.
- `d` - Represents a directory.
- `l` - Represents a link, a shortcut that contains the path to the real file or folder.
- `s` - Represents a socket, a connection between two programs.

Permissions

- `r` - Represents read.
- `w` - Represents write.
- `x` - Represents execute.

String Representation

- `---` No Permission
- `--x` Execute Permission
- `-w-` Write Permission
- `-wx` Write & Execute Permission
- `r--` Read Permission
- `r-x` Read & Execute Permission
- `rw-` Read & Write Permission
- `rwx` Read, Write & Execute Permission

Binary Representation

- `000` No Permission
- `001` Execute Permission
- `010` Write Permission
- `011` Write & Execute Permission
- `100` Read Permission
- `101` Read & Execute Permission
- `110` Read & Write Permission
- `111` Read, Write & Execute Permission

Octal Representation

- `0(0+0+0)` No Permission
- `1(0+0+1)` Execute Permission
- `2(0+2+0)` Write Permission
- `3(0+2+1)` Write & Execute Permission
- `4(4+0+0)` Read Permission
- `5(4+0+1)` Read & Execute Permission
- `6(4+2+0)` Read & Write Permission
- `7(4+2+1)` Read, Write & Execute Permission

## Examples

- -rw-rw----
- drwxrw----
- srwxrw-rw-

## What I Learned

(your own summary)
