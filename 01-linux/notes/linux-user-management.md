# Linux User Management

## Key Concepts

- Adding, deleting and modifying users in Linux is an important port of Devops.
- This requires `sudo` command to do so.

## Commands

- `sudo useradd examplename` - 'useradd creates a new user or updates default new user information.

- `su - examplename` - Switches user to defined user.

- `whoami` - to check active user.

- `sudo usermod -aG sudo examplename` - `sudo` gives admin powers, `usermod` modifies user account, `-aG` adds a group at the end of the users current group of users, `sudo` used again to define what group is being attached to user, `examplename` is the target argument being the new user.

- `groups` - to check what groups the current active user is attached to.

- `sudo deluser examplename sudo` - `deluser`q removes a user of group from the system. By making `sudo` the target argument, here it's removing the `sudo` group. if the target argument was the user name, it would delete the user.

- `sudo gpasswd -d examplename sudo` - removes the user example name from the group.

- `id` - Example `id examplename`, prints user and group information. When user is omitted uses active user.

## Examples

(code examples)

## What I Learned

(your own summary)
