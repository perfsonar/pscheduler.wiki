**NOTE:  This page contains development notes for a feature which is not yet implemented.  It will eventually be turned into documentation.**

# Priorities

pScheduler priorities are integer values, where a larger value takes priority over a smaller one.

When a task is due to start, 

The default priority is `0`.

Task requests can ask for any priority but should not assume 

of zero or less.  Any requested priority beyond zero 

# Limits

Priority evaluated _per-run_ with jq after checking limits.  Input will be the same as for the task rewriter, with the following functions available:

 * `adjust(n)` - Adjusts the priority by the integer value `n`.
 * `change(message)` - Adds a message to the diagnostics in the format `message (p)`, where `p` is the current priority.  Use this function after `adjust()` or `set()` to indicate that something has been done to the priority.
 * `classifiers` - Returns an array of stings containing the classifiers.
 * `classifiers_has(value)` - Returns a boolean indicating whether or not `value` is among the classifiers.
 * `default` - Returns the initial (default) priority, normally `0`.
 * `priority` - Returns the current priority.
 * `requested` - Returns originally-requested priority or `null` if there wasn't one.
 * `set(n)` - Sets the priority to the integer value `n`.

Return is an integer with the new priority for the run.


## Database & Daemons

Conflicts will have to take priority into account.  Do runs get booked if there's a higher-priority run already overlapping, or do we treat those as conflicts?



## JSON & CLI

Tasks will need a `priority` for the requested priority.