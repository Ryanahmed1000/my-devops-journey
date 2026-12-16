# Absolute and Relative Paths

## Key Concepts

- Absolute paths start at the root `/` and are used for fixed system locations that follow the Linux hierarchical structure. Also for scripts and when you are unsure where you are.

- Relative paths begin inside the directory you are currently in and are used for personal projects. They keep working when the whole project moves, to GitHub or another machine, because everything inside moves together.

- A links path starts from the folder the file sits in.

## Commands

- `/` - root symbol. When used at the start of a path, this indicates an absolute path (from root).
- `.` - means current directory or here.
- `..` - means one level above the current directory.
- `../..` - this means two levels above the current directory and every `..` added means another level above.
- `../../03-git` - going up then down, reaches folders sideways.

| Target is... | Path | Example from your repo |
| --- | --- | --- |
| in the same folder | just the name | `linux-basics-1.md` like in my current notes links |
| in a folder below | the folder, then the name | `labs/user-lifecycle.md` |
| in a folder above | `..` for each level up | `../../README.md` |
| in a folder beside | up with .., then down | `../../03-git/notes/README.md` |

## Examples

(code examples)

## What I Learned

(your own summary)
