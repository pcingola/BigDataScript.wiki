### Summary

If you always get `Task disappeared from cluster's queue` fatal error, you need to check that `pidRegex`, `pidRegexCheckTaskRunning` and `pidColumnCheckTaskRunning` are properly configured in your `bds.config`

### Task disappear or bad configuration?

Sometimes clusters fail in ways that the cluster management system is unable to detect, let alone report the error.
It can happen that tasks disappear without any trace from the cluster (this is not as rare as you may think, particularly when executing thousands of tasks per pipeline).
For this reason, `bds` performs active monitoring, to ensure that tasks are still alive. If any task "mysteriously disappears", `bds` reports the problem and considers the task as failed.

**Incorrect `bds.config`**: Sometimes, the mechanism that `bds` uses to check tasks is not properly configured in your `bds.config`.
In this case, `bds` is unable to find the tasks even though they are running on the cluster which leads to the fatal error `Task disappeared from cluster's queue`


### Definitions:

_taskID_: This is the unique task that bds uses internally to identify tasks.


_PID_: This is the processID / jobID that the cluster management system uses to identify the processes/jobs running in the cluster.

### How does task execution mechanism work?

Here is how bds executes tasks on clusters:

1. When you run a 'task' bds creates a shell script file.
1. then bds runs the proper command to schedule the job (e.g. qsub).
1. bds parses the output of the previous command (e.g. qsub) in order to find the jobs' PID. Parsing is done by trying to find any match of 'pidRegex' (only the first match on the first line is used). If `pidRegex` is not configured, `bds` uses the whole line as PID. This is a reasonable default because many cluster systems only output the PID when tunning the scheduling command.
1. This PID is stored and used to check that tasks are running.

### How does the task check mechanism work?

Bds checks every few minutes if all tasks are still running in the cluster. If any task mysteriously disappears from cluster, a fatal error is thrown.

1. In order to check if tasks are alive, bds runs a 'stat' command
1. then `bds` and parses the output of the 'stat' command. It splits the command's output into lines and parses each line using the regular expression defined in 'pidRegexCheckTaskRunning'. If nothing matches, it tries to split the line into columns and use the column defined in 'pidColumnCheckTaskRunning' as PID.
1. PIDs found executing the tasks are matched against all the PIDs found in this 'stat' command.
1. If any PID is **not** found, then a "missing counter" is incremented.
1. When the "missing counter" reaches a value (default is 3), the task is declared as missing and a fatal error is issued.




