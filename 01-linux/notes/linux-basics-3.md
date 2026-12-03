# Linux Basics 3

## Key Concepts

- Linux commands are just instructions. When typing these commands we are communicating with the operating system using the `shell`. The shell interprets the commands I type, finds the matching program in the bin folders using PATH, and runs the program. The CPU then reads the binary and carries out the instructions.
- `Shells` - Most common is `BASH`, `Bourne- Again Shells`. Just like different languages, linux has different shells.
- Commands like ls, echo, cat, are small programmes, written in a programming language, compiled in a format called `Binaries` that the system can read.

## Commands

- `$` means "give me the value of this variable" (a name that follows it)
- `$BASH` - Bash is the variable name. `$BASH` brings forward (expands to) its value, which is /bin/bash.

## Examples

- Example - Combined with `echo`, `echo $BASH`, prints `/bin/bash`. Echo prints to terminal, `$` requests the value of the variable `BASH` that follows it.

## What I Learned

Commands are small programs written by developers as source code, which can be read by humans. However, system cpu's cannot read source code, only raw information known as machine code. Developers use a programme called a compiler to translate source code into binaries known as machine code. Essentially making complied versions of the programmes.

When a command is entered into a terminal, we use shell interpretation to communicate with the system. Shell is the systems from of language and there are different types of Shell's, for example BASH. Bash uses paths to find a programs in bin folders, that contain binary files that need to be read, in order for the programme to be executed.
