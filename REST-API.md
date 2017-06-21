**NOTE:**  This page is in the larval stage.

# General Information

## I/O Format

Unless otherwise noted, all URLs produce valid JSON as output.  URLs which take `PUT` or `POST` take valid JSON as input.

## Standard Parameters

All endpoints understand the following parameters:

`api` - An integer indicating which version of the API is being used, defaulting to `1` if not provided.  The API will, to the extent possible, emulate the behavior of older versions where applicable.

`pretty` - If present, JSON output will be pretty printed for better readability by humans.



# Administrative



## `/pscheduler/` - Root (API 1)
Test to see if the server is alive and functioning.

### GET
Retrieves a standard message
```
GET /pscheduler/ HTTP/1.1

"This is the pScheduler API server on somehost."
```

## TODO

```
@application.route("/", methods=['GET'])
@application.route("/exception", methods=['GET'])
@application.route("/hostname", methods=['GET'])
@application.route("/schedule-horizon", methods=['GET'])
@application.route("/clock", methods=['GET'])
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

