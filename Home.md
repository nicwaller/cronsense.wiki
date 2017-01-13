# cronsense
Yet another cron wrapper.

## Niche
What makes cronsense unique?

- Sends metrics to graphite or statsd. Send metrics every minute while the job is still running. You can use this in Graphite to see how long jobs run, and whether there are overlapping jobs.
- Writes logfiles suitable for shipping to Logstash. (One file per user, in their home folder.)
- Writes "last state" files that show full output of the last run and all extra report data. Keeps only a single file per cron job by default, but has option to create new files for each run (use pid in filename) as long as admin configures logrotate to clean up the results.
- Touch a "last run" file in a consistent path to show the last time the cron job was executed. This can be used for integrating with other monitoring systems.
- No arguments or options. Only environment variables and config file in `~/.cronsense`
- Allow defining arbitrary metadata to be included in fault reports, like responsible person or link to an operations playbook.
- Define a timeout that triggers a fault notification. To detect long-running jobs. Especially useful when scheduling several jobs back-to-back. Report output includes percentage of time used, and time remaining or overtime.


## Functionality
- Default options:
  - PASS_STDOUT = False
  - PASS_STDERR = True
  - EXIT_ZERO_SILENT = True
- auto-detection of process name from command line, if not explicitly set in environment or via config file
- If no job name is specified, then guess the job name based on command being executed.
- Reads and reports on the exit code of the cron job process
- Provides some extra information when reporting faults:
  - hostname
  - uid and username / gid and group name
  - parent PID, cronsense PID, child process PID
  - All environment variables (same as cron already provides in `X-Cron-Env` mail headers)
- Sends emails if exit code is non-zero. By comparison, the default behaviour for cron is to ignore exit code and only look at stdout/stderr. Yes that's right, you can have a process that exits with an error code and no message is generated.

## Chef cookbook
- Chef cookbook integration
  - Add name of the Chef resource and cookbook to the run output
  - custom resource that mimics the cron resouce, but sets up cronsense
  - auto-populates cron schedule in config file
  - auto-populates chef name in payload extra metadata
  - fail the Chef run if attempting to set up cron with a binary that doesn't exist in /usr/bin:bin
  - configures logrotate, if applicable
  - set up symlinks to the per-user logfiles

## Comparison with
to be filled in later

## Future plans
- Measuring memory usage of cron jobs
- Slack integration
- Notify user-definable HTTP webhooks
- Include the cron schedule in the report, along with a calculation of the next run time and the job gap (time until next run) that helps to troubleshoot bad cron configuration. (The Chef cookbook provides the cron schedule automatically.)
- Detect and report on overlapping jobs.

## Out of scope
- This cron wrapper will never send email directly. If you want this, use a different cron wrapper.
- Never mind the idea of installing a failsafe wrapper into /bin. If cron jobs are trying to call cronsense, but cronsense is not installed, that's not our problem.