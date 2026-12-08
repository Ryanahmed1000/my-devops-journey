# Topic Name

## Key Concepts

- Three essential file management commands are `cp`, `mv` and `rm`.
- Point 2

## Commands

- `cp` - used to copy files and directories. This command followed by the argument of the file name that you want to copy, then followed by the argument of the new file you want to copy into, creates a copy of the existing file. To use with directories the command requires the option `-r` which represents recursive, which means it looks inside the folders within folders until there is nothing left.

- `mv` - moves or renames. If the destination is an existing folder, the item goes into it. Otherwise, the destination becomes the item's new name, in the same or a different folder..

## Examples

- `cp` - `cp multiline.txt multiline_copy.text` - creates a copy of multiline.txt into multiline_copy.txt, making two version exist.

- `mv` -
- New file name doesn't exist `mv multiline.txt multiline_copy.txt` - `mv` renames multiline.txt to the new name multiline_copy.txt.
- New file does already exists `mv` overwrites already existing file, wiping it and keeping the source file with the overwritten file name. Using option `-i` makes terminal give prompt before overwriting.
- Moving a file to a directory - `mv file.txt my_directory`, moves the file into the directory.
- Moving the file into a directory and renaming it - `mv file.txt my_directory/file_copy.txt`
- Moving directory into directory - `mv` source name into the target source name, using the name or a path if necessary.

- `rm` - removes files or directories. For directories the command requires the option `-r` to work recursively to remove everything within the parent directory. `rm file.txt` or `rm -r my_directory`.

- `mkdir` - Used to make directories. `-p` option is required to make parent directories.

- `rmdir` - Used to remove "empty" directories. Argument can be a path for an empty directory within its parent directories to be removed.

- `" "` - keeps spaces together, and allows swaps if there's anything to swap. If there isn't, it just keeps the spaces together.

- `' '` - keeps spaces together and allows no swaps.

- `\` - escape treats the next character as ordinary text, not as something special. This can be used for spaces when dealing with file or directory names with spaces, as space usually means split here, where as `\` tells the shell treat the space as ordinary text making it a part of the name `mkdir My\ files\ 2` = My files 2 or `cd my\ files\ 2`

## What I Learned

(your own summary)
