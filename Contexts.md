**NOTE:  This page is a work in progress.**

**NOTE:  This page describes a feature which has not been released.**

# Introduction

pScheduler's supports a construct called a _context_ which allows certain user-specified changes to the execution context prior to execution of that tool running a test.  One example of such changes (and the only one implemented at this time) is the selection of a non-root network namespace on a Linux system to allow alternate routing.

This feature has several limitations that must be understood before using it:

 * Context changes are applied _only_ to the the tool used to run the test.
 * All pScheduler-to-pScheduler communication used to arrange the task run in the same context as the rest of pScheduler.  This means that you must use the the node specifiers built into tests (e.g., `source-node`, `dest-node` or `host-node`) to specify where pScheduler should connect.  **pScheduler cannot divine the participating nodes correctly when using contexts.**
 * Archiving is done in the same context as the rest of pScheduler.


# Basic JSON Syntax

Changing contexts is accomplished by providing a _context specification_ as a pair in the test specification.  The context specification is an array containing one sub-array per participant in the test:
```
{
    "context": [
        [ ... Contexts for Participant 0 ... ],
        [ ... Contexts for Participant 1 ... ]
    ]
}
```

Each sub-array contains zero or more objects, 

```
{
    "context": "network-namespace",
    "data": {
        "namespace": "123658-
    }
}
```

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

The archivers listed below are supplied as part of the standard distribution of pScheduler.

Note that all items listed in _Archiver Data_ are required unless otherwise noted.

## `bitbucket`

The `bitbucket` archiver sends measurement results to the [bit bucket](http://catb.org/jargon/html/B/bit-bucket.html) (i.e., it does nothing with them).  This archiver was developed for testing pScheduler and serves no useful function in a production setting.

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

The `esmond` archiver submits measurement results to the [esmond](http://software.es.net/esmond/) time series database using specialized translations of results for `throughput`, `latency`, `trace` and `rtt` tests into a format used by earlier versions of perfSONAR. If it does not recognize a test it will store the raw JSON of the pscheduler result in the `pscheduler-raw` event type. 

### Archiver Data

`url` - The URL for the esmond server which will collect the result.

`_auth-token` - Optional. The authorization token to be used when submitting the result.  Note that the `_` prefix indicates that this value is considered a secret and will not be supplied if the task specification is retrieved from pScheduler via its REST API.  If not specified, IP authentication is assumed. 

`measurement-agent` - Optional. The name of the pScheduler host that produced the result. If not specified, defaults to the endpoint pscheduler deemed the lead.

`retry-policy` - Optional. Describes how to retry failed attempts to submit the measurement to esmond before giving up.  The default behavior is to try once and then give up.

`data-formatting-policy` - Optional.  Indicates how the record should be stored.  Valid values are:
  * `prefer-mapped` - This is the default. It means that if test is type `throughput`, `latency`, `trace` and `rtt` than store using the traditional metadata and event types. If it does not recognize the result it will store as a `pscheduler-raw` record.
  * `mapped-and-raw` - Store both a mapped type and a raw record.  Will not store either if not a recognized type that can be mapped.
  * `mapped-only` - Only store a mapped type and do not store anything if it is not a known type
  * `raw-only` - Only store a `pscheduler-raw` record regardless of test type. 

`summaries` - Optional.  A list of objects containing an `event-type`, `summary-type` and `summary-window`.  If not specified, defaults to a standard set of summaries used by perfSONAR.  See the [esmond documentation](http://software.es.net/esmond/perfsonar_client_rest.html#base-data-vs-summaries) for more details on summaries.

`verify-ssl` - Optional.  Defaults to `false`. If enabled, check SSL certificate of esmond server against list of known certificate authorities (CAs).  See the [requests documentation](http://docs.python-requests.org/en/v1.0.0/user/advanced/#ssl-cert-verification) for more details on environment variables and other options for specifying path to CA store.

### Example
```
{
    "archiver": "esmond",
    "data": {
        "measurement-agent": "ps.example.net",
        "url": "http://ma.example.net/esmond/perfsonar/archive/",
        "_auth-token": "35dfc21ebf95a6deadbeef83f1e052fbadcafe57",
        "retry-policy": [
            { "attempts": 1,  "wait": "PT60S"   },
            { "attempts": 1,  "wait": "PT300S"  },
            { "attempts": 11, "wait": "PT3600S" }
        ]
    }
}
```



## `failer`

The `failer` archiver provides the same archiving function as `bitbucket` but introduces failure and retries a random fraction of the time.  This archiver was developed for testing pScheduler and serves no useful function in a production setting.

### Archiver Data

`fail` - The fraction of the time that archive attempts will fail, in the range `[0.0,1.0]`.

`retry` - The fraction of the time that archive attempts will be retried after a failure, in the range `[0.0,1.0]`.

### Example
```
{
    "archiver": "failer",
    "data": {
        "fail": 0.5,
        "retry": 0.75
    }
}

```


## `rabbitmq`

The `rabbitmq` archiver sends raw JSON results to [RabbitMQ](https://www.rabbitmq.com).

### Archiver Data

`_url` - An `amqp` URL for the RabbitMQ instance which will receive the result.

`routing-key` - Optional.  The routing key to be used when queueing the message.

`template` - Optional.  An JSON object containing data to be submitted to the queue.  Any pair whose value is a string that exactly matches `__RESULT__` will have the value replaced with the full JSON provided to the archiver by pScheduler.  Note that the `_` prefix in the name of this item indicates that this value is considered a secret and will not be supplied if the task specification is retrieved from pScheduler via its REST API.  If not specified, IP authentication is assumed. 

`retry-policy` - Optional. Describes how to retry failed attempts to submit the measurement to esmond before giving up.  The default behavior is to try once and then give up.


### Example
```
{
    "archiver": "rabbitmq",
    "data": {
        "_url": "amqp://rabbithole.example.org/",
        "routing-key": "bugs",
        "template": {
            "type": "measurement-result",
            "format": "pscheduler",
            "message": "__RESULT__"
        }
        "retry-policy": [
            { "attempts": 5,  "wait": "PT1S" },
            { "attempts": 5,  "wait": "PT3S" }
        ]
    }
}
```

## `syslog`

The `syslog` archiver sends the raw JSON result to the system log.

Note that because most syslog implementations cannot handle arbitrarily-long log messages, this archiver should not be relied upon for anything other than debugging.

### Archiver Data

`ident` - Optional.  The identification string to be used when submitting the log message.

`facility` - Optional.  The syslog facility to be used when the log entry is submitted.  Valid valies are `kern`, `user`, `mail`, `daemon`, `auth`, `lpr`, `news`, `uucp`, `cron`, `syslog`, `local0`, `local1`, `local2`, `local3`, `local4`, `local5`, `local6` and `local7`.

`priority` - Optional.  The syslog priority to be used when the log entry is submitted.  Valid values are `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info` and `debug`.

### Example
```
{
    "archiver": "syslog",
    "data": {
        "ident", "mytests",
        "facility", "local3",
        "priority", "warning",
    }
}
```
