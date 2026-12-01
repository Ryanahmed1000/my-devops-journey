# linux basics

## Key Concepts

- Linux is an operating system and Ubuntu is a version of it.
- A command is an instruction given to a system.
- A flag changes how the instruction (command) is carried out. Flags can be identified with `-` in front which is for short letters/abbreviations and `--` in front for full words.

## Commands

`pwd` - Means `Print Working Directory`, which shows you the current directory you are working within.

`cd` - `Change directory` - Example: `cd ..` moves up one level in the path of the directory, therefore changing the current directory.

`ls` - Command that lists the contents of the current directory.

`-l` - A more comprehensive/detailed list including whether its a socket `s`, folder `d`, file `-` or link `l`, also including what the owner, group and everyone else are and their permissions.

`-a` - List all hidden files (including files that start with `.` and `..`.)

`-A` - List almost all files, do not ignore hidden files that start with `.` and `..`. Only ignore `.` and `..`.

`.` - Represents the current folder.

`..` - Represents moving one level up in the path of a folder.

`~` - Represents moving one level down in the path of a folder.

`|` - Send one command output into the next, example `ls -a | wc -l`

`Path` - an address of a file or folder that comes after a command: the folder names in order, with `/` between them. Example: `ls -l /var/run/docker.sock`

`Absolute path` - Starts at the very top of the system (called the root, `/`) and works from anywhere, whichever folder you are in.

`Relative path` - Terminal looks inside the folder you're already in. (Doesn't start with `/`)

`bin` - In Linux `bin` is short for binaries, which means programs you can run.

`Command` - Is an action.

`Flag` - Represented by `-` preceding a letter, changes the action of a command.

`Argument` - Is what the command in combination with a flag is tasked to do.

`->` - Is an arrow. that links multiple folder together.

## Examples

(code examples)

## What I Learned

(your own summary)
