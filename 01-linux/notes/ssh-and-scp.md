# SSH and SCP

## Key Concepts

- SSH (Secure Shell) allows someone to log into another computer and use its terminal , over an encrypted connection. The typing and its output are scrambled over transit, so no one in between can read them.
- SCP (Secure Copy) uses the same secure connection to copy files between computers. Its essentially `cp`, but across computers.

## Commands

- `scp -P` - to copy files over SSH (capital P for the port).
- `ssh -1` - to log in with a key
- `chmod 400` on private keys - permissions needed for private keys.

## Examples

- `scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private ./` - `scp` to copy over server, `-P 2220` to choose what server to copy from, `bandit13@bandit.labs.overthewire.org:~/sshkey.private` the USER@Host:path of specific file to copy, `./` path to copy to.

- `ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org` - `ssh` to connect to a server, `-i sshkey.private` to use a private key file, `-p 2220` to indicate what port to connect to, `bandit14@bandit.labs.overthewire.org` the USER and host.

## What I Learned

(your own summary)
