# Environment Variables

## Key Concepts

- In Linux environment variables play a crucial role in defining the environment in which processes run. A program's behavior depends on the environment variables it starts with.
- Shell passes environment variables down to every program it stars.
- Shell variables are withheld from programs.

## Commands

- `printenv` - Prints all available variables and their value.

- `export` - Is what turns one into the other. Only temporary in the current terminal. Example, `name=Ryan` a plain shell variable: only this shell knows it. `export name=Ryan` an environment variable: passed to programs this shell starts

- To make one permanent, you'd put it in ~/.zshrc or ~/.bashrc.

- `export PATH=$PATH:/home/ryan` - Existing variables can be modified using export command, followed by the variable name equals to $ prefixing the word and then `:` being used to add something.

## Examples

- `$HOME` - Gives path of home directory.
- `$USER` - Gives the username of the currently logged-in user.
- `$UID` - Gives user ID of current user.
- `$PWD` - Gives the path of present working directory.
- `$HOSTNAME` - Gives name of host.
- `$LANG` - Gives the default system language.
- `$PATH` - Gives search path for commands.
- `$EDITOR` - Gives default file editor.

## What I Learned

(your own summary)
