**NOTE:**  This page is in the larval stage.

# General Information

## Endpoints

The endpoints described below are relative to `https://<hostname>/pscheduler`.  It is possible (but not common) to run pScheduler on alternate ports; see [[Alternate Server Ports]] for more information.

## Common Parameters

All endpoints understand the following parameters as part of the query string:

`api` - An integer indicating which version of the API is being used, defaulting to `1` if not provided.  The API will, to the extent possible, emulate the behavior of older versions where applicable.

`pretty` - If present, JSON output will be pretty printed for better readability by humans.

## I/O Format

Unless otherwise noted, all URLs produce [JSON](http://json.org) as output.  URLs which take `PUT` or `POST` take valid JSON as input.


The remainder of this document breaks up the various endpoints by function.

# Administrative

## `/` - Root (Since API 1)
### GET
Retrieves a standard message as a string.
```
GET /pscheduler/ HTTP/1.1

"This is the pScheduler API server on somehost."
```

## `/api` - Application Programming Interface Version (Since API 1)
### GET
Retrieves the higest API version supported by the version of pScheduler on the server as a number.
```
GET /pscheduler/api HTTP/1.1

2
```

## `/clock` - System Clock (Since API 1)
### GET
Returns information about the state of the system's clock as an object containing the following pairs:
 * `time` - A string containing the current time as an ISO 8601 timestamp
 * `synchronized`- A boolean indicating whether or not the clock is synchronized to an external reference.
 * `source` - A string describing the source of the synchronization.  The sole value for this is currently `ntp`.  Not present if `synchronized` is `false`.
 * `reference` - A free-form string describing the external reference.  Not present if `synchronized` is `false`.
 * `offset` - A number indicating the number of seconds by which the system believes the time deviates from the source.
```
GET /pscheduler/clock HTTP/1.1

{
    "offset": 1.9788742065429688e-05,
    "reference": "secondary reference (3) from 107.170.0.6",
    "source": "ntp",
    "synchronized": true,
    "time": "2017-08-04T14:16:13.744876-04:00"
}
```

## `/hostname` - Server Host Name (Since API 1)
### GET
Retrieves the name of the host as the server knows it and returns it as a string.
```
GET /pscheduler/hostname HTTP/1.1

"pscheduler6.example.org"
```

## `/schedule-horizon` - Schedule Horizon (Since API 1)
### GET
Retrieves the amount of time in advance that this server is willing to schedule task runs.  Returns a string containing an ISO 8601 duration.
```
GET /pscheduler/schedule-horizon HTTP/1.1

"P1D"
```


# Tests
```
@application.route("/tests", methods=['GET'])
@application.route("/tests/<name>", methods=['GET'])
@application.route("/tests/<name>/spec", methods=['GET'])
@application.route("/tests/<name>/spec/is-valid", methods=['GET']) -- API 2
@application.route("/tests/<name>/tools", methods=['GET'])
@application.route("/tests/<name>/lead", methods=['GET'])


```

# Tools
```
@application.route("/tools", methods=['GET'])
@application.route("/tools/<name>", methods=['GET'])
```

# Archivers
```
@application.route("/archivers", methods=['GET'])
@application.route("/archivers/<name>", methods=['GET'])
@application.route("/archivers/<name>/data-is-valid", methods=['GET']) -- API 2
```

# Tasks
```
@application.route("/tasks", methods=['GET', 'POST'])
@application.route("/tasks/<uuid>", methods=['GET', 'POST', 'DELETE'])
@application.route("/tasks/<uuid>/cli", methods=['GET'])
@application.route("/tasks/<task>/runtimes", methods=['GET'])
```

# Runs
```
@application.route("/tasks/<task>/runs", methods=['GET', 'POST'])
@application.route("/tasks/<task>/runs/<run>", methods=['GET', 'PUT', 'DELETE'])
@application.route("/tasks/<task>/runs/<run>/result", methods=['GET'])
```

