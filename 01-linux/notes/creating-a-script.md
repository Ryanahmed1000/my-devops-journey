# Creating a Script

## Key Concepts

- A variable can hold the name or path of a program, and when bash expands it in the command position, the first word, that program runs.
- If something is given as a value to a variable, that value can then be recognised as a program for a script to be used in.
- A script is a text file full of commands that run one after another, as if you'd typed each one yourself.

## Commands

- `vim greet.sh` - vim can be used to edit text in a script and `.sh` is used to identify script files.

In the script file -

- `#!/bin/bash` - shebang path placed in the first line of a text file. Linux reads this line and tells bash to read the rest of the file.

- `#` and `spaces` are ignored by bash for comments to be written ro humans and spaces to be used to make the script readable.

- `# A simple script to greet users` - An example of a comment that could be written before the command follows.

- `echo "Hello, $USER! Welcome to $HOSTNAME."` - The command for the script to be run. A script reads commands in order from top to bottom.

- `wq!` - save and quit the script file.

- `chmod +x` - gives a text file the exactable permission.

- `./greet.sh` - `./` to run the program.

- Now greet.sh is recognised as a program.

## Examples

(code examples)

## What I Learned

(your own summary)
