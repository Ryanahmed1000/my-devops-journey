# Changing File/Directories Ownership for Users & Groups

## Key Concepts

- Files ownership can be changed using a command, however, directories require a specific flag.
- Point 2

## Commands

- `chown` - Means change user ownership.

- `chgrp` - Means change group ownership.

- `-R` - Means recursively when used with above commands.

## Examples

- `sudo chown newuser example.txt` - `sudo` required for admin power, `chown` changes user ownership, `newuser` is the variable and `example.txt` is the target argument.

- `sudo chgrp newuser example.txt` - `sudo` required for admin power, `chgrp` changes group ownership, `newuser` is the variable and `example.txt` is the target argument.

- `sudo chown newuser:newuser example.txt` - user and group separated by `:`, can be used to change user and group ownership together.

- `sudo chown newuser:admin2 -R my_directory` - Here the command is the same about however, `-R` is used so that the command works recursively within the directory to change the ownerships for everything within the directory as well.

## What I Learned

(your own summary)
