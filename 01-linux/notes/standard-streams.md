# Standard Streams

## Key Concepts

- There are three main standard streams of information within the Linux file system.
- `Standard Input`, is information inputted into the Linux system using a keyboard for example, this can also be information inputted into a file.
- `Standard Output`, is information outputted onto the terminal screen by the Linux file system, this can also be information outputted into a file.
- `Standard Error`, is error messages outputted by the linux file system that appears on the terminal screen.

## Commands

- `stdin` - Standard Input
- `echo "This is a test file" > input.txt` - Here we are using standard input to enter information and then use `>` to direct the output, into a file.

- `stdout` - Standard Output
- `echo "This is a test file" > output.txt` `cat < output.txt` the content of the file is outputted using `<` to direct it to a command that outputs it to our terminal screen.

- `stderr` - Standard Error
- `ls nonexistent` the terminal outputs `ls: cannot access 'nonexistent': No such file or directory` an error message. The error message can be directed into a file using `2>`. `ls nonexistent 2> error.txt`.

- `>` send the output into a file. Overwrites the content. `>>` appended version.

- `<` inputs the content of a file into a command.

- `2>` send the error message outputted into a file. This overwrites the content previously present in the file. `2>>` appended version.

- `&>` sends both the standard output and standard error message into a file. This overwrites the previous file content. `&>>` appended version.

- `<<` - Delimiter - means the marker for when something stops. Can be used as `cat << EOF > Script.sh` this is used to write lots of sentences and is only ended when EOF is entered. The EOF can be any word.

- `/dev/null` is a special "bin" device in `/dev` that throws away anything sent to it. Used to throw away error messages.

## Examples

(code examples)

## What I Learned

(your own summary)
