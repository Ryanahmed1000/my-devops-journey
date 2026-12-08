# Topic Name

## Key Concepts

- When using `sudo` to change shells, it provides the power to change any users shell/log in shell.
- Point 2

## Commands

- `echo $SHELL` - Command that displays our default shell.

- `chsh` - The chsh command changes the user login shell. This determines the name of the user's initial login command.

- `chsh -s /bin/zsh` - When `chsh` is combined with the option `-s`, the flag directs the command to change the startup shell to whatever shell the path is listed as, in the argument. The shell must be listed within `/etc/shells` file and it doesn't require `sudo` due its permission settings containing `setuid`.

- `!!`- called history expansion - When using two `!!`, we are telling the terminal to use the most recently entered command.

- `sudo chsh -s $(which zsh) $(whoami)` - This is another command that enables changing the shell.
- Command `sudo` provides admin control.
- `chsh -s` changes log in shell,
- `$(which zsh)` and `$ (whoami)` - `$()` swaps the command output with its value. Ultimately, the command changes the shell, to the chosen shell for the current working user.
- `which` - finds the location of a command.

## Examples

(code examples)

## What I Learned

(your own summary)
