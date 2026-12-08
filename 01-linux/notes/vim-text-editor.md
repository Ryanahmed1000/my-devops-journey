# VIM Text Editor

## Key Concepts

- VIM is a programmer's text editor. This command can be used to edit all kinds of plain text. Used to edit programs.
- Point 2

## Commands

`vim` - opens text editor.
`:set number` to show the numbers of each line.

## Examples

(code examples)

## What I Learned

- VIM has 4 different modes.

- Normal - Vim starts here 'home base'. For moving around and editing. - Requires Esc to get there.
- The below actions can include a number to specify how many times the action should occur.
- `b` to move back 1 word.
- `w` to move forward 1 word.
- `k` to move up one line.
- `j` to move down one line.
- `0` to go to the start of a line.
- `$` to go to the end of a line.
- `number(G)` to go to a specific line number.
- `{` to move to a previous blank line, good for reading paragraphs.
- `x` you can delete a single character where the cursor is present.
- `dd` deletes a whole line.
- `yy` copies a whole line.
- `p` pastes below the line the cursor is on.
- `P` pastes above the line the cursor is on.
- `u` undoes the previous action.
- `gg` straight to the top of a file.
- `G` to go straight to the bottom of the file.
- `Ctrl+U` to go up half a page.
- `Ctrl+D` to go down half a page.
- `/` the argument to find a specific pattern of words.
- `n` to find the next same pattern.
- `N` to go to the previous same pattern.

- Insert - For typing text, like a normal editor. Requires `i`, `a`, `I`, or `A` to get there.

- Visual - For selecting text first, then acting on it.
- Requires `v` to get there and selects characters the cursor is on.
- Requires `V` to get there and select whole lines.
- `y` to copy highlighted text and `d` to delete highlighted text.

- Command-line - For file and editor commands.
- Requires `:` to get there.
- `:w` to save.
- `:q` to quit.
- `:wq` to do both.
- `:q!` to quit without saving.
- `:set number` to make line numbers visible.
