# Topic Name

## Key Concepts

- Point 1
- Point 2

## Commands

- `sudo adduser newuser` - Uses `sudo` powers to create a new user. Then give a password when requested.

- Multiple Ways To Check Users

- `id newuser` - prints the information of user or group specified.
- `getent passwd newuser` - Gets the entries in a specified library matching a key pattern if specified such as the name of the user.
- `cut -d: -f1 /etc/passwd` - `cut` takes a part of each line, `-d:` `-d` sets the delimiter, the characters that separate the fields and `:` is the delimiter here. `-f1` `-f` is requesting the field and `1` indicated the first so `-f1` is requesting the first field which is username.
- `man 5 passwd` or `cat /etc/passwd` to check what field number represents what.
-Example -

```
ryan : x : 1000 : 1000 :   : /home/ryan : /bin/zsh
 1     2    3      4     5      6           7
 ```

| Field | Example | Meaning |
| --- | --- | --- |
| 1 | ryan | Username |
| 2 | x | Password placeholder: real one found in /etc/shadow |
| 3 | 1000 | user ID (UID) |
| 4 | 1000 | main group ID (GID) |
| 5 | (empty) | comment or full name, :: means nothings there, but still counts as a field |
| 6 | /home/ryan | home folder |
| 7 | /bin/zsh | default shell |

- `sudo groupadd devops` - creates a new specified group.

- `cat /etc/group` or `grep devops /etc/group` - to check if the group was successfully created.

- `sudo usermod -aG devops newuser` - modifies a users account, `-aG` appends at the end of a users group, devops being the group argument, and newuser being the target argument.

- `su - newuser`- switches active user to the specified user. Requests password to authenticate.

- `id newuser` - to check what groups the specified user is attached to.

- `exit` to go back to original user.

- `sudo delgroup devops` - to delete a group from the system.

- `sudo userdel -r newuser` - to delete a user from the system and remove their home directory.

- `cat /etc/group` or `grep devops /etc/group` - to check if the group was successfully deleted.

- `id newuser` or `getent passwrd newuser` - to check if the user was successfully deleted.

## Examples

(code examples)

## What I Learned

(your own summary)
