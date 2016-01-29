# Notes on Single-Participant pScheduler

## Screen

Use of GNU Screen on the VM you set up is highly recommended.  If there’s interest, I can do a 30-minute brown bag session sometime and provide a full-featured screenrc file to get you started.

## The pScheduler Account

Yes, there is one.  This is in place as a stopgap until we start doing full integration with perfSONAR.  Changing to another account is a one-line change.  Since everything is going to end up HTTP-based, we might want to leave it that way so the `perfsonar` account can’t stomp on anything pScheduer is doing.

The `pscheduler` account can only be accessed via `su`.  It does not have a password, so you must be root to assume the UID.  If you set the system up with your own user account, this alias is handy:  `alias sup 'su - -c "su - pscheduler"'`

Any directions to run things below this point assume you're the `pscheduler` user.

## Runtime Services

Right now, the ticker (low-budget cron for the database) starts at boot.

The runner does not, although that may change in the near future.  To run the runner, execute `pscheduler-runner -v`.  This will execute in the foreground and spit out some information about what it's doing.  Leave off the `-v` to keep it quiet.  This program is not particularly bulletproof, so it may die if it encounters an error.  (Haven't seen that happen yet.)

## The Monitor

You can monitor what pScheduler is up to by running `pscheduler-monitor`.  Available switches:
```
     --sleep n   Sleeps for n seconds between checks.  The default
                 is 2.
     --uuid      Show task/run UUIDs instead of DB row IDs
```

## The Database

The `pscheduler` account has full access to the database without a password.  This will change at some point.

Files containing the host-unique database password and a full DSN are in `/etc/pscheduler` should you need them.

A list of interesting tables for browsing is forthcoming.  Meanwhile, if you want to know what's going on, use the monitor.

## Scheduling Tasks

You can schedule a task with a query like this:

```
SELECT * FROM api_task_add( $$
{
    "schema": 1,
    "schedule": {
        "duration": "PT5S",
        "repeat": "PT10S",
        "max_runs": 50
    },

    "test": {
        "type": "idle",
        "spec": {
            "schema": 1,
            "starting_comment": "Starting to sleep.",
            "parting_comment": "Done sleeping."
        }
    },

    "archives": [
        { "name": "bitbucket", "data": {} },
        { "name": "failer",    "data": {} }
    ]

}

$$, 'sleep', 0 );
```

The first argument is the full task specification as JSON, the second is the name of the tool to use and the third is the participant number (always `0` for now).  You will get back a row with the task's row ID and a meaningless slip figure.  **THIS API IS LIKELY TO CHANGE.**

Note that the scheduler is dumb as a box of rocks and will raise an exception if you try to add a task with runs that overlap with existing runs from other tasks.  (Slipped scheduling is coming with multi-participant.)  It is possible to get multiple tasks with multiple runs interleaved if you get the timing right.

All times are truncated to one-second boundaries.

You cannot stop a run in progress, although that's coming in the future, too.

If you want to peek at the results of runs, they're in the `run_result` table.  There will be API in the future for plucking this stuff out.


