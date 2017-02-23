# Introduction

pScheduler's architecture features the concept of _archivers_, which send completed measurement results elsewhere for storage or processing.  Archivers are plugins, which means the set of destinations available for use with pScheduler can be easily expanded.

Archiving in pScheduler is reliable.  After each attempt to dispose of the result, the archiver plugin will tell pScheduler whether it succeeded and, if not, whether or not to try again and how long to wait before the next attempt.

# Basic JSON Syntax

Archiving is accomplished by providing an _archive specification_ in the form of a JSON object containing these values:

`archiver` - The name of the archiver to use.  (See list below.)

`data` - A JSON object containing archiver-specific data to be used in deciding how to dispose of the result.  This will be described in the _Archivers_ section, below.

`ttl` - The absolute amount of time after which the result should be discarded if not successfully archived, specified as an [ISO8601 duration](https://en.wikipedia.org/wiki/ISO_8601#Durations).  This value is optional and will be treated as infinite as not provided.

For example (commentary is not part of the specification):
```
{
    "archiver": "bitbucket",      Send to the archiver that goes nowhere.
    "data": { },                  The "bitbucket" archiver takes no specific data.
    "ttl": "PT12H"                Give up after 12 hours if not successfully archived.
}
```


# Archiving from the Command Line

pScheduler can be directed to send measurement results to an archiver by using the `--archive` switch followed by an archive specification.  

## Specifying Archivers

### Directly, as a String Literal

The archive specification may be added directly to the command line as a string literal containing its JSON:
```
% pscheduler task --archive '{ "archiver": "bitbucket", "data": {} }' trace --dest www.perfsonar.net
```

### Indirectly, From a File

If the argument given to the `--archive` switch begins with `@`, the remainder of the argument will be treated as the path to a JSON file containing an archive specification which will be opened, read and treated as if it had been typed in by hand.  (Note that the tilde (`~`) is not expanded to the user's home directory.  Use `$HOME` instead.)  For example:

```
% cat /home/fred/archive-to-bitbucket.json
{
    "archiver": "bitbucket",
    "data": {}
}

% pscheduler task --archive @/home/fred/archive-to-bitbucket.json trace --dest www.perfsonar.net
```

## Multiple Archivers

The results of a task can be sent to multiple archivers by using the `--archive` switch multiple times:
```
% pscheduler task \
      --archive @/home/fred/archive-to-esmond.json \
      --archive '{ "archiver": "bitbucket", "data": {} }' \
      trace --dest www.perfsonar.net
```

Other than system-imposed limits on the length of the command line, there is no limit on the number of archivers that may be specified as part of a task.

## Archiving as Part of a JSON Task Specification

Archive specifications can be added to a JSON task specification as an array of JSON objects as part of the `archives` pair:
```
% cat mytask.json
{   
    "schema": 1,
    "test": {
        "type": "trace",
        "spec": {
            "schema": 1,
            "dest": "www.perfsonar.net"
        }
    },
    "schedule": {
        "slip": "PT5M"
    },
    "archives": [
        {   
            "archiver": "bitbucket",
            "data": { }
        },
        {   
            "archiver": "syslog",
            "data": { "ident": "just-testing" }
        }

    ]
}

% pscheduler task --import mytask.json .
```
(Note that the `.` in the command above is a placeholder for the test type, which is imported from `mytask.json`.)



# Archivers

The archivers listed below are supplied as part of the standard distribution of pScheduler:

## `bitbucket`

The `bitbucket` archiver sends measurement results to the [bit bucket](http://catb.org/jargon/html/B/bit-bucket.html) (i.e., it does nothing with them).

### Archiver Data

This archiver uses no archiver-specific data.

### Example
```
{
    "archiver": "bitbucket",
    "data": { }
}
```

## `esmond`

The `esmond` archiver submits measurement results to the [esmond](http://software.es.net/esmond/) time series database using specialized translations of results for `throughput`, `latency` and `rtt` tests into a format used by earlier versions of perfSONAR.

### Archiver Data

`measurement-agent` - The name of the pScheduler host that produced the result.

`url` - The URL for the esmond server which will collect the result.

`_auth-token` - The authorization token to be used when submitting the result.  Note that the `_` prefix indicates that this value is considered a secret and will not be supplied if the task specification is retrieved from pScheduler via its REST API.

`retry-policy` - Describes how to retry failed attempts to submit the measurement to esmond before giving up.

### Example
```
{
    "archiver": "esmond",
    "data": {
        "measurement-agent": "ps.example.net",
        "url": "http://ma.example.net/esmond/perfsonar/archive/"
        "_auth-token": "35dfc21ebf95a6deadbeef83f1e052fbadcafe57",
        "retry-policy": [
            { "attempts": 1,  "wait": "PT60S"   },
            { "attempts": 1,  "wait": "PT300S"  },
            { "attempts": 11, "wait": "PT3600S" }
        ],

    },
}
```


## `failer`

TODO:  Write this.


## `rabbitmq` - xx

TODO:  Write this.


## `syslog`

TODO:  Write this.