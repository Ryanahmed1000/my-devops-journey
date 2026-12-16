# Aliases

## Key Concepts

- Aliases are shortcuts that allow you to create custom commands. These simply long commands that are used frequently.
- Point 2

## Commands

- `aliases` - Lists all the current custom commands.

- `alias hello='echo "Hello World"` - Creates a temporary alias of `hello` that outputs Hello World.

- To make it permanent, the command `alias hello='echo "Hello World"` needs to be entered into the .zshrc file found in ~/.zshrc or the bash version .bashrc file.

- `source .zshrc`- to load the current file in the active terminal or load a new terminal.

- To use aliases in scripts, you need to load alias expansion. By default, alias expansion is turned off in non-interactive shells. To enable it you have to write `shopt -s expand_aliases` under shebang at the top of a script.

## Examples

(code examples)

## What I Learned

(your own summary)
