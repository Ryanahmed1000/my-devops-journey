# Topic Name

## Key Concepts

- Point 1
- Point 2

## Commands

- `curl -v "GitHub Link"` - My terminal sends a a Client Hello, Server either replies Hello, or nothing is responded.

- `WSL --shutdwon` - Must be entered in Powershell, turns off the WSL virtual machine.

## Examples

(code examples)

## What I Learned

There has been a persistent issue that I have been facing with WSL. I noticed when I put my laptop to sleep and I do not shutdown the terminal or VSCode, when I log back in at a later point, there is a network issue where I don't seem to receive any responses from GitHub.

When I commit my changes, I am able to save them locally but when I try to push them to my git repo, there is a long sync, followed by a fatal error message.

 I then type `curl -v "GitHub Link"` in my terminal to send a Client Hello, and if the network is broken, the server never replies. Thats how I confirm the network issue.

 In order to fix this WSL issue, I open Powershell, and enter `WSL --shutdown`. This command line turns off the WSL virtual machine in windows and when I reboot it, a new network connections is established. 

 Thereafter, I type again `curl -v "GitHub Link"`, however, this time I receive  a Server Hello, confirming the re-established connection.
