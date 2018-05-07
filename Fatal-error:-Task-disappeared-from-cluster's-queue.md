### Summary

If you always get `Task disappeared from cluster's queue` fatal error, you need to check that `pidRegex`, `pidRegexCheckTaskRunning` and `pidColumnCheckTaskRunning` are properly configured in your `bds.config`

### Task disappear or bad configuration?

Sometimes clusters fail in ways that the cluster management system is unable to detect, let alone report the error.
It can happen that tasks disappear without any trace from the cluster (this is not as rare as you may think, particularly when executing thousands of tasks per pipeline).
For this reason, `bds` performs active monitoring, to ensure that tasks are still alive. If any task "mysteriously disappears", `bds` reports the problem and considers the task as failed.

**Incorrect `bds.config`**: Sometimes, the mechanism that `bds` uses to check tasks is not properly configured in your `bds.config`.
In this case, `bds` is unable to find the tasks even though they are running on the cluster which leads to the fatal error `Task disappeared from cluster's queue`

### How does task mechanism work?

Here is how bds executes tasks on clusters:

1. When you run a 'task' bds creates a shell script file
1. then bds runs the proper command to schedule the job (e.g. qsub)
1. bds parses the output of the previous command (e.g. qstat) in order to find the PID. Parsing is done by trying to find any match of 'pidRegex' (only the first match on the first line is used). If `pidRegex` is not configuredd, `bds` uses the whole line as PID. This is a reasonable default because many cluster systems only output the PID/TaskId when tunning the scheduling command
1. This PID is stored and used to check that tasks are running.




