# Orphaned Files and Fixes

## Key Concepts

- Sometimes, users who are created have home directories and other such directories that could be left behind with no owner, if their home directories are not also deleted when the user is deleted.

## Commands

-

## Examples

(code examples)

## What I Learned

I made a new user using `sudo useradd newuser`. However, I forgot to use `m` to make the home directory.

I decided to `sudo su newuser` to check the users uid and gid, using `id newuser`. This gave back 1001 and 1002.

I then used `sudo getent passwd newuser` to get the users information, which was `newuser:x:1001:1002::/home/newuser:/bin/zsh`.

Here I confused myself as I initially thought the home directory existed and was created when creating newuser, because I could see the path. This was a mistake as `passwd` hold the path but that doesn't mean the directory exists.

I used `ls -ld /home/newuser` to check if the directory existed. The terminal outputted `Total 0`. This meant the folder existed but there was nothing visible inside.

I decided to check hidden files and used `ls -la /home/newuser`. This outputted:

total 20
drwxr-x--- 2 1002 newuser 4096 Dec  9 14:12 .
drwxr-xr-x 4 root root    4096 Dec  9 14:12 ..
-rw-r--r-- 1 1002 newuser  220 Dec  9 14:12 .bash_logout
-rw-r--r-- 1 1002 newuser 3771 Dec  9 14:12 .bashrc
-rw-r--r-- 1 1002 newuser  807 Dec  9 14:12 .profile

I realised, the home directory for newuser already existed before I created newuser today from Dec 9th and it was an orphaned directory currently existing to uid 1002. This was dangerous as when a user obtains uid it would gain access to the directory.

I then gave newuser ownership and its group ownership of the home directory using `sudo chown -R newuser:newuser /home/newuser`.

So in essence, 1002 was a uid left after a previous user was deleted without -r being used to recursively delete all the contents of the users directories, I created a newuser without home folder using -m, but when I checked the home folder path for newuser, it showed one existed, the catch was this was an previous user named newuser I had created but didn't not delete properly, so when I searched the uid attached was an old 1002 and not the actually current 1001, so now I changed ownership over to 1001, so when I use `ls -la` it shows the hidden files but with newuser instead of a uid.
