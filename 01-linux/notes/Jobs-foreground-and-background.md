# Jobs Foreground and Background

## Key Concepts

- At most one job can be in the foreground at a time. But there doesn't have to be one: when at the prompt, and typing a command, no job in foreground.
- All other jobs sit in the background.
- Jobs can be paused/stopped in background or running in background. Brought to the foreground or sent to the background.

## Commands

- `jobs` - Shows all jobs currently running/stopped in the active shell.

- `[1]` `[2]` `[3]` - Each job is given a respective number, which increases as the list of jobs increases.

- `CTRL+Z` - Pauses a command and gives your prompt back.

- `CTRL+C` - Ends a job for good.

- `bg` - Sends a job to the background. Also resumes a paused/stopped job, running in the background.

- `fg` - sends a job to the foreground.

- `%1` `%2` `%3` - How you name a specific job.

- `&` - Starts a command in background as its run.

- `+`- next to a number means the current job, usually the most recently paused or started in the background. Plain `fg` or `bg` acts on this one.

- `-` - the previous job, the one before that current job. If `+` finishes, `-` job becomes the new `+`.

## Examples

(code examples)

## What I Learned

(your own summary)
