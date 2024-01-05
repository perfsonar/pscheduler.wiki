Notes:

 * The `enumerate` methods of all plugin types take no input and are not listed below.
 * The use of `"#": "..."` as comments is not standard JSON but 

## Test Plugins

### cli-to-spec
This method can usually also be invoked directly on the command line without input.
```
[ "arg1", "arg2", ... ]
```

### participants
```
{
    "#": "Test spec for plugin's test type",
    "param-1": "value-1",
    "param-2": "value-2",
}
```

### result-format
This method takes an optional command-line argument, the MIME type for the output (`text/plain` or `text/html`).
```
{
    "#": "Result for plugin's test type",
    "param-1": "value-1",
    "param-2": "value-2",
}
```

### spec-format
This method takes an optional command-line argument, the MIME type for the output (`text/plain` or `text/html`).
```
{
    "#": "Test spec for plugin's test type",
    "param-1": "value-1",
    "param-2": "value-2",
}
```

### spec-is-valid
```
{
    "#": "Test spec for plugin's test type",
    "param-1": "value-1",
    "param-2": "value-2",
}
```

### spec-to-cli
```
{
    "#": "Test spec for plugin's test type",
    "param-1": "value-1",
    "param-2": "value-2",
}
```


## Tool Plugins

TODO


## Archiver Plugins

TODO


## Context Plugins

TODO