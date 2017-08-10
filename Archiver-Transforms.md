**NOTE:  This page describes a feature which will be released with perfSONAR 4.0.2.**

## Introduction

As part of an archive specification, pScheduler may be instructed to pre-process a run result before it is handed to the archiver plugin.  This is accomplished by adding a `transform` section to the archive specification:

```
{
    "archiver": "syslog",
    "data": {
        "ident": "user-task",
        "facility": "local4",
        "priority": "info"
    },
    "transform": {
        "script": "...JQ Script...",
        "raw-output": false
    }
}
```

The `script` is a string containing a valid script for the [jq JSON processor](https://stedolan.github.io/jq) version 1.5.  The value returned by the script should be JSON or plain text (see `raw-output`, below).

If the script returns a JSON value of `null`, pScheduler will discard the result and not pass it to the plug-in.  Because the transformation happens within pScheduler before any plugin code is invoked, this mechanism is a very efficient way to filter results and is preferred over writing custom plugins.

If `raw-output` is present and `true`, the output will be treated as plain text instead of JSON.

## Example Transforms

### Convert to Plain Text

```
    "transform": {
        "script": "\"Ran \\(.test.type) with \\(.tool.name)\"",
        "output-raw": true
    }
```

### Generate Different JSON
```
    "transform": {
        "script": "{ \"foo\": 123456, \"type\": .test.type, \"tool\": .tool.name }"
    }
```

### Archive Only One Test Type
```
    "transform": {
        "script": "if (.test.type == \"trace\") then . else null end"
    }
```

### Archive One Test Type, Log Others
```
    "transform": {
        "script": "if (.test.type == \"trace\") then . else \"Discarded unwanted \\(.test.type) test.\" end"
    }
```


### Drop and Transform
```
    "transform": {
        "script": "if (.test.type == \"idle\") then null else { \"foo\": 123456, \"type\": .test.type, \"tool\": .tool.name } end"
    }
```


### Summarize Trace Results
```
    "transform": {
        "script": "if (.test.type == \"trace\") then \"Trace to \\(.test.spec.dest), \\(.result.paths[0] | length) hops\" else null end"
    }
```

### Alternate JSON with Trace Hop List
```
    "transform": {
        "script": "if (.test.type == \"trace\") then { \"test\": .test.type, \"from\": .participants[0], \"to\": .test.spec.dest,  \"id\": .id, \"start\": .schedule.start, \"ips\": [ .result.paths[0] | .[].ip ] } else null end"
    }
```


