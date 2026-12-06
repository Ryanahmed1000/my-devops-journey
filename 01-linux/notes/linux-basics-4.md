# Topic Name

## Key Concepts

- Point 1
- Point 2

## Commands

- `echo $SHELL` - Command that displays our default shell.

- `chsh` - The chsh command changes the user login shell. This determines the name of the user's initial login command.

- `chsh -s /bin/zsh` - When `chsh` is combined with the option `-s`, the flag directs the command to change the startup shell to whatever shell the path is listed as, in the argument. The shell must be listed within `/etc/shells` file and it doesn't require `sudo` due its permission settings containing `setuid`.

- `!!`- called history expansion - When using two `!!`, we are telling the terminal to use the most recently entered command.

## Examples

(code examples)

## What I Learned

(your own summary)