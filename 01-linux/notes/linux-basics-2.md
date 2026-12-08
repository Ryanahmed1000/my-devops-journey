# Linux Basics 2

## Key Concepts

- Commands are textual instructions that tell and OS what to do. That can be entered in the terminal and are case sensitive. They have various options and arguments to modify their behavior and every command has instruction via a manual.
- Least Privilege rule, use the lowest level of access needed to make a change and only use `sudo` when it genuinely and necessarily needs it.

## Commands

`pwd` - `Print working directory` - Shows you the current directory you are in.

`cd` - `Change directory` - To navigate through linux files and directories.

`~` - Shortcut for the home folder.

`ls` - Lists the contents of your current directory.

`mkdir` - Makes a directory within the current directory.

`rmdir` - Removes a directory within the current directory. Only removes empty directories.

`rm` - To remove/delete.

`touch` - To create something such as a file.

`locate` - To locate a file.

`mv` - To move files.

`cat` - `Concatenate` - To combine file(s), read file input, combine output with input. Refuses with directories.

`cp` - To copy files from the current directory into a different directory.

`man` - The manual command, used with an argument, gives all the necessary information regarding a specific command. Example `man ls` gives all the information on `ls`.

`..` - To move one level up in a directory.

`sudo` - Runs a command as root, so anything is creates is owned by root..

`touch` -  Creates a empty file if it didn't previously exist within a directory, or it modifies the last time it was edited/touched.

`echo` - Prints exact text onto the terminal.

`>` - Send the output of any command, whatever it normally prints on screen into a file instead. This replaces the original body of text which the directed output.

`>>` - Send the output of any command, whatever it normally prints on screen into a file instead. This appends (adds at the end) the directed text to the original body of text.

`grep` - Used to search specific patterns/content within a file.

## Examples

`$ ls -a .`
$ command options arguments

`command` - is what you want the terminal to do.
`options` is how you want the terminal to preform the command. Can also be referred to as a `flag`.
`argument` is what you want the terminal to target that command on.

## What I Learned
