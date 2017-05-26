**NOTE:  This page describes a feature which has not been released.**

## Introduction

The pScheduler limit system's `ip-cidr-list-url` identifier may be instructed to pre-process the data it fetches before it is interpreted.  This allows the identifier to understand JSON data without having to rely on additional software by converting it into a plain-text, newline-separated list of CIDR blocks.

The transformation is accomplished by adding a `transform` section to the identifier:

```
{
    "name": "example",
    "description": "Example",
    "type": "ip-cidr-list-url",
    "data": {
        "source": "https://www.example.com/our-cidr-blocks.json",
        "transform": {
            "script": "...JQ Script...",
            "raw-output": true
        },

    }
}
```

The `script` is a string containing a valid script for the [jq JSON processor](https://stedolan.github.io/jq) version 1.5.  The value returned by the script should be JSON or plain text (see `raw-output`, below).

If `raw-output` is present and `true`, the output will be treated as plain text instead of JSON.

## Example Identifier Transforms

### Identify Amazon Web Services IP Blocks
```
{
    "name": "aws",
    "description": "Amazon Web Services",
    "type": "ip-cidr-list-url",
    "data": {
        "source": "https://ip-ranges.amazonaws.com/ip-ranges.json",
        "transform": {
            "script": '.prefixes[].ip_prefix, .ipv6_prefixes[].ipv6_prefix',
            "raw-output": true
        },
        "update": "P1D",
        "retry": "PT4H",
        "exclude": [
            "10.0.0.0/8",
            "172.16.0.0/12",
            "192.168.0.0/16"
        ],
        "fail-state": false
    }
}
```