*This page is a work in progress.*

# Introduction

TODO: Write this.

You may wish to familiarize yourself with the [[nomenclature|Nomenclature]] and [[data types|Data Types]] before proceeding.

## The `pscheduler` Command

Everything in the pScheduler CLI begins by running the `pscheduler` program:

`% pscheduler`

A short-form alias, `psc`, is provided and can be used as a substitute.  This will be used throughout the rest of this guide.

## Getting Help

At all points along the command line, using the `--help` switch will cause pScheduler to display a synopsis of the command so far, available options and, where appropriate, examples.


# Tasking Commands

## `task` - Run a task

**Synopsis:**  `psc task ` _task-options_ _test-type_ _test-options_

This command submits a task to pScheduler.

### The Basics

`psc task rtt --dest ps.example.net`

`psc task throughput --dest there.example.org`

`psc task throughput --source here.example.org --dest there.example.org`

`psc task throughput --source there.example.org --dest elsewhere.example.org`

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
* `--slip` _duration_ - Allow the start of each run to be as much as _duration_ later than their ideal scheduled time.

For example, to measure round-trip time 50 times once per hour:
`psc task --repeat PT1H --max-runs 50 rtt --dest pingme.example.com`

It is strongly recommended that repeating tasks apply as much slip as is tolerable to allow pScheduler to work around scheduling conflicts.  Larger slip values will will give tasks a better chance of executing.  For example:  `psc task --repeat PT1H --slip PT30M rtt --dest pingme.example.com`


## `watch` - Monitor Runs of a Task

**Synopsis:**  `psc watch` _task-url_

**Example:** `psc watch https://ps.example.org/pscheduler/tasks/f1fc3a56-080c-46ec-a777-91c26460a233`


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