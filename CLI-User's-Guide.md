# Introduction

This page introduces basic usage of the pScheduler command-line interface.

You may wish to familiarize yourself with the [[nomenclature|Nomenclature]] and [[data types|Data Types]] before proceeding.

**NOTE:**  The CLI is not intended for programmatic control of pScheduler.  There is a ReST interface available for that purpose, and using that instead is strongly recommended.

## The `pscheduler` Command

Everything in the pScheduler CLI begins by running the `pscheduler` program and specifying a command and, optionally, arguments:

`% pscheduler` _command_ `[` _arguments_ `]`

A short-form alias, `psc`, is provided and can be used as a substitute.  This will be used throughout the rest of this guide.  Note that `psc` is an alias; if invoking the CLI in a script, it should be done in its longer form (`pscheduler`).

## Getting Help

At all points along the command line, using the `--help` switch will cause pScheduler to display a synopsis of the command so far, available options and, where appropriate, examples.


# Tasking Commands

These commands are used to give pScheduler work to do, monitor progress and display the results.

## `task` - Run a task

**Synopsis:**  `psc task [` _task-options_ `]` _test-type_ _test-options_

This command submits a task to pScheduler.

### The Basics

The simplest task that can be run is a one-shot test with no special options, such as this one which conducts a round-trip time (`rtt`) test betwen the local host and `ps.example.net` and display the results:

`psc task rtt --dest ps.example.net`

Note that the `--dest` option following `rtt` is a _test option_ specific to the test type being requested.  Each test has its own set of options, so what follows the test type will vary.  Most tests that have an option in common that serves the same purpose have consistent names between them.  For example, any test that involves sending data to another host (`rtt`, `trace`, `throughput`, `latency`) will specify the other hosts using the `--dest` option.

The `task` command has a set of its own options (_task options_) that go before the test type.  These options are related to how the task is run rather than what test is being conducted.  For example, the `--quiet` switch suppresses the diagnostic information that is usually produced.

`psc task --quiet rtt --dest www.perfsonar.net`

### Running Tests from Other Hosts

Many tests have a `--source` switch which specifies where the test should originate:

`host1%  psc task latency --source 12.34.56.78 --dest host3`

If the source is an address on another host, pScheduler will contact the pScheduler system on that host and attempt to submit the task there.  For example:

`host1%  psc task latency --source host2 --dest host3`

This will cause `host1` to contact `host2` ask it to measure latency between there and `host3`.

### Selecting Tool(s) for Tasks

By default, pScheduler will automatically select a tool for a task based on three factors:
* Availability of tools on each of the participating nodes that can conduct the type of test requested.
* The ability of those tools to carry out the test according to the parameters.  Not all tools are capable of making good on all of the parameters.  For example, `traceroute` is capable of setting the number of hops allowed by adjusting the time to live but `tracepath` is not.  In a `trace` test where this is requested, `traceroute` will list itself as able to participate but `tracepath` will not.
* A preference value hard-wired into each tool by its authors.  If multiple tools can carry out a task as requested, pScheduler will select one with the highest preference value or, in the event of a tie, the one that is alphabetically first.  The preference value is used to promote the use of newer, better tools while still keeping older, deprecated tools available for situations where they're required.

Using the `--tool` switch, the user can control what tool(s) pScheduler selects for a task:

`psc task --tool tracepath trace --dest www.perfsonar.net`

This will specify that the `tracepath` tool should be used for running the test.  Similarly, repeating the switch forms a list of acceptable tools with those specified earlier being preferred over those specified later.  For example:

`psc task --tool tracepath --tool paris-traceroute trace --dest www.perfsonar.net`

Whether or not tools are specified, a task where no available tool is capable of making the measurement will be rejected.

### Repeating Tasks

Any pScheduler task can be configured to run repeatedly by adding options to the `task` command:

* `--start` _timestamp_ - Run the first iteration of the task at _timestamp_.
* `--repeat` _duration_ - Repeat runs at intervals of _duration_.
* `--max-runs` _n_ - Allow the task to run up to _n_ times.
* `--until` _timestamp_ - Repeat runs of the task until _timestamp_.
* `--slip` _duration_ - Allow the start of each run to be as much as _duration_ later than their ideal scheduled time.  If the environment variable `PSCHEDULER_SLIP` is present, its value will be used as a default, and.  Failing that, the default will be `PT5M`.  (Note that the slip value also applies to non-repeating tasks.)

For example, to measure round-trip time 50 times once per hour:
`psc task --repeat PT1H --max-runs 50 rtt --dest pingme.example.com`

It is strongly recommended that repeating tasks apply as much slip as is tolerable to allow pScheduler to work around scheduling conflicts.  Larger slip values will will give tasks a better chance of executing.  For example:  `psc task --repeat PT1H --slip PT30M rtt --dest pingme.example.com`

Repeating tasks can be stopped using the `cancel` command.

### Exporting tasks to JSON

The JSON version of a task specification can be sent to the standard output without scheduling using the `--export` switch:

`psc task --export throughput --dest wherever --udp --ip-version 6 > mytask.json`

**NOTE:**  Tasks are not validated until submitted for scheduling, so it is possible to export invalid tasks.

### Importing tasks from JSON

A JSON file that was previously exported or generated elsewhere can be imported using the `--import` switch:

`psc task --import mytask.json throughput`

Test parameters may be changed on the fly by adding them to the command line after the test type:

`psc task --import mytask.json throughput --dest somewhere.else`

## `watch` - Monitor Runs of a Task

**Synopsis:**  `psc watch` _task-url_

This command waits for runs of a task to complete and displays their results as they're produced.  The _task-url_ is the URL provided by the `task` command when a task is submitted.

Breaking out of the program will have no effect on the task continuing to run.

**Example:** `psc watch https://ps.example.org/pscheduler/tasks/f1fc3a56-080c-46ec-a777-91c26460a233`


## `cancel` - Stop a Repeating Task from Running

**Synopsis:**  `psc cancel` _task-url_

This command cancels any future runs of the task specified by _task-url_, which is the URL provided by the `task` command when a task is submitted.  Any run of the task which is underway will continue to completion.

**Example:** `psc cancel https://ps.example.org/pscheduler/tasks/f1fc3a56-080c-46ec-a777-91c26460a233`



## `schedule` - Query the Schedule

**Synopsis:**  `psc schedule [ --host` _host_ `] [ ` _delta_ ` | ` _start_ _end_ `]`

This command asks pScheduler to fetch scheduled task runs from the past, present or future.

With no arguments, all runs for the next hour will be displayed.

With one (_delta_) argument, the schedule between now and some point in the past or future will be shown.  Deltas are ISO 8601 durations, with `-PT1H` meaning one hour in the past and `P1D` meaning one day in the future.

With two (_start_ and _end_) arguments, the schedule within a range of times will be shown.  Either argument can be a delta as described above (e.g. `-P2D`) or a ISO 8601 timestamp (e.g., `2016-09-04T12:34:56+0400`).

**Example:** `psc schedule -PT1H PT2H`

## `result` - Get Run Results

**Synopsis:** `psc result` _run-url_

This command retrieves and displays the results of a previous run of a task.

Note that pScheduler systems have a configurable retention period for old data (default one week), so run URLs will only be valid until the results have been purged from the system.

**Example:**  `psc result https://somehost/pscheduler/tasks/8035c79c-5a08-41bf-8fef-639739d1850c/runs/f2ee21f2-e49b-40b1-be5f-ee6e7efc1640`


# Other commands

## `debug` - Enable or Disable Debugging

**Synopsis:**  `psc debug [ on | off ] [` _service_ _..._ `]`

The `debug` command enables or disables the sending of debug output from pScheduler's internal components to the system log.  Specify the state by providing `on` or `off` as the first argument and optionally list the service(s) whose debug state you want to change.  The valid services are:

* `api` - REST API
* `archiver` - Transfer of run results to long-term storage
* `runner` - Execution of measurements
* `scheduler` - Scheduling of tests
* `ticker` - Periodic activities

If no services are specified, debugging on all are turned on or off.

This command must be run as the `pscheduler` user or `root`.


## `diags` - Produce a Diagnostic Dump

**Synopsis:**  `psc diags`

The `diags` command produces a very long file of diagnostic information useful in troubleshooting problems.  Normally, the output will be redirected to a file and sent to someone on the perfSONAR development team who will have requested it.  You must be the superuser (`root`) to run this command.