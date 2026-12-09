# Root and Sudo Commands

## Key Concepts

- `sudo` is a prefix command where when used, everything that comes after is arguments. This command enables admin authority.
- Root is also called superuser, in Linux, it has the highest level of authority enabling unrestricted access and powers to run commands.

## Commands

- `sudo su` - starts a new shell running as root, therefore no `sudo` is needed each time, `exit` needs to be typed to leave `root`. Prompt starts with `root@` and ends with `#`.

- `sudo /var/log/auth.log` records every sudo use.
- `sudo grep COMMAND /var/log/auth.log` shows the commands entered using sudo, and who entered them.

## Examples

(code examples)

## What I Learned

Using `sudo` command or running the shell as `root` is very dangerous and much be used with care.

For example, `rm -rf /` is a dangerous example of how you can accidentally delete your whole Linux system breaking it.
