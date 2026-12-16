# SSH and SCP

## Key Concepts

- SSH (Secure Shell) allows someone to log into another computer and use its terminal , over an encrypted connection. The typing and its output are scrambled over transit, so no one in between can read them.
- SCP (Secure Copy) uses the same secure connection to copy files between computers. It's essentially `cp`, but across computers.

## Commands

- `scp -P` - to copy files over SSH (capital P for the port).
- `ssh -i` - to log in with a key
- `chmod 400` on private keys - permissions needed for private keys.

## Examples

- `scp -P 2220 bandit13@bandit.labs.overthewire.org:~/sshkey.private ./` - `scp` to copy over server, `-P 2220` to choose what port, `bandit13@bandit.labs.overthewire.org:~/sshkey.private` the USER@Host(the server):path of specific file to copy, `./` path to copy to.

- `ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org` - `ssh` to connect to a server, `-i sshkey.private` to use a private key file, `-p 2220` to indicate what port to connect to, `bandit14@bandit.labs.overthewire.org` the USER and host.

## What I Learned

## Fingerprints

- Every SSH server has its own unique ID called a host key. The fingerprint is a short summary of that ID. When I connect for the first time to a server, and my laptop ha never seen it before, so SSH shows a fingerprint and asks if i trust it, I have to answer yes or no. The fingerprint is stored in `~/.ssh/known_hosts` if I say yes. Next time, SSH checks it matches without asking.
- Saying no cancels the connection.
- If I already have the server's real fingerprint from a trusted source, like the website or a company's admin, I can paste it in and SSH will compare it for me.
- This matters because if I ever connect to a server I have saved before, and the fingerprint changes, SSH shows a big WARNING and refuses. That could mean someone is pretending to be the server.

## Public and Private keys

- A public key is stored on the server and is safe to share, because on its own it can't get anyone in. A private key stays on my computer and is never sent. When I log in, my private key creates proof that I have it, and the server checks that proof against the public key. If they match, I'm let in.
